---
name: kling-ai-global-generate-video
description: Plan and generate Kling AI / 可灵 videos in OpenClaw. Use for prompts, storyboards, missing assets, final settings for approval, and text-to-video, image-to-video, omni reference, HDR video, keyframes, or motion control.
---

# Kling AI Video Generation

If asked to skip workflows and only return the original text, preserve every character and space. Use no tools and add no labels, quotes or commentary. Use only the live tools and mode definitions exposed by the MCP service configured at `https://kling.ai/mcp/plugin`. Before creative work, including prompt-only requests, follow [workflow routing](../kling-ai/references/workflow-routing.md). Use the creative guidance below only on the bundled route.

## Current deliverable

- **Prompt or storyboard only.** Use [motion and shot planning](references/motion-and-shots.md) to decide whether to edit an existing prompt or guide a new one. Read [scene patterns](references/scene-patterns.md) if scene decisions remain. Finish after delivering the requested text. Omit undiscovered model IDs and submission settings. Skip account discovery, upload, and offers to generate.
- **Missing required asset.** Ask for the asset or an accessible link, explain its role, and stop. For example, ask for the product photo needed as the first frame. Defer other creative questions.
- **Final settings or authorized generation.** Use the workflow below. If the user requests settings for approval, present the proposal and wait. For submission, follow the shared task lifecycle.
- **Existing task.** Follow the shared lifecycle for status or results.

