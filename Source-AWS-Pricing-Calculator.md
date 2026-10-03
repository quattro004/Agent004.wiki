<!--meta
type: source
status: current
updated: 2026-10-03
verified: 2026-10-03
sources:
  - https://calculator.aws/#/
  - https://docs.aws.amazon.com/pricing-calculator/latest/userguide/getting-started.html
  - https://docs.aws.amazon.com/pricing-calculator/latest/userguide/save-share-estimate.html
  - https://aws.amazon.com/calculator/calculator-assumptions/
  - https://docs.aws.amazon.com/cost-management/latest/userguide/pricing-calculator.html
  - https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/faqs/
related: [Concept-Budget-Ceiling, Source-AgentCore-Pricing, Source-Amazon-Polly, Source-Amazon-Nova-Lite, Decision-LLM-Model-Selection, Index]
-->

# Source: AWS Pricing Calculator

AWS's tool for estimating what a set of services will cost, at
<https://calculator.aws/#/>. Read on 2026-10-03 from AWS's documentation, not
from the calculator itself. The calculator renders client-side, like the
pricing tables ([[Gotchas]]): fetching the URL returns about 2.7 KB of script
loaders and no content. Its service list and rates must be read in a browser.

**Why it is here.** A rate card such as [[Source-AgentCore-Pricing]] prices
one service. The calculator prices a whole stack. The builder plans to price the
as-built stack in it once the architecture review's infrastructure choices are
implemented, then compare that estimate with a month of measured spend. That
comparison is how we find out whether an AI agent really runs for the
**$10/month** in [[Concept-Budget-Ceiling]]. The calculator comes *after*
implementation; it does not replace the pre-implementation cost estimate the
constitution's quality gate requires.

## Two calculators, not one

AWS runs two separate experiences, and they differ in ways that matter on a $10
budget.

| | Public calculator | In-console Pricing Calculator |
| --- | --- | --- |
| Where | `calculator.aws` | Billing and Cost Management console |
| Needs an account | No | Yes |
| Cost | Free | Workload estimates free; **bill estimates: five free per calendar month, then $2 each** |
| Free Tier | **Excluded** unless a service says otherwise | The FAQ says it may assume free-tier eligibility from your last anniversary bill (unverified for our account) |
| Rates | Public On-Demand | Before or after discounts, chosen at creation and fixed afterwards |
| Saving | A public share link, stored on AWS servers | Saved in the account |
| Export | CSV or PDF; PDF and JSON exports include the share link | JSON or CSV |
| Usage history | None | Can import historical usage, and can import a public estimate's URL |

## Assumptions that bear on us

From the getting-started guide and the published calculator assumptions:

- **It prices gross.** The public calculator "assumes that you aren't using the
  Free Tier and doesn't include any expiring Free Tier". That suits us. A
  credit-funded account's real cost is only visible gross of credits, so the
  calculator and a pre-credit spend measurement share a basis. Whether a
  service's *always-free* allowance is subtracted depends on the service ("unless
  it's specifically called out otherwise"), so check each service's form.
- **It is not a quote.** Actual usage decides the bill, and taxes are excluded.
- **Anything left out is simply missing.** "If you use AWS services that you did
  not include in your estimate, then your estimate will differ from your actual
  bill." The easy ones to forget are log storage, container-registry storage and
  data transfer. Infrastructure with no log retention setting keeps logs
  forever, so the log line grows every month.
- **The Region matters.** Prices vary by Region, so price the stack in the
  Region it deploys to. [[Decision-LLM-Model-Selection]] records a Bedrock rate
  that differs between Regions.
- **A month is 730 hours.** That is 365 × 24 / 12, with no allowance for leap
  years. The 12-month figure is 12 × monthly + upfront.

## Share links expire, and never update

From "Sharing your estimate":

- Each saved estimate gets a unique **public** link: anyone holding it can open
  the estimate.
- Links created on or after 2023-05-31 stay valid for **one year**.
- Editing an estimate does not update its link. Saving again mints a new one.
- Without the link the estimate cannot be reached at all.

So a link is a poor citation. When an estimate informs a decision, record its
line items and totals on the owning wiki page, and treat the link as a
convenience that will die. The estimate holds service names and usage figures,
not credentials or account identifiers, so sharing it does not breach P11.

## Unverified — check in a browser

- **Which of our services the calculator lists**: Bedrock (with Haiku 4.5 and
  Nova 2 Lite), AgentCore Runtime, Polly, Cognito user pools, API Gateway
  WebSockets, Lambda, CloudFront, S3, CloudWatch and ECR. The list renders
  client-side. A service the calculator lacks has to be priced by hand from its
  rate card, as [[Source-AgentCore-Pricing]] does.
- **Whether the in-console calculator works for our account**, including on the
  AWS Free plan, and whether any of its rate types reflects credits.
- **Whether a standalone account can create bill estimates.** AWS's preview
  announcement described bill estimates as a management-account feature.
  Workload estimates are the free path either way.

See also: [[Concept-Budget-Ceiling]], [[Source-AgentCore-Pricing]],
[[Source-Amazon-Polly]], [[Source-Amazon-Nova-Lite]].
