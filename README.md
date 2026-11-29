# dopo-mobile build workflows

Public build harness only. Private source: `InstaFarms/dopo-mobile`.

The koha-dev staging coordinator pins the source commit, runs CI, then dispatches Linux Android and macOS iOS builds. Signing credentials and a read-only source deploy key are encrypted GitHub secrets. Signed binaries and checksums are uploaded to private storage; no application source or binaries are committed here. Store submissions run on koha-dev.

Web deployment runs separately on koha-dev from the same checked commit.

## Silent runs

Every workflow here runs its `run:` steps through the `silent` shell, so the public log shows a
step's script and its exit code, never its output. The output goes to a private log that the
job's last step encrypts with `age` for the owner and uploads as the artifact
`silent-log-<job>-<n>` (kept 7 days). Masks (`::add-mask::`) and the workflow's own
`::error::` / `::warning::` lines still reach the public log; step summaries go to the private
log.

Read a run's private log on inf:

    silent-log OWNER/REPO RUN_ID [JOB]

The key is `/root/.config/buildkit/silent-logs.agekey` on inf. Its public half is the
repository variable `SILENT_LOG_RECIPIENT`. A new workflow is made silent with
`python3 /root/wt/harness/silentify.py <workflow.yml>`, and `silent-selftest.yml` in
hasanraza504/jarvis-admin-deploy checks the behaviour on ubuntu and macOS.
