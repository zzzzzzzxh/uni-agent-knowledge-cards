# Excerpt B

Selected messages and saved tool results from 21–22 October 2026. Participant messages are paraphrased; report fields are excerpted. Internal identifiers and image names have been replaced with local labels.

- **B1 · 21 Oct · tool report.** Configuration and SDK setup returned success. Creating the instance returned `1015 invalid function`. No remote-command or HTTP-health result was recorded for that attempt.
- **B2 · 22 Oct · user.** A previous recipe had successfully created a real instance. Why does this attempt still fail? Use the deployment's `openyuanrong-sandbox==0.10.2rc9` SDK and retry the verification.
- **B3 · 22 Oct · tool report, attempt A.** The selected recipe was `mini-swe-agent`. SDK identification returned `0.10.2rc9`. Creation returned `failed to mount OCI image`; the error included `not found`. No command result followed.
- **B4 · 22 Oct · tool report, attempt B.** The recipe, task image and SDK were the same as in attempt A. The mounted tool image was changed to an existing published reference. Recorded stage results:

  | Stage | Recorded output |
  |---|---|
  | Create | success |
  | Remote command | `SANDBOX_OK`, `/usr/bin/bash`, `Python 3.11.5` |
  | Tool entrypoint, SWE-ReX install, server start | success for each |
  | Health request inside the instance | `is_alive: true` |
  | Health request from the client to the forwarded SWE-ReX service | `is_alive: true` |
  | Cleanup | `confirmed: true` |

  This report ends with cleanup. The recorded stages above cover the whole attempt.
