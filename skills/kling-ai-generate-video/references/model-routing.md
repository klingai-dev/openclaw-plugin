# 视频入口与模型选择

先遵循[能力发现](../../kling-ai/references/capability-discovery.md)，以实时 `who_am_i.availableModels` 作为模型可用性、默认分辨率与默认时长的唯一服务端权威；绝不因 `query_membership_and_credits` 显示非会员而在本地预拦 `kling-video-v4_5_preview`。

## 默认视频模型与默认分辨率／时长规则

- **可用性、字段级能力与远程工作流指针严格服从实时 `who_am_i`（服务端权威）：** **绝不**把 `query_membership_and_credits` 显示非会员视为“账号不支持 `kling-video-v4_5_preview`”，也绝不提交 `who_am_i` 未返回的模型 ID。模型能力、支持的输入组合、音频／音效行为（含未声明独立声音开关时的提示词驱动原生音频）及远程工作流指针均以实时 `who_am_i`（`description`、`inputs[].description`、`arguments[]`）为准，优先于本插件静态摘要：当实时 `who_am_i` 指示为所请求能力（如多图参考或专项流程）调用特定 `skill_catalog` 工作流 ID 时，直接以该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流（工具 Schema 声明顶层 `workflowSource` 时按声明传入），不得本地拦截或强行改换其他模型／工具。只要实时 `who_am_i` 包含 `kling-video-v4_5_preview`，会员与非会员均默认可用，并遵循实时 `who_am_i` 返回的默认分辨率、默认时长与约束。

当没有启用远程 `skill_catalog` 工作流且**用户未指定视频模型**时：

