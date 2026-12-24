<!--meta
type: component
status: draft
updated: 2026-12-23
verified: 2026-12-23
sources:
  - specs/004-continuous-delivery/spec.md
  - specs/004-continuous-delivery/research.md
  - .github/workflows/release.yml
  - .github/scripts/release-lib.sh
  - packages/infra/lib/delivery/cli.ts
  - https://github.com/quattro004/Agent004/pull/125
  - https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
  - https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
  - https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_BatchDeleteImage.html
  - https://github.com/actions/runner/blob/55f52e57985ab40b2bce0e5747564787525abaae/src/Runner.Worker/JobExtension.cs
related: [Guide-Deployment, Component-Infra-Stacks, Concept-Credential-Hygiene, Concept-Supply-Chain-Discipline, Gotchas]
-->

# Component: Release workflow

How a merged commit reaches production without the owner running `cdk deploy`.
**Status: draft.** It lives on the `004-continuous-delivery` branch (PR #125),
not yet on `main`, and `release.yml` ships **disabled** until the supervised
pilot (spec 004, FR-016). Everything below was checked against the code and
against stubbed `aws` and `gh`; none of it has run against real AWS or GitHub.
The pilot-only items are one list, tasks T063 in
`specs/004-continuous-delivery/tasks.md`.

The design is spec 004 (`research.md`, `contracts/`), authoritative while it is
being implemented. This page keeps what the spec does not: the traps the review
of PR #125 found, each of which looked correct until someone read it closely.

## Shape

`release.yml` runs three jobs: `gate` (is this commit allowed to prepare?),
`prepare` (build, create change sets, no approval) and `release` (the owner
approves, then execute and verify). Shell stays thin: `release-lib.sh` holds the
helpers, and every **decision** is a command in `packages/infra/lib/delivery/`
(`cli.ts`), unit-tested and exiting 0 (ok), 1 (a refusal) or 2 (bad input or an
invalid record). Workflow shell has no unit test (only a YAML parse, `bash -n`
on each `run:` block and a pin test), so a decision made in bash is unproven;
see [[Guide-Validation-Gate]].

## Traps

These are the rules a change to the workflow must keep. Each is on the
[[Gotchas]] list.

**1. `errexit` is off inside `$(...)`, `if` conditions and `&&`/`||` lists.**
`shell: bash` runs `-eo pipefail`, but a failing command in those contexts does
not stop the script. `changed_paths` ran `git diff` inside `$(...)`, so a failed
diff produced an empty list and a persona change classified as routine,
skipping the golden-set approval: a fail-open on the gate that exists to stop
exactly that. The fix writes `git diff -z` to a file at the top level of the
step, where failure stops the job, and the CLI treats a missing file as an error
(`release.yml` near line 283). Any read that feeds a decision must fail closed.

**2. A newly queued run replaces the pending one in a concurrency group.**
A group holds one running and one pending run, and a newer run takes the
pending slot ([GitHub Docs][concurrency]). CI fires `release.yml` for every
completed run, including failed and cancelled ones that only skip, so a failed
CI run could cancel the one real candidate waiting behind an approval. Only a run
that can prepare joins `max-height-production`; every other run takes
`release-ignored-<run_id>` (`release.yml` lines 28 to 44). The group expression
must stay equal to the `gate` job's `if:`.

**3. A job output that contains a masked value is dropped.** The runner skips
any job output where `SecretMasker.MaskSecrets(value) != value`, with the
warning `Skip output '...' since it may contain secret`
([runner source][runner]; [GitHub Docs][syntax]). The account ID is masked, so
an ARN cannot cross jobs as an output. `prepare` hands `release` only the change
set UUID, and `plan-execute` matches it against what is observed.

**4. `batch-delete-image` returns HTTP 200 with a `failures` list.** The exit
status says nothing about whether an image was deleted
([ECR API][ecr]). `check-image-delete` reads the list, counts failures by an
allow-listed code and never echoes the reason or image ID; `ImageNotFound` is
not a failure, since the goal is that the image is gone.

**5. Approval binds to what `prepare` staged, not to a name.** The release
checks the SHA-256 of the stored record against the one `prepare` output, then
executes by change set **ARN**, so a change set deleted and recreated under the
same name is not run in its place. `prepare` can write only `candidates/*` and
`pointers/latest-candidate.json`; only `release` writes `releases/*` and
`pointers/known-good.json` (`specs/004-continuous-delivery/contracts/delivery-iam.md`,
property 9). Record writes chain
on their own ETags (`record_put`), so a write that lost a race fails instead of
overwriting.

**6. Each step is a fresh shell, and a loop can swallow its own list.**
Each step runs in a fresh shell, so a helper from `release-lib.sh` is missing
unless that step sources it. A `while read` loop reads stdin, and `aws`, `gh` and
the cmd.exe interop shim swallow it, so a later item is silently skipped (a probe
dropped 5 of 105 images). Loops read their list from a file on a dedicated fd
(`<&3`), and `release-workflow.test.ts` rejects process substitution and any
loop that does not.

**7. Validation errors must not echo input.** `record.ts` names the failing rule,
never an unknown field name from a record the prepare role wrote, because that
text reaches the public log.

**8. The decision is made late, and a window always remains.**
`plan-execute` rereads the `main` head, latest candidate and baseline just before
the change set starts, and the known-good commit is trusted as the diff base only
while production's live template hashes match it (tasks C40, C41). The site
archive is pinned to an S3 object version and rechecked around the frontend
stack, but after that stack the check can only detect, not prevent (C42).

**9. Cleanup trusts the repository listing, never a record.** The prepare role
writes `candidates/` records, so a digest in one is not proof the image is ours.
Cleanup lists the bootstrap repository and deletes only images whose tags are all
`md-release-*` and outside the keep set; records only protect. The listing also
reclaims an image staged by a run that failed before writing a record (C43).

**10. Cleanup keeps what production runs now, and one hole is accepted.** A
manual Agent deploy publishes `md-release-*` images and moves production without
a record or the concurrency group, so cleanup reads the live runtime's image
digest itself (`liveDigest`) and keeps it, and rechecks each image's tags with
`check-image-tags` (a non-empty list, all `md-release-*`) because a jq test that
accepted `null` and `[]` let an untagged image through (C44). Do not deploy the
Agent by hand while a release runs. The prepare role's `PutImage` can still tag
an unrelated image into the delete set; the owner accepted that rather than
stop reclaiming images from runs that failed before release (T066).

**11. A change set and the site archive are checked against what the run
built.** `prepare` compares each change set's original template hash with the
synthesized one (`check-change-set-templates`) and unzips the recorded site
archive version to `diff -r` it against `cdk.out/asset.<hash>` (C45). Both
assumptions are unverified until the pilot (T063). On a known-good mismatch the
record's `deployedCommitBefore` is `unknown`, and the summary sanitizer has no
hex-neighbour exemption, so reason text cannot hide an account ID (C46).

**12. A tag that already exists is not proof of its content.** cdk skips the
build and the push when `md-release-<hash>` exists, and the prepare role can
write any tag, so a pre-created tag would make the recorded digest the
attacker's and `release`'s live-digest check circular. `prepare` runs
`check-image-provenance` first: an image this run built must match the
registry, and a reused one must equal the known-good record's or the running
image's digest (C47). A rerun whose unreleased image is neither fails closed
until the source changes or the owner deletes the tag. A compromised running
job can still misreport, which is accepted. The docker `.Id` meaning and the
manifest shape are unverified until the pilot (T063). Two smaller traps from
the same review: `get-object --version-id` needs `s3:GetObjectVersion` (C48),
and a header check must read values, since an empty CSP or `max-age=0` has
every header name (C49).
## Decisions worth knowing

- **`RELEASE_ENABLED` gates the workflow.** The repository variable
  `vars.RELEASE_ENABLED == 'true'` is in both the gate `if:` and the concurrency
  group, so a clone or a re-enabled workflow does nothing until the owner sets it
  (C39). The variable name is this branch's choice, not a spec number.
- **The site marker is a content hash, not the commit SHA.** `release.json`
  holds a SHA-256 over every file the site serves
  (`packages/frontend/scripts/releaseMarker.ts`), and verification requires the
  live site to return the recorded value. A commit SHA would change the site
  asset hash on every commit, so no commit could classify as a no-op and every
  docs, spec or wiki merge would need approval. Identical content hashes
  identically.
- **The stranded-record sweep is in `release`, not `prepare`.** The prefix split
  (trap 5) leaves the prepare role unable to write `releases/`.
- **`deployment: false` on both environment jobs is unverified.** GitHub
  documents that required reviewers and branch policies still apply. It does not
  say the OIDC `sub` claim stays `environment:<name>` or that the approvals API
  still names the approver; both roles' trust depends on them. The pilot checks
  both (T063); if either differs the job fails closed and the setting comes off.

[concurrency]: https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
[syntax]: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
[runner]: https://github.com/actions/runner/blob/55f52e57985ab40b2bce0e5747564787525abaae/src/Runner.Worker/JobExtension.cs
[ecr]: https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_BatchDeleteImage.html

See also: [[Guide-Deployment]], [[Component-Infra-Stacks]], [[Concept-Credential-Hygiene]], [[Index]].
