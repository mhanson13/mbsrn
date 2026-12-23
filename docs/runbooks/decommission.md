# MBSRN GCP Decommission Runbook

Status: COMPLETE. Teardown executed 2026-12-23 with user approval. All verification
checks at the bottom passed: the project now contains only the `mbsrn` public DNS zone
(SOA/NS records only, nameservers unchanged) plus free defaults (default VPC and its
three `default-allow-*` firewall rules, Compute default service account).

Known benign leftover: the `servicenetworking-googleapis-com` VPC peering on the
default network refused deletion with `FLOW_SN_DC_RESOURCE_PREVENTING_DELETE_CONNECTION`
because Google's Cloud SQL producer side had not yet released internal resources from
the just-deleted instance. It is free; retry
`gcloud services vpc-peerings delete --network=default --service=servicenetworking.googleapis.com --project mbsrn-prod`
in a few days if a fully bare project is wanted.

Follow-ups outside GCP: cancel the Datadog subscription at datadoghq.com; keep
`mbsrn.com` renewal active at the external registrar; move
`backups/decommission-2026-12-23/` (105 MB SQL dump + 17 MB media + zone exports, the
only remaining copies) to durable storage; optionally archive the GitHub repository.
GitHub state: all 7 deploy workflows disabled; GCP deploy secrets deleted; CI/CodeQL
workflows and app-level secrets/variables left in place.
Date prepared: 2026-12-23
Project: `mbsrn-prod` (1068908288067), region `us-central1`

## Decision

Dismantle all MBSRN runtime infrastructure to stop recurring cost (~$180–260/month).
**Option B** was selected: the `mbsrn-prod` project is retained as an empty shell that
holds only the public Cloud DNS zone `mbsrn` (`mbsrn.com.`), so the domain's existing
`ns-cloud-a*.googledomains.com` nameservers keep working with no registrar change.
The `mbsrn.com` registration itself lives at an external registrar (no Cloud Domains
registration exists in GCP) and is unaffected; keep its renewal active there.

Residual GCP cost after teardown: one hosted zone, ~$0.20/month plus negligible query
charges.

## Backups taken (2026-12-23, non-destructive, complete)

Local copies under `backups/decommission-2026-12-23/` (git-ignored; move to durable
storage before deleting the buckets):

- `mbsrn-postgres-prod-db-2026-12-23.sql.gz` — full export of database
  `mbsrn-postgres-prod-db` from instance `mbsrn-postgres-prod` (105 MB). Also present
  at `gs://mbsrn-build-logs/final-backup/` until the bucket is deleted.
- `media/` — full copy of `gs://mbsrn-prod-migration-media-1068908288067`
  (17.39 MB, matches bucket size; live generations only).
- `mbsrn-zone.yaml`, `sites-zone.yaml` — record exports of both public DNS zones.

Not backed up (rebuildable from this repository): Artifact Registry images (74.6 GB),
`mbsrn-build-source` (6.5 GiB), `mbsrn-build-logs`.

## Inventory to be destroyed

- GKE Autopilot cluster `mbsrn-prod` (API, UI, WWW, Redis, capture-worker workloads)
- Cloud SQL `mbsrn-postgres-prod` (Postgres 18, db-custom-1-3840; deletion protection
  already disabled)
- 5 global forwarding rules: shared preview Gateway (`gkegw1-*`, 34.95.117.146),
  app Ingress (34.144.221.43), www Ingress (34.36.31.54), plus their proxies, URL maps,
  backend services, NEGs, health checks, and `k8s2-*`/`gkegw1-*` firewall rules
- Static external IPs: `mbsrn-app-ip`, `mbsrn-preview-edge-ip`,
  `k8s2-fr-5g1d2vrh-mbsrn-mbsrn-www-ingress-d05nxx50`
- Artifact Registry repo `mbsrn` (Docker, 74.6 GB)
- Buckets: `mbsrn-build-source`, `mbsrn-build-logs`,
  `mbsrn-prod-migration-media-1068908288067`
- Certificate Manager: certificate `mbsrn-preview-wildcard`, its map/map entry, and the
  `site.mbsrn.com` DNS authorization
- 17 Compute SSL certificates (16 `mcrt-*` managed + `mbsrn-preview-mtb-*` self-managed)
- Secret Manager: `mbsrn-tls-1b6fa9ec-*`, `mbsrn-tls-bec9b51e-*`
- Cloud DNS zone `sites` (`site.mbsrn.com.`) and its NS delegation records in the
  `mbsrn` zone
