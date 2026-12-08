# uni-agent knowledge cards

When a sandbox starts but the agent still uses the wrong Python, where should you check? When a task finishes but its trajectory file is missing, which log should you open? This library collects decisions like these from real development work on [uni-agent](https://github.com/verl-project/uni-agent). Each card gives the next check, the evidence behind it, and the limits of the conclusion. It is maintained independently of the upstream project.

## Find a card

| Stage | Developer question | Start here |
|---|---|---|
| 1. Integrate an agent and build its sidecar | How do I connect the agent, package its tools, and select the interpreter that actually runs a tool call? | [OpenClaw native exec and the task interpreter](knowledge/01-agent-sidecar/openclaw-native-exec-conda-interpreter.md) |
| 2. Run one sandbox | Can one instance be created, execute a command, serve a request, and clean up? | [Trace a failed image mount through a successful single-instance check](knowledge/02-single-sandbox/retry-after-tool-image-mount-failure.md) |
| 3. Scale to concurrent requests | What do queue times, overlapping calls and failed rounds tell me about capacity? | [Interpret a larger Ray submission window](knowledge/03-concurrency/when-a-larger-ray-window-reduces-create-overlap.md) · [Report a repeatable burst size](knowledge/03-concurrency/one-shot-size-supported-by-strict-pass.md) |
| 4. Hand off a reproducible run | Can another developer reproduce the result with the delivered image, inputs, mounts and entrypoint? | [Check what was actually tested when an image tag is reused](knowledge/04-reproducible-run/verify-image-p-reproduction.md) |
| 5. Trace a training job | How do I follow the job and session through logs, trajectories, reward and a training update? | [Find the last verified stage when a trajectory file is missing](knowledge/05-training-traces/missing-trajectory-after-session-completion.md) |

**An example.** A parent runtime image scored 1.0 on one task. A later image kept the same tag and added editor tools. The receiver verified the archive and the loaded image ID, but the build manifest recorded `model_tests_rerun=false`. The practical check is to match the accepted run to the actual image ID before reporting model validation. [Parent image single-task acceptance](sources/2026-10-29-parent-runtime-single-task-acceptance.md) · [Derived image build and receipt](sources/2026-10-29-derived-runtime-image-receipt.md)

## Use the skill with your own conversation

Clone the library and open the checkout in your development agent:

```sh
git clone https://github.com/zzzzzzzxh/uni-agent-knowledge-cards.git
cd uni-agent-knowledge-cards
```

Give it the current chat, a transcript file, or a few turns with the relevant tool output. Replace the bracketed text in this prompt:

> Read `skills/distill-uni-agent-runs/SKILL.md`. Use this checkout as the knowledge library. My input is [current chat or transcript path]. Focus on [the decision I want to preserve]. The supporting evidence is [message, log, or result file]. Check the existing cards first. Create or update an English card in the appropriate stage if the evidence adds something. Tell me the path, the observation I should verify, and what remains uncertain.

For a first try, point the agent at [the single-sandbox image mount and health checks](sources/2026-10-22-single-sandbox-image-mount-and-health-checks.md). The existing card covers that evidence, so **no change** is a valid result. To try creating a card from scratch, specify a separate, empty directory as the library root and keep the skill and source paths pointed at this checkout.

The same [skill](skills/distill-uni-agent-runs/SKILL.md) works from a supplied file path across Codex, Claude Code and DeepSeek Harness (DSH). The agent writing the card can differ from the tool that recorded the session. A DSH training profile with a restricted tool set can export the session for use in a development workspace. If the agent has no filesystem access, supply the skill, transcript and relevant existing cards as text and ask it to return the proposed path and Markdown.

For long JSONL exports, the optional Python reader shows line numbers, roles and matching text:

```sh
python skills/distill-uni-agent-runs/scripts/read_rollout.py "session.jsonl" --find "finalize_session"
python skills/distill-uni-agent-runs/scripts/read_rollout.py "session.jsonl" --start 80 --end 102
```

Supported inputs include native Codex rollout records, complete Claude Code messages, DSH session events and generic role/content JSONL. Plain JSONL and gzip use the Python standard library. Zstandard files (`.zst` or `.zstd`) also require the `zstandard` package. For other formats, use a speaker-labelled text excerpt and retain tool-call identities where available.

## Contribute an observation

Name each source excerpt `sources/YYYY-MM-DD-topic.md` using the date of the main observation and a short description of the decision or result. For a multi-day investigation, include the full date range in the excerpt. Separate runs on the same date by their topic, as in the two image handoff records above.

1. Choose one decision a developer needs to make. Put the card in the stage where that decision happens. Keep the condition, next check and expected observations together.
2. Check whether an existing card already answers that question. Update it when a new run changes its scope or supplies missing evidence. Start a separate card for a different decision. Repeated evidence needs no edit.
3. Link each decisive claim to a short, shareable excerpt in [`sources/`](sources/), or to public code, a test or a review. Distinguish a live observation, a controlled replay, an inspected code path and a proposed next test. Keep raw private conversations and credentials outside the repository.
4. Before opening a pull request, follow the links and verify the numbers, units, run or image identity, and which component actually produced the result. An unresolved incident can still yield a diagnostic card when evidence identifies the next discriminating check.
