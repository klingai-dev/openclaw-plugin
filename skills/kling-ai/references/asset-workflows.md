# 主体库、动作库与素材上传

以实时工具和模型定义为准，素材管理与生成分开授权。

## Element 主体库

- 浏览使用 `element_list`，展示真实 ID 和名称；名称歧义时让用户选择。复用或更新前调用 `element_get`，不能猜 ID 或资源类型；同一会话内复用已获取的 `element_get` 结果，不重复查询同一主体。
- 仅用户明确要求保存可复用主体时调用 `element_create`；普通参考图生成不自动建主体。收集名称、描述、标签及完整资源，按[MCP 契约](mcp-contract.md)验证。
- 更新前读取完整对象，将指定变更合并到 `name`、`description`、`resource`、`tags`，保留未修改字段及图片封面。`secondary[]` 是整体替换，保留未改副图并遵守实时数量限制。
- 不静默转换图片/视频主体。若改封面需删除重建，先解释 ID 会变并获明确授权；删除仅在用户明确指定主体后进行。

## 生成中使用主体

1. 已知 ID 先 `element_get`；仅有名称则先列表、消歧再读取。
2. 检查账号可访问及资源真实类型，不能用视频封面冒充视频或图片主体。
3. 所选模型须声明该资源类型和绑定参数，包括全能参考；按[模型参数](model-parameters.md)检查 `elementSupport` 和条件总上限。
4. 使用真实 ID 和该模型的提示词/结构化绑定语法。只有模型明确声明 `<<<ELEMENT_ID>>>` 和 `elements` JSON 数组字符串时，才采用该格式，不沿用其他模型字段。
5. Element 不能代替必填 `image_1`、`first_image` 或动作控制的主体 `image`。
6. 按[图片 Skill](../../kling-ai-generate-image/SKILL.md)或[视频 Skill](../../kling-ai-generate-video/SKILL.md)完成生成确认及单次提交。

## 动作库

- 使用 `motion_library_list` 展示真实名称、ID、时长和音频信息；毫秒除以 1000 可显示秒。空列表不编造动作。
- 名称歧义时让用户选择。浏览动作库不调用 `motion_control`；未暴露的动作创建、更新、删除能力不臆造，也不用 Element 工具管理动作。
- 动作控制要求主体 `image`；来源只能是 `motionId` 或 `video` 之一，不能同时传入，预览 URL 不能作 ID。
- 调用 `who_am_i` 并按所选模型定义设置 `motionDirection`、`resolution`、`keepOriginalSound`。`image_direction` 遵守实时来源时长约束，不把动作时长传入未声明的 `duration`。

## 音色库与个人音色

- 调用任何 `voice_*` 工具、在 `voice_create` 前上传本地文件，或在 `omni_ref_video` 中绑定 `VOICE_ID` 之前，必须先检查实时 `tools/list` 与 `who_am_i`。若工具不存在、`who_am_i` 未返回对应模型/槽位，或服务端返回灰度/白名单/权限拒绝，直接向用户说明该功能正在灰度放量、当前账号暂未开放并停止（不要重新登录、不要切换站点/渠道、不要重试，也不要调用 `feedback`）。
- 通过 `voice_list` 查个人音色 `userVoices` 与官方音色 `ttsVoices`，展示返回的名称、ID 和需要的试听信息。交互界面可用时交由界面选取。同名时请用户指定具体音色。官方音色只读。
- 用户明确要求新建个人音色时，先确认实时 `tools/list` 中存在 `voice_create`，再采用清晰的单人音频或视频，按当前工具声明核验时长、大小和名称限制。本地文件先按下方上传流程取得媒体 URL，再调用 `voice_create`（`url` 和可选的 `name`）。
- 用户要求改名时，用 `voice_update` 传入选定个人音色的 `id` 和新名称。删除前确认目标音色，再调用 `voice_delete`。
- 生成时先确认实时 `tools/list` 与 `who_am_i` 声明该槽位的 `allowedInputTypes` 包含 `VOICE_ID`，再绑定 `{name, inputType: "VOICE_ID", voiceId}`。全能参考视频的同一音频槽位若同时支持 `URL` 与 `VOICE_ID`，二选一，两者均计入音频和总参考数量上限。文生音频与音频编辑的槽位命名不同，见[音频 Skill](../../kling-ai-generate-audio/SKILL.md)。

## 上传

- 优先使用对话附件中模型接受的引用。实时工具接受公开 URL 时直接使用，无需下载；历史生成结果复用前通过原 `generationId` 刷新，不复用旧签名 URL。
- 无可用引用且暴露 `file_upload` 时，以真实文件名、MIME、字节大小和同一 `taskTraceId` 获取票据，本地路径不能充当远端 URL。
- 按返回契约完成第二步上传：multipart 表单包含 `ticket` 和二进制 `file`。票据不等于上传成功，服务确认后才使用媒体 URL。
- 优先让宿主直接绑定上传成功响应中的 `data.url` 或实时响应声明的等价字段。手动填写时逐字复制完整 URL，保留路径、查询参数顺序、大小写和转义，包括 `x-kcdn-pid`、`pkey`、`cacheKey`。勿使用聊天预览、截断链接或上传地址，也勿解码、重编码或拼接。能读取待提交参数时，逐字比对 `inputs[].url` 和响应原值；取不到原值时按[上传排查](troubleshooting.md#上传或素材引用失败)停止准备依赖该素材的提交。
- 票据单次使用并按 `expireAt` 过期；不显示或记录票据、签名上传 URL 或凭据。
- 宿主不能读取文件或工具不支持上传时，说明限制并要求可用附件，不提交依赖缺失素材的生成或主体写入，不循环请求票据。
