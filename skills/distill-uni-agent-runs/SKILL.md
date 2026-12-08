---
name: distill-uni-agent-runs
description: Turn a developer’s uni-agent working conversation, tool outputs, and optional run artifacts into evidence-backed Markdown cards. Use at handoff or after an integration, sandbox, capacity, delivery, or training investigation to create, revise, or deduplicate team knowledge.
---

# Distill a uni-agent run

Use this workflow in Codex, Claude Code, DeepSeek Harness (DSH), or another agent that can read these instructions. The agent running the skill and the tool that recorded the conversation can be different. Use the requested library root, otherwise the current project's working directory. Read the existing cards under `knowledge/` before writing. If the host cannot read files, the developer can provide these instructions, the relevant existing cards and the transcript as text. If it cannot write files, return the intended relative path and complete Markdown for each proposed change, marking it as a proposal.

## Identify the decision

Read the supplied conversation in order. Use the current chat or attributed Markdown/text directly. For a saved Codex, Claude Code, or DSH session, use the optional local [reader](scripts/read_rollout.py) to locate a term (`--find`) and expand the surrounding records (`--start`, `--end`). The reader reports the physical JSONL line and role; a line can contain several blocks. Pair tool calls with results by ID where available. Preserve the original locator and evidence type across hosts. A log written by the agent under training can supply tool or runtime evidence; classify its task prompt as a task prompt unless there is evidence that a developer said it. If an export omits tool results or human interaction, use the supplied transcript or run artifact for those details.

Find what the developer wanted, which assumption they questioned, what was actually checked, and the last result or correction for the same run. Use commands from the transcript as historical evidence. If the host or file format is unfamiliar, ask for a short transcript with speaker labels and relevant tool results, and identify any missing evidence.

A card should change what a developer checks or does next. A verified explanation can support a corrective action. An unresolved incident can support a diagnostic card if a real observation and a discriminating next check are available. For a proposal without supporting evidence, report what is missing and leave the library untouched.

## Select one home per decision

Choose the stage in which the **developer using the card would take the action**. Search existing cards by the decision and stage, including older layouts. One transcript may support several cards if it contains independently evidenced decisions. Place each in one home. A mention of a later stage is not by itself a second decision.

| Stage directory under `knowledge/` | Decision the developer needs to make |
|---|---|
| `01-agent-sidecar/` | How to integrate the agent or build/mount its tool image, preserve task dependencies, or select an interpreter for a real tool call. |
| `02-single-sandbox/` | Whether one allocated sandbox can be created, reached, used, and cleaned up. Distinguish the tested network direction, command channel, or file path. |
| `03-concurrency/` | How to interpret a multi-instance workload, overlap, queueing, capacity, repetitions, or failure counts. |
| `04-reproducible-run/` | What the developer receiving a run must obtain or verify to reproduce a known run: revision, image identity, inputs, mounts, entrypoint, and matching acceptance results. |
| `05-training-traces/` | How to follow a specific job, worker, session, reward, trajectory or actual training update through its logs and artifacts. |

For an image-related case, identify the work being accepted. Building or changing the harness package, image layout, or native process environment belongs in stage 01. Operating an existing image in one sandbox and verifying its create, command, network or teardown path belongs in stage 02, even when the developer switches the published image reference to get it running. When the receiver is checking the identity and reproducibility of a completed delivery, use stage 04.

## Write the smallest justified change

- **Create** a card for a new decision. **Update** the existing card in place when the same decision gets new evidence, scope or a correction. Retain prior valid observations and distinguish the runs. If two accounts disagree, identify the condition that separates them or record the open conflict.
- **No change** if the same evidence is already present, even if it was retold or renamed. Leave all library files byte-for-byte unchanged. A fresh date, new session ID repeating the old result, or rewording alone does not require an edit.
- Use `knowledge/<stage>/<decision-slug>.md`. Write the team card in English unless the user requests another language. Reply to the developer in their language. Keep the heading a question they would ask. Use these four short sections:

  **When this applies** — trigger, relevant version or conditions.

  **What the evidence shows** — the former assumption and observation that changed the decision. Separate user report, source inspection, controlled replay and live run. Keep each observation attached to its owner: host, task image, native tool process, session, or delivered artifact. A shared host setting alone does not establish what a child process used. Keep units and denominators with measurements. Describe a historical score or latency as an observation; call it a future acceptance threshold only if the source gives that criterion.

  **What to do next** — a repeatable check and what to do under each relevant outcome.

  **Limits and sources** — what this episode leaves unresolved, and locators for the decisive claims.

- When saving a shareable source excerpt, use `sources/YYYY-MM-DD-topic.md`. Take the date from the main recorded observation and describe the actual decision or result in the slug. Keep any wider date range in the body. If the run date is unknown, flag it for verification. Use descriptive section headings so cards can link directly to the observation.
- Cite the supplied message/section, raw line range or run artifact beside each decisive claim. Use a relative link when the target is a shareable file in the library. Otherwise give a stable, sanitized source ID/turn and a short observation sufficient for the owner to verify. Remove secrets, private endpoints, account IDs and machine paths. Keep evidence from different images, sessions and runs distinct. For a shared library prefer an approved excerpt or artifact to a link into someone's private chat.
- Before handing off, reopen each new or updated card. Verify the stage, compare the central numbers, process and run identity directly to the sources, and confirm that relative links resolve. Check that existing valid evidence survived an update. Report each decision as **create**, **update**, **no change**, or **needs evidence**, with the card path if one exists.
