# Supabase templates: follow-ups

Open work after the 2026-12-07 upstream sync (self-hosted 0.8.6, Envoy, Postgres 17), the per-tenant Postgres redesign and the schema-upgrade and backup work (`_shared/supabase-db-lifecycle`). Everything below was validated with `tofu validate` and Docker only, never on real DOKS, ECS or Spaces.

Landed on `main` as `6e81706` (staticbot) and `1d9ce57` (staticbot-control-center). Anything below that is still open is *not* in those commits.

## 0. Done in the 2026-12-07 sync (self-hosted 0.8.6)

Upstream commit `f44f89534f`; `scripts/supabase-sync.state.json` records it and `detect` reports "Everything is in sync with upstream".

- Image bumps across all four targets (33 references): Envoy 1.39.6, GoTrue 2.199.0, Realtime 2.177.1, Storage 1.98.7, Studio 2026.11.30, Meta 0.100.1, Logflare 1.56.0, Edge Runtime 1.79.2, Supavisor 2.10.2, Vector 0.62.0. Postgres stays 17.6.1.136, so no image migrations.
- imgproxy moved to `ghcr.io/imgproxy/imgproxy:v4.0.25`. `SERVICE_IMAGES` in the sync script now knows that registry, so imgproxy is a normal TIER 1 bump again instead of a TIER 4 "upstream no longer ships it".
- `docker/` copies re-synced. The tenant template's subset list now includes the Edge Functions runtime modules (`logging.ts`, `memory-pressure.ts`, `events/index.ts`), which it previously carried an `index.ts` for without the modules it imports.
- Config the image bumps depend on, ported to every stack that runs the service:
  - Vector: `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true`. Without it Vector 0.62 sends the literal token placeholder as the API key and drops every log.
  - Edge Functions: the three new files in the ConfigMap/seed, plus `--event-worker /home/deno/functions/main/events`.
  - Realtime: `GEN_RPC_SOCKET_IP=127.0.0.1` and `CLUSTER_STRATEGIES=""` replace `DNS_NODES`. Every deployment is one replica, so `RELEASE_COOKIE` stays unset as upstream recommends for single-node; set it explicitly (same value on every node) before ever running more than one replica.
  - Storage: `UPLOAD_SIGNED_URL_EXPIRATION_TIME=7200`; `POSTGREST_URL` removed.
  - Auth: `GOTRUE_DB_MAX_POOL_SIZE` and `GOTRUE_DB_MAX_IDLE_POOL_SIZE`, both 10. Without them Auth opens a new database connection per query.
  - PostgREST: `PGRST_DB_USE_LEGACY_GUCS` removed.
  - imgproxy: `IMGPROXY_USE_ETAG=false` plus the new source-size, animation-frame and quality settings.
  - Analytics: `LOGFLARE_SHUTDOWN_WITHDRAWAL_TIMEOUT_MS=0`.
- Envoy: upstream `cds.yaml` now addresses the Realtime cluster by the Compose service name `realtime`. The single-tenant templates dropped their now no-op `replace()`; the tenant template re-anchored its `replace()` to that string, so tenants still reach the shared Realtime. Both renders were evaluated and parsed as YAML.
- `FUNCTIONS_MEMORY_LIMIT` has no Kubernetes equivalent: upstream only uses it to set the Compose `mem_limit`, and the runtime reads its own cgroup limit, so `resources.limits.memory` governs. The tenant template keeps 512Mi — the runtime's per-worker budget and idle-worker reclaim adapt to it.
- Template READMEs updated to the versions actually deployed.
- The multi-tenant **shared** module moved from Postgres 15.8.1.085 to 17.6.1.136, so all four stacks are on the same major. That fix needed three changes in `modules-tenants/shared`: the image now comes from `local.postgres_image` with the same `postgres_major` derived from it, the `check-postgres-major` guard runs as an init container, and PGDATA moved to the `pgdata` sub-path of the PVC (a `do-block-storage` volume root holds `lost+found`, and `initdb` refuses a non-empty directory — the module would not have initialised as written). It also gained the `JWT_EXP` env var that upstream's `jwt.sql` reads; the module had `jwt_expiry` as a variable but never passed it, so `app.settings.jwt_exp` would have been empty.

