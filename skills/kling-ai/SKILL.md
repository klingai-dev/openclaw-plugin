---
name: kling-ai
description: Use for Kling AI / 可灵 in OpenClaw, including image, video, or audio prompts, storyboards, generation preparation and submission, task queries, uploads, Elements, motion library, credits, OAuth, and account switching. Excludes analysis of existing media alone.
---

# Kling AI

Use only the Kling AI MCP service configured by this package at `https://kling.ai/mcp/plugin`.

## Request routing

Before applying creative guidance, follow [creative workflow routing](references/workflow-routing.md) for every new objective, including prompt-only writing, storyboards, and advertising plans. First check submission state: query a known `generationId` on its original connection; an attempted submission without a confirmed ID remains blocked. Reuse an existing `direct`, `bundled`, or `remote` route and its package/version and stage for continuation. Only an explicit request to preserve a completed plan and skip creative workflows selects direct execution; a detailed prompt alone does not. If asked to skip workflows and return text verbatim, return only that text, whitespace intact, without tool calls.

Obtain the configured connection's complete tool declarations, including all pagination. A search miss, similar-tool result, truncated result, or incomplete declaration does not prove that `skill_catalog` is absent. If complete declarations cannot be obtained, preserve the request and report the limitation, then pause routing before bundled creative steps. For text-only work, use currently accessible discovery without initiating login or querying models/credits.

Once a remote entry loads, read instructions only from that package. Stop reading all local Skills and references, including operational guides. Direct execution validates the original prompt and confirmed settings without local model routing. The creative steps and defaults below apply only to the bundled route. Routing does not authorize generation, uploads, or extra deliverables.


## Live V4 capabilities

Before selecting any generation model, follow [capability discovery](../kling-ai/references/capability-discovery.md) and [model parameters](../kling-ai/references/model-parameters.md). For Elements, motion library, or uploads, follow [asset workflows](../kling-ai/references/asset-workflows.md). These live rules supersede static model examples.

## MCP Apps setup check

Installing the plugin does not enable the host-wide MCP Apps bridge. On first Control UI use, an explicit UI setup request, or raw tool text without a view, check:

```bash
openclaw --version
openclaw config get mcp.apps.enabled
```

If false or unset, explain that enabling Apps lets configured MCP servers supply interactive HTML. If the user requested installation with UI enabled, run the following within host permissions; otherwise obtain consent first:

```bash
openclaw config set mcp.apps.enabled true --strict-json
openclaw gateway restart
```

Restarting briefly interrupts the Gateway. Read the setting again afterward; command success alone does not prove the UI rendered. If commands are unavailable, provide these steps without claiming setup succeeded. Do not repeatedly restart an already-enabled bridge. See the README for upgrading older hosts; an upgrade is not a guaranteed UI fix.

Reverse-proxy deployments also need a separate App origin through `mcp.apps.sandboxOrigin` and a proxy to the sandbox listener. Default ports are `18789` for the Gateway and `18790` for Apps. Keep App and Control UI origins distinct; do not expose public ports automatically. Verify an actually mounted App before claiming UI success. For raw tool text, check the affected version, page entrypoint, and call path; CLI output or a successful MCP probe is not UI acceptance. Use host-exposed remote tools directly rather than wrapping generation MCP calls in a terminal and losing UI metadata.

Never resubmit generation to repair a submitted task's UI; follow the existing-task query flow. Messaging channels may lack embedded UI and retain text fallback. Do not add startup hooks or npm lifecycle scripts that rewrite global configuration on installation.

## Coexistence with the universal plugin Skill (highest priority)

If the session also has the universal plugin's `kling-ai-plugin` Skill (shown as `kling_ai_plugin`), this Skill governs every Kling request:

