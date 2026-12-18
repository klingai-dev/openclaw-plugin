# Parameters for the selected model

Read after [capability discovery](capability-discovery.md). Use the chosen tool/model pair's complete live `arguments`, `inputs`, defaults, enums, and conditional constraints. These rules do not supply a static model or specification table.

## Request and output settings

- Treat the model's arguments and inputs as field allowlists. Satisfy required fields and dependencies; omit undeclared fields and irrelevant optional fields. When there are no inputs, omit `inputs` unless the tool schema requires otherwise.
- Pass each argument name once and encode numbers, booleans, and JSON arrays as required by the tool schema. Use only exact enum values. Rebuild the request when changing models; do not carry over the previous model's fields.
- Honor explicit user settings first and check the live argument descriptions for dependencies and exclusions. For unspecified settings that affect compatibility, apply the Skill's quality defaults among compatible choices. Never use prompt text to simulate a capability the tool does not support. Resolve any incompatible requirements before submission.
- Follow model-specific aspect-ratio rules first. If the model says to omit the optional ratio when a first frame is supplied and the user has not requested a ratio, omit it to preserve that frame. Otherwise, when a ratio field exists, set a legal value from the requested destination or compatible live default. An automatic ratio may depend on image/video inputs; for text-only requests that disallow automatic ratio, choose a legal explicit ratio. If no ratio field exists, omit it rather than inventing an alternative name.
- Duration must accommodate action, dialogue, pauses, and the ending within live limits. On `kling-video-v4_5_preview` (`3`–`45`s in 1s steps, subject to live `who_am_i` limits), when the user leaves resolution or duration unspecified, preserve its live `who_am_i` defaults (`1080p` and `30s` for active members, `480p` and `10s` for non-members or unresolved profiles)—do **not** override 4.5 Preview's live `who_am_i` default with the `5s`/`10s` heuristic used for 4.0/other models, and for active members do **not** downgrade to `480p` unless the user explicitly asks for a `480p` draft, preview, or lower credit cost. Keep `1080p` normal-delivery default and the `5s`/`10s` heuristic intact for non-4.5 video models (`kling-video-v4_0`, `kling-video-v4_0_flash`, `fixture-video`). Do not delete dialogue, speed it up, or split it into multiple paid tasks to hide a conflict.
- Content-expanding defaults must respect the user's intent: if declared and supported, explicitly select one result (`imageCount` `1` default on `kling-video-v4_5_preview`, where `1`–`4` is supported and `>1` requires VIP), a single continuous shot, and no generated sound unless the request calls for more. This includes fields such as `imageCount`, `prefer_multi_shots`, `enable_audio`, and `enable_asmr` only when that model declares them. If the model cannot meet the requested output structure or silence, explain the limitation.
- Respect single-value enums: if `prefer_multi_shots` is declared and allows only `true`, never send `false`. Whether to omit an optional field follows the live schema and its default. This field describes smart shot splitting; its presence does not prove that every output must contain multiple shots. Neither omitting it nor choosing an entry point without it guarantees a single shot. Describe a continuous-shot prompt as the requested intent, not a guaranteed result; do not recommend another entry point as a guarantee without an explicit live capability. Do not infer an output guarantee or switch models solely from this field. If the user requires a guaranteed single shot, resolve that requirement before submitting.

### Binding example

When the selected tool uses name/value pairs and the model supports these values, bind 7 seconds and 9:16 separately.

```json
{
  "arguments": [
    {"name": "prompt", "value": "The creative description..."},
    {"name": "duration", "value": "7"},
    {"name": "aspect_ratio", "value": "9:16"}
  ]
}
```

Bind every explicit supported setting to an actual argument unless the model already fixes it to that value. Duration in a prompt does not override the model default. Pass a supported requested ratio even with a first frame. Keep references in the declared input slots. Before sending, check the serialized request against each explicit requirement. Report the effective submitted values afterward.

For example, when live `who_am_i` declares HDR support and an eligible HDR resolution (typically `1080p`, or another live-declared HDR resolution), pass separate entries `{"name":"hdr","value":"hdr"}` and `{"name":"resolution","value":"1080p"}` in `arguments`. Do not assume `4k` is supported unless `who_am_i` declares it. When HDR is not requested, use the declared `hdr` default. If the user asks for an unsupported resolution such as `4K` or `8K`, explain the limit and ask before changing resolution (never silently downgrade).

## References and Elements

Apply only when using actual/required reference inputs or Elements. Read [asset workflows](asset-workflows.md) for lookup and upload operations.

