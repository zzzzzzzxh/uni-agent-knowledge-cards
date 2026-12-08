# 2026-06-23 — Ray submission window and sandbox creation overlap

Sanitized excerpt from the operator’s two run summaries and subsequent discussion on 23 June 2026. The figures were checked against the saved experiment notes. Both copies describe the same two runs.

## Workload and completed requests

The local Ray driver ran 1,000 tasks at each configured window. Each task created one sandbox and issued three tunnel requests. Ray reserved zero CPU slots per task. Each run completed all 1,000 tasks and all 3,000 requests. The observed peak counts of outstanding tasks reached their configured windows.

## Overlap and throughput at both submission windows

| Metric from the run summaries | Window 256 | Window 512 |
|---|---:|---:|
| Peak overlapping Ray tasks | 256 | 506 |
| Peak overlapping client `Sandbox(...)` create calls | 208 | 160 |
| Mean Ray queue time | 0.33 s | 24.17 s |
| Mean SDK import time | 14.95 s | 29.41 s |
| Wall time | 93.94 s | 174.06 s |
| Task throughput | 10.65 tasks/s | 5.75 tasks/s |

## Proposed test with preloaded Ray actors

After reviewing the results, the assistant proposed preloading the SDK in Ray actors, waiting until all actors were ready, and then releasing their create calls together. The selected record contains one task-based run per window and no results from that proposed comparison. It contains no service-side request timing, host-resource attribution or production training measurement.
