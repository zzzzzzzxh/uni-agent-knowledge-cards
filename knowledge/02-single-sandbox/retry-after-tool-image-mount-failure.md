# How should a single-sandbox check proceed after a tool-image mount failure?

## When this applies

Use this when a known recipe still cannot create one sandbox and the create error says the mounted OCI image was not found. The observed deployment used the `mini-swe-agent` recipe with `openyuanrong-sandbox==0.10.2rc9`. [Source: B3–B4](../../sources/B.md)

## What the evidence shows

A previously successful recipe did not make every later create attempt valid. In attempt A, the SDK identified itself as `0.10.2rc9`, but creation stopped at `failed to mount OCI image` with `not found`; no command ran. [Source: B2–B3](../../sources/B.md)

In attempt B, the recipe, task image, and SDK stayed the same, while the mounted tool image changed to an existing published reference. Creation then succeeded. The sandbox returned `SANDBOX_OK`, `/usr/bin/bash`, and `Python 3.11.5`; the tool entrypoint, SWE-ReX installation, and server start succeeded; health was `is_alive: true` both inside the instance and from the client through the forwarded service; cleanup was confirmed. This isolates tool-image availability as the decisive observed difference between attempts A and B. [Source: B4](../../sources/B.md)

## What to do next

1. Confirm the deployment SDK reports the required version.
2. If create reports an OCI mount `not found` error, verify that the mounted tool-image reference exists and is accessible, then retry with a known published reference while keeping the recipe and task image unchanged.
3. Do not stop at create success. Run a remote command, start the tool service, check health inside the sandbox and from the client through forwarding, and confirm cleanup.
4. If creation still fails with a known-existing tool image, investigate the create path separately; if only client-side health fails, investigate forwarding rather than image mounting.

## Limits and sources

This episode does not explain the earlier `1015 invalid function` failure because that attempt recorded neither command nor health results, and it does not preserve the sanitized image identities needed to compare registries or digests. It demonstrates one successful retry, not a general guarantee for all images or deployments. Decisive records: [`sources/B.md`, B1–B4](../../sources/B.md).