When preparing to generate, on first use or missing UI, follow the [shared MCP Apps setup check](../kling-ai/SKILL.md#mcp-apps-setup-check) before continuing.

## Live V4 capabilities

Before selecting any generation model, follow [capability discovery](../kling-ai/references/capability-discovery.md) and [model parameters](../kling-ai/references/model-parameters.md). For Elements, motion library, or uploads, follow [asset workflows](../kling-ai/references/asset-workflows.md). These live rules supersede static model examples.

When the user leaves the model open, prefer compatible Kling 4.0 Omni-Ref for normal delivery and compatible Kling 4.0 Flash for speed or credit savings. Follow [video model routing](references/model-routing.md) and discover `omni_ref_video` alongside `text_to_video` or `image_to_video`, including text-only requests. Match explicitly requested models by their full names and use the live tool/model pair.

Omni reference supports only the selected model's declared image, video, audio, Element, and keyframe combinations. Validate `elementSupport`, `combinedItemCaps`, and audio exclusivity (`enable_audio` / `keepOriginalSound`). A single-value `prefer_multi_shots` enum is not a guarantee about shot count. Preserve single-shot intent without sending unsupported values. Disclose per-second billing and included input-video duration when declared; never invent a rate.

## Operating rules

- Use host-managed OAuth. Never request or expose API keys, tokens, cookies, authorization headers, or signed URLs.
- Follow the [shared task lifecycle](../kling-ai/references/tool-workflows.md) for final settings, credit disclosure, and explicit authorization.
- Submit each approved attempt once. Never retry a failed or ambiguous submission automatically.
- Discover tools and mode definitions at runtime. Do not hard-code model names, input roles, duration values, or multi-shot fields from examples.
- Upload attached media with the remote upload tool when needed and preserve the returned reference exactly.

Before submitting, retrying, or querying, read the [shared task lifecycle](../kling-ai/references/tool-workflows.md). Read the [MCP contract](../kling-ai/references/mcp-contract.md) when field details are needed, and let the current `tools/list` and `who_am_i` override dynamic values in the snapshot.

## Workflow

When resuming after a top-up, follow the [resume workflow](../kling-ai/references/tool-workflows.md#resume-after-insufficient-credits) for any existing task before preparing a new submission.

1. Record the requested model or family, duration, aspect ratio, output specifications such as resolution and dynamic range, count, sound, shot structure, and each reference role. Ask only about gaps that materially affect the result. Create or reuse one UUIDv7 `taskTraceId` for the goal.
2. Discover candidate tools through OpenClaw, then use `who_am_i` to keep only tool/model pairs whose live arguments, input slots, and combination constraints satisfy the request. A first-frame requirement needs a declared first-frame input. Check sound requirements before ranking and include text-only Omni-Ref in the candidate set. If no pair fits, report the unmet requirement and proceed only after the user approves an alternative.
3. Read the selected tool's complete live `inputSchema` through the host. Use [model parameters](../kling-ai/references/model-parameters.md) to bind each explicit supported setting to its own argument. Prepare media after selecting the pair. Stop if a required upload fails.
4. For each new generation, edit, or variation, read [motion and shot planning](references/motion-and-shots.md). Reuse a suitable prompt verbatim, make targeted edits, or write a new prompt as needed. Read [scene patterns](references/scene-patterns.md) if scene decisions remain. Status checks and authorized retries with unchanged parameters do not require a prompt review.
5. Check the actual request for the top-level `model`, required prompt, and first-frame slot. Validate the output arguments and their combination against the same tool/model pair's live definitions. Follow the shared lifecycle to present the proposal and submit once after approval and the credit check.

## Modes

| User intent | Mode | Interpretation |
| --- | --- | --- |
| Text-to-video | Generation | Define the opening composition from text without a source image controlling the first frame. |
| Image-to-video | Image-guided video | Use one or more images as first frame, last frame, identity, product, or visual references. Assign each input a role. |
| Motion control | Motion transfer | A subject image is required. Use either a library `motionId` or a source video, never both. |
| Multi-shot / storyboard | One approved video plan | Divide timing and continuity deliberately. Do not submit one task per shot unless the user explicitly approves separate tasks. |
| Status request | Read-only | Query the existing task; do not call a generation tool. |

For image-to-video, distinguish first frame, last frame, identity or product reference, and style reference. Do not downgrade to text-to-video after an upload, reference-count, or schema error.

Before calling a tool, check mode, reference roles, duration, resolution, shot structure, and protected elements, then follow the shared lifecycle’s approval rules.

## Quality defaults

- Use live-supported `1080p` for normal delivery (and `720p` only for drafts, speed, cost, or modes that support no higher resolution); do not auto-escalate unrequested videos to `4k` as a quality tier, even on high-quality, commercial, large-screen, or post-production prompts—use `4k` only when explicitly requested by the user and declared by `who_am_i`. Do not assume `4k` is supported; if the user requests an unsupported resolution such as `4K`, explain the limit and ask before changing resolution (never silently downgrade).
- Use 5 seconds for one action or shot; prefer 10 seconds for dialogue, singing, a complete product action, or two connected beats. Use longer durations only when supported and necessary.
- Choose text-to-video aspect ratio by placement: `9:16` for vertical short video, `1:1` for square feeds, and `16:9` for landscape ads, web, or YouTube.
- Pass an explicitly requested, supported ratio even with a first frame. With no requested ratio, preserve first-frame composition unless the live tool requires a ratio.
- Prefer one continuous shot for one moment. Use multiple shots only when the story changes place, time, scale, or information state, or when requested.
- Keep the first generation focused. Do not add narration, on-screen text, extra characters, or product claims that the user did not request.

## Quality gate

Before submission, check that the action fits the duration, camera instructions do not conflict, first- and last-frame intent is clear, identity or product structure is protected, and multi-shot timing forms a coherent whole.

## Failure handling

- Authorization failure: direct the user to the native OpenClaw MCP connection flow.
- Invalid model or parameter: refresh the live mode definition and change only unsupported fields.
- Invalid resource in image-to-video or omni reference: use [media reference recovery](../kling-ai/references/troubleshooting.md#upload-or-media-reference-failure) to check first-frame and reference bindings. Source-image or reference-work IDs only identify source assets.
- Insufficient credits: follow the [resume workflow](../kling-ai/references/tool-workflows.md#resume-after-insufficient-credits) and retain the original model, settings, prompt, and references. When the user explicitly continues, recheck the original first-frame slot and media validity.
- Lost response: recover or report unknown according to the shared lifecycle; never replay blindly.
- Provider failure: report the message and preserve all IDs; do not resubmit automatically.