1. **实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员）：**
   - **纯文生视频（`text_to_video`）与单首帧／首尾帧图生视频（`image_to_video`，`first_image` 必填、不支持仅尾帧）：** 不含中间关键帧（`keyframe_*`）、参考视频、参考音频／`VOICE_ID` 或 Element 主体时，默认选用 **`kling-video-v4_5_preview`**。
   - **严格保留实时 `who_am_i` 默认分辨率与时长：** 有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`（均以实时 `who_am_i` 返回为准）。**不得**把 `1080p` 或 `30s` 强加给实时 `who_am_i` 默认/上限为 `480p`/`10s` 的非会员；也**不得**用 4.0 等其他模型的 `5s`/`10s` 短时长选档覆盖会员的 `30s` 默认，或把会员默认 `1080p` 静默降为 `480p`（用户明确要求 `480p` 样片／预览／节省积分时可选 `480p`）。
   - **多模态混合参考、中间关键帧或视频修改：** 先检查实时 `who_am_i` 是否为所请求能力（如多图参考）声明了 `skill_catalog` 工作流指针，有则按该精确 ID 调用 `skill_catalog` 并遵循加载后的工作流；未声明此类指针时，多图、参考视频、参考音频／`VOICE_ID`、Element、中间关键帧（`keyframe_*`）以及已有视频修改/编辑默认选用 `omni_ref_video`（或关键帧 `image_to_video`）的可灵 4.0（`kling-video-v4_0`），速度或成本优先时选可灵 4.0 Flash（`kling-video-v4_0_flash`）。
2. **实时 `who_am_i` 未返回 `kling-video-v4_5_preview`，或请求规格触发实际服务端会员门控：**
   - 用户**未指定模型**且 `who_am_i` 未返回 `kling-video-v4_5_preview` 时：自动回退为该账号实时 `who_am_i` 中可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`），并在待确认设置方案中说明所选模型。
   - 仅当请求的模型或规格受实际服务端门控限制（例如 `kling-video-v4_5_preview` 未出现在 `who_am_i`，或非会员明确要求 `1080p`、`30s`／`31–45s`、`draft_to_final_video` 并触发 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`）时：**不得**静默切换模型，也**不得**只报错停止而无替代方案；说明当前请求需要有效可灵会员，并提供**两个清晰选项**供用户选择（不重新登录、不切区、不自动重试、不调用 `feedback`）：
     1. **方案一：开通／升级可灵会员** —— 前往可灵官网查看套餐并升级（优先使用 MCP `tools/list` 或 `query_membership_and_credits` 返回的动态官方链接，或访问 https://klingai.com/app/membership/membership-plan?r=26），升级后在当前会话继续；
     2. **方案二：改用当前账号实时支持的规格或模型** —— 继续使用 `kling-video-v4_5_preview` 的实时可用规格（如 `480p`/`10s`），或切换为实时 `who_am_i` 中可用的兼容模型（如 **可灵 4.0 `kling-video-v4_0`** 或 **可灵 4.0 Flash `kling-video-v4_0_flash`**；原请求为 31–45s 或 `draft_to_final_video` 时同步说明限制与替代方式），在用户确认后再提交。
3. **非 4.5 视频模型的默认规格：** `kling-video-v4_0`、`kling-video-v4_0_flash` 及测试 `fixture-video` 等非 4.5 模型保持常规交付 `<=1080p`（遵循实时 `who_am_i` 默认且不自动升档至 `4k`/`8k`）及 `5s`/`10s` 时长选档经验。使用实时返回的完整型号，并保留用户所需的数量和分辨率。

| 完整发现结果 | 路由 |
| --- | --- |
| 实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员）+ 纯 `text_to_video` 或单首帧／首尾帧 `image_to_video`（未指定模型） | 默认选用 `kling-video-v4_5_preview`，并保留实时 `who_am_i` 默认分辨率与时长（会员 `1080p` + `30s`，非会员 `480p` + `10s`；会员要求时可选 `480p` 样片）。 |
| `draft_to_final_video`（480p 样片转 1080p 正式片） | 有效会员且工具／模型可用：对已完成、未过期且 `canUpscaleFinal=true` 的作品传 `model: "kling-video-v4_5_preview"` 与 `arguments: [{"name": "source_work", "value": "<最新 workRef>"}]`（省略 `prompt` 与 `inputs`）。 |
| 多模态参考、中间关键帧、视频修改，或实时 `who_am_i` 未返回 `kling-video-v4_5_preview`（未指定模型） | 与 `text_to_video` / `image_to_video` 共同查询 `omni_ref_video`；默认或自动回退为实时 `who_am_i` 可用的 `kling-video-v4_0` 或 `kling-video-v4_0_flash`，并在方案中说明所选模型。 |
| 实际触发服务端会员门控（`who_am_i` 未返回 4.5 Preview，或非会员明确要求 `1080p`、`30s`/`31–45s`、`draft_to_final_video` 返回 `AUTH.MembershipNeed`） | 说明需有效可灵会员并提供**方案一**（通过实时 MCP 链接或 https://klingai.com/app/membership/membership-plan?r=26 升级后继续）与**方案二**（确认后改用当前账号实时支持的 `480p`/`10s` 4.5 Preview 规格或实时可用的 `kling-video-v4_0` / `kling-video-v4_0_flash`）。 |
| 发现失败或明确请求不可满足 | 排查或说明限制，不静默降级、不删素材、不通过付费生成探测。 |

## 可灵 4.5 Preview 规格、帧规则、`sampleInfo` 与视频修改

- **参数范围（`text_to_video` / `image_to_video` 上的 `kling-video-v4_5_preview`）：** `duration` `3`–`45`s（1s 步进；会员默认 `30`，非会员默认 `10`），`resolution` 会员默认 `1080p`、非会员默认 `480p`（均以实时 `who_am_i` 为准），`aspect_ratio` `auto`（默认）、`21:9`、`16:9`、`4:3`、`1:1`、`3:4`、`9:16`，`imageCount` `1`–`4`（默认 `1`，`>1` 需 VIP），`prompt` 上限 `maxPromptTokens` `16000`。
- **`image_to_video` 帧规则：** `first_image` **必填**；仅支持单首帧（`first_image`）或首尾帧（`first_image` + `tail_image`）；**不支持**无 `first_image` 的仅尾帧（`tail_image`）输入；传入 `first_image` 时允许显式空提示词 `""`；不支持中间 `keyframe_*`、参考音频/视频或 Element。
- **`query_tasks` 样片元数据：** `480p` 样片返回 `sampleInfo`（`isSample`、`ttlDays`、`expireTime`、`isExpired`、`expireTip`）、`canUpscaleFinal` 和 `workRef`；无挂载 MCP App 的文本回落交付 `480p` 样片时，展示 `sampleInfo.expireTip`（或 `ttlDays`／`expireTime`）与 `canUpscaleFinal`。
- **已有视频修改/编辑（`omni_ref_video`）：** 不存在独立的 `video_edit` 工具；视频修改固定使用 `omni_ref_video`（`kling-video-v4_0`，以 `works[].url` 传入 `video_1` `URL`，绝不用 `workRef`），要求短边 `>= 700px`（`inputs.video_*:shortEdgePx >= 700`）且时长 `3`–`30`s：`480p` 样片不可直接修改（须先经 `draft_to_final_video` 升至 `1080p`）；`1080p` 且 `<= 30s` 的视频可修改；`1080p` 且 `> 30s` 的视频不可修改。

- 用户点名可灵 4.0（V4）或可灵 4.0 Flash（V4 Flash）时，按当前账号返回的完整型号分别匹配。标准版图生视频支持首帧、尾帧和中间关键帧，全能参考可组合图片、视频、音频和 Element。Flash 图生视频使用单张首帧，全能参考可组合图片、视频和 Element。独立音频参考需要模型声明的音频输入槽，同步声音和原声保留使用输出参数。
- 纯文本可用全能参考的前提是所选模型允许无媒体输入，否则选兼容文生视频模型。
- 图片、视频、Element、音频及其组合必须由所选模型支持，工具级描述不等于每个模型的能力。
- 关键帧使用声明相应槽位的工具/模型，不固定到某一入口，不发明中间帧或用身份参考代替帧控制。
- 动作迁移须明确支持该意图；保留主体图和唯一动作源要求。
- 工具/模型配对不可分割，不能把全能模型传给其他入口。

- 必须静音时，先排除没有声明可关闭声音或明确保证静音的配对。缺少音频字段、工具名是文生视频或提示词写了静音都无法保证静音。兼容的纯文本全能参考仍可参与筛选，且须保留用户的模型限制。

选择后执行[模型参数](../../kling-ai/references/model-parameters.md)的条件上限、主体绑定与音频互斥规则。多镜头仍是一条确认任务，除非用户批准拆分。实时定义声明按秒且包含输入视频时长计费时，两点都要在提交确认前说明，不猜单价。

全能参考视频的 `audio_1` 至 `audio_3` 若声明 `VOICE_ID`，通过[音色库](../../kling-ai/references/asset-workflows.md#音色库与个人音色)取得 ID，在对应槽位传入 `{name, inputType: "VOICE_ID", voiceId}`。URL 和音色 ID 共用槽位及参考上限。
