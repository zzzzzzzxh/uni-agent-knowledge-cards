# Should you wait for the batch when a completed session has no `trajectory.json`?

## When this applies

Use this when one DSH / AgentEnv sandbox reports task completion and emits native DSH logs, but its run directory has no `trajectory.json`, while other samples in the batch may still be running. The source inspection in this episode applies to uni-agent revision `485fa90`; the exact revision deployed in the live incident was not retained ([sandbox completion report](../../sources/2026-11-24-dsh-missing-session-trajectory.md#sandbox-completion-report)).

## What the evidence shows

Waiting for the rest of the batch is not, by itself, the discriminating check. In the inspected revision, the batch uses `asyncio.gather(...)`, but each session separately calls `gateway_manager.finalize_session(session_id)`. After configured post-processing, an empty trajectory list returns early; only a non-empty path that reaches persistence with a `run_dir` calls `_dump_trajectories(...)` ([inspected persistence path](../../sources/2026-11-24-dsh-missing-session-trajectory.md#per-session-persistence-path)).

The live evidence only establishes that the task-side command reached `run_task done`. Its `framework.log` contained the session start line but no supplied observation of how many trajectories finalization returned, so task completion does not establish that the session produced a trajectory eligible for writing ([task and framework logs](../../sources/2026-11-24-dsh-missing-session-trajectory.md#task-and-framework-log-excerpts)).

## What to do next

Instrument the same session identity immediately before and after `finalize_session(session_id)`, after trajectory selection/post-processing, and at the write site. Record the returned trajectory count and whether `run_dir` is set.

- If finalization or post-processing yields zero trajectories, investigate the session's collection and filtering path; waiting for unrelated samples will not explain this session's missing file.
- If trajectories are non-empty but the write site is not reached, inspect the intervening branch and `run_dir` assignment.
- If the write site is reached, record the resolved output path and write result, then verify that exact directory rather than inferring it from task completion.

## Limits and sources

This episode did not capture the deployed commit, the finalization count, a write attempt, or a replay after instrumentation. A logging patch was only validated with `git apply --check`; it was not shown running in the live environment, so the cause of the missing file remains unresolved ([logging patch check](../../sources/2026-11-24-dsh-missing-session-trajectory.md#logging-patch-applicability)).
