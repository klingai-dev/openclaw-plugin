# 当前账号的能力发现

生成或推荐模型前阅读本文。查状态、额度和素材库不需要模型发现。

1. 通过宿主完整发现当前连接的工具，处理分页；只调用实际暴露的工具。`tools/list` 是宿主协议，不是假定模型可调用的工具。发现失败不等于工具不存在，不能回退到旧能力。
2. 若实时 `who_am_i` schema 声明 `tools` 过滤，传入非空的相关生成工具集合；否则读取完整响应。不发明模型过滤字段。
3. 当前账号的 `availableModels` 和各工具 `models` 是模型权限与能力依据。仅匹配返回的规范名或声明别名；工具存在、会员等级、示例及 `defaultModel` 本身不能证明模型可用，默认模型也必须在返回集合中。
4. 请求模型未出现时，检查其余已发现且适合目标输出的工具。过滤结果不能证明未查询工具没有该模型。不要把视频模型用于图像生成，不因此声称账号权限不足。
5. 固定工具/模型配对后，按[模型参数](model-parameters.md)构造请求，不能跨工具搬用模型或字段。

## 视频候选集

文生视频同时检查 `text_to_video` 与已发现的 `omni_ref_video`；图生视频或关键帧同时检查 `image_to_video` 与全能参考；480p 样片转 1080p 正式片检查 `draft_to_final_video`；已有视频的修改/编辑检查 `omni_ref_video`（无独立的 `video_edit` 工具）。纯文本也检查全能参考，附件是否必填由所选模型定义。只搜索旧入口不算完成候选发现。动作迁移保留主体图片与唯一动作源要求。详见[视频模型路由](../../kling-ai-generate-video/references/model-routing.md)。

## 音频候选集

调用 `text_to_audio`、`audio_edit`、`voice_*` 或在 `omni_ref_video` 中绑定 `VOICE_ID` 之前（尤其是 `voice_create` 上传本地文件之前），必须先检查实时 `tools/list` 与 `who_am_i`。新作品发现 `text_to_audio`，已有专业作品编辑发现 `audio_edit`，并通过 `who_am_i` 核对模型、模式、数量、提示词上限与音色槽位。若对应工具未出现在 `tools/list`、`who_am_i` 未返回该工具的模型，或服务端返回灰度/白名单/权限拒绝，直接向用户说明该功能正在灰度放量、当前账号暂未开放并停止（不要重新登录、不要切换站点/渠道、不要重试，也不要调用 `feedback`）。独立音频使用音频工具；视频模型的声音能力只适用于视频。

## 选择与刷新

- 用户指定且满足实时能力与会员可用性的模型优先。`kling-video-v4_5_preview`（及 `draft_to_final_video`）的可见性与可用性严格以实时 `who_am_i` 与 `query_membership_and_credits` 为准——部分账号在 `who_am_i`／`tools/list` 中未出现（不可见），部分非会员账号虽在 `who_am_i` 中可见但需有效可灵会员才可执行（返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`）；绝不未经实时 `who_am_i` 假定其存在，也绝不提交 `who_am_i` 未返回的模型 ID。无远程 `skill_catalog` 工作流时：
  - **有效可灵会员且实时 `who_am_i` 包含 `kling-video-v4_5_preview`（未指定模型）：** 纯 `text_to_video` 以及单首帧（`first_image`）或首尾帧（`first_image` + `tail_image`）的 `image_to_video`（`first_image` 必填、不支持仅尾帧；无中间 `keyframe_*`、参考视频/音频、Element）默认选 `kling-video-v4_5_preview`（默认 `1080p` + `30s`，未指定时保留；用户要求时可选 `480p` 样片；拿不到画像且 `who_am_i` 默认 `480p`／`10s` 时遵循 `who_am_i`）；多图、参考视频、参考音频／`VOICE_ID`、Element、中间关键帧（`keyframe_*`）及视频修改默认选 `omni_ref_video`（或关键帧 `image_to_video`）的 `kling-video-v4_0`（草稿、速度或成本优先时选 `kling-video-v4_0_flash`）。
  - **当前账号不支持 `kling-video-v4_5_preview`（`who_am_i` 未返回或 `query_membership_and_credits` 确认非会员）：** 若用户未指定模型，自动回退／降级到该账号实时 `who_am_i` 可用的 `kling-video-v4_0` 或 `kling-video-v4_0_flash` 并在建议设置中说明；若用户明确指定可灵 4.5 / 4.5 Preview、单段 31–45s 时长或 `draft_to_final_video`（或调用返回上述会员等级错误），不静默换模型、也不只报错停止，说明需有效可灵会员并提供**两个清晰选项**：① **开通／升级可灵会员**（优先使用 MCP `tools/list` / `query_membership_and_credits` 返回的动态官方链接，或访问 https://klingai.com/app/membership/membership-plan?r=26，升级后回当前会话继续）；② **降级为当前账号可用模型**（如 **可灵 4.0 `kling-video-v4_0`** 最高 30s／1080p 或 **可灵 4.0 Flash `kling-video-v4_0_flash`** 最高 20s／720p，说明 31–45s 时长上限或改用可用模型重新生成，待用户确认降级后提交），不重新登录、不切区、不自动重试、不调用 `feedback`。
- 普通视频请求没有兼容 V4 时，保留已有兼容入口及其可用默认模型并说明原因；明确要求视频 V4 时不静默降级。
- 未指定图片模型时，从适合当前模式的图像入口优先选择可用且兼容的可灵图片 4.0（`kling-image-v4_0`），即使该入口的 `defaultModel` 是其他型号。4.0 不可用或不兼容时，先选该入口兼容的 `defaultModel`，再考虑其他兼容模型。用户明确指定模型或要求使用 MCP 入口默认模型时，按该选择校验；无法满足时说明限制。
- 素材、时长、音频及预算要求优先于版本偏好；不得删除素材、增加数量或降低规格来适配模型。
- 同一准备过程复用成功发现结果。重新连接、切换账号/区域、权益变化、能力通知或参数被拒绝后刷新；候选集扩展时查询剩余工具。
- 完整发现仍未返回请求模型时，只报告当前连接未返回它。用户表示已开放时按[故障排查](troubleshooting.md)刷新，不能猜模型 ID 或通过付费生成探测。
- 模型能力来自 `who_am_i`，请求结构来自工具 `inputSchema`。示例不能扩大能力；冲突时刷新，无法同时满足则提交前停止。
