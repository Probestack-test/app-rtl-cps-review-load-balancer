# ForgeSphere pipeline logs

The Cloud Run workflow reports to https://forgesphere.probestack.io/pipeline-logs,
using the same API, OAuth flow and event envelope as
[the shared Apigee workflow](https://github.com/ForgeCrux/pipeline-template/blob/main/.github/workflows/apigee.yaml).

## Configuration

Make these GitHub Actions secrets available to this repository, either as repository
secrets or organization secrets with access granted to this repository:

- PROB_SERVICE_TOKEN_URL
- PROB_SERVICE_TOKEN_CLIENT_ID
- PROB_SERVICE_TOKEN_CLIENT_SECRET
- PROB_SERVICE_TOKEN_TENANT_ID
- RESOURCE_ID: the ForgeSphere microservice resource ID
- FLOW_TYPE: the flow type expected by ForgeSphere for this resource
- FLOW_CHANGE_ID: optional bare UUID or UUID:commit-sha:branch from the triggering flow

The logger authenticates with the service token and sends events to
/pipeline-logs/v1/api/events. PL_PIPELINE_TYPE is MICROSERVICE, matching the shared
microservice template.

Every job resolves the same flow ID. A matching commit-bound ID or bare UUID is
reused; otherwise a UUID derived from the repository, run ID and run attempt
keeps jobs together without reusing stale commit-bound flow IDs.

## Reported stages

BUILD, TEST, PACKAGE, DOCKER_CONFIG, DOCKER_BUILD, DOCKER_PUSH, DEPLOY and VERIFY
forward command stdout/stderr and RUNNING/COMPLETED/FAILED events. Output also
remains visible in GitHub Actions. The always-running pipeline-status job sends
EXECUTION status after build/deploy finish, including when deploy is skipped
because build failed. Action internals such as checkout and Google authentication
remain in GitHub Actions; their job failure is reflected in final pipeline status.

The existing continue-on-error policy for Maven tests is preserved: TEST can
report FAILED while deployment proceeds and the overall workflow completes.

Logging API failures print diagnostics and do not replace the command exit code.
Missing credentials disable reporting with a visible diagnostic. A successful
deployment alone does not prove that ForgeSphere received logs: confirm the
flow's stages in ForgeSphere after the first run.

## Maintenance and checks

.github/scripts/pipeline_logs.py is vendored unchanged from
ForgeCrux/pipeline-template/scripts/pipeline_logs.py (source blob
24f2648e5e4ce246ec0ad58fb79b6a2ad8002a0e, retrieved 2026-12-02).
Keeping the reporter local avoids a cross-repository checkout dependency.

Run offline checks with Python 3 and Bash:

    python3 .github/scripts/test_pipeline_logging.py
    bash -n .github/scripts/run_logged.sh

No cloud deployment or API credentials are needed for these checks.
