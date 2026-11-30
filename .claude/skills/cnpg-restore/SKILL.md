---
name: cnpg-restore
description: Restore a CloudNativePG (CNPG) Postgres database from its Barman/OCI object-storage backup in this gitops repo, either full or point-in-time. Use whenever the user mentions restoring, recovering, rolling back or rewinding a database, PITR, "the db is gone/corrupted/empty", a lost node or namespace for a database, a restore drill, or checking whether a CNPG database can be recovered, even if they never say "CNPG" or "runbook". Covers charts/cnpg-database environments such as group-wishlist-db.
allowed-tools: Read Grep Glob Edit Write Bash(kubectl get:*) Bash(kubectl describe:*) Bash(kubectl logs:*) Bash(kubectl cnpg status:*) Bash(helm template:*) Bash(git status:*) Bash(git diff:*) Bash(git log:*) Bash(git switch:*) Bash(git add:*) Bash(git commit:*)
---

# CNPG restore

Restores here are done through GitOps: a values change in a PR, then ArgoCD and CNPG do the work. Nothing is rewound in place. Recovery always bootstraps a **new** cluster from the bucket. The full background is in `docs/runbooks/cnpg-postgres.md`; read it if anything below doesn't fit the situation.

## Working rules

- Cluster state changes go through git. Read-only `kubectl` (`get`, `describe`, `logs`, `kubectl cnpg status`) is fine to run directly, because the checks need live data and they change nothing.
- Ask the user before any step that mutates the cluster directly or destroys data (deleting a Cluster or PVCs, scaling an app down by hand, deleting archive paths, forcing a WAL switch). Explain what it does and why it's needed. These steps are rare, so asking costs little, and a wrong delete can destroy the only copy of the data.
- Before asking to delete a Cluster or its PVCs, say explicitly that the original archive path in the bucket must be confirmed to still hold data first. The live volume may be the only copy of recent writes, and an empty cluster that kept archiving can have overwritten the good backups. You usually can't see the bucket, so ask the user to check it (bucket and path from `values.yaml`) rather than assuming.
- If what you find contradicts the user's description (say they report an empty database but it is old and holds rows), report the evidence and ask, but still draft the values change so it is ready the moment they confirm.
- The skill pre-approves only read-only commands (`kubectl get/describe/logs`, `kubectl cnpg status`, `helm template`, and local git). Anything else, including `kubectl exec` for the `psql` data checks, needs the user's approval each time. Don't look for a way around that. Offer the command and let them run it or approve it.
- Never print or commit credentials. Backup credentials live in 1Password and sync through an ExternalSecret.

## Before starting: pin down the goal

A restore always builds a new cluster, so "restore to the latest point" can mean quite different things. If the request doesn't make these clear, ask in one short message before investigating, skipping anything the user already answered:

- **What happened?** Is the current cluster broken, empty or gone, or healthy with the user wanting to rewind or compare?
- **Which point?** The default is the latest archived WAL, which needs no `targetTime`. There is no "latest backup" to pick, because recovery restores a base backup and replays WAL on top of it. Otherwise get an exact time with a timezone.
- **Preview or final?** Is the restored copy something to inspect and throw away, or the database that will be used from now on? This decides the path in step 3.

Restoring a healthy cluster to its own latest state achieves nothing. Say so instead of building it.

## Procedure

### 1. Identify the database

Find the environment folder with `grep -rl cnpg-database environments/*/*/config.yaml`. Read its `values.yaml` for: `fullnameOverride` (cluster name), namespace (from `config.yaml`), `backup.bucket`, `backup.serverName`, `backup.retentionPolicy`, and whether `recovery.enabled` is already true. Take the bucket and endpoint from the values file, not from the runbook, since the runbook's example can drift.

If more than one database matches and the user didn't say which, ask.

### 2. Establish what can be recovered

If the cluster still exists, run these read-only checks:

```
kubectl get cluster,objectstore,scheduledbackup,backup -n <ns>
kubectl cnpg status <cluster> -n <ns>
kubectl get externalsecret -n <ns>
```

Look for: `ContinuousArchiving=True`, a recent completed `Backup`, a "First Point of Recoverability" earlier than any requested target time, and a synced ExternalSecret. If the cluster is gone, you can't verify the bucket from here. Say so plainly and rely on the `serverName` in git.

For a point-in-time target, also compare it with "Last archived WAL" in `kubectl cnpg status`. A `targetTime` later than the last archived WAL makes recovery fail, and a quiet database can go hours between archives. If the target is newer, the fix is to force a WAL switch (`SELECT pg_switch_wal()` on the primary) or take an on-demand backup first. Both change the live cluster, so ask, and say it has to happen before the PR is merged.

