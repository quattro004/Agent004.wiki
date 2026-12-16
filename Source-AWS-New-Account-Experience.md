<!--meta
type: source
status: current
updated: 2026-11-02
verified: 2026-11-02
sources:
  - https://builder.aws.com/content/3Jjk5VP4G85LdDg3plnLLaDLXbF/the-new-way-to-start-on-aws
  - https://aws.amazon.com/blogs/aws/aws-reimagines-the-getting-started-experience/
  - https://builder.aws.com/content/3KhRoY1377bjJA9xiynASsbuSeq/aws-launched-hard-spend-limits-heres-how-they-work
  - https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html
  - https://docs.aws.amazon.com/accounts/latest/reference/create-spend-limit.html
  - https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html
  - https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html
  - https://docs.aws.amazon.com/accounts/latest/reference/activate-advanced-features.html
  - https://docs.aws.amazon.com/accounts/latest/reference/upgrade-account.html
  - https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html
  - https://docs.aws.amazon.com/accounts/latest/reference/scps-and-rcps-for-projects.html
  - https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
  - https://windowsforum.com/news/aws-new-sign-up-puts-us-projects-in-ohio-limits-control.444941/
related: [Decision-AWS-Account-Plan, Concept-Budget-Ceiling, Component-Infra-Stacks, Source-Spec-003, Gotchas, Index]
-->

# Source: AWS's new account experience and spend limits

AWS's "Sign up for AWS (new)" path, read on 2026-11-02. It is a **separate
account type** for new customers, rolling out gradually. Its headline feature
for us is the **spend limit**, a cap that pauses a project instead of only
sending an email. The builder pointed at it on 2026-11-02 while considering
raising the monthly ceiling to $20 ([[Concept-Budget-Ceiling]]).

Nothing is adopted here. The decision it feeds is on
[[Decision-AWS-Account-Plan]].

## What it is

- **Sign-up.** Email, Google, GitHub, Apple or Amazon. Most new customers need
  no card and get $100 in Free Tier credits, plus up to $100 more for
  activities. Some applicants are ineligible for the Free Tier and go straight
  to the Paid plan.
- **Projects.** A project is an AWS account plus sharing settings. All your
  projects form an AWS Organization that AWS manages, with Identity Center
  and managed SCPs and RCPs. Collaborators join by email; there are no IAM
  users to create. A Builder ID owns each project account instead of a root
  user.
- **Existing accounts are untouched.** AWS says the experience is for *new*
  sign-ups only. A new project is a new account.
- **Agent setup.** The console offers a prompt that configures a coding agent
  with the AWS CLI and the Agent Toolkit for AWS.

## Spend limits

All of this is from AWS's *Create a spend limit* page unless noted.

| Property | Value |
| --- | --- |
| Scope | One **project** (account). Up to 10 projects. Only the owner can change it |
| Plan | **Paid plan only.** A Free plan account must upgrade first, and keeps its credits |
| Minimum | The greater of **$20/month** or AWS's *conservative estimate* of your spend. Month-to-date, running resources and the prior month all feed it. A busy prior month becomes the floor |
| What it caps | Pre-tax monthly cost. A ceiling, not a fee: a $50 limit with $32 of use bills $32. The page says limits "exclude credits"; whether that means credits do not reduce the counted spend is not spelled out, so treat it as unverified |
| Mechanism | A type of AWS Budget |
| Notifications | 50%, 75% and 90% of the limit, and when on track to hit it within 10 days |
| At the limit | The **whole project is paused** and all resources stop. Data is kept. Raising the limit reactivates it, and some resources need a manual restart |
| Pause timeout | Untouched for **90 days**, AWS deletes the project data. Reminders at 60, 30 and 2 days |

Three optional **early controls** act before the limit:

| Control | About when | What happens |
| --- | --- | --- |
| Stop new resource launches | 7 days out | An AWS-managed SCP denies *create* actions. Running resources keep running; auto-scaling cannot add instances. The SCP's deny list (tail read 2026-11-02) includes `cloudformation:CreateStack`, `cognito-idp:CreateUserPool`, `secretsmanager:CreateSecret`, `kms:CreateKey` and `ecr:CreateRepository` |
| Pause idle resources | 5 days | Compute Optimizer idle findings. Only EC2, RDS and SageMaker endpoints today, so **none of our services** |
| Pause top cost drivers | 4 days | Picks the highest-cost active resources among EC2, RDS, **Lambda**, **Bedrock** and SageMaker. AWS says it can prevent a runaway Lambda or Bedrock spike. A secondary source says it disables Lambda event-source mappings and triggers; not confirmed in AWS's own pages |

AWS says limits suit "experimentation, learning, and sandbox workloads" and
production use "when it is acceptable to have a brief pause". A fan project for
friends fits that.

