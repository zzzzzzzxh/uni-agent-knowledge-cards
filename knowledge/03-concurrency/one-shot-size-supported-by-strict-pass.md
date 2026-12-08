# What one-shot submission size is supported by the repeated strict-pass evidence?

## When this applies

Use this when choosing or reporting a one-shot concurrency level for the 21 August 2026 burst test: the user requested three separate rounds per size, with `cpu=100`, `memory=1024`, a 5-second hold, a 900-second schedule timeout, and no mounted sidecar. A strict pass requires complete create, hold, SDK-kill, and runtime-cleanup counts, no create/runtime/transport/keepalive errors, and a zero process exit code. [Requested repetitions](../../sources/2026-08-21-sandbox-burst-repeatability.md#requested-repetitions-for-each-burst-size) · [Burst settings and strict-pass criteria](../../sources/2026-08-21-sandbox-burst-repeatability.md#burst-settings-and-strict-pass-criteria)

## What the evidence shows

The working assumption was that candidate sizes around 1,200–1,500 could be compared after three repetitions each. The aggregate tool read shows that 1,216 is the highest size in this excerpt with all three required rounds present and all three strict passes; its recorded create P95 values were 112,595.50 ms, 113,642.25 ms, and 101,232.25 ms. The 1,152 level also passed all three rounds ([Recorded rounds across burst sizes](../../sources/2026-08-21-sandbox-burst-repeatability.md#recorded-rounds-across-burst-sizes)).

The evidence does not establish 1,248 or 1,280 as repeatable strict-pass levels. At 1,248, round 1 completed 1,248/1,248 through cleanup, while round 2 completed 1,247/1,248 and failed strict pass ([Two rounds at 1,248 instances](../../sources/2026-08-21-sandbox-burst-repeatability.md#two-rounds-at-1248-instances)). The failed create was reported as internal code 1001, HTTP 499, `Client Closed Request` ([Error reported for the failed create](../../sources/2026-08-21-sandbox-burst-repeatability.md#error-reported-for-the-failed-create)). Only two 1,248 rounds and one 1,280 round were present; the 1,280 round created 1,279 instances ([Recorded rounds across burst sizes](../../sources/2026-08-21-sandbox-burst-repeatability.md#recorded-rounds-across-burst-sizes)). These observations show incomplete or failed submissions, but do not by themselves prove a service-side capacity ceiling because HTTP 499 records client closure.

## What to do next

Report 1,216 as the highest **three-round strict-pass level demonstrated by this excerpt**, not as the absolute capacity limit. Keep every result from the original series. To evaluate a changed setup or make a fresh repeatability claim, register a new three-round series in advance and report it separately.

For 1,248, capture the client cancellation/request timing together with the corresponding service-side create record. If a fresh, separately identified three-round series strictly passes at 1,248, report that result alongside the earlier failed round. If any round fails again, keep 1,216 as the demonstrated level and classify whether the request was closed by the load driver or rejected/unfinished by the service before attributing the failure to capacity. Apply the same three-round rule to 1,280 and any larger candidate; a single incomplete round is neither a pass nor a measured ceiling.

## Limits and sources

This excerpt does not include the missing third 1,248 round, two further 1,280 rounds, server-side evidence for the 499, or results above 1,280. It therefore supports a reproducible interpretation of the recorded rounds, not a final maximum-capacity claim. [Recorded rounds across burst sizes](../../sources/2026-08-21-sandbox-burst-repeatability.md#recorded-rounds-across-burst-sizes) · [Error reported for the failed create](../../sources/2026-08-21-sandbox-burst-repeatability.md#error-reported-for-the-failed-create)
