# Excerpt C

Selected messages and tool outputs from 21 August 2026 (UTC). User intent is paraphrased. Measurements are taken from the archived run output.

- **C1 · 07:52 · user.** Focus on one-shot submission around 1,200–1,500 instances. Test the candidate sizes separately and repeat each level three times.
- **C2 · run settings recorded in the conversation.** One burst per round. `cpu=100`, `memory=1024`, `hold=5` seconds, `schedule_timeout=900` seconds; no mounted sidecar. The recorded strict-pass check includes complete create/hold/kill/cleanup counts, no create/runtime/transport/keepalive errors and a zero process exit code.
- **C3 · 08:38 & 08:42 · tool results.**

  | Submission size | Round | Created | Finished hold | SDK kill complete | Runtime cleanup complete | strict_pass |
  |---:|---:|---:|---:|---:|---:|---|
  | 1,248 | 1 | 1,248 | 1,248 | 1,248 | 1,248 | true |
  | 1,248 | 2 | 1,247 | 1,247 | 1,247 | 1,247 | false |

- **C4 · 08:43 · tool reads the aggregate.** At 1,152, three rounds are present, three strict passes. At 1,216, three rounds are present, three strict passes. Their create P95 values are 112,595.50 ms, 113,642.25 ms and 101,232.25 ms respectively at 1,216. At 1,248 there are two round results; the second includes one failed create. At 1,280 there is one round with 1,279 created.
- **C5 · 08:46 · tool reads the report.** The failed creation at 1,248 was reported with internal code 1001, HTTP 499 and `Client Closed Request`.
