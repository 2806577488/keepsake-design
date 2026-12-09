# 交互说明 v3.14：对话页「+」里的叙事态开关（2026-12-10）

对应 `SPEC.md` §4.6.1；验收见 `docs/CHECKLIST.md` §34。工程实现：keepsake 0.4.57
（`lib/features/chat/chat_screen.dart` 的 `_showAttachMenu` / `_setNarrative`）。

## 背景

文游（角色扮演）之前只有设置页的**全局**开关和底层 `StorySessionMeta.setNarrative`，
对话页没有入口：用户没法把某一个会话切到叙事态。入口不放顶栏、不新开按钮，
按用户要求放进输入栏左侧「+」的底部菜单。

## 结构

「+」弹层沿用 §4.6 外壳（`r-sheet` 上两角、抓手 36×4、内距 20、遮罩 50%），
行高 64，图标 `primary`，标题 16 / 副标题 13 `onV`：

| 顺序 | 行 | 副标题 |
|---|---|---|
| 1 | 图片 | 拍照，或从相册选择 |
| 2 | 文件 | 从常用文件目录里选文档、压缩包、音频等 |
| 3 | 叙事态（文游） | 三态见下 |

## 叙事态行的三态

| 状态 | 行外观 | 副标题 | 交互 |
|---|---|---|---|
| 插件关闭（默认） | 图标/文字 `onSurfaceVariant` 40%，`Switch` disabled | 先在 设置 → 文游 打开「文游模式」 | 点击无反应 |
| 已开启 · 普通聊天 | 正常 | 当前：普通聊天 · 打开后本会话按剧情回复 | 点整行或 `Switch` → 开 |
| 已开启 · 叙事态 | 正常，`Switch` 选中（`sel-bar`） | 当前：叙事态 · 按角色口吻回复，记忆只读不写 | 点整行或 `Switch` → 关 |

## 行为

1. 切换后立即收起弹层；
2. 顶部 toast（§4.9）：`已切到叙事态（文游）` / `已切回普通聊天`；
   插件关闭时点击/切换提示 `文游未开启：先在 设置 → 文游 打开「文游模式」`；
3. 只写 `story.json` 的 `sessions` 镜像 + `wy_events` 的 `narrative-state` 事件，
   **不碰 brain**（不建角色卡、不写事实/情绪）；
4. 切换只影响当前会话；关闭文游插件后所有会话回到普通聊天（零副作用）。

## 工程映射

- `chat_screen.dart`：`_showAttachMenu`（第三行）、`_setNarrative`（调用
  `StorySessionMeta.setNarrative`）、`storyStoreProvider` 读取；
- 测试：`test/story_narrative_toggle_test.dart`（开关往返、插件关闭不落文件）；
- 参考稿：`reference/full-chat.html` 的「聊天 · 「+」菜单」场景。
