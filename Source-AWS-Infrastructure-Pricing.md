<!--meta
type: source
status: current
updated: 2026-11-01
verified: 2026-11-01
sources:
  - https://aws.amazon.com/blogs/aws/aws-price-list-api-update-regional-price-lists/
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonDynamoDB/20260911124422/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCognito/20261020233814/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/20261015173540/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/20261030234255/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/20261007115540/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECR/20260911124425/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/20260911124610/us-west-2/index.json
  - https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudFront/20261019150500/index.json
  - https://aws.amazon.com/dynamodb/pricing/
  - https://aws.amazon.com/cognito/pricing/
  - https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
  - https://aws.amazon.com/cloudfront/faqs/
  - https://aws.amazon.com/cloudwatch/pricing/
  - https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Enable-TransactionSearch.html
  - https://aws.amazon.com/lambda/pricing/
  - https://aws.amazon.com/ecr/pricing/
  - https://aws.amazon.com/bedrock/agentcore/pricing/
  - specs/003-architecture-review/research.md
related: [Concept-Budget-Ceiling, Concept-Observability, Source-AgentCore-Pricing, Source-Spec-003, Gotchas, Index]
-->

# Source: AWS infrastructure pricing

Primary-source pricing research for spec 003 T138, checked on **2026-11-01**.
Regional rates below are for **US West (Oregon)**. CloudFront rates depend on
the viewer's geography; its paid rates below are for the United States.
These are low-volume, on-demand rates, not commitments or introductory credits.

**This is research, not a completed cost gate.** The prices have been checked
automatically against AWS sources. Spec 003's required human price read,
account-wide allowance availability and workload sizing remain separate.
Nothing here changes the adopted services or marks T138 complete.

## A client-rendered table is not an unavailable price

AWS publishes JSON and CSV price lists independently of its pricing-page UI.
The [regional price-list documentation](https://aws.amazon.com/blogs/aws/aws-price-list-api-update-regional-price-lists/)
describes the public offer index and each service's regional index.

1. Read the public offer index to discover the service's `currentRegionIndexUrl`.
2. Follow the requested Region's `currentVersionUrl`.
3. Match the product's usage type and read its `terms.OnDemand` price dimensions:
   unit, USD price, tier boundaries and effective date.
4. Record the versioned URL and check the service's official pricing page for
   allowances, eligibility and exclusions. The numeric offer alone is not the
   complete billing rule.

Downloads require **no AWS credentials**, create no resources and invoke no
models. This avoids handing every client-rendered table back to the builder.
It does not silently waive FR-007's human-read requirement.

## Rates and ongoing allowances

| Item | Low-volume paid rate | Ongoing allowance or qualification |
| --- | --- | --- |
| DynamoDB Standard provisioned reads | $0.00013 per RCU-hour | 25 RCUs free per Region, per payer account |
| DynamoDB Standard provisioned writes | $0.00065 per WCU-hour | 25 WCUs free on the same basis |
| DynamoDB Standard storage | $0.25 per GB-month | First 25 GB free on the same basis |
| Cognito Lite, direct/social users | $0.0055 per billable MAU in the first paid tier | 10,000 MAUs free monthly; does not expire. Google social sign-in belongs here |
| S3 Standard storage | $0.023 per GB-month | Do not assume a permanent introductory storage allowance |
| S3 PUT/COPY/POST/LIST | $0.005 per 1,000 requests | DELETE is free; request charges remain separate from CloudFront |
| S3 GET | $0.0004 per 1,000 requests | No permanent request allowance established in this pass |
| Lambda Event Function requests | $0.20 per million | One million requests free monthly |
| Lambda Event Function x86 compute | $0.0000166667 per GB-second | 400,000 GB-seconds free monthly, shared across supported architectures |
| Lambda Event Function Arm compute | $0.0000133334 per GB-second | Same aggregate compute allowance; do not subtract it twice |
| Private ECR storage | $0.10 per GB-month | The private-repository 500 MB allowance lasts one year; not counted as permanent |
| CloudWatch Standard log ingestion | $0.50 per GB | Official page lists a 5 GB monthly logs allowance covering ingestion, archive storage and Insights scanning |
| CloudWatch log storage | $0.03 per GB-month | Apply the relevant account-wide logs allowance and model the 14-day retention |
| CloudWatch Logs Insights scanning | $0.005 per GB scanned | Console/query usage must be sized rather than assumed absent |
| Standard-resolution metric alarms | $0.10 per alarm-metric-month | 10 alarm metrics free; applies to directly listed metrics, not Metrics Insights query alarms |
| Transaction Search telemetry ingestion | $0.35 per GB | Do not rely on the three-month Application Signals/Transaction Search trial |
| X-Ray span indexing | $0.75 per million indexed spans | Default 1% indexing is free; full span ingestion is still billed |
| Secrets Manager, only if chosen | $0.40 per secret-month; $0.05 per 10,000 API calls | Not adopted by this research; the proposed SSM approach is a different cost path |

Cognito's **50-MAU** allowance and $0.015 paid rate apply to enterprise
SAML/OIDC federation, not the built-in Google social provider. Do not infer
enterprise billing merely because the sign-in flow uses OIDC protocols.

The Lambda rates above are for **Event Functions**, including deployment and
operational handlers. They are not the Web Functions rates described on
[[Decision-AgentCore-Runtime-V2]].

## CloudFront: price the configured plan

The existing spec targets pay-as-you-go, not the newer flat-rate Free plan.
The [AWS FAQ](https://aws.amazon.com/cloudfront/faqs/) distinguishes them:
pay-as-you-go has account-wide allowances and bills overages; the flat-rate
plans bundle other services and have different capabilities and limits.
Changing plans is a design decision, not a free-tier assumption.

| Pay-as-you-go item | Ongoing monthly allowance | United States paid rate |
| --- | --- | --- |
| HTTP/HTTPS requests | 10 million | HTTPS: $0.01 per 10,000 requests |
| Data transfer to internet | 1 TB | $0.085 per GB in the first paid tier |
| CloudFront Function executions | 2 million | $0.10 per million executions |
| Invalidation paths/tags | 1,000 | $0.005 per path/tag |
| Transfer to origin, including POST bodies | No allowance established in this pass | $0.02 per GB |

AWS-origin-to-CloudFront origin-fetch transfer is free, but the origin's own
storage, requests and compute are not. Friends outside the United States use
their viewer geography's CloudFront rates.

## Memory extraction is already resolved for built-ins

Re-read the AgentCore pricing page on 2026-11-01: built-in strategies include
automatic processing. The built-in $0.75 per 1,000 stored records/month is
not supplemented by a separately billed extraction-model call.
Overrides/self-managed strategies instead cost $0.25 per 1,000 records/month
and can incur model usage in the account. The full account of that distinction
is on [[Source-AgentCore-Pricing]] and [[Source-AgentCore-Long-Term-Memory]].
The unresolved R-cost row is stale for built-ins; choosing a different strategy
still changes the calculation.

## What this does not prove

T138 still needs the monthly projection, not just a rate table. It must size
runtime CPU/memory time, conversation turns, retained images/assets, Memory
records and retrievals, requests, logs, spans and the account-wide allowances.
Guardrail usage and other ancillary charges must not vanish from that total.
SNS, SSM/KMS and any additional deployment costs were not priced in this pass.
Human confirmation remains pending under the current spec.

See also: [[Concept-Budget-Ceiling]], [[Concept-Observability]],
`specs/003-architecture-review/`, [[Index]].
