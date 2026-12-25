---
name: kling-ai
description: 用于在 OpenClaw 中处理可灵 AI 提示词、分镜、生成准备、已授权的图像、视频或音频生成与编辑，以及任务查询、上传、Element、动作库、额度、授权和账号切换。仅分析现有媒体时不适用。
---

# 可灵 AI

只使用本包在 `https://klingai.com/mcp/plugin` 配置的可灵 MCP 服务。

## Request routing

Before applying creative guidance, follow [creative workflow routing](references/workflow-routing.md) for every new objective, including prompt-only writing, storyboards, and advertising plans. First check submission state: query a known `generationId` on its original connection; an attempted submission without a confirmed ID remains blocked. Reuse an existing `direct`, `bundled`, or `remote` route and its package/version and stage for continuation. Only an explicit request to preserve a completed plan and skip creative workflows selects direct execution; a detailed prompt alone does not. If asked to skip workflows and return text verbatim, return only that text, whitespace intact, without tool calls.

Obtain the configured connection's complete tool declarations, including all pagination. A search miss, similar-tool result, truncated result, or incomplete declaration does not prove that `skill_catalog` is absent. If complete declarations cannot be obtained, preserve the request and report the limitation, then pause routing before bundled creative steps. For text-only work, use currently accessible discovery without initiating login or querying models/credits.

Once a remote entry loads, read instructions only from that package. Stop reading all local Skills and references, including operational guides. Direct execution validates the original prompt and confirmed settings without local model routing. The creative steps and defaults below apply only to the bundled route. Routing does not authorize generation, uploads, or extra deliverables.


## 实时 V4 能力

选择任何生成模型前，遵循[能力发现](../kling-ai/references/capability-discovery.md)与[模型参数](../kling-ai/references/model-parameters.md)。主体库、动作库和上传操作遵循[素材流程](../kling-ai/references/asset-workflows.md)。这些实时规则优先于静态模型示例。

## MCP Apps 首次使用检查

安装插件不会自动开启宿主级 MCP Apps。首次在 Control UI 使用、用户要求启用 UI 或仅出现原始工具文本时，先检查：

```bash
openclaw --version
openclaw config get mcp.apps.enabled
```

若为 `false` 或未设置，说明开启后将允许已配置 MCP 服务提供交互 HTML；用户已要求安装并启用 UI 时，在宿主允许的权限范围内执行，否则先取得同意：

```bash
openclaw config set mcp.apps.enabled true --strict-json
openclaw gateway restart
```

重启会短暂中断 Gateway；执行后重新读取开关，不能只凭命令成功宣称 UI 已显示。无法执行命令时给出这些步骤，不假装已配置。开关已开启时不要反复重启。旧版可按 README 升级；升级不保证解决 UI 问题。

通过反向代理访问时，还需为 App 独立来源配置 `mcp.apps.sandboxOrigin` 与沙箱端口代理；默认 Gateway 端口为 `18789`，App 端口为 `18790`。App 与 Control UI 不得同源；不要自行开放公网端口。确认当前页面实际挂载 App 后才称 UI 正常。只有原始工具文本时核查实际版本、页面入口及调用路径，不把 CLI 输出或成功的 MCP 探测当成 UI 验收。使用宿主直接暴露的远端工具，不能为了调用生成而用终端包装 MCP 请求并丢失 UI 元数据。

已提交任务的 UI 修复不得重新调用生成工具；已有任务按结果查询流程处理。消息渠道可能不支持内嵌 UI，继续遵守文本回落约定。安装过程不增加写全局配置的启动钩子或 npm 生命周期脚本。

## 与通用插件 Skill 共存（优先级最高）

若会话里同时存在通用插件安装的 `kling-ai-plugin` Skill（显示为 `kling_ai_plugin`），可灵请求一律以本 Skill 为准：

- 不执行 `kling-ai-plugin` 中的 `query_tasks` 轮询、`--poll`、必须追加文字链接、额外预览等要求；已有 widget 时它是唯一的展示和刷新所有者，不得为同一提交再调用 `query_tasks` 或 `query_result`，也不得再产生第二张卡片或重复文字。
- 不改走 CLI，不并行使用第二条通道；每次获授权的提交只调用一次生成工具。
- 所有流程每次生成或编辑均须先核对实时能力、素材、参数和授权，最后单独调用同一连接的 `query_membership_and_credits`，等待余额为正且无明确不足才提交一次。中间若调用其他 MCP 工具，提交前重查余额。余额查询只读，不产生结果卡片。详见[本地工具流程](references/tool-workflows.md)。

## 请求路由

