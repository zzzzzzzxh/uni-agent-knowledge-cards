# 2026-08-21 — Sandbox burst repeatability

The user's request is paraphrased. Measurements and tool observations come from the archived run output. All times are UTC.

## Requested repetitions for each burst size

At 07:52 the user asked to test one-shot submissions around 1,200–1,500 instances. Each candidate size was to be tested separately for three rounds.

## Burst settings and strict-pass criteria

The conversation records one burst per round with `cpu=100`, `memory=1024`, a 5-second hold (`hold=5`), a 900-second scheduling timeout (`schedule_timeout=900`) and no mounted sidecar. A strict pass required complete create, hold, kill and cleanup counts, no create, runtime, transport or keepalive errors, and a zero process exit code.

## Two rounds at 1,248 instances

The tool reported the following counts at 08:38 and 08:42.

| Submission size | Round | Created | Finished hold | SDK kill complete | Runtime cleanup complete | strict_pass |
|---:|---:|---:|---:|---:|---:|---|
| 1,248 | 1 | 1,248 | 1,248 | 1,248 | 1,248 | true |
| 1,248 | 2 | 1,247 | 1,247 | 1,247 | 1,247 | false |

## Recorded rounds across burst sizes

At 08:43 the tool read the aggregate results. The 1,152 and 1,216 levels each recorded three strict passes in three rounds. At 1,216, create P95 was 112,595.50 ms, 113,642.25 ms and 101,232.25 ms across the three rounds, in that order. At 1,248 the aggregate contained two rounds, with one failed create in the second. At 1,280 the only recorded round created 1,279 instances.

## Error reported for the failed create

At 08:46 the tool read the failure report for the 1,248-instance run. It recorded internal code 1001, HTTP 499 and `Client Closed Request`.