If the requested target time is earlier than the first recoverability point (retention is only 7d), stop and tell the user which window is actually available.

### 3. Decide the scenario

- **Preview: the live cluster keeps running while the user inspects or compares:** create a **new environment folder** (for example `environments/<env>/<db>-restore/`, with a copy of the original `config.yaml` and its own `values.yaml` carrying a new `fullnameOverride`). Do not rename the cluster in the existing folder. The ApplicationSet makes one ArgoCD app per folder, so renaming in place replaces the live cluster instead of adding a second one. Give the copy its own `backup.serverName` and turn its `scheduledBackup` off if it is only for comparison. A cluster can't be renamed in place, so if the copy turns out to be right and the user wants the original name back, delete the preview folder and do a final restore under the original name (next bullet) instead of renaming the preview. Keeping the `-restore` name permanently is the alternative: one cutover and no second outage, at the cost of a less tidy name.
- **Final restore: the cluster is gone or empty, or is being replaced:** keep the existing name and folder, so nothing needs renaming afterward. Order matters here, because ArgoCD auto-syncs with `selfHeal` and recreates a deleted Cluster from git within seconds. Merge the values PR (steps 4 and 5) **before** deleting anything. Then delete the Cluster and its PVCs, and ArgoCD rebuilds the cluster in recovery mode from what is in git. Deleting first rebuilds an empty cluster that starts archiving into the original path. A running cluster ignores bootstrap changes, so merging first is harmless. Before the delete, confirm the bucket path for the original `serverName` still has data. Deleting is destructive, so get the user's confirmation.

### 4. Make the values change

Edit `values.yaml` (the original's for total loss, the new folder's for side-by-side):

```yaml
backup:
  serverName: <new-archive-name>      # must differ from the source; e.g. <cluster>-v2, then -v3 next time
recovery:
  enabled: true
  sourceServerName: <old serverName>  # the archive being restored FROM (cluster name if backup.serverName was unset)
  targetTime: "2026-10-24 13:00:00+00"  # optional PITR; omit for latest WAL
```

Pitfalls worth checking before committing, since each fails slowly and confusingly:
- Reusing the source `serverName` for `backup.serverName` makes CNPG refuse to start ("expected empty archive").
- `sourceServerName` must be the name the old cluster actually archived under. If an earlier restore bumped it, the source is the previous bump, not the cluster name.
- `targetTime` needs a timezone offset.

Then run `helm template` on `charts/cnpg-database` with those values to confirm it renders (`recovery.sourceServerName is required` is the usual error).

### 5. Open the PR

Branch from an up-to-date `main`, not from whatever is checked out, since the user may be on an unrelated feature branch and the PR should contain only the restore change. If another branch is checked out, use `git worktree add` so their checkout isn't switched. ArgoCD syncs from `main`, so the PR targets `main`. Follow the repo's branch and commit conventions, and the commit/PR attribution lines given in the session. The PR description should state the source archive, target time, new archive name, and the app-side follow-ups from step 7. The pull-request workflow posts an ArgoCD diff comment, which is the reviewer's check that only the Cluster changes. Do not merge unless the user says to.

### 6. After merge: delete (final restore only), then watch recovery

For a final restore, this is the point to ask the user to approve deleting the old or empty Cluster and its PVCs. ArgoCD then recreates it in recovery mode. For a preview there is nothing to delete.

```
kubectl get pods -n <ns> -w          # a full-recovery pod runs, then the instance starts
kubectl cnpg status <cluster> -n <ns>
```

Then verify the data (`kubectl exec ... -c postgres -- psql -d <database> -c '\dt'`, plus row counts or latest records the user cares about). Offer these checks and report the results rather than just saying it's fine.

### 7. Cut over and clean up

- If the cluster name changed, the app has to point at the new `<cluster>-app` Secret and `<cluster>-rw` Service. Find where the app's values reference the database and propose that change in a PR. Writers must be stopped during the restore, and the cleanest GitOps way is a replicas/sync change in git, so propose that rather than scaling by hand.
- Remove the old cluster, or the temporary `-restore` folder, by deleting it from git. The ApplicationSet has `preserveResourcesOnDeletion: true`, so the Cluster and its PVC survive the deletion and must be removed by hand. Ask the user before running that delete.
- Once the restored cluster is healthy and has taken its first backup, open a follow-up PR with `recovery.enabled: false`. Keep `backup.serverName` as it is, because changing it back would write to the old archive path. Leave a comment next to it saying why, and use `-v3` for the next restore. The archive path is only a folder in the bucket, so the suffix is harmless.
- Offer to update "Last drill" in the runbook if this was a drill.

## Output

Keep the user oriented: after each stage say what you found, what you're about to do, and what is still pending (merge, cutover, cleanup PR). End with a short list of any manual follow-ups that remain.
