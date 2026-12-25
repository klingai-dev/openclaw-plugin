# OpenClaw 故障排查

## 缺少工具或未授权

由操作者按包根 README 使用 `openclaw mcp add` 配置唯一的 `kling-ai` 服务，再执行 `openclaw mcp login kling-ai`。OpenClaw 2026.9.4 的 `mcp login` 从操作员管理的 MCP 配置读取目标；插件清单中的同名服务仍用于 Agent Runtime。使用 `openclaw plugins inspect kling-ai` 检查 Bundle，再用 `openclaw mcp doctor kling-ai --probe` 检查已保存的连接。不要请求 API key、token、cookie 或完整授权头。

当前本机 OpenClaw 2026.9.4 使用 `OpenClaw MCP` 作为动态注册 client_name。若服务端拒绝注册或回调，报告脱敏错误；不要编造 client_id、oauth_resource、scope 或另建授权代理。若触发 OAuth 权限不足（`insufficient_scope`），引导用户断开连接并重新授权时授予完整访问权限，不要调用 `feedback`（绝不把 `feedback` 当作恢复权限的客服工单）。

## 任务与结果

提交超时或通用「服务暂不可用」提示按服务异常处理，即使外层错误码为 `InvalidParameter`。有本次 `generationId` 时走[已有任务流程](tool-workflows.md#4-只保留一个刷新所有者)，没有编号且提交结果不明确时保留 `taskTraceId`，报告创建或计费状态待确认。只有实际错误指向具体字段时才进入参数校验。

App 已挂载时由 App 刷新，模型不重复查询；没有 App 时返回文本回落，按[归一化结果](tool-workflows.md#5-归一化结果)交付主结果链接。不要把视频封面当成视频，不把受理状态当成完成。历史素材链接可能过期，按实时工具契约刷新已有任务结果；无法恢复时要求重新提供素材。

生成队列已满（`TASK.MembershipQueueLimit`）时，批量或多镜头视频默认串行或并发 `<= 2`，立即停止继续提交后续任务，等待已有运行中的 `generationId` 进入终态后再继续，严禁反复重试；按服务返回说明是否排队并保留设置和已知编号。查询遇到限流（`RateLimitExceeded` / 429）时，图片/音频查询间隔 `>= 5–8s`、视频首查及后续间隔 `>= 15s`，触发限流至少等待 `>= 20s` 再复查，连续限流则停止查询并返回编号和最近一次确认的状态。灵感值不足时按[恢复流程](tool-workflows.md#灵感值不足后的恢复)区分提交前暂停、服务明确拒绝和状态待确认；若本会话未提交过生成但 `query_membership_and_credits` 余额变化，说明本会话未发起扣费，灵感值在可灵 App 与网页端之间实时共享。

## 参数或规格校验失败

- 触发 `InvalidWhoAmITools` 时，检查 `who_am_i` 的 `tools` 参数：不确定过滤范围直接传 `{}`，需要过滤时仅传入 `tools/list` 中精确工具名的严格字符串数组（绝不传逗号拼接字符串、`mcp__` 前缀或已废弃名称）。
- 检查实际请求的顶层 `model` 是否缺失或为空，再对照实时定义检查所有 `required: true` 字段（`arguments[]` 必填参数及 `inputs[]` 槽位），避免 `InvalidParameter`。`image_1` 与 `first_image` 以所选模型声明为准；`workRef` 仅用于 `draft_to_final_video` / `audio_edit` 的 `source_work`，绝不填入图片或视频输入槽。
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

`kling-video-v4_5_preview` 的可用性、分辨率与时长上限严格以实时 `who_am_i.availableModels` 为唯一服务端权威（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`）。**绝不**因为 `query_membership_and_credits` 显示非会员而在本地预拦 `kling-video-v4_5_preview`，也绝不提交 `who_am_i` 未返回的模型 ID。若实时 `who_am_i` 未返回 `kling-video-v4_5_preview` 且用户未指定模型，自动回退为该账号实时 `who_am_i` 可用的兼容模型（如 `kling-video-v4_0` 或 `kling-video-v4_0_flash`）并在建议设置中说明。仅当请求的模型或规格受实际服务端门控限制——例如 `kling-video-v4_5_preview` 未出现在实时 `who_am_i`，或非会员明确要求 `1080p`、`30s`／`31–45s`、`imageCount > 1`、`draft_to_final_video` 并触发 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`——时，不要静默替换模型，也不要仅报错停止而不给替代选项，应说明当前请求需要有效可灵会员并提供**两个清晰选项**：① **开通／升级可灵会员**（优先使用 MCP `tools/list` 或 `query_membership_and_credits` 返回的动态官方链接，或访问国内站官方会员计划页 https://klingai.com/app/membership/membership-plan?r=26，升级后回到当前会话继续）；② **改用当前账号实时支持的规格或模型**（例如继续使用 `kling-video-v4_5_preview` 的实时可用默认规格 `480p`/`10s`，或切换为实时 `who_am_i` 可用的 **可灵 4.0 `kling-video-v4_0`** / **可灵 4.0 Flash `kling-video-v4_0_flash`**，若原请求为 31–45s 或 `draft_to_final_video` 则同步说明限制与替代方式，待用户确认后提交）。不要重新登录、不要切区、不要自动重试、不要调用 `feedback`。

## 模型能力不一致

V4 未出现时，完成包含 `omni_ref_video` 的相关视频入口发现；重连或权益变化后刷新 `who_am_i`。过滤结果不能证明未查询工具不支持，只报告当前连接未返回兼容模型，不声称账号无权限、不猜模型 ID、不提交付费探测。
