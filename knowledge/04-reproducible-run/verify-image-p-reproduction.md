# Which checks transfer when a delivered runtime image keeps the parent tag?

## When this applies

Use this when handing off the 2026-10-29 delivery that kept the previous tag but added Vim and `ll` to the accepted `image-P` lineage. The delivered artifact is `image-V`; the unchanged tag is not sufficient to identify it.

## What the evidence shows

The earlier acceptance attachment identifies the parent uni-agent runtime image as `image-P`. Its run manifest records source revision `6b0015a3`, external data and model mounts, 8 GPUs, `TP=8`, and a model service managed inside the container by `LLMServerManager`. Exactly one scored session is recorded, with score 1.0. This supports only that `image-P` configuration and session. ([Parent single-task acceptance record](../../sources/2026-10-29-parent-runtime-single-task-acceptance.md#single-task-acceptance-record), 2026-10-29 UTC)

The follow-up build manifest distinguishes the new artifact from that accepted parent: `parent_image_id=image-P`, `image_id=image-V`, and `built_from_live_container=false`. A newly created container was checked for Vim, `vi`, and `ll`. The manifest explicitly says `model_tests_rerun=false`; its parent runtime validation is a reference to the earlier `image-P` single-session score, not a model result produced by `image-V`. ([Derived image manifest and tool check](../../sources/2026-10-29-derived-runtime-image-receipt.md#build-manifest-and-tool-check), 2026-10-29 UTC)

The receiving attachment reports `archives_verified=true` and that loading the archive produced `image-V`. It also records `running_containers_recreated=false`. Both ordinary and compressed exports were reported complete under the old tag, so artifact acceptance depends on the loaded image ID and manifest lineage rather than the tag alone. ([Receiving-side record](../../sources/2026-10-29-derived-runtime-image-receipt.md#receipt-on-the-destination) · [Export completion report](../../sources/2026-10-29-derived-runtime-image-receipt.md#export-completion-report), 2026-10-29 UTC)

## What to do next

For this exact handoff, verify that the loaded image ID is `image-V`, its manifest names `image-P` as the parent, and `built_from_live_container=false`. In a newly created container, check that Vim, `vi`, and `ll` are available. Treat the archive verification and successful load as artifact checks only.

If model behavior must be accepted for `image-V`, recreate a running container from the loaded artifact and replay the same scored-session path with source revision `6b0015a3`, the external data and model mounts, 8 GPUs, `TP=8`, and `LLMServerManager` owning the in-container model service. Record that as a new `image-V` result. Do not reuse the parent image's 1/1 score as evidence that the modified image passed.

## Limits and sources

The sources do not provide concrete mount paths, the container command, the native single-task entrypoint, or archive checksums. They also do not show a model test on `image-V` or a running container recreated from the received archive. Those details remain necessary to reconstruct the command or establish runtime equivalence after transfer. Sources: [Parent run conditions](../../sources/2026-10-29-parent-runtime-single-task-acceptance.md#single-task-acceptance-record) · [Derived image checks](../../sources/2026-10-29-derived-runtime-image-receipt.md#build-manifest-and-tool-check).
