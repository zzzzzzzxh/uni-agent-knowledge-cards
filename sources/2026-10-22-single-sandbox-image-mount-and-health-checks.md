# 2026-10-21 to 2026-10-22 — Single-sandbox image mount and health checks

Selected messages and saved tool results from 21–22 October 2026. Participant messages are paraphrased and report fields are excerpted. Internal identifiers and image names have been replaced with local labels.

## Earlier create failure after successful SDK setup

**21 Oct · Tool report.** Configuration and SDK setup returned success. Creating the instance returned `1015 invalid function`. No remote-command or HTTP-health result was recorded for that attempt.

## Request to retry with the deployment SDK

**22 Oct · User.** A previous recipe had successfully created a real instance. Why does this attempt still fail? Use the deployment's `openyuanrong-sandbox==0.10.2rc9` SDK and retry the verification.

## Create failure while mounting the tool image

**22 Oct · Tool report.** The selected recipe was `mini-swe-agent`. SDK identification returned `0.10.2rc9`. Creation returned `failed to mount OCI image`; the error included `not found`. No command result followed.

## Instance checks with a published tool image

**22 Oct · Tool report.** The recipe, task image and SDK were the same as in the failed mount attempt. The mounted tool image was changed to an existing published reference.

| Stage | Recorded output |
|---|---|
| Create | success |
| Remote command | `SANDBOX_OK`, `/usr/bin/bash`, `Python 3.11.5` |
| Tool entrypoint, SWE-ReX install, server start | success for each |
| Health request inside the instance | `is_alive: true` |
| Health request from the client to the forwarded SWE-ReX service | `is_alive: true` |
| Cleanup | `confirmed: true` |

This report ends with cleanup. The recorded stages above cover the whole attempt.
