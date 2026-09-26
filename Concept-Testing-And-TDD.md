<!--meta
type: concept
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - .specify/memory/constitution.md
  - AGENTS.md
  - package.json
related: [Source-Constitution, Guide-Validation-Gate, Concept-Personality-Gate]
-->

# Testing And TDD

Testing and TDD is constitution principle P10 plus the repository workflow that
enforces behavior changes through tests.

The constitution says all non-trivial logic must have unit tests. Pull requests
that add or modify behavior must include corresponding test coverage. Trivial
glue code can be exempt, but the bar for "trivial" is high; when in doubt,
test.

This repo uses a mandatory RED-GREEN-REFACTOR loop for production code:

1. **RED**: write a test that asserts the desired behavior and run it. It must
   fail for the intended behavioral reason, not because of a setup error.
2. **GREEN**: write the minimum production code that makes that test pass.
3. **REFACTOR**: clean up the design while preserving behavior. If refactoring
   changes behavior, start another RED step first.

The loop repeats for each behavior. Bug fixes start with a failing regression
test. Features start with a test for the user-observable behavior. Refactors
that should not change behavior are protected by existing tests.

The final repository gate is:

```sh
pnpm run validate
```

`package.json` defines that gate as:

```text
lint -> format:check -> typecheck -> build -> test
```

Concretely, it runs ESLint, Prettier check, TypeScript build mode, workspace
builds, and workspace tests. All five must pass before work is considered
complete.

For Max Height, tests also protect the constitutional priorities. Personality
behavior is guarded by [[Concept-Personality-Gate]], fallback behavior by
[[Concept-Graceful-Degradation]], and supply-chain or CI behavior by
[[Concept-Supply-Chain-Discipline]].

Documentation-only changes do not require the validation gate unless they
change executable examples or documented commands. Production code changes do.

When a targeted test is available, run it during the RED and GREEN steps, then
run the full validation gate before completion.

See also: [[Guide-Validation-Gate]], [[Source-Constitution]].