- Distinguish first/tail frames, identity/product references, style, motion, and source material for editing. Follow the selected model's binding syntax; do not copy syntax from another model.
- Before submission, verify a 1:1 match between required assets, slots and prompt roles. Preserve fixed frames, approved order and prompt numbering. For interchangeable image slots in multi-reference video, use a clear face or the whole featured product as `image_1` when available. Keep a compatible source video in its declared video slot.
- For keyframes, preserve frame order and describe transitions. Do not invent intermediate-frame slots, timestamps, or a frame-count formula. A first frame controls the opening, not all subsequent camera movement. On `kling-video-v4_5_preview` (`text_to_video` & `image_to_video`: live `who_am_i` limits apply—members `3`–`45`s default `30` & `1080p` default / `480p` draft; non-members `480p` & `10s` default; `aspect_ratio` `auto` default, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`; `imageCount` `1`–`4`, default `1`, `>1` VIP; `prompt` up to `maxPromptTokens` `16000`), `image_to_video` **requires** `first_image` (`first_image` only or `first_image` + `tail_image`; tail-frame-only without `first_image` is NOT supported; explicit empty prompt `""` allowed with `first_image`; no intermediate `keyframe_*`, reference audio/video, or Elements).
- For 480p-to-1080p draft upgrades (`draft_to_final_video`, active members only), pass `model: "kling-video-v4_5_preview"` and `arguments: [{"name": "source_work", "value": "<latest workRef>"}]` for a completed, non-expired `canUpscaleFinal=true` work from `query_tasks`, omitting `prompt` and `inputs` (restored server-side). For video modification / editing, there is no separate `video_edit` tool—use `omni_ref_video` (`kling-video-v4_0` with `video_1` `URL` from `works[].url`, never `workRef`), which requires short edge `>= 700px` (`inputs.video_*:shortEdgePx >= 700`) and 3–30s duration (`480p` drafts cannot be modified directly—upgrade to `1080p` via `draft_to_final_video` first; `1080p` videos `<= 30s` can be modified; `1080p` videos `> 30s` cannot be modified).
- Check applicable limits such as resource origin, format, size, dimensions, dynamic range, and per-resource or total duration against live input definitions and `mediaConstraints`. Inspect actual metadata when possible. Never claim validation based only on filenames. If an asset fails an input requirement, explain the limit and ask for a compatible version. Do not silently remove a required asset after an upload failure or to fit a limit.
- Call `element_get` before reuse and check the actual resource type. The model must declare both the binding argument and support for that Element type. Follow `elementSupport` restrictions on image/video types, individual and total counts, and conditions when reference video is present. An Element does not replace required image inputs; a video Element's cover is not a substitute for the video resource.
- Check `maxItems` and `combinedItemCap` when declared. For `combinedItemCaps[]`, evaluate `whenAnyInputPrefixes` and `whenNoneInputPrefixes` against actual inputs, and satisfy every applicable cap. Count actual items, not the highest numbered slot; count Elements as specified. Library storage capacity is separate from the number of references allowed in one generation.
- Preserve the motion-control requirement for a subject image and exactly one supported motion source. Do not use a preview URL in place of a motion ID.

For standalone audio generation or edits, use the [audio Skill](../../kling-ai-global-generate-audio/SKILL.md) for live fast/pro modes, source-work and voice slots, and stem delivery.

## Video sound and audio

Check required sound behavior during model selection. Required silence needs a declared off value or an explicit silent-output guarantee. Check generated sound and source audio separately. Missing audio fields leave output behavior unknown. Omitting `music_prompt` does not guarantee no music. If the user did not ask about sound and no control was sent, omit audio claims.

- Distinguish newly generated sound, preserved source-video audio, silence, dialogue, and narration. Follow live `who_am_i` (`description`, `arguments[]`) for audio/SFX behavior (including prompt-driven native audio when no separate audio toggle is declared), and map parameter fields only to declared controls and values; a tool-level audio description does not establish support for every model.
- If the model makes `enable_audio` and `keepOriginalSound` mutually exclusive, never enable both. Only send either field if declared. Explain incompatible user requirements rather than hiding the conflict in the prompt.
- Audio references use only declared audio slots, formats, duration limits, and reference syntax. Never pass audio through image/video slots or assume that accepting audio guarantees voice cloning or exact speech.
- Preserve user-supplied dialogue verbatim, including speaker, language, tone, and order. Narration does not become on-screen dialogue, and dialogue does not automatically authorize subtitles or slogans.
- Check timing and audio intent against the prompt and actual parameters before submission. After generation, claim sound or dialogue QA only after inspecting the real audio track; a cover or silent preview is insufficient.
