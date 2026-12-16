# OpenClaw troubleshooting

## Missing tools or authorization

Configure the single `kling-ai` service with `openclaw mcp add` as described in the root README, then run `openclaw mcp login kling-ai`. OpenClaw 2026.9.4 resolves `mcp login` from its operator-managed MCP configuration even though the plugin manifest also contributes the same server to agent runtimes. Use `openclaw plugins inspect kling-ai-global` to inspect the bundle, then `openclaw mcp doctor kling-ai --probe` to test the saved connection. Never request an API key, token, cookie, or full authorization header.

OpenClaw 2026.9.4 uses `OpenClaw MCP` as the dynamic registration `client_name`. If registration or callback fails, report a redacted error. Do not invent a `client_id`, `oauth_resource`, scope, or separate auth proxy.

## Tasks and results

Treat submission timeouts and generic “service unavailable” messages as service errors, even when the outer code is `InvalidParameter`. If this attempt has a `generationId`, use the [existing-task flow](tool-workflows.md#4-keep-one-refresh-owner). If the outcome is ambiguous and there is no task ID, keep `taskTraceId` and report unconfirmed creation or billing. Use field validation only when the error identifies a specific field.

When an App is mounted, let it refresh and do not query again. Without an App, return text and primary links according to [result normalization](tool-workflows.md#5-normalize-results). Do not treat a video cover as a video or an accepted state as completion. Historical media links may expire; refresh the existing task according to the live contract.

When the generation queue is full, keep the settings and any known task ID. Report whether the service confirmed queuing. If the user later asks to continue, handle any known original task first. If a status query is rate-limited, stop querying and report the task ID and last confirmed status. For insufficient credits, follow the [resume workflow](tool-workflows.md#resume-after-insufficient-credits) and distinguish a pre-submission pause, an explicit service rejection, and an unconfirmed submission.

## Parameter or resolution validation failure

- Inspect the actual request for a missing or empty top-level `model`, then check all required `arguments[]` items and `inputs[]` slots against the live definitions. Bind `image_1` or `first_image` only as declared by the selected model.
- For a resolution rejection, refresh `who_am_i` for the same connection, tool, and model. Compare the actual value with its enum and conditions. If a matching request is still rejected, retain redacted fields and `taskTraceId`. If the requested resolution is unavailable, ask the user to choose a supported option before any further submission.
- To locate a field change, compare the same attempt's original model tool arguments, OpenClaw's actual MCP request, and the live tool schema's `required` list where available. Record missing samples and retain only redacted details.

## Upload or media reference failure

Use only media references accepted by the current model. Upload only when a live upload tool and the host support file reading and transfer. A local path is not a remote image URL. Take parameter and model values from the live schema.

- If the error identifies a slot, media reference, or signature, use the [upload rules](asset-workflows.md#local-media-uploads) to check the actual input against the successful upload response. If no generation call has been sent, correct the reference and follow the normal submission steps.
- If the error says to retry with the same generation ID, recover status using only a `generationId` confirmed for this attempt. Use its mounted widget or follow the [existing-task query flow](tool-workflows.md#4-keep-one-refresh-owner). A source-work, upload, or other step's ID cannot identify this attempt. If no ID can be confirmed, keep `taskTraceId` and report unconfirmed creation and billing.
- To locate a URL change, compare available samples from the same attempt's successful upload response, model tool arguments, and actual OpenClaw MCP request. Retain only redacted URL summaries and query parameter names, and record missing samples. `ResourceNotFound` alone does not identify where the failure occurred.

## Gradual rollout / feature not yet enabled

Audio 1.0 tools (`text_to_audio`, `audio_edit`, `voice_*`) and `VOICE_ID` binding in `omni_ref_video` are rolling out gradually. Always check live `tools/list` and `who_am_i` before calling those tools or uploading local files for `voice_create`. If a tool is absent from `tools/list`, `who_am_i` returns no models for it, or the server returns a rollout, allowlist, or permission refusal, explain that the feature is rolling out gradually and is not yet enabled for this account, then stop. Do not ask the user to re-login, do not switch region or channel, do not retry, and do not call `feedback`.

## Kling 4.5 Preview and draft upgrade visibility, fallback, and two-option guidance

Availability, resolution, and duration limits of `kling-video-v4_5_preview` and `draft_to_final_video` are strictly governed by live `who_am_i` (active members default to `1080p` + `30s`; non-members can use `kling-video-v4_5_preview` within their live `who_am_i` limits, defaulting to `480p` + `10s`; never pre-block non-members locally when `who_am_i` exposes `kling-video-v4_5_preview`). Never assume `kling-video-v4_5_preview` is present without checking live `who_am_i`, and never submit a model ID or parameter value omitted from `who_am_i`. Only when `kling-video-v4_5_preview` is absent from `who_am_i`, or when a requested member-only spec/capability (`1080p`, `>10s`, `imageCount > 1`, `draft_to_final_video`, or a server rejection with `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`) is unavailable to the current account: if the user left the video model unspecified and `kling-video-v4_5_preview` is absent from `who_am_i`, automatically fall back to a compatible model in live `who_am_i` (such as `kling-video-v4_0` or `kling-video-v4_0_flash`) and state it in the proposed settings; otherwise do not silently switch models or specs and do not just stop with an error and no alternative—explain the membership limit and present **two clear options**: (1) **Upgrade / subscribe to Kling Membership** (prefer any dynamic official URL returned by MCP `tools/list` / `query_membership_and_credits`, or visit https://kling.ai/app/membership/membership-plan?r=26, then continue in this session after upgrading); (2) **Continue within live `who_am_i` limits or downgrade to an available model** (e.g. `480p` / `≤10s` on `kling-video-v4_5_preview` when exposed in `who_am_i`, or **Kling 4.0 `kling-video-v4_0`** up to 30s / 1080p or **Kling 4.0 Flash `kling-video-v4_0_flash`** up to 20s / 720p, noting the duration cap if 31–45s was requested or regenerating with an available model if `draft_to_final_video` was requested), submitting once the user confirms. Do not ask the user to re-login, switch region/channel, retry automatically, or call `feedback`.

## Model capability mismatch

If a requested V4 model is missing, complete discovery across relevant video tools including `omni_ref_video`, then refresh `who_am_i` after reconnecting or entitlement changes. A filtered response cannot establish absence on unqueried tools. Report only that the current connection did not return a compatible model; do not claim the account lacks permission, guess an identifier, or submit a paid probe.
