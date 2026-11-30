# CloudNativePG: Backup & Restore Runbook

Databases are provisioned by [`charts/cnpg-database`](../../charts/cnpg-database) (e.g.
`environments/sandbox-oci/group-wishlist-db`), backed up with the
[Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/)
(`environments/sandbox-oci/plugin-barman-cloud`) to an OCI Object Storage bucket through its
S3-compatible API.

## How backups work

- **WAL archiving** is continuous (`isWALArchiver: true` on the Cluster), enabling point-in-time recovery.
- **Base backups** run daily at 00:00 UTC via a
  [`ScheduledBackup`](../../charts/cnpg-database/templates/scheduledbackup.yaml).
- **Location**: `s3://sandbox-oci-bk-cnpg-backups/<serverName>/`. `serverName` defaults to the cluster name.
- **Retention**: `7d` (set per environment), enforced by Barman. The bucket has versioning but no expiry rule, so don't add one.
- **Credentials**: an OCI Customer Secret Key stored in 1Password item `cnpg-backups-oci`, synced by an
  [`ExternalSecret`](../../charts/cnpg-database/templates/externalsecret-backup-credentials.yaml)
  into `<cluster>-backup-credentials`. Keys are created in `bkonicek/terraform`.
- **Storage caveat**: Postgres PVCs are on `local-path-provisioner`, which is node-pinned and not
  replicated. If the node is lost the volume is lost, so the bucket is the only copy. See
  [actual-budget.md](actual-budget.md) for the same failure mode.

## Check backup health

```
kubectl get cluster,objectstore,scheduledbackup,backup -n group-wishlist
kubectl cnpg status group-wishlist-db -n group-wishlist
kubectl get cluster group-wishlist-db -n group-wishlist \
  -o jsonpath='{.status.conditions[?(@.type=="ContinuousArchiving")]}'
```

Healthy: `ContinuousArchiving=True`, the latest `Backup` is `completed`, and `kubectl cnpg status`
shows a recent "First Point of Recoverability" and "Last archived WAL".

If WAL archiving or a backup fails, check the plugin sidecar logs first:

```
kubectl logs -n group-wishlist group-wishlist-db-1 -c plugin-barman-cloud
kubectl logs -n cnpg-system deploy/barman-cloud
```

Common causes: `ExternalSecret` not synced (`kubectl get externalsecret -n group-wishlist`), wrong
`endpointURL` namespace/region, revoked Customer Secret Key, or a checksum error from the S3 API (the
`AWS_*_CHECKSUM_*` env vars in [`objectstore.yaml`](../../charts/cnpg-database/templates/objectstore.yaml)
work around this for OCI).

## Take an on-demand backup

GitOps is the source of truth, but a one-off `Backup` is a safe exception:

```
kubectl cnpg backup group-wishlist-db -n group-wishlist --method plugin --plugin-name barman-cloud.cloudnative-pg.io
kubectl get backup -n group-wishlist -w
```

## Restore (full or point-in-time)

Recovery always creates a **new** cluster from the bucket. It never rewinds a running one.

1. **Pick the source.** Note the `serverName` of the backed-up cluster (the cluster name unless
   `backup.serverName` was set). List what's available:
   ```
   kubectl get backup -n group-wishlist
   kubectl cnpg status group-wishlist-db -n group-wishlist   # first recoverability point
   ```
   For a disaster where the cluster is gone, use the `serverName` from the values in git.
2. **Stop writers.** Scale the app to 0 (or suspend its ArgoCD sync) so nothing writes to the old or new DB.
3. **Edit `environments/<env>/<db>/values.yaml`** and open a PR:
   ```yaml
   backup:
     serverName: group-wishlist-db-v2        # NEW archive path, must differ from the source
   recovery:
     enabled: true
     sourceServerName: group-wishlist-db     # where to restore from
     targetTime: "2026-10-24 13:00:00+00"    # optional PITR. Omit to recover to the latest WAL
   ```
   If the old cluster still exists, give the restored one a new `fullnameOverride` (e.g.
   `group-wishlist-db-restore`) so both can run side by side. If the cluster is gone, keep the name.
   Using the same `serverName` as the source makes CNPG refuse to start ("expected empty archive").
4. **Merge and watch ArgoCD sync.** CNPG runs a `full-recovery` pod, then starts the instance.
   ```
   kubectl get pods -n group-wishlist -w
   kubectl cnpg status <cluster> -n group-wishlist
   ```
5. **Verify the data** (row counts, latest records):
   ```
   kubectl exec -n group-wishlist <cluster>-1 -c postgres -- psql -d wishlist -c '\dt'
   ```
6. **Cut over.** If the name changed, point the app at the new cluster's `-app` Secret / `-rw` Service,
   scale the app back up, and delete the old cluster by removing it from git. **Restart the app even
   if the name is unchanged**: recreating the Cluster regenerates the `<cluster>-app` Secret with a new
   password, and a running pod keeps the old `DATABASE_URL` in its environment (readiness fails with 503).
7. **Clean up.** Once the cluster is healthy and has taken a first backup, set `recovery.enabled: false`.
   Keep `backup.serverName` as is. Changing it back would write to the old archive path.
   Old archive paths expire naturally under the retention policy, or delete them from the bucket manually.

## Total loss (cluster, node or namespace gone)

1. ArgoCD recreates the namespace, `ExternalSecret`, `ObjectStore` and plugin. Confirm the
   credentials Secret exists: `kubectl get secret -n group-wishlist group-wishlist-db-backup-credentials`.
2. If the cluster was recreated empty by ArgoCD before you noticed, delete it (`kubectl delete cluster ...`
   and its PVCs) so it doesn't archive an empty database. Only do this once you've confirmed the bucket
   path for the original `serverName` still has data.
3. Follow [Restore](#restore-full-or-point-in-time) from step 3 using the same name.

## Test restores

Do a drill roughly quarterly, since an untested backup is only a hope. Restore into a throwaway
`fullnameOverride` in a scratch namespace, check the data, then delete it.

Last drill: 2026-11-30 (in-place restore of `group-wishlist-db` from the latest WAL; succeeded).
The old Cluster took about 3 minutes to terminate, because CNPG waits out `smartShutdownTimeout`
(180s) while the app holds connections.

## Rotating the backup credentials

1. In `bkonicek/terraform`, replace the `oci_identity_customer_secret_key` (OCI allows 2 per user, so create the new one first).
2. Update the 1Password item `cnpg-backups-oci`. The ExternalSecret picks it up within its refresh interval.
3. Run an on-demand backup to confirm, then remove the old key.
