# Knative Tests Project

Please be careful when making changes to infrastructure in this folder. Pay _extra_ attention when modifying GKE Clusters as Prow runs on it.

Key Infrastructure:

- prow cluster
- prow build cluster
- prow trusted cluster

## Prow build testing pool migration

`testing-pool-v1` limits each node to 32 Pods, including system and DaemonSet
Pods. GKE therefore allocates a `/26` Pod CIDR per node instead of the default
`/24`. The pool keeps the `prow-build-pods-v2` secondary range and the
`type=testing` label used by CI jobs. The system pool is unchanged.

The previous `testing-pool-v1` was deleted during the Pod range expansion;
this new pool reuses its name, not its configuration or nodes.

The maximum Pods setting is immutable, so the migration used a replacement
pool rather than modifying v2 in place:

1. Created v1 alongside v2 with a creation-only Terraform plan.
2. Disabled v2 autoscaling and cordoned its nodes, leaving existing CI jobs
   running until they finished. Confirmed v1 scaled up and its nodes had `/26`
   Pod CIDRs and an allocatable Pod count of 32.
3. Drained v2 without forcing deletion, allowing Boskos janitors their
   five-minute shutdown grace period. Verified janitors, DNS, and metrics-server
   rescheduled and became ready.
4. Removed v2 through Terraform with a plan containing exactly one resource
   deletion and no other changes. The cluster now uses the system pool and v1.

For future migrations, disabling autoscaling with `gcloud` temporarily diverges
from Terraform. Do not reapply the coexistence configuration while the old pool
is cordoned: it would re-enable autoscaling. Simply setting `autoscaling=false`
in this module also sets a fixed per-zone node count and could resize the pool.

Monitor peak Pod density and scheduling failures: the 32-Pod limit includes
system and DaemonSet Pods, not just CI jobs.

## TestGrid result notifications

Cloud Storage notifications on `gs://knative-prow` publish result-object changes
under `logs/` to `projects/knative-tests/topics/prow-updates`. The bucket
notification and topic already exist; `testgrid.tf` references the topic and
manages the `testgrid` subscription and its subscriber IAM permission.

The shared TestGrid updater runs in the `knative` namespace of the `auto` GKE
cluster in `k8s-testgrid` (`us-central1`). Its configuration lives in
[GoogleCloudPlatform/testgrid](https://github.com/GoogleCloudPlatform/testgrid/blob/main/cluster/prod/knative/updater.yaml)
and consumes `knative-tests/testgrid` as
`testgrid-updater@knative-tests.iam.gserviceaccount.com`.
Without this subscription, result ingestion falls back to hourly polling.
The subscription has auto-expiration disabled so updater inactivity does not
remove it.