### 0.1 No existing installation to migrate

Nothing consumes these templates yet, so there is no deployed Supabase state: no database was initialised from the stale `volumes/db/jwt.sql` / `webhooks.sql` copies, so no remediation SQL and no `_shared/supabase-db-lifecycle/migrations/` entries are needed. Every database will be created from the synced SQL. The migrations machinery stays for future upgrades.

## 1. Before the first multi-tenant test run

- [ ] **staticbot-app: new migration for the tenant template.** `V20260416100000__create_multi_tenant_supabase_template.sql` registers it with the old path and variables:
  - `repo_path`: `infrastructure/_templates/do_supabase_multi_tenant_tenant` → `infrastructure/_templates/do_supabase_multi_tenant_template` (renamed).
  - Add the required variables: `shared_api_jwt_secret`, `wal_g_image`, `backup_s3_bucket`, `backup_s3_region`, `backup_s3_access_key_id`, `backup_s3_secret_access_key`. Also add `image_pull_secret_name`, which is optional but needed with the DOCR image. All come from the tenants env outputs.
  - Remove `shared_db_host`, `shared_db_port` and `shared_imgproxy_host`. Tenants now run their own Postgres, and the ImgProxy host is derived from `shared_namespace`.
  - Bump the pinned commit.
- [ ] **Tenants env tfvars** (`prod-tenants`, `qa-tenants`): `aws_access_key_id`, `aws_secret_access_key`, `aws_region`, `tenant_backup_bucket_name`, `registry_name`, `wal_g_image`.
- [ ] **WAL-G image in DOCR**: `scripts/build_and_push_do_images.sh -e prod -i wal-g` (and `-e qa`).
- [ ] **tf-runner**: provision tenants with the per-tenant template. Nothing does this today.
- [ ] **DOKS version**: the shared module's `k8s_version` default `1.31.1-do.5` (prod-tenants sets `1.33.1-do.3`) is probably no longer offered. Check `doctl kubernetes options versions`.

## 2. Before rolling out the single-tenant changes

- [ ] **Public WAL-G image**: merging control-center to `main` runs `publish-wal-g.yml`, which publishes `ghcr.io/bitfiction/wal-g:v3.0.9`. Make the package public once in the GitHub package settings, then check that both architectures pull (`docker pull --platform linux/arm64 ...`). The DO and AWS templates default to this image.
- [ ] **AWS Template registration** (`V20260322140000__create_self_hosted_supabase_template.sql`):
  - Bump the pinned commit to whatever lands this sync.
  - The description still says Kong.
  - `domain_name` is registered but isn't a template variable. This predates the sync.
- [ ] **AWS deploy credentials** now also need S3 bucket creation (versioning, encryption, lifecycle, public access block) plus `iam:CreateUser`, `PutUserPolicy` and `CreateAccessKey` for the backup user.
- [ ] **DO single-tenant registration**: none exists yet. When adding one:
  - Pass the customer's Spaces key as `spaces_access_id`/`spaces_secret_key`, or set `SPACES_ACCESS_KEY_ID`/`SPACES_SECRET_ACCESS_KEY` in tf-runner. The backup bucket can't be created with the DO API token alone.
  - Don't pass `postgres_version`; it was removed.
  - Check the `k8s_version` default (`1.31.1-do.5`).
  - The ImgProxy image now comes from `ghcr.io`, so the DOCR pull-through (if any) needs that registry too.

## 3. Verify on real infrastructure

The first deploy starts from empty volumes, so none of the upgrade caveats apply yet. From the next update onward: 0.8.6's Logflare migrations are **one-way**, as are 0.8.5's Realtime migrations (rolling back breaks Postgres Changes), so back up `_supabase` before bumping the shared stack.

- [ ] **DOKS**:
  - Cilium enforces the NetworkPolicies (tenant isolation, shared services).
  - The DOCR integration pull secret appears in new tenant namespaces, and `ghcr.io/imgproxy/imgproxy` pulls there.
  - The backup sidecar and migrate Job run.
  - The restore runbooks work, for a tenant and for the shared DB, as a deliberate drop-and-restore drill.
