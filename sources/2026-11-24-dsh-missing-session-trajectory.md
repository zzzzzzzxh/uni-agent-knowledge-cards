# 2026-11-24 — DSH task completed with no session trajectory

Sanitized paraphrases from one DSH / AgentEnv verification session on 24 November 2026, in chronological order. The code observations refer to the revision inspected during the conversation. The exact revision deployed for the reported incident was not retained.

## Sandbox completion report

**User report.** One sandbox had finished running and the user could see DSH's native logs, but the corresponding directory had no `trajectory.json`. Did the user need to wait for the other samples to finish?
## Per-session persistence path

**Source inspection and tool output.** In the inspected uni-agent revision `485fa90`, the batch waits via `asyncio.gather(...)`. The per-session path calls `gateway_manager.finalize_session(session_id)`. After trajectory selection and any configured post-processing, it returns early if the trajectory list is empty. If execution reaches the write path and `run_dir` is set, it calls `_dump_trajectories(...)`.
## Task and framework log excerpts

**Additional evidence from the user.** In the same directory, `task.log` ended with `run_task done`. The supplied `framework.log` excerpt contained only `start: runner=task sample_index=0 session_index=0 global_steps=0`. The user did not supply a count of trajectories returned by finalization for this session.
## Logging patch applicability

**Follow-up.** The user asked for logging immediately before and after the finalization call and at the write site. A tool successfully ran `git apply --check` on files extracted from the inspected revision and then reported the diff statistics. The supplied material ends at that check.

[Inspected finalization and persistence code at the recorded revision](https://github.com/verl-project/uni-agent/blob/485fa90f7a9a21837c7c402b4c308e4e169a5df2/uni_agent/framework/framework.py#L945-L1034)
