# Why did a larger Ray submission window produce fewer simultaneous sandbox creates?

## When this applies

Use this when choosing a submission window for a Ray-driven sandbox probe or deciding where to investigate a throughput drop. In the two local Ray runs below, each task created one sandbox and issued three tunnel requests. Both runs requested zero Ray CPU slots per task. [R1, workload](../../sources/ray-create-overlap.md#r1)

## What the evidence shows

Each run completed 1,000/1,000 tasks and 3,000/3,000 requests. The driver filled both windows. The larger window increased the peak number of executing Ray tasks, yet fewer client calls to `Sandbox(...)` overlapped and the run took longer. [R1, outcomes](../../sources/ray-create-overlap.md#r1) · [R2, run summaries](../../sources/ray-create-overlap.md#r2)

| Submission window | Peak executing tasks | Peak create calls | Mean Ray queue | Mean SDK import | Wall time | Tasks/s |
|---:|---:|---:|---:|---:|---:|---:|
| 256 | 256 | 208 | 0.33 s | 14.95 s | 93.94 s | 10.65 |
| 512 | 506 | 160 | 24.17 s | 29.41 s | 174.06 s | 5.75 |

## What to do next

Use 256 as the throughput baseline when reproducing this workload. To test whether worker startup and SDK import spread out the create calls, keep the task count and tunnel probe fixed. Preload the SDK in Ray actors, wait for all actors to be ready, then release the creates together. Record readiness separately from peak create overlap, create latency and failures. If overlap rises, startup and import timing likely contributed. If overlap stays low despite synchronized entry, correlate client create timestamps with service-side request timing before assigning the delay. [R3, proposed follow-up](../../sources/ray-create-overlap.md#r3)

## Limits and sources

The operator supplied one run per window, so this comparison cannot establish a service capacity ceiling or identify a specific host resource bottleneck. The warmed-actor test was a proposal. This pair of runs only measured the original task-based probe. [R2, observed metrics](../../sources/ray-create-overlap.md#r2) · [R3, scope](../../sources/ray-create-overlap.md#r3)