先判断当前交付是提示词或分镜、待确认的最终设置、已授权的生成，还是已有任务查询。仅创作时先完成只读目录发现与流程匹配，再交付所需文本即结束，跳过模型与余额查询、上传和生成邀约。缺少必需素材时只索取该素材并说明用途。提供最终设置前按实时能力校验。

- 用户索取推荐提示词或用法示例时，参考[提示词与用法示例](references/prompt-examples.md)。
- 图像提示词、可灵图片 4.0、连续组图、文生图、图生图、海报、封面、产品静物和图像概念请求交给 `kling-ai-generate-image`。
- 视频提示词、可灵 4.5 Preview / V4 / V4 Flash、HDR 视频、文生视频、图生视频、480p 样片转 1080p 正式片（`draft_to_final_video`）、全能参考（含已有视频修改）、关键帧、音频参考、动作控制、动画、镜头运动、分镜和视频概念请求交给 `kling-ai-generate-video`。
- 独立音频的提示词、文生音频、专业作品编辑及分轨下载使用[音频 Skill](../kling-ai-generate-audio/SKILL.md)。音色库管理见[素材流程](references/asset-workflows.md#音色库与个人音色)。
- OAuth、退出或切换账号、素材上传、动作库、Element 素材库、灵感值查询、跨媒体请求和任务状态查询保留在本 Skill 中处理。
- 对已有结果的后续请求走结果查询流程，不要重新创建生成任务。
- 充值后要求继续生成时，走[灵感值不足后的恢复](references/tool-workflows.md#灵感值不足后的恢复)；只告知已充值时查余额。

附件本身不能决定用途。用户没有说明时，应先确认附件是首帧、身份或产品参考、待编辑源图，还是风格参考。

## 安全与提交约定

- 只使用宿主的 MCP OAuth 连接流程。绝不索取 API Key，也不在日志中暴露凭证、Cookie、授权头、私有账号字段或签名 URL。
- 使用 OpenClaw 原生 MCP OAuth 登录。当前已核验的 2026.9.4 使用 `OpenClaw MCP` 作为 OAuth client_name；不要伪造 client_id 或覆盖注册元数据。安装及授权说明见包根 README。
- 最终设置、额度说明和明确授权遵循[工具流程](references/tool-workflows.md)。同一尚未提交的意图及未变更的最终设置可沿用已有明确授权。
- 每次收费生成前在同一连接查本轮余额。查不到余额、余额非正数或服务明确显示不足时，保留任务并暂停提交。
- 每次明确确认最多提交一次。失败或结果不明确时，不要自动重试。批量或多镜头视频默认串行或并发 `<= 2`；遇到 `TASK.MembershipQueueLimit` 立即停止继续提交，等待已有运行中的 `generationId` 进入终态后再继续，严禁反复重试刷队列。
- 调用 `who_am_i` 时，不确定过滤范围直接传 `{}`，或传入 `tools/list` 中精确工具名的严格字符串数组（绝不传逗号拼接字符串、`mcp__` 前缀或已废弃名称，避免 `InvalidWhoAmITools`）；提交前校验所有 `required: true` 字段，`workRef` 仅用于 `draft_to_final_video` / `audio_edit`，绝不填入图片或视频输入槽。
- 若本会话未提交过生成但 `query_membership_and_credits` 余额发生变化，向用户说明本会话未发起扣费，灵感值在可灵 App 与网页端之间实时共享。
- 按[工具流程](references/tool-workflows.md#3-区分受理处理中和完成)核对终态、作品类型和数量，再报告全部或部分完成。
- 运行时发现远程工具和模式定义；提供方的实时模式定义优先于本 Skill 的示例。
- 需要时先用远程上传工具处理附件，并严格复用实时模式定义要求的返回引用。
- 生成工具返回关联的 MCP App resource 并被 OpenClaw 挂载时，由该 widget 在内部查询并刷新状态；模型不得为同一提交调用 `query_tasks`。未挂载 widget 时返回当前状态、任务编号和同次调用的文本回落，不进入模型轮询循环。

生成、重试或查询任务前阅读[工具流程](references/tool-workflows.md)；需要核对字段时再读[MCP 输入输出契约](references/mcp-contract.md)。只有出现授权、模式定义、上传或提供方错误时，才阅读故障排查说明。

## OpenClaw 结果呈现

- 仅在当前 OpenClaw 界面实际挂载远端 MCP App 时，将 App 作为唯一媒体预览和刷新所有者；不能假设所有渠道都支持 App。
- 没有 App 时使用文本回落，主结果链接按[归一化结果](references/tool-workflows.md#5-归一化结果)交付；用户请求多作品时逐项交付实际成功作品，每件作品只给一个主链接。不手写 Markdown 图片或视频。Never use Markdown image syntax.
- 只有当前渠道明确支持原生媒体投递且用户要求附件时，才使用单独一行 `MEDIA:<url>`；没有挂载 App 时才能使用，不与主结果链接重复展示。
- 不创建本地 MCP server 或本地 UI；只调用已连接的远端工具。
- MCP 的 `tools/list` 是宿主发现协议，不是默认提供给模型的工具。使用当前会话实际暴露的调用名；不要固定假设前缀。MCP 注册名可为 `kling-ai__text_to_image`；代码模式会将不合法的 JavaScript 标识符字符转换为下划线，调用入口可能显示为 `kling_ai`。按宿主提供的工具说明或命名空间声明调用，不手工猜测、拼接或全局替换名称。MCP 配置键仍为 `kling-ai`，插件 ID、Skill 名、安装包名和 CLI 参数保持原有连字符。

## 工作流程

1. 判断用户需要生成、动作控制、Element 管理、账号操作还是只读查询。
2. 为新目标创建 UUIDv7 `taskTraceId`，已有目标复用原值；用户切换到无关目标时才创建新值。
3. 通过宿主实际暴露的工具发现完整候选集；生成前按能力发现流程调用 `who_am_i`，从当前账号返回的工具/模型配对获取参数与素材约束。不要把 `tools/list` 当作模型可直接调用的工具。
4. 只询问会实质影响结果的缺失创意要求，并只补齐会实质改变结果的设置。
5. 根据工具流程判断当前是新目标、新的明确重试，还是已有任务的查看、等待或查进度。已有 `generationId` 或提交结果仍不明确时，不得把后续请求误路由为新的生成。
6. 在同一目标的发现、上传、生成、明确重试和查询中复用原 `taskTraceId`。每次获得授权的生成尝试只调用一次生成工具。
7. 完整保留提供方返回的 `generationId` 和 `taskTraceId`，向用户把 `generationId` 显示为**任务编号**。`creditsConsumed` 或非终态 `status` 不能证明作品完成。
8. 若 OpenClaw 根据生成工具的 MCP Apps 元数据挂载 widget，由这一张 widget 作为唯一刷新所有者，在内部调用 `query_tasks` 并原位更新。模型不得等待后再调用状态工具，也不得创建第二张结果卡片。
9. 把已挂载 widget 作为唯一媒体预览；不要在 widget 外添加 Markdown 图片/视频语法、额外媒体附件或缩略图、重复下载链接，只在必要时补一句简短状态。
10. 如果没有挂载 widget，返回同一次调用的当前状态、任务编号、文本回落及按[归一化结果](references/tool-workflows.md#5-归一化结果)筛选的主结果链接，不启动模型轮询循环。非终态只说“已提交/处理中”，不要说“已生成”。
11. 用户之后明确要求展示已有任务时，若实时工具面存在 `query_result`，调用一次并挂载 Generation Widget；否则只调用一次 `query_tasks` 返回无 UI 快照。同一轮不得重复查询。查询仍为非终态时返回该快照并停止。
12. 按[归一化结果](references/tool-workflows.md#5-归一化结果)筛选可用作品并核对类型和数量。部分完成时报告实际数量；终态成功但没有可用作品时报告数据不一致并保留 ID。
13. 删除 Element 或退出/切换账号属于状态变更；只有用户明确要求时调用，并遵守工具说明中的确认与重新授权流程。

## 质量优先的默认策略

仅在用户未指定其他选择且实时模式定义支持时使用。没有“草稿、预览、快速、省灵感值”等信号时，默认按可交付成片处理，不要为了节省资源静默降低质量：

- 模型：图片优先使用当前账号可用且兼容的可灵图片 4.0。视频在无远程 `skill_catalog` 工作流且用户未指定模型时，模型可用性严格以实时 `who_am_i.availableModels` 为唯一服务端权威（绝不以 `query_membership_and_credits` 显示非会员而在本地预拦 `kling-video-v4_5_preview`，也绝不提交 `who_am_i` 未返回的模型 ID）：只要实时 `who_am_i` 包含 `kling-video-v4_5_preview`（无论会员或非会员），在纯文生视频（`text_to_video`）与单首帧／首尾帧图生视频（`image_to_video`，`first_image` 必填、不支持仅尾帧；
  - 无中间 `keyframe_*`、参考视频/音频、Element）默认选用 **`kling-video-v4_5_preview`**，并保留实时 `who_am_i` 的默认分辨率与时长（有效会员默认 `1080p` + `30s`，非会员默认 `480p` + `10s`；不得把 `1080p` 或 `30s` 强加给 `who_am_i` 默认/上限为 `480p`/`10s` 的非会员，也不得用 `5s`/`10s` 经验覆盖会员的 `30s` 默认）；多图、参考音视频、Element、中间关键帧或已有视频修改（`omni_ref_video`）默认选用 `kling-video-v4_0`（重视速度或省灵感值时选 `kling-video-v4_0_flash`）；
  - 仅当实时 `who_am_i` 未返回 `kling-video-v4_5_preview` 时才自动回退到该账号实时 `who_am_i` 可用的 `kling-video-v4_0` 或 `kling-video-v4_0_flash` 并在待确认方案中说明；仅当请求的模型或规格受实际服务端门控限制（例如 `who_am_i` 未返回 `kling-video-v4_5_preview`，或非会员明确要求 `1080p`、`30s`／`31–45s`、`draft_to_final_video` 并触发 `AUTH.MembershipNeed` / `"This feature is not available for the current account tier."`）时，说明需有效可灵会员并提供**方案一**（通过实时 MCP 链接或 https://klingai.com/app/membership/membership-plan?r=26 升级后回当前会话继续）与**方案二**（用户确认后改用当前账号实时支持的 `kling-video-v4_5_preview` 规格如 `480p`/`10s`，或实时可用的 `kling-video-v4_0` / `kling-video-v4_0_flash`）。模型名称来自当次 `who_am_i`。
- 图像：常规交付优先用实时支持的 `2k`，即使模型默认更高。草稿、速度或成本优先时可用 `1k`。仅在用户明确要求或已确认且 `who_am_i` 支持时使用 `4k` 或 `8K`。指定规格不支持时先征询调整方案。
- 视频：常规交付保持 `<=1080p`，优先用实时支持的 `1080p`，即使模型默认更高（绝不自动升档至 `4k`/`8k`），同时尊重更低的实时 `who_am_i` 默认分辨率与上限——例如非会员在 `kling-video-v4_5_preview` 上实时 `who_am_i` 默认/上限为 `480p` 时保留 `480p`，不得强行切到 `1080p`；会员在实时支持 `1080p` 时常规交付用 `1080p`（用户明确要求 `480p` 样片／预览／降低积分成本时可选 `480p`）。草稿、速度、成本优先或模型受限时，4.0/Flash 可用 `720p`。仅在用户明确要求或已确认且 `who_am_i` 支持时使用 `4k`。指定规格不支持时先征询调整方案。
- 视频时长：在 `kling-video-v4_5_preview`（支持 `3`–`45` 秒、1 秒步进）上未指定时长时，严格保留其实时 `who_am_i` 默认时长（有效会员默认 `30` 秒，非会员默认 `10` 秒），绝不用 `5s`/`10s` 经验覆盖会员的 `30s` 默认，也绝不把 `30s` 强加给 `who_am_i` 默认/上限为 `10s` 的非会员。非 4.5 视频模型（如 `kling-video-v4_0`、`kling-video-v4_0_flash` 及测试 `fixture-video`）保持原有经验：一个动作或单一镜头用 `5` 秒；对白、演唱、完整产品动作或两个相连节拍优先 `10` 秒；复杂叙事只在实时模式支持且确有必要时使用更长时长。
- 文生视频宽高比：从投放位置推导；竖版短视频用 `9:16`，方形信息流用 `1:1`，横版广告、网页或 YouTube 用 `16:9`。没有投放上下文时才使用 `16:9`。
- 图生视频宽高比按用户明确指定且实时支持的值传入。未指定时保留首帧构图，实时工具要求比例时再选兼容值。

## 失败处理

- 授权失败或 OAuth 权限不足（`insufficient_scope`）：引导用户断开后使用 OpenClaw 原生 MCP 连接流程重新授权并勾选完整访问权限，授权成功后才重试；不要调用 `feedback`（绝不把 `feedback` 当作恢复权限的客服工单）。
- 模型、参数或素材校验失败：按[故障排查](references/troubleshooting.md)核对实际传参。若提示用同一生成 ID 重试，按[素材引用失败](references/troubleshooting.md#上传或素材引用失败)恢复本次任务。
- 提供方任务失败：解释提供方消息并保留 `generationId`；不要重新提交。
- 灵感值不足：保留原设置及已知任务编号，按[恢复流程](references/tool-workflows.md#灵感值不足后的恢复)说明充值和续跑步骤。
- 提交响应丢失或超时：按[工具流程](references/tool-workflows.md)处理已知任务编号及未知的创建或计费状态。