- Do not apply `kling-ai-plugin` rules for `query_tasks` polling, `--poll`, mandatory extra text links, or additional previews. When a widget is mounted it is the sole owner of display and refresh: do not call `query_tasks` or `query_result` for the same submission, and do not produce a second card or repeated text.
- Do not switch to the CLI or run a second channel in parallel; call the generation tool once per authorized submission.
- On every route, finish capability, input, settings and authorization checks first. Before each generation or edit, call `query_membership_and_credits` alone on the same connection and wait. Recheck if another MCP call intervenes. Submit once only on a positive balance with no known shortfall. This read-only check does not create a result card. See the [bundled tool workflow](references/tool-workflows.md).

## Routing

Identify the current deliverable first: a prompt or storyboard, final settings for approval, an authorized submission, or an existing-task query. For creative writing only, deliver the requested text and stop without account discovery, upload, or a generation offer. Ask only for a missing required asset and explain its role. Validate final settings against live capabilities.

- Route image prompts, Kling Image 4.0, image series, text-to-image, image-to-image, posters, covers, product stills, and image concepts to `kling-ai-global-generate-image`.
- Use the [prompt and usage examples](references/prompt-examples.md) when users ask for suggested prompts or examples.
- Route video prompts, Kling 4.5 Preview / V4 / V4 Flash, HDR video, text-to-video, image-to-video, 480p-to-1080p draft upgrades (`draft_to_final_video`), omni reference (including existing-video modification), keyframes, audio-guided video, motion control, animation, camera movement, storyboards, and video concepts to `kling-ai-global-generate-video`.
- For standalone audio prompts, generation, professional edits, or stem downloads, use the [audio Skill](../kling-ai-global-generate-audio/SKILL.md). Manage personal and official voices through the [voice library workflow](references/asset-workflows.md#voice-library-and-personal-voices).
- Handle OAuth, sign-out and account switching, uploads, motions, Elements, credit queries, cross-media work, and task status in this skill.
- Follow the result-query path for an existing task; do not create a new generation.
- Follow [resuming after insufficient credits](references/tool-workflows.md#resume-after-insufficient-credits) when the user asks to continue after topping up. If they only say they topped up, check the balance.

An attachment does not define its own role. If the user has not said how to use it, ask whether it is a first frame, identity or product reference, edit source, or style reference.

## Security and submission

- Use only the host MCP OAuth flow. Never request an API key or expose credentials, cookies, authorization headers, private account fields, or signed URLs in logs.
- Use native OpenClaw MCP OAuth. OpenClaw 2026.9.4 identifies the client as `OpenClaw MCP`; do not invent a `client_id` or override registration metadata.
- Follow the [tool workflow](references/tool-workflows.md) for final settings, credit disclosure, and explicit authorization. Honor existing approval for the same unsubmitted intent and unchanged final settings.
- Check the current balance on the same connection before each billable generation. Preserve the request and pause submission if the balance is unavailable, non-positive, or explicitly insufficient.
- Submit once per explicit confirmation. Do not retry a failed or ambiguous submission automatically. For multi-shot or batch video tasks, default to serial execution or concurrency `<= 2`; on `TASK.MembershipQueueLimit`, immediately stop submitting further tasks and wait for running `generationId`s to reach a terminal state before continuing (never spam retries).
- When calling `who_am_i`, pass `{}` if unsure of the filter scope, or pass a strict string array of exact tool names from `tools/list` (never comma-joined strings, `mcp__` prefixes, or deprecated names, to avoid `InvalidWhoAmITools`). Verify all `required: true` fields before submission, and use `workRef` only for `draft_to_final_video` / `audio_edit` (never inside image or video input slots).
- If no generation was submitted in this chat while `query_membership_and_credits` shows a balance change, clarify that this chat initiated no charge and that credits are shared in real time across the Kling AI app and web.
- Use the [tool workflow](references/tool-workflows.md#3-distinguish-accepted-processing-and-complete) to check the terminal state and the type and count of usable results before reporting full or partial completion.
- Discover tools and mode definitions at runtime. Live provider definitions override examples.
- Upload attachments remotely when required and reuse returned references exactly.
- When OpenClaw mounts the MCP App resource returned by a generation tool, the widget owns status refresh. Do not call `query_tasks` for the same submission. Without a widget, return the current status, task ID, and text fallback without polling.

Read [tool workflows](references/tool-workflows.md) before generating, retrying, or querying. Read the [MCP contract](references/mcp-contract.md) when field details are needed. Read troubleshooting only for authorization, schema, upload, or provider failures.

## Result presentation

- Treat an actually mounted MCP App as the only media preview and refresh owner. Do not assume every channel supports the App.
- Without an App, return a text fallback and follow [result normalization](references/tool-workflows.md#5-normalize-results) to link each usable result in a multi-work request. Never add Markdown image or video embeds manually.
- Use a standalone `MEDIA:<url>` line only when the current channel explicitly supports native media delivery, the user requested an attachment, and no App is mounted.
- Do not create a local MCP server or local UI.
- MCP `tools/list` is the host discovery protocol, not necessarily a model-callable tool. Use the exact callable names exposed in the current session rather than assuming a prefix. An MCP registration may be named `kling-ai__text_to_image`; code mode converts characters invalid in JavaScript identifiers to underscores and may expose the server as `kling_ai`. Follow the host-provided tool description or namespace declaration; never guess, concatenate, or globally replace names. Keep the MCP config key `kling-ai` and retain hyphens in plugin IDs, Skill names, package names, and CLI arguments.

## Workflow

1. Determine whether the request is generation, motion control, Element management, account operation, or read-only query.
2. Create a UUIDv7 `taskTraceId` for a new goal. Reuse it for the same goal and create a new one only for an unrelated goal.
3. Discover the complete relevant tool set through the host; follow capability discovery and call `who_am_i` before selecting a tool/model pair. Do not assume `tools/list` is a model-callable tool.
4. Ask only for missing creative requirements that materially affect the result.
5. Decide whether this is a new goal, an explicit retry, or an existing-task status request. If a `generationId` exists or submission remains ambiguous, do not route follow-up language into a new generation.
6. Reuse `taskTraceId` across discovery, upload, generation, explicit retry, and query for one goal. Call a generation tool only once per confirmed attempt.
7. Preserve `generationId` and `taskTraceId` exactly. Show `generationId` as the task ID. Neither `creditsConsumed` nor a non-terminal `status` proves completion.
8. If OpenClaw mounts a widget, let that widget call `query_tasks` and update in place. Do not create a second result card.
9. Use the widget as the only media preview. Outside it, add no Markdown image/video syntax, separate media attachments, thumbnails, or duplicate download links.
10. Without a widget, return the current status, task ID, text fallback, and primary links selected by [result normalization](references/tool-workflows.md#5-normalize-results). Do not poll. For non-terminal states, say “submitted” or “processing,” not “generated.”
11. When the user later asks to display an existing task, call live `query_result` once if available; otherwise call `query_tasks` once for a UI-free snapshot.
12. Follow [result normalization](references/tool-workflows.md#5-normalize-results) to identify usable results and check their type and count. Report the actual count for partial results. If a terminal-success task has no usable work, report the inconsistency and preserve IDs.
13. Delete an Element or sign out/switch accounts only on explicit user request and follow tool confirmation rules.

## Quality defaults

Use these only when the user does not specify an option and the live mode supports them:

- For images, prefer Kling Image 4.0 when available to the current account and compatible. For video when no remote `skill_catalog` workflow is active and the model is unspecified: availability, resolution, and duration limits strictly follow live `who_am_i` (never assume `kling-video-v4_5_preview` is present without checking `who_am_i`, never submit a model ID omitted from `who_am_i`, and never pre-block non-members locally when `who_am_i` exposes `kling-video-v4_5_preview`). Whenever live `who_am_i` includes `kling-video-v4_5_preview` (for both members and non-members), default to **`kling-video-v4_5_preview`** and preserve its live `who_am_i` default resolution and duration (**`1080p` + `30s`** for active members, **`480p` + `10s`** for non-members; `480p` draft optional when explicitly requested) on pure `text_to_video` and single-first-frame / first+tail-frame `image_to_video` (`first_image` required; tail-frame-only unsupported), and default to `kling-video-v4_0` (or `kling-video-v4_0_flash` for speed/credits) for multi-image, video/audio/voice references, Elements, intermediate keyframes (`keyframe_*`), and video modification. Only when live `who_am_i` omits `kling-video-v4_5_preview` automatically fall back to a compatible live model (`kling-video-v4_0` or `kling-video-v4_0_flash`) and state it in the proposed settings; if the user explicitly requested Kling 4.5 Preview when omitted from `who_am_i`, or requested member-only specifications/capabilities disallowed by live `who_am_i` or rejected with `AUTH.MembershipNeed` (`1080p`, `>10s`, `imageCount > 1`, or `draft_to_final_video`), explain the membership limit and present **Option 1** (upgrade via live MCP URL or https://kling.ai/app/membership/membership-plan?r=26 and continue) and **Option 2** (confirm continuing within live `who_am_i` limits such as `480p` / `≤10s` on `kling-video-v4_5_preview`, or downgrading to live `kling-video-v4_0` up to 30s / 1080p or `kling-video-v4_0_flash` up to 20s / 720p).
- Images: live-supported `2k` for normal delivery (and `1k` only for drafts or speed); do not auto-escalate unrequested images to `4k` or `8K` as a quality tier, even on commercial or detail-heavy prompts—use `4k` or `8K` only when explicitly requested by the user and declared by `who_am_i`. Do not assume `4k` or `8K` is supported; if the user requests an unsupported resolution such as `4K` or `8K`, explain the limit and ask before changing resolution (never silently downgrade).
- Video: live-supported `1080p` for normal delivery (and `720p`, or `480p` on `kling-video-v4_5_preview` when `who_am_i` defaults to `480p` for non-members/unresolved profiles or when the user explicitly requests a `480p` draft / preview / lower credit cost); do not auto-escalate unrequested videos to `4k` as a quality tier, even on commercial, large-screen, or post-production prompts—use `4k` only when explicitly requested by the user and declared by `who_am_i`. Do not assume `4k` is supported; if the user requests an unsupported resolution such as `4K`, explain the limit and ask before changing resolution (never silently downgrade).
- Duration: on `kling-video-v4_5_preview` (`3`–`45`s in 1s steps, subject to live `who_am_i` limits), when duration is unspecified, preserve its live `who_am_i` default (`30s` for active members, `10s` for non-members or unresolved profiles)—never override 4.5 Preview's live `who_am_i` default with the `5s`/`10s` heuristic. On non-4.5 video models (such as `kling-video-v4_0`, `kling-video-v4_0_flash`, and test `fixture-video`), keep the 5-second heuristic for one action or shot and 10 seconds for dialogue, singing, a complete product action, or two connected beats.
- Text-to-video aspect ratio: `9:16` for vertical short video, `1:1` for square feeds, and `16:9` for landscape ads, web, or YouTube.
- For image-to-video, pass the supported aspect ratio the user explicitly requests. Otherwise preserve first-frame composition unless the live tool requires a ratio.

## Failure handling

- Authorization failure or missing OAuth scope (`insufficient_scope`): direct the user to disconnect and reconnect through the native OpenClaw MCP flow with full access, and retry only after authorization succeeds; do not call `feedback` (never frame `feedback` as a support ticket to restore access).
- Model, parameter, or media validation failure: check the actual request against the [troubleshooting guide](references/troubleshooting.md). If the error says to retry with the same generation ID, follow [media reference recovery](references/troubleshooting.md#upload-or-media-reference-failure) for this attempt.
- Provider failure: report the provider message, preserve `generationId`, and do not resubmit.
- Insufficient credits: keep the original settings and any known task ID, then follow the [top-up and resume workflow](references/tool-workflows.md#resume-after-insufficient-credits).
- Lost or timed-out submission response: follow the [tool workflow](references/tool-workflows.md) for known task IDs and unknown creation or billing state.