**Latency is not documented.** The limit is a Budget, and
[[Concept-Budget-Ceiling]] records that Budgets data lags by hours. Whether
spend limits enforce faster is not stated. Do not assume the in-path breaker
becomes redundant.

## The trade-offs that matter for Max Height

### 1. Region is pinned, and ours is us-west-2

AWS assigns the project's Region by the contact-address country. For the
United States it is **US East (Ohio), `us-east-2`**. The choice cannot be
changed, and changing the address later does not move it. The comparison table
says "Select a specific AWS Region" is **No** for the new experience.

AWS's managed SCP goes further. As read on 2026-11-02, it denies almost every
action outside the project's Region, `us-east-1` and `us-west-2`, and in
`us-west-2` it allows only a short list: Bedrock inference calls such as
`InvokeModel`, plus a few console and identity actions. **A new-experience
account could not host our `us-west-2` stack.** Everything the specs cost and
test in Oregon would move to Ohio. AWS's regional-availability catalog (queried
2026-11-02) lists `AWS::BedrockAgentCore::Runtime`, `AWS::Cognito::UserPool`,
`AWS::CloudFront::Distribution`, `AWS::ApiGatewayV2::Api`, Polly
`SynthesizeSpeech` and Bedrock Runtime `InvokeModel` as available in **both**
`us-east-2` and `us-west-2`, so the resource types exist in Ohio. Still **not
verified** for Ohio: Haiku 4.5 profile behavior and the prices. The cost
model's Oregon-sourced rates ([[Source-AWS-Infrastructure-Pricing]],
[[Source-AgentCore-Pricing]]) would need re-reading for `us-east-2`.

### 2. Advanced features and spend limits are mutually exclusive

"Activate advanced features" is the way out, and it is **one-way**. It must
follow the upgrade to the Paid plan. It unlocks Regions and the full service
catalog, but AWS states: *"If you have a spend limit for any of your AWS
accounts, it is removed ... You cannot create a spend limit if you activate
advanced features."* The comparison table agrees: spend limits are Yes for
new, No for advanced. So a spend limit and a free choice of Region cannot
coexist. An advanced-style account, which is what a classic sign-up gives, has
only Budgets and Budgets actions.

### 3. Cross-Region inference is ambiguous

AWS's supported-services page says "Multi-Region or cross-Region features are
not supported for any services", for the Free Tier list **and** the Paid plan
list. Yet the managed SCP explicitly allows Bedrock inference actions in
`us-east-1`, `us-west-2` and the project Region. Read together, inference
profiles may work while cross-Region features of other services do not. That is
an inference from the policy, not a documented guarantee.

### 4. Other limits

- Lambda@Edge is unsupported. Our CloudFront Function plan is unaffected.
- AWS Marketplace access is "Bedrock and Free only". Claude bills through
  Marketplace, so Anthropic models still work.
- No net-terms billing, and no HIPAA or SEC designation. Irrelevant to us.
- Several AWS pages say the account's Organization, SCPs and RCPs are managed by
  AWS. Our CDK stacks create IAM roles and a budget stack with a hard-stop
  Lambda. Whether the managed SCPs allow everything `BudgetStack` and
  `CognitoStack` do is **not verified**. The SCP forbids creating, changing or
  deleting roles under `role/managed/`, which our roles do not use.

The builder confirmed on 2026-11-02 that the current account is **classic**, so
everything above is background for a possible *new* account, not a description
of the current one.

## Where our current wiki claim came from

[[Decision-AWS-Account-Plan]] and [[Gotchas]] say the Free plan documents no
cross-Region inference. That sentence is on the **new-experience** supported
services page, which describes the new account type. AWS's general
[Choosing a plan](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
page, which describes the Free and Paid plans on any account, lists no such
restriction. The builder's account is **classic** (confirmed 2026-11-02), so
the Free-plan reason for rejecting cross-Region inference never applied. The
wiki's claim is withdrawn and the sentence stays only as history.

## Dates and sources

- Primary: AWS News Blog launch post (screenshots uploaded 2026-08-19), the
  Account Management User Guide pages above, and an AWS builder-center post
  (2026-10-15) saying spend limits launched in September 2026.
- Secondary: a WindowsForum write-up of The Register (2026-09-18), used only
  for the Lambda behavior above and flagged where unconfirmed.
- Credits: the launch post says $100, another AWS announcement reportedly says
  "up to $200", and the user guide says $100 plus up to $100 in activities.
  Treat credits as onboarding help, not a budget input.

See also: [[Decision-AWS-Account-Plan]], [[Concept-Budget-Ceiling]],
`specs/003-architecture-review/`, [[Index]].