- [ ] **ECS (AWS template)**:
  - Container ordering in the db task: `prepare` SUCCESS, then `db` HEALTHY, then `backup` and `migrate`.
  - EFS access points work as uid 100.
  - The `db-restore` task works with the EFS root mount.
  - Deployments run with 0% minimum and 100% maximum.
  - The functions task seeds `main/logging.ts`, `main/memory-pressure.ts` and `main/events/index.ts` from the new env vars on first start.
- [ ] **DO Spaces**: the versioning and noncurrent-version-expiration lifecycle rules are accepted and honored, and WAL-G works with the bucket-scoped key.
- [ ] **Per-tenant E2E** against a real tenant: the same 18 checks that passed in Docker (legacy and `sb_` keys, ES256, RLS, Realtime through the shared service, Storage, Functions, gateway restrictions).
- [ ] **Logs after the upgrade**: confirm entries still arrive in the Logs Explorer. Vector 0.62 needs the new interpolation flag, and the failure mode is silent (rows simply never appear).
- [ ] **Edge Functions structured logs**: upstream 0.8.6 emits `supabase.edge.logs.v1` records; check they land in the `function_logs`/`function_events` tables rather than as unstructured stderr.

## 4. Hardening and design debt

- [ ] **One backup key for everything**: every tenant and the shared DB use the same IAM key. A leaked tenant namespace Secret exposes all archives. Before real tenants arrive, switch to per-tenant credentials scoped to `tenants/<id>/*`, e.g. an IAM user per tenant or STS with session policies.
- [ ] **Backup alerting**:
  - `backup.sh` only logs failed archiving or base backups; nothing alerts.
  - Add a check, e.g. a control-center job that alerts on the age of `wal-g backup-list` per database, or on `pg_stat_archiver.failed_count`.
  - On ECS, `backup` and `migrate` aren't essential containers, so their failures only show in CloudWatch.
- [ ] **Restore drills**: periodically restore each archive into a scratch pod and compare row counts.
- [ ] **Pre-migration snapshot**: `migrate.sh` doesn't take a base backup before applying migrations; it relies on PITR.
- [ ] **Extension updates** are only reported, never applied.
- [ ] **Postgres major upgrades**: add a pg_upgrade path before moving off 17. `check-postgres-major` only refuses mismatched data.
- [ ] **AWS**:
  - Secrets, now including the backup keys, are plain task env; move them to Secrets Manager.
  - The ALB serves HTTP only, with no TLS.
  - Logs Explorer is empty on Fargate.
- [ ] **DO volume attachment limit** (7 per Droplet; verify): every tenant has db and functions PVCs, which caps tenants per node. Plan node sizing and autoscaling.
- [ ] **Staticbot's own DB backup bucket**: check that it has noncurrent-version expiration. A versioned bucket otherwise keeps everything `wal-g delete` removes.
- [ ] **After a restore**, `pgdata.before-restore-*` (or `/db.before-restore-*` on EFS) has to be deleted by hand.

## 5. Multi-tenant product gaps

- [ ] Supavisor isn't reachable from outside the cluster, so there's no external connection string.
- [ ] No Studio per tenant; its gateway routes answer 503.
- [ ] Logs from all tenants go to one shared Logflare, so there's no per-tenant Logs Explorer.
- [ ] OAuth providers (Google, ...) are enabled only for stacks with a custom domain, never on `{tenant}.sb.*` URLs. Staticbot has to enforce this when it configures Auth.

## 6. Housekeeping

- [ ] Run `python scripts/supabase-sync.py detect` after every upstream pull; it reads the fork checkout's working tree, so `git pull --ff-only` the mirror (a fetch alone still reports "all images up to date").
- [ ] `supabase-sync.py` still reads upstream's deprecated `docker-compose.pg15.yml`. Drop it when upstream removes the file.
- [ ] The sync script needs Python 3.10+ (`str | none` annotations). The macOS default `python3` (3.8) fails on import; use `python3.13` explicitly.