- WIF pool `github-pool` and GitHub-side deploy secrets/workflows

Known impact: `platfire.site.mbsrn.com`, `integratedsafetyservices.site.mbsrn.com`,
`mbsrn-www.site.mbsrn.com`, `app.mbsrn.com`, and `www.mbsrn.com` all stop resolving or
serving. Datadog is cancelled separately at datadoghq.com.

## Teardown order

Ordering matters in Phase 2: GKE does not reliably garbage-collect load balancers for
deleted clusters, so delete the Kubernetes networking objects first and wait for the
forwarding rules to drain.

### Phase 1 — stop deployment machinery

1. Disable GitHub Actions workflows: `deploy-prod`, `deploy-gke`, `deploy-www-prod`,
   `deploy-site-preview`, `publish-site-web-image`, `deploy-datadog`, `ai-eval-gke`
   (`gh workflow disable <name>`), or archive the repository.
2. Delete GitHub repo secrets (`GCP_DEPLOY_KEY`, cluster secrets) and variables.

### Phase 2 — drain LBs, then cluster

```sh
gcloud container clusters get-credentials mbsrn-prod --region us-central1 --project mbsrn-prod
kubectl delete httproute,gateway --all -n mbsrn
kubectl delete ingress --all -n mbsrn
# wait until empty:
gcloud compute forwarding-rules list --project mbsrn-prod
gcloud container clusters delete mbsrn-prod --region us-central1 --project mbsrn-prod --quiet
```

Sweep orphans afterwards (expect empty lists; delete anything left):
`target-https-proxies`, `target-http-proxies`, `url-maps`, `backend-services`,
`network-endpoint-groups`, `health-checks`, `ssl-certificates`, `firewall-rules`
with `k8s2-*`/`gkegw1-*`/`mcrt-*` names, then release the three static addresses.

### Phase 3 — data plane and platform

```sh
gcloud sql instances delete mbsrn-postgres-prod --project mbsrn-prod
gcloud artifacts repositories delete mbsrn --location us-central1 --project mbsrn-prod --quiet
gcloud storage rm -r gs://mbsrn-build-source gs://mbsrn-prod-migration-media-1068908288067 gs://mbsrn-build-logs
gcloud certificate-manager maps entries delete <entry> --map <map> --project mbsrn-prod
gcloud certificate-manager maps delete <map> --project mbsrn-prod
gcloud certificate-manager certificates delete mbsrn-preview-wildcard --project mbsrn-prod
gcloud certificate-manager dns-authorizations delete <auth> --project mbsrn-prod
gcloud secrets delete mbsrn-tls-1b6fa9ec-1786-4a70-8670-90e9b8f9becd --project mbsrn-prod
gcloud secrets delete mbsrn-tls-bec9b51e-8b87-4088-b26e-b5ca73a164d0 --project mbsrn-prod
```

Delete the `mbsrn-build-logs` bucket only after the local SQL dump is confirmed stored
durably elsewhere.

### Phase 4 — DNS trim and IAM

1. In zone `mbsrn`: delete the `A` records for `mbsrn.com.`, `app.mbsrn.com.`,
   `www.mbsrn.com.` and the `site.mbsrn.com.` NS delegation. Keep the zone, its
   SOA/NS records, and nothing else.
2. Delete zone `sites`.
3. Delete WIF pool `github-pool` and MBSRN runtime/deploy service accounts.
4. Optionally disable now-unused APIs (container, sqladmin, artifactregistry,
   certificatemanager, secretmanager) — leave `dns.googleapis.com` enabled.

### Verification / end state

- `gcloud compute forwarding-rules list`, `addresses list`, `ssl-certificates list`,
  `container clusters list`, `sql instances list`, `storage buckets list`,
  `artifacts repositories list` → all empty.
- `gcloud dns managed-zones list` → `mbsrn` public zone only (plus auto-managed
  private zones disappear with the cluster/SQL).
- Billing for `mbsrn-prod` trends to ~$0.20/month within a day.
- Domain renewal confirmed active at the external registrar.

## Restore notes

Rebuild path if MBSRN is ever revived: repo workflows recreate the cluster workloads
and images; restore Postgres with `gcloud sql import sql` from the dump; re-upload
`media/` to a new bucket; re-create records from the zone YAML exports. Preview TLS
requires re-running the shared-edge bootstrap (new DNS authorization and wildcard
certificate).
