# How should a single-sandbox check proceed after a tool-image mount failure?

## When this applies

Use this when a known recipe still cannot create one sandbox and the create error says the mounted OCI image was not found. The observed deployment used the `mini-swe-agent` recipe with `openyuanrong-sandbox==0.10.2rc9`. [Failed tool-image mount](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#create-failure-while-mounting-the-tool-image) · [Published-image retry](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#instance-checks-with-a-published-tool-image)

## What the evidence shows

A previously successful recipe did not make every later create attempt valid. In the failed mount attempt, the SDK identified itself as `0.10.2rc9`, but creation stopped at `failed to mount OCI image` with `not found`; no command result was recorded. [Requested SDK version](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#request-to-retry-with-the-deployment-sdk) · [Create error from the retry](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#create-failure-while-mounting-the-tool-image)

In the retry with a published tool image, the recipe, task image, and SDK stayed the same, while the mounted tool image changed to an existing published reference. Creation then succeeded. The sandbox returned `SANDBOX_OK`, `/usr/bin/bash`, and `Python 3.11.5`; the tool entrypoint, SWE-ReX installation, and server start succeeded; health was `is_alive: true` both inside the instance and from the client through the forwarded service; cleanup was confirmed. The mounted tool-image reference was the recorded change between these two attempts. [Remote command, health checks and cleanup](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#instance-checks-with-a-published-tool-image)

## What to do next

1. Confirm the deployment SDK reports the required version.
2. If create reports an OCI mount `not found` error, verify that the mounted tool-image reference exists and is accessible, then retry with a known published reference while keeping the recipe and task image unchanged.
3. Do not stop at create success. Run a remote command, start the tool service, check health inside the sandbox and from the client through forwarding, and confirm cleanup.
4. If creation still fails with a known-existing tool image, investigate the create path separately; if only client-side health fails, investigate forwarding rather than image mounting.

## Limits and sources

This episode does not explain the earlier `1015 invalid function` failure because that attempt recorded neither command nor health results, and it does not preserve the sanitized image identities needed to compare registries or digests. It demonstrates one successful retry, not a general guarantee for all images or deployments. [Earlier create failure](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#earlier-create-failure-after-successful-sdk-setup) · [Checks completed with the published tool image](../../sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md#instance-checks-with-a-published-tool-image)
