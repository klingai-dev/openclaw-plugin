# MCP 输入输出契约

模型、默认值、枚举、必填字段、素材数量及组合以当前 `tools/list` 和 `who_am_i` 为准。先读[能力发现](capability-discovery.md)与[模型参数](model-parameters.md)。

## 工具组

- 发现与账号：`who_am_i`、`query_membership_and_credits`、`logout`。
- 生成与状态：`text_to_image`、`image_to_image`、`text_to_video`、`image_to_video`、`draft_to_final_video`、`omni_ref_video`、`motion_control`、`text_to_audio`、`audio_edit`、`query_tasks`。
- 音色库：`voice_list`、`voice_create`、`voice_update`、`voice_delete`。
- 素材与复用：`file_upload`、`motion_library_list`、`element_create`、`element_list`、`element_get`、`element_update`、`element_delete`。

只调用当前实际暴露的工具，不凭列表推断已连接。

## 请求

- 常见顶层字段为 `model`、`arguments[]`、`inputs[]`、`rationale`、`taskTraceId`（遵循 `skill_catalog` 工作流且实时工具 `inputSchema` 声明时，还包含顶层 `workflowSource`），实际结构与编码服从实时 `inputSchema`。实时 `who_am_i`（`description`、`inputs[].description`、`arguments[]`）声明的能力、输入组合、原生音频行为与远程工作流指针优先于静态摘要或示例。
- 每次生成都显式传顶层 `model`，逐字使用 `who_am_i` 为所选工具返回的规范 ID，即使工具 Schema 的 `required` 未列出该字段。必填值不能是 `null`、空串或纯空白，写在提示词里也不能替代顶层字段。
- `arguments[]` 项为 `{name,value}`。逐项补齐模型要求的参数，包括 `prompt`（`kling-video-v4_5_preview` 最长 `maxPromptTokens` 为 `16000`）；只有模型明确允许且符合用户意图时才用空提示词 `""`（如 `kling-video-v4_5_preview` 的 `image_to_video` 在传入必填 `first_image` 时允许显式空提示词 `""`）。按工具要求编码字符串，每个参数名只传一次。分辨率按所选模型的字段、枚举和适用条件填写。
- URL 输入项为 `{name,inputType,url}`；音色槽位可按声明传入 `{name,inputType:"VOICE_ID",voiceId}`，必须绑定本模式要求的素材槽位，如 `omni_ref_video` 声明必填的 `image_1`，或 `kling-video-v4_5_preview` 在 `image_to_video` 下必填的 `first_image`（仅支持单首帧 `first_image` 或首尾帧 `first_image` + `tail_image`，不支持缺少 `first_image` 的单独 `tail_image`，不支持中间 `keyframe_*`、参考音视频或 Element）。按实时 Schema 的字面值填写 `inputType`，声明 `URL` 时保持大写。上传成功后按[上传规则](asset-workflows.md#上传)使用完整 URL；模式不需要素材且 Schema 允许时省略 `inputs`。
- `draft_to_final_video` 将 `query_tasks` 中已完成且未过期（`canUpscaleFinal=true`）的 `480p` 样片升级为 `1080p` 正式片：传顶层 `model: "kling-video-v4_5_preview"` 和 `arguments: [{"name": "source_work", "value": "<最新 workRef>"}]`，省略 `prompt` 与 `inputs`（服务端还原）；需有效会员、明确授权及提交前 `query_membership_and_credits` 余额预检。
- 修改或编辑已有视频不存在独立的 `video_edit` 工具，固定使用 `omni_ref_video`（`kling-video-v4_0`），以 `works[].url` 传入 `video_1`（`inputType: "URL"`，绝不用 `workRef`），要求短边 `>= 700px`（`inputs.video_*:shortEdgePx >= 700`）且时长 `3`–`30` 秒（`480p` 样片须先经 `draft_to_final_video` 升级为 `1080p` 后才能修改；`1080p` 且 `<= 30s` 的视频可修改；`1080p` 且 `> 30s` 的视频不可修改）。
- `rationale` 解释目标与参数选择，不能代替提示词。`taskTraceId` 使用 UUIDv7，同一目标复用，无关目标新建。
- 模型能力与请求结构必须同时满足；冲突时刷新并在无法满足时停止，不靠示例扩大能力。

## 稳定约束

- Element 支持由所选模型声明的绑定参数及资源类型决定，不按入口名一律禁止或允许。使用前 `element_get`，检查 `elementSupport`、必填素材、单项和组合上限及参考视频条件。
- 图片主体的封面与副图遵循工具允许的数量，不能混入视频；视频主体仅在工具允许时附声音，不混入图片封面或副图。
- 标签只能使用声明值。更新前读取并提交合并后的完整对象，删除或删除重建须明确授权。
- 动作控制需要主体图片及 `motionId` / 源视频二选一。
- 要求 `file_upload` 来源时不得直接传本地路径或任意外链。不能传未声明字段或枚举。

## 响应

提交通常返回 `generationId`、`status`，可能包含 `creditsConsumed`；这些不能单独证明成品完成。查询按实时响应解释状态、时间及 `works[]` 的主媒体与封面（`kling-video-v4_5_preview` 的 `480p` 样片还返回 `sampleInfo` 含 `isSample`、`ttlDays`、`expireTime`、`isExpired`、`expireTip`，以及 `canUpscaleFinal` 和 `workRef`），结果展示遵循[任务生命周期](tool-workflows.md)。签名 URL 可能过期，不记录或当永久标识。无公开输出 schema 时使用实际返回，不发明字段或成功状态。
