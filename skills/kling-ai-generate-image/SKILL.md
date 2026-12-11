---
name: kling-ai-generate-image
description: 用于编写或优化可灵 AI 图像提示词，以及在 OpenClaw 中准备或执行文生图、图生图、编辑、重绘和受控变体，适合海报、商品图、广告、人像和社交媒体视觉。
---

# Kling AI 图像生成

Before using the creative rules below, follow [creative workflow routing](../kling-ai/references/workflow-routing.md), including prompt-only work and direct Skill invocation. Continue an existing route without rediscovery. A selected remote package owns the objective; stop using bundled creative guidance and follow its entry and required files. On `direct`, preserve the original prompt/settings and use execution checks only. Apply the creative defaults below only on `bundled`. Incomplete tool discovery or catalog/read failure blocks automatic local fallback.


仅使用在 `https://klingai.com/mcp/plugin` 配置的 MCP 所提供的实时工具和模式定义。

仅写或优化提示词时，按[提示词构建](references/prompt-construction.md)判断是否需要修改，保留左侧文案留白等构图要求。需要进一步决定场景时再读[场景模式](references/scene-patterns.md)。交付提示词即结束。除非用户要求，否则省略模型、画幅、分辨率、数量建议和生成邀约，也无需查账号或上传。

准备生成且首次使用或 UI 缺失时，先执行[共享 MCP Apps 检查](../kling-ai/SKILL.md#mcp-apps-首次使用检查)，再继续生成流程。

## 实时 V4 能力

选择任何生成模型前，遵循[能力发现](../kling-ai/references/capability-discovery.md)与[模型参数](../kling-ai/references/model-parameters.md)。主体库、动作库和上传操作遵循[素材流程](../kling-ai/references/asset-workflows.md)。这些实时规则优先于静态模型示例。

Element 以所选模型声明的资源类型和绑定参数为准，包括实时支持的文生图；使用前调用 `element_get`，保留必填图片输入。视频支持 V4 不代表存在 V4 图像模型。

## 使用约定

- 使用宿主管理的 OAuth。绝不请求或暴露 API key、token、cookie、授权头或签名 URL。
- 最终设置、额度说明和明确授权遵循[共享任务生命周期](../kling-ai/references/tool-workflows.md)。
- 调用 `text_to_image` 或 `image_to_image` 前，用同一连接的 `query_membership_and_credits` 查询本轮余额。查不到、余额非正数或明确不足时暂停提交，不能用生成工具探测余额。
- 每个已批准的意图只提交一次。绝不盲目重试结果不明确或失败的提交。
- 先发现实时模式定义，再选择工具、模型、输入名称或枚举值。实时提供方字段优先于本文示例。
- 需要时，使用远程上传工具上传附带的参考媒体，并原样复用返回的提供方引用。

提交、重试或查询前阅读[共享任务生命周期](../kling-ai/references/tool-workflows.md)；需要核对字段时再读[MCP 输入输出契约](../kling-ai/references/mcp-contract.md)，以当次 `tools/list` / `who_am_i` 为准。

## 工作流程

充值后续跑时，先按[恢复流程](../kling-ai/references/tool-workflows.md#灵感值不足后的恢复)处理已有任务，再判断能否准备新提交。

1. 使用下方模式表判断请求类型。
2. 每次准备新生成、编辑或变体时，阅读[提示词构建](references/prompt-construction.md)，检查已有提示词或指导新写。纯查询和已授权的原参数重试无需重做提示词。
3. 产品、广告、缩略图、人像、编辑视觉或概念创作需要进一步决定场景时，再读[场景模式](references/scene-patterns.md)。
4. 只询问会实质影响结果的缺失信息：主体或产品、用途、宽高比、必需文案或必须保持一致的参考身份。
5. 按[能力发现](../kling-ai/references/capability-discovery.md#选择与刷新)选模型。未指定模型时，文生图和图生图均优先选当前账号可用且符合需求的可灵图片 4.0（`kling-image-v4_0`）。
6. 逐字复用已达标的提示词，按需局部修改或新写。需要落实“高级、电影感、高质量”等抽象要求时，用可见的光线、材质、景深、色彩或构图表达。
7. 检查实际请求的顶层 `model`、必填参数和参考图槽位。模型要求 `image_1` 时，将完整素材 URL 绑定到该槽位；工具 Schema 声明 `URL` 时，`inputType` 使用大写 `URL`。
8. 复用仍有效的原上传素材，按共享流程完成授权、余额预检和单次提交。

## 生成模式

| 用户意图 | 模式 | 必须采用的理解方式 |
| --- | --- | --- |
| 文生图 / text-to-image | 新建图像 | 不使用源图控制身份或构图，完全根据文字需求构建场景。 |
| 连续组图 | 所选模型支持的图像生成模式 | 一次生成。选择明确支持连续组图及所需张数的模型，按其声明传组图开关和张数字段。支持多张输出的模型也须核对连续组图能力。 |
| 图生图 / image-to-image | 编辑或参考图引导的图像 | 至少一张图像用于控制内容、身份、产品结构、构图或风格。为每项输入明确指定角色。 |
| Element 参考主体 | 实时支持的图片生成模式 | 先调用 `element_get`，仅选择声明该资源类型和绑定参数的模型，并保留必填图片输入。 |
| 变体 / restyle | 聚焦单项变化的图生图 | 锁定源图中所有未指定的事实，并明确唯一允许改变的内容。 |
| 查进度 / status | 只读 | 不调用生成工具；查询已有任务。 |

可灵图片 4.0 的连续组图：先确认当前图像入口返回 `kling-image-v4_0`，且所选入口的实时 `who_am_i` 声明支持组图、所需张数和目标分辨率的组合（不要默认假设支持 `8K` 或 `4K`）。对于一次生成 3 张组图，按实时 schema 绑定 `story_mode=true`、`imageCount=3` 和实时支持的 `img_resolution` 值。仅设置张数会生成同一构图的多张图；组图提示词应按顺序描述每张画面，并写明贯穿全组的主体和风格。若用户请求 `4K`、`8K` 或其他未支持的分辨率或组合，先说明限制并询问是否调整，绝不静默降级。

不要静默切换模式。附带图像不等于自动要求图生图：如果用户要求生成一张无关的新图像，只有在确认附件与请求无关后才能忽略它。反过来，在上传或模式定义校验失败后，也绝不能把明确的图生图请求降级为文生图。

调用工具前，在内部检查所选模式、宽高比、参考图角色和允许的改动，随后遵循共享任务生命周期的授权规则。

## 质量优先的默认策略

- 用户未指定分辨率时统一默认使用实时 `who_am_i` 支持的 `2k`（只有草稿或速度优先时使用 `1k`），严禁在高质量、商用、广告、精细材质或后期裁切等场景擅自将像素分辨率自动拉高至 `4k` 或 `8K`；仅当用户明确要求且 `who_am_i` 声明支持时才使用 `4k` 或 `8K`。不要默认假设支持 `4k` 或 `8K`，若模型默认分辨率更高不要主动降级；若用户请求 `4K` 或 `8K` 等未支持的分辨率，先说明限制并征询用户后再修改，绝不静默降级。
- 当实时模型提供 `quality` 参数时，普通交付使用中档，高质量或商用需求使用高档，草稿才使用低档；参数值必须来自实时枚举。
- 根据投放位置选择宽高比：`1:1` 用于方形社交媒体图或产品图，`4:5` 用于信息流竖图，`9:16` 用于故事或竖版封面，`16:9` 用于横幅或缩略图。
- 用户没有要求多个结果时只生成 `1` 张；不要用批量近似图替代清晰的创意决策。
- 除非用户明确要求在生成图中包含文字，否则优先生成无文字的干净图像。
- 制作变体时，每次已批准的生成只改变一个明确维度：概念、构图、色彩、镜头距离或表情。不要使用几乎重复的提示词。
- 将用户提供的品牌名称、标签、标志、人脸和产品结构作为锁定约束保留。绝不虚构功效、价格、认证、成分、效果或统计数据。

## 质量门禁

提交前，按本次用途检查适用项：焦点主体、视觉层级、投放安全区域、光线，以及镜头和构图指令是否冲突。如果宿主能够检查输出，应验证参考图还原度、文字准确性、主体数量和明显瑕疵。无法检查时，不要声称已完成视觉质检。

## 失败处理

- 授权失败：引导用户使用 OpenClaw 原生 MCP 连接流程。
- 参数或素材不合规：刷新实时定义，保留原提示词、生成模式和参考图角色，只修正出错字段或补齐缺失素材。资源无效时按[素材引用失败](../kling-ai/references/troubleshooting.md#上传或素材引用失败)区分本次图生图任务与源图任务。
- 灵感值不足：按[恢复流程](../kling-ai/references/tool-workflows.md#灵感值不足后的恢复)保留原提示词、规格及参考图用途，等待用户明确继续。
- 响应丢失：按共享任务生命周期恢复或报告未知，不得盲目重放生成调用。
- 提供方失败：报告提供方消息并保留各项 ID；不要自动重新提交。
