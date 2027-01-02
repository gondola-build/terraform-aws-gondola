# Self-hosted GitHub Actions runners on AWS with Gondola

Run one Linux job per EC2 instance in your VPC. This Terraform and OpenTofu
module deploys the Gondola controller on ECS Fargate. The controller starts
runners for queued jobs and terminates each instance after its job. You manage
the AWS account, network, permissions and runner images. No Kubernetes cluster
is required.

**[Check a workflow for free](https://gondola.build/docs/runner-check)**
· [Connect to private RDS](https://gondola.build/docs/private-networking)
· [Install the module](https://gondola.build/docs/install)

## Before you deploy

- **Check the economics.** Enter the durations of your GitHub Actions jobs in
  the [workflow check](https://gondola.build/docs/runner-check). It rounds each
  job separately, estimates the EC2 budget left after fixed costs and lets you
  download a comparison report. It runs in your browser without repository
  access. Hosted runners can cost less, especially at low usage.
- **Inspect the plan without AWS credentials.** With Terraform 1.17.3, run
  the commands below in a fresh checkout. The six
  [storage tests](tests/storage.tftest.hcl) use a mock provider. They check
  encryption, deletion on termination and per-fleet gp3 settings in the plan.
  Initialization downloads the provider. These tests launch no instances.

```sh
terraform init -backend=false
terraform test -filter=tests/storage.tftest.hcl
```

The module is Apache-2.0 licensed. The controller is separate, proprietary
software and requires a signed entitlement.
[Business](https://gondola.build/start?plan=business) covers one GitHub
organization and includes a 14-day trial without a card, then costs USD 49
per month or USD 490 per year. [See all plans](https://gondola.build/#pricing)
for personal or multi-organization use. AWS bills infrastructure separately,
including during the trial. Even with zero idle runners, controllers and
networking can incur charges.

## Requirements

- Terraform 1.5 or later, or OpenTofu 1.12 or later
- AWS provider 6.0 or later
- An existing VPC and private subnets with outbound HTTPS access
- A private GitHub App installed for the repositories Gondola will serve
- A digest-pinned Gondola controller image in ECR
- A signed Gondola entitlement stored in AWS Secrets Manager

The default two-controller configuration requires controller subnets in at
least two Availability Zones.

The default runner uses the GitHub Actions runner 2.339.1 container pinned
by digest. A custom `runner_container_image` takes precedence. Review the
[runner image guide](https://gondola.build/docs/runner-images) before upgrading
and [estimate AWS and license costs](https://gondola.build/docs/costs) before applying.

## Usage

```hcl
module "gondola" {
  source  = "gondola-build/gondola/aws"
  version = "0.8.2"

  name            = "gondola-production"
  vpc_id          = var.vpc_id
  subnet_ids      = var.controller_subnet_ids
  container_image = var.container_image

  github_config_url                 = "https://github.com/example"
  github_app_client_id              = var.github_app_client_id
  github_app_installation_id        = var.github_app_installation_id
  github_app_private_key_secret_arn = var.github_app_private_key_secret_arn

  entitlement_secret_arn = var.entitlement_secret_arn
  entitlement_public_key = var.entitlement_public_key
  entitlement_key_id     = var.entitlement_key_id

  fleets = {
    linux_x64 = {
      scale_set_name = "gondola-linux-x64"
      architecture   = "x64"
      capacity_mode  = "spot-with-on-demand-fallback"
      instance_type  = "m7i.large"
      subnet_ids     = var.runner_subnet_ids
      min_runners    = 0
      max_runners    = 10
    }
  }
}
```

Use an image reference ending in `@sha256:<digest>`. Gondola also requires
digest-pinned runner images by default.

The module uses separate compatibility metadata for each engine and is tested
with Terraform 1.17.3 and OpenTofu 1.13.14. Choose one engine for a state and
keep using it for plans, applies, upgrades, and destroys. Follow OpenTofu's
migration guide before moving an existing Terraform-managed deployment.

See the [installation guide](https://gondola.build/docs/install) for GitHub App
setup, entitlement storage, deployment, and verification.

## What the module creates

- An ECS cluster and one or two Fargate controller tasks
- A DynamoDB table for short-lived leadership and readiness coordination
- CloudWatch logs and optional metrics and alarms
- EC2 launch templates and security groups for each runner fleet
- Narrow controller and runner IAM roles, unless existing runner roles are used

The controllers and runners initiate outbound connections. The module does not
create a public listener or inbound product endpoint.

## Optional entitlement renewal

Module 0.7.0 and its matching signed controller release support
`entitlement_renewal_enabled = true`. Existing installations remain manual.
Set `renewal_activation_secret_arn` to a separate raw Secrets Manager secret
containing the activation key, and configure `alarm_action_arns` for renewal
failure notifications. This opt-in requires entitlement enforcement, the
module's DynamoDB coordination, and a raw unversioned entitlement secret in
the same AWS account and region.

The module adds a separate small Fargate helper, a six-hour EventBridge
Scheduler timer, scoped IAM and failed/missing-check alarms. The helper renews
within seven days of expiry, verifies against operator-pinned signing keys,
conditionally promotes a later token for the same license and organization,
then rolls the existing service and observes readiness for that token. It
receives no GitHub key and cannot register task definitions or pass roles.
AWS task, scheduling, log and secret charges remain customer costs.

Allow HTTPS egress to `https://gondola.build/api/entitlements/activate` and required
regional AWS APIs. The helper does not add vendor access to the scheduling
path. Immediate mid-period plan changes still require a manual refresh and
rollout. `entitlement_trusted_keys` permits overlap of up to four explicitly
pinned verification keys; it does not trust keys returned by activation.
Disabling the helper returns future renewal to the manual procedure.

Use this feature only with the matching released controller/module pair from
the verified release manifest. Older controller images do not implement it.

## Optional S3 caching

S3 caching is included in module 0.7.0 and its matching controller release.
`cache_fleets` creates one private, encrypted S3 bucket for each explicitly
enabled fleet, with scoped runner IAM and lifecycle expiry (14 days by default).
No cache resources or permissions are added when the map is empty.

Each entry names its `repository`, `trust_namespace` and optional `read_only`
policy. Set `helper_image` to the public multiarchitecture controller reference
from that same verified release manifest. Controller images mirrored to private
ECR do not make runner-host pulls automatically authenticated.

Restrict the fleet's GitHub runner group to the configured repository and trusted
workflows. The fleet IAM role and GitHub scheduling policy provide isolation;
the repository string alone is not an authorization boundary. Never share a
writable cache between untrusted pull requests and privileged builds.

Caching uses explicit paired restore/save steps or the shipped CLI. It does not
redirect `actions/cache`, setup-action caches, or BuildKit `type=gha`. Obtain the
reviewed composite action and customer workflow guide from the signed public
release bundle and commit the action into the customer repository. No access to
Gondola's private product-source repository is required.

S3 storage, transfer and request charges remain customer costs. Expiry is
asynchronous and does not enforce a byte or spending quota. Cache buckets use
`force_destroy=false`; drain jobs and explicitly empty a populated bucket before
removing it. Existing buckets and external runner IAM profiles are unsupported
by this first integration.

## Runner storage and image profiles

The upcoming module 0.5.0 adds gp3 performance settings without increasing the
default provisioned performance. Global settings apply to the compatibility
fleet and to named fleets that omit the corresponding override:

| Setting | Global input | Per-fleet override | Default |
| --- | --- | --- | --- |
| Root volume size | `runner_root_volume_size` | `root_volume_size` | 50 GiB |
| Provisioned IOPS | `runner_root_volume_iops` | `root_volume_iops` | 3000 |
| Throughput | `runner_root_volume_throughput` | `root_volume_throughput` | 125 MiB/s |

Values must be integers: 30–65536 GiB, 3000–80000 IOPS, and 125–2000 MiB/s.
The effective configuration, including inherited values, must stay within
500 IOPS per GiB and 0.25 MiB/s per IOPS. These are regional EC2 gp3 settings;
Outposts is outside this module's support scope. Higher provisioned IOPS or
throughput add AWS charges, and the instance's EBS limits can constrain actual
performance. These settings do not promise measured build speed or throughput.

Runner-image profiles are a separate choice from storage and the EC2 AMI.
For a matching release that publishes them, use the digest-pinned
`.runner_images.lean.reference` or `.runner_images.development.reference` from
the verified signed release manifest as `runner_container_image`, globally or
inside a fleet. Choose a profile supporting the fleet's Linux architecture.
Older release manifests, including v0.2.0, do not contain these fields; do not
infer a digest or combine unreviewed release versions.

This draft prepares module 0.5.0; it does not establish published image
availability, live AWS acceptance, or a performance benchmark. Use the matching
released controller/module/profile references only after release verification.

## Observed bootstrap diagnostics

The upcoming module 0.6.0 adds `bootstrap_diagnostics_enabled = true` as an
explicit opt-in. It preserves allowed, observed bootstrap stages in the
customer's existing controller CloudWatch log group using bounded background
EC2 console reads. The default is `false`; disabled deployments retain their
existing permissions and generation configuration. Enabling or disabling the
option changes the controller generation and follows the normal upgrade drain.

The option grants `ec2:GetConsoleOutput` only for instance ARNs in the module's
account and region, conditioned on Gondola's managed tag and the module's
fleet deployment tags. It adds no guest agent, service, or vendor telemetry.
Only validated stage fields are emitted; the collector does not retain raw
console responses, workflow output, or runner diagnostic files. Existing
`log_retention_days` applies, and CloudWatch ingestion, storage, and query
charges remain the customer's responsibility.

Collection is best effort. Latest console output requires Nitro; buffering,
truncation, bounded read budgets, restart, and instance teardown can leave
missing or repeated observations. Stages do not establish job execution,
instance termination, or an attestation, and local runner logs are not
preserved after teardown. Live Nitro and teardown acceptance is still required
before relying on coverage.

Use the matching verified signed release bundle's operator-guides archive for
`docs/operations/observability.md`, including customer CloudWatch queries and
collection limits. This draft prepares module 0.6.0 and does not establish
release availability or live AWS acceptance.

## Approved capacity and UTC minimum windows

Module 0.7.0 introduced optional instance-type alternatives and weekly
minimum/replenishment windows. Empty defaults retain existing behavior. Use
these settings only with the matching released controller/module pair from the
verified release manifest; this draft does not establish release availability
or live AWS/GitHub acceptance.

Set a named fleet's ordered `instance_type_alternatives`, or the legacy fleet's
`runner_instance_type_alternatives`, to explicitly approved EC2 types. The
primary type is tried across configured subnets before each alternative. Only
explicit AWS capacity rejections advance the sequence; ambiguous responses,
timeouts, and authorization failures stop it. Spot-only fleets remain Spot;
`spot-with-on-demand-fallback` tries On-Demand after every approved Spot
combination is rejected. Gondola does not automatically rerun workflows.

At most eight unique types, including the primary, and 32 type/subnet pairs are
allowed. Terraform checks the approved types' architecture; operators must also
verify AMI compatibility, CPU/memory/storage/network suitability, quotas, and
price for the fleet's existing workflow labels. IAM pairs each opted-in fleet's
launch template with its exact approved types. Alternatives affect future
launches and provide no capacity, performance, or lower-cost guarantee.

The `warm_windows` map uses fleet names (`default` for the legacy fleet). Each
window contains `days` (unique lowercase weekdays such as `mon`), `start_utc`
(`HH:MM`), `duration_minutes` (15–1440 whole minutes), and `min_runners` (a
non-negative integer no greater than that fleet's `max_runners`). A fleet
accepts at most 16 windows. Times use UTC with
no daylight-saving conversion; starts are inclusive, ends exclusive, and
windows may cross midnight or the week boundary.

Overlapping windows take the highest minimum and never lower the ordinary
`min_runners`. Desired capacity is that effective minimum plus assigned jobs,
capped by `max_runners`. Changes take effect on the next successful leader
reconciliation, so budget for launch and registration time. No separate
scheduler service or vendor callback is added.

When a window ends, replenishment returns to the ordinary minimum; there is
no immediate scale-in. Existing runners remain until their one job completes
or `max_runner_lifetime` expires. That hard lifetime still applies independently,
including to long-running jobs. Budget for higher minimums and delayed
wind-down; windows are not a spending cap or an off-hours shutdown guarantee.

The matching verified signed release bundle's operator-guides archive includes
`docs/capacity.md` with configuration examples, failure boundaries, logs and
metrics, and the remaining published-image acceptance steps.

## Optional adaptive capacity and daily allowances

Module 0.8.2 pairs with Gondola controller v0.8.3 and includes
`adaptive_warm_pools` and `fleet_budgets`. Module/controller 0.7.0 does not
support these settings. Use the verified v0.8.3 release manifest to select
the controller digest and module version before enabling either policy.

Add these inputs to the module configuration for the existing `linux_x64`
fleet. The hourly rate is illustrative, not an AWS price quote:

```hcl
adaptive_warm_pools = {
  linux_x64 = {
    max_runners                 = 2
    target_queue_seconds        = 30
    adjustment_interval_minutes = 5
  }
}

fleet_budgets = {
  linux_x64 = {
    daily_limit_usd        = 20
    runner_hourly_rate_usd = 0.10
  }
}
```

Both maps default to empty and can be enabled independently per fleet. Keys
must identify existing fleets; use `default` for the legacy single fleet.
Fleets without a budget retain unrestricted admission under their runner limits.
Separate release and experimental fleets have separate allowances; Gondola does
not transfer allowance or reorder GitHub jobs.

Adaptive capacity adjusts the warm target using the observed 90th percentile
of GitHub queue-to-runner-assignment delays. It needs ten fresh samples, changes
capacity gradually, and decays the target during inactivity. The target is not
a job-start guarantee. Baseline and scheduled minimums remain effective, and
learning resets after a listener/controller restart. Lowering the target stops
replenishment; it does not terminate existing runners. This policy changes
warm capacity, not instance types or workflow configuration.

Before every launch, including warm replenishment, Gondola reserves the
configured hourly rate multiplied by the maximum runner lifetime, rounded up
to a millionth of a dollar. With the default six-hour lifetime, this example
reserves US$0.60 per runner. Choose a rate covering every approved instance type
and On-Demand fallback. Short jobs, failed launches, and uncertain outcomes do
not refund allocations. The allowance is conservative admission accounting,
not actual AWS billing or a total spending cap; storage, networking,
control-plane costs, price changes, and cleanup delays affect actual charges.

Each full reservation belongs to its UTC admission date. Midnight opens a new
allowance on the next successful reconciliation without a restart. GitHub's own
queue limits still apply. Exhaustion or ledger errors block new launches while
existing jobs and completion/expiry cleanup continue; warm targets cannot bypass
admission. Existing maximum-lifetime termination still applies.

Budgets create a separate encrypted DynamoDB ledger with point-in-time recovery
and 90-day retention. Usage survives controller restarts and configuration
changes. Preserve the table and fleet identities: removing all budget entries
plans deletion of the table and removes enforcement; recreating it resets
accounting. Review that change before applying.

Decisions appear in controller logs. With `metrics_enabled`, CloudWatch reports
adaptive capacity, remaining allowance, blocked launches, and admission errors.
With `alarms_enabled`, budget fleets receive an admission-error alarm; ordinary
exhaustion does not trigger it. A healthy listener does not imply available
allowance or working ledger writes.

## Security

The GitHub App private key and signed entitlement are read from Secrets Manager
or Systems Manager Parameter Store. Their values do not enter Terraform state.
The controller receives `iam:PassRole` only for runner roles configured in the
module.

Report a suspected vulnerability privately to
[support@gondola.build](mailto:support@gondola.build). Do not open a public
issue for sensitive reports.

## License

The infrastructure module in this repository is licensed under the
[Apache License 2.0](LICENSE). The Gondola controller, release artifacts, and
commercial service are separate products and are not licensed by this module's
license.
