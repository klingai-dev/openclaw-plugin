# OpenClaw 故障排查

## 缺少工具或未授权

由操作者按包根 README 使用 `openclaw mcp add` 配置唯一的 `kling-ai` 服务，再执行 `openclaw mcp login kling-ai`。OpenClaw 2026.9.4 的 `mcp login` 从操作员管理的 MCP 配置读取目标；插件清单中的同名服务仍用于 Agent Runtime。使用 `openclaw plugins inspect kling-ai` 检查 Bundle，再用 `openclaw mcp doctor kling-ai --probe` 检查已保存的连接。不要请求 API key、token、cookie 或完整授权头。

当前本机 OpenClaw 2026.9.4 使用 `OpenClaw MCP` 作为动态注册 client_name。若服务端拒绝注册或回调，报告脱敏错误；不要编造 client_id、oauth_resource、scope 或另建授权代理。

## 任务与结果

提交超时或通用「服务暂不可用」提示按服务异常处理，即使外层错误码为 `InvalidParameter`。有本次 `generationId` 时走[已有任务流程](tool-workflows.md#4-只保留一个刷新所有者)，没有编号且提交结果不明确时保留 `taskTraceId`，报告创建或计费状态待确认。只有实际错误指向具体字段时才进入参数校验。

App 已挂载时由 App 刷新，模型不重复查询；没有 App 时返回文本回落，按[归一化结果](tool-workflows.md#5-归一化结果)交付主结果链接。不要把视频封面当成视频，不把受理状态当成完成。历史素材链接可能过期，按实时工具契约刷新已有任务结果；无法恢复时要求重新提供素材。

生成队列已满时，按服务返回说明是否排队并保留设置和已知编号；用户要求继续时先处理已知原任务。查询遇到限流时返回编号和最近一次确认的状态，结束本轮查询。灵感值不足时按[恢复流程](tool-workflows.md#灵感值不足后的恢复)区分提交前暂停、服务明确拒绝和状态待确认。

## 参数或规格校验失败

- 检查实际请求的顶层 `model` 是否缺失或为空，再对照实时定义检查 `arguments[]` 中的必填参数及 `inputs[]` 槽位。`image_1` 与 `first_image` 以所选模型声明为准。
- 规格被拒绝时，用同一连接刷新对应入口及模型的 `who_am_i`，比对实际提交值、枚举和适用条件。提交值符合实时声明仍被拒绝时，记录脱敏字段和 `taskTraceId`。用户明确指定的规格不可用时请用户选择，不静默降档或重提。
- 排查字段变化时，比较同一轮可取得的模型原始工具参数、OpenClaw 实际 MCP 请求及当轮工具 Schema 的 `required`，标记缺失的采样点。只保留脱敏信息。

## 上传或素材引用失败

只使用当前模型接受的素材引用。只有实时上传工具及宿主实际支持文件读取和上传时，才执行上传；本地路径不能冒充远程图片 URL。参数和模型值以实时 schema 为准。

- 错误指向素材槽、引用或签名时，按[上传规则](asset-workflows.md#上传)核对实际输入及上传成功响应。尚未发出生成调用时，可修正引用后按正常提交规则继续。
- 提示「用同一生成 ID 重试」时，只有确认属于本次提交的 `generationId` 才能用于恢复状态；已有 widget 时沿用其刷新，否则按[已有任务流程](tool-workflows.md#4-只保留一个刷新所有者)查询。源图、上传响应或其他步骤的编号不能替代本次编号。没有可确认的编号时，保留 `taskTraceId`，报告创建及扣费状态待确认后暂停。
- 定位 URL 变化时，比对同一轮可取得的上传成功响应、模型工具参数与 OpenClaw 实际 MCP 请求。只保留脱敏的 URL 摘要和查询参数名，标记缺失的采样点。`ResourceNotFound` 本身无法确定故障位置。

## 灰度放量 / 功能暂未对当前账号开放

Audio 1.0 相关工具（`text_to_audio`、`audio_edit`、`voice_*`）以及 `omni_ref_video` 中的 `VOICE_ID` 绑定正在逐步灰度放量。在调用上述工具或为 `voice_create` 上传本地文件之前，必须先检查实时 `tools/list` 与 `who_am_i`。若工具未出现在 `tools/list`、`who_am_i` 未返回对应模型，或服务端返回灰度/白名单/权限拒绝，直接向用户说明该功能正在灰度放量、当前账号暂未开放并停止。不要让用户重新登录，不要切换站点或渠道，不要重试，也不要调用 `feedback`。

## 可灵 4.5 Preview 与样片升级的可见性、回退及双方案引导

`kling-video-v4_5_preview` 与 `draft_to_final_video` 的可见性与可用性严格以实时 `who_am_i` 及账号会员状态为准：部分账号在 `who_am_i`／`tools/list` 中**完全未出现（不可见）**，部分非会员账号虽在 `who_am_i` 中**可见但需有效可灵会员才可执行**（非会员调用会在计费前被拒绝，返回 `"This feature is not available for the current account tier."` / `AUTH.MembershipNeed`）。绝不未经实时 `who_am_i` 假定 `kling-video-v4_5_preview` 存在，也绝不提交 `who_am_i` 未返回的模型 ID。若当前账号不支持 `kling-video-v4_5_preview`（未出现在 `who_am_i` 或 `query_membership_and_credits` 确认为非会员）：当用户未指定视频模型时，自动回退／降级为该账号实时 `who_am_i` 可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`）并在建议设置中说明；当用户明确要求可灵 4.5 / 4.5 Preview、单段 `>30s` 时长（31–45s）、`imageCount > 1` 或 `draft_to_final_video`（或调用已返回上述会员等级错误）时，不要静默替换模型，也不要仅报错停止而不给替代选项，应向用户说明当前账号不支持可灵 4.5 Preview（需有效可灵会员）并提供**两个清晰选项**：① **开通／升级可灵会员**（优先使用 MCP `tools/list` 或 `query_membership_and_credits` 返回的动态官方链接，或访问国内站官方会员计划页 https://klingai.com/app/membership/membership-plan?r=26，升级后回到当前会话继续）；② **降级为当前账号可用模型**（切换为实时 `who_am_i` 可用的 **可灵 4.0 `kling-video-v4_0`** 最高 30s／1080p 或 **可灵 4.0 Flash `kling-video-v4_0_flash`** 最高 20s／720p，若原请求为 31–45s 则同步说明时长上限，若原请求为 `draft_to_final_video` 则说明改用可用模型重新生成，待用户确认降级后提交）。不要重新登录、不要切区、不要自动重试、不要调用 `feedback`。

## 模型能力不一致

V4 未出现时，完成包含 `omni_ref_video` 的相关视频入口发现；重连或权益变化后刷新 `who_am_i`。过滤结果不能证明未查询工具不支持，只报告当前连接未返回兼容模型，不声称账号无权限、不猜模型 ID、不提交付费探测。
