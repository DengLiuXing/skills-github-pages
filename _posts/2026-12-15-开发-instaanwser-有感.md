---
title: "开发 instaanwser 有感"
date: 2026-12-15
categories: [开发笔记]
---

其实主要功能很快就可以搭建起来,但是还是会花很多时间在前端上面下功夫, 因为我有的时候太执着于自己的交互设计了, 不过, 能搭建出自己喜欢的工具也缺失很有成就感啊

# 拍立答（quick_answer）：从产品定位到具体设计

## 一句话定位

**把“拍图提问”压缩到相机里：选好一套提示词后，连续拍、立刻发、异步收答案，全程不离开取景画面。** 目标用户是一次性有几十、上百张图要处理的场景（作业、文档、代码截图），核心诉求不是单张识别质量，而是**批量吞吐 + 零等待节奏**。

---

## 五个关键理念与对应设计

### 1. 提示词在任务开始时固定

**理念**：批量场景里，决策成本要降到一次。

- 新建任务弹层 [new_session_sheet.dart](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/new_session_sheet.dart) 选定提示词后生成一个 `PromptChoice(taskId, taskName, prompt)`，`SessionStore.beginSession` 把它固化进 `Session`。
- 相机页顶部只展示不可点击的「`xxx任务 · 提示词已锁定`」徽标 [camera_page.dart:639-673](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L639-L673)，相机界面内**没有**任何提示词切换控件。
- 提示词任务本身可在「设置 → 任务提示词」增删改，并在弹层里横向卡片快选；预览区限定高度内可滚动 [new_session_sheet.dart:149-190](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/new_session_sheet.dart#L149-L190)，方便确认长提示词再开拍。
- 好处：每张照片的请求上下文完全一致，结果可比；相机界面只保留拍摄动作。

### 2. 拍照与识别彻底解耦——拍摄零等待

**理念**：快门按下即结束，网络和模型耗时绝不阻塞下一次拍摄。

- `_capture()` 只做 `takePicture()` → 读字节 → 删临时文件，随后把处理任务追加到 `_processingChain`，**不 await** 识别结果 [camera_page.dart:270-307](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L270-L307)。
- `_processingChain` 是一个 `Future` 串行链，保证高频率连点时图片压缩/落盘按点击顺序执行、不乱序（Flutter UI 线程也不会被解码拖住）。
- 压缩在 isolate 中完成：`compute(processCaptureTask, ...)` [camera_page.dart:328-331](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L328-L331)；`image_processor.dart` 做方向矫正、按取景框裁剪、最长边 1280/质量 85 的上传图 + 最长边 320/质量 72 的缩略图 [image_processor.dart:58-112](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/image_processor.dart#L58-L112)。
- 只有识别请求本身是异步的：`vision.enqueue(...)` 返回即忘 [camera_page.dart:334-339](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L334-L339)。

### 3. 并发队列 + 乱序完成 + 流式输出

**理念**：吞吐来自“同时多发”，速度感来自“看得见的进展”。

- `VisionService` 是全局队列，**最多 4 个并发请求**，`_pump()` 在任一请求结束 `finally` 中补位 [vision_service.dart:54-78](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/vision_service.dart#L54-L78)；每个 `_VisionJob` 自带 `session/shot/prompt/channel`，彼此独立，因此**后拍的图可以先出答案**。
- 请求采用 SSE 流式：`buildVisionRequest` 固定 `'stream': true` [vision_api.dart:54](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/vision_api.dart#L54)，`VisionApi.ask` 的 `onDelta` 回调把每个增量交给 `store.appendShotAnswer` [vision_service.dart:64-69](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/vision_service.dart#L64-L69)，模型还没答完，界面已经在打字。
- 答案卡片在流式阶段自动跟随滚动到底 [camera_page.dart:1095-1129](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L1095-L1129)，用户不用手动追着文字滚。
- 每个 Shot 独立状态机 `pending → done / error`，错误只影响当张卡片，不会中断队列。

### 4. 相机是主舞台，答案抽屉不打断拍摄

**理念**：批量场景中，取景画面和快门必须始终可达，答案属于“旁侧信息”。

- 全屏 `CameraPreview` + 取景框 + 圆形快门是一等公民；抽屉从上方滑入，`bottomReserved = 158 + 安全区` 给快门留位 [camera_page.dart:470-474](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L470-L474)。
- 收起状态只露出一条「拍摄记录」底栏和 `done/total` 进度胶囊 [camera_page.dart:799-868](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L799-L868)——**不用翻页就能看到队列消化进度**。
- 抽屉展开时显示「继续拍照」按钮 [camera_page.dart:581-605](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L581-L605)，点它或按快门都会先收回抽屉。
- 抽屉内是 `PageView`：按拍摄时间从旧到新排列，左右滑动看每张的答案，支持代码块横向手势透传 [camera_page.dart:772-796](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/pages/camera_page.dart#L772-L796)。
- 「拍完自动展开结果抽屉」是**可关闭设置** [settings_page]，批量连拍时可以关掉自动弹出，蓄满再统一复盘。
- 抽屉已展开时，新答案只更新对应卡片，不会强制跳转打断查看当前那张。

### 5. 结果可靠落盘，离场不丢请求

**理念**：批量任务通常很长，过程中的应用切后台、退出相机、强杀都不能毁掉已有成果。

- `SessionStore` 用 `ChangeNotifier` 管理会话列表；每个 session 一个目录：`session.json` + `<shotId>.jpg` 缩略图 [session_store.dart:66-80](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/session_store.dart#L66-L80)。
- 保存按 session **串行队列**，主文件用「写临时文件 → 删旧 → rename」原子替换 [session_store.dart:186-217](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/session_store.dart#L186-L217)，避免并发写入损坏。
- 原图不落盘；只存上传压缩图和缩略图，控制磁盘占用。
- 答案到达时写入 `shot` 并 `notifyListeners()`，即使此时用户已离开相机页，数据仍写回对应历史任务；重启时仍为 `pending` 的 shot 统一标为「应用已关闭，识别中断」 [session_store.dart:149-184](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/session_store.dart#L149-L184)。
- 删除历史用 `_deletedSessionIds` 拦住晚到的写入/保存，避免竞态复活已删会话 [session_store.dart:112-133](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/session_store.dart#L112-L133)。

---

## 支撑理念的配套设计

| 设计 | 作用 |
|---|---|
| 多 OpenAI 兼容渠道、可切换、可不填 API Key、可设 reasoning_effort | 自由选择更快/更省/更强的模型服务，批量执行时按需切换；本地端点也能接 [vision_api.dart:34-38](C:/Users/Acer/daily/coding/andorid/quick-anwser/lib/vision_api.dart#L34-L38) |
| 首页历史列表 + 多选批量删除 + 会话详情页 + 单张详情 | 批量任务结束后高效清理/回看 |
| API 请求日志页（耗时、推理长度、token 信息） | 观测每个请求，定位慢请求/失败请求 |
| `_SectionLabel`、卡片、图标底色等 Design Token `theme.dart` | 视觉一致、轻量，无重型状态管理依赖 |
| 构造器注入 `SessionStore / ChannelStore / VisionService / SettingsStore` | 测试可替换 fake；40 个单测覆盖压缩、 SSE、并发、持久化、UI |
| `IndexedStack`/路由页面分层 | 相机页专注拍摄，设置/历史页承担低频操作 |

---

## 总结

这个项目的“快”，不是某一处优化，而是一条完整设计链：

> **一次决定（锁提示词）→ 零等待输入（拍照即入列，isolate 压缩）→ 高吞吐并发（4 并发、乱序完成、SSE 流式）→ 不离开取景的反馈（抽屉 + 进度胶囊 + 可关自动展开）→ 不怕中断的存储（缩略图即存、串行原子写、离场不丢请求）**

所有细节都指向同一个产品判断：**批量识图的瓶颈是用户启动下一次拍摄的间隔；只要绷住这条主航道上的每一步，答案处理就可以放心地异步、并行、放到旁侧抽屉里。**
