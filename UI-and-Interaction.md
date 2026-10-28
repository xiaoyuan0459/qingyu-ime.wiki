# 界面与交互

> 核对日期：2026-10-28
> 适用范围：键盘、辅助面板、设置、编辑器、首启向导，以及后续新增功能共同遵守的交互语义。**规范覆盖 ≠ 已实现 ≠ 已真机验收**，三者分开记。

## 轻便的定义

轻便不是把字缩小、按钮做窄，而是：输入路径短、层级清楚、状态变化可理解、低频能力按需展开，渲染与加载只做当前界面需要的工作。能力可以全，负担要靠组织和反馈减掉。

## 视觉语言

- 键盘：安静的底色、清楚的键面、常规字重；主字清晰、次符号弱化；强调色只给当前状态和主要动作。
- 设置：Material 明暗色 + 同一套列表层级；平铺入口、页内分组、细分隔。
- 图标：简洁线形、相近光学分量、配稳定文案；不同形状不强行拉成同宽同高；新工具优先复用现有矢量和控件。
- 层级顺序固定：页面标题 → 功能名 → 当前值或摘要 → 辅助说明。摘要只描述该页真实能力。
- 状态四态齐全：普通 / 按下 / 选中 / 禁用，开关状态能被无障碍读出。
- 跳转用箭头，立即生效的偏好用开关，连续调整显示当前值；导入、清空、恢复这类动作要说明影响范围。
- 工具列数按可用宽度、真实文案和 sp 字号计算；窄屏与大字体时减列、换行、可滚动，不省略到无法辨认。
- 48 dp 是最小命中基准；键盘字母键保留既有真实触摸矩形。

## 操作语义

| 行为 | 约束 |
| --- | --- |
| 进入面板 | 面板不设标题，进入即内容；返回与收起竖排在右侧，位置稳定；面板整块接管候选区与键盘区，保持输入窗口占位 |
| 返回 / 收起 | 返回回到上一层或语言键盘，保留该保留的组合、光标与滚动状态；收起只关闭输入窗口 |
| 开关 | 点一次即生效并刷新可见状态，不另设「保存」；同一开关从工具箱、设置、键盘进入时语义一致 |
| 编辑 | 有「保存 / 取消」的流程先编辑草稿；保存成功才提交，取消与返回保留原配置；恢复默认先作用于草稿，保存失败保留内容并允许重试 |
| 数值调整 | 调整时显示当前值并给预览；触感与声音在合适事件预览，连续滑动或退格不连续震动 |
| 长按 / 手势 | 与普通点击语义区分；取消触摸、隐藏窗口、切输入框时结束气泡、重复操作与过期回调 |
| 宿主变化 | 密码、禁止学习、电话、数字、邮箱按编辑框语义适配；外观统一不能替代状态正确性 |
| 耗时操作 | 当前界面显示加载，阻止重复触发；成功说明结果，失败给持续可见的原因与重试 / 返回，不能只靠一闪而过的提示 |
| 空 / 不可用 | 空态解释如何添加或继续；缺能力 / 权限时说明下一步；禁用操作不可触发，无障碍暴露相同状态 |
| 数据操作 | 备份与词库包分别命名；恢复先说明覆盖范围和重启要求，失败保留原数据 |

## 动效

- 键盘与面板之间**原地直接切换**，不加位移；设置页不透明横移 220 ms。
- 快速操作要取消旧动画并收敛到最终状态；系统关闭动画时直接切换。
- 少用全屏淡入、多层缩放、重复弹跳、持续装饰动画。
- 真实触感、声音与跟手程度只能真机验收。

## 功能族与落点

| 功能族 | 主要实现 |
| --- | --- |
| 九宫格 / 全键 / 双拼 / 17 键 / 笔画 / 英文 | `InputModeSwitcher`、`TextKeyboard`、`SettingsContainer` |
| 候选、前缀、起笔与单字筛选 | `CandidatesContainer`、`CandidatePanelState` |
| 联想、常用语候选、日期时间、英文空格、成对符号 | `AppPrefs.Input`、候选 / 符号链路 |
| 数字、电话、邮箱、URL、密码 | `EditorContext`、`InputView`、布局加载 |
| 符号 / Emoji / 颜文字 / 花样字 | `SymbolContainer`、`FlowerTypeface` |
| 剪贴板、常用语 | `ClipBoardContainer`、`ClipboardSplitPanel`、`ImeDataRepository` |
| 文本编辑、空格移光标 | `TextEditContainer`、`TextInputManager` |
| 工具箱与键盘选择 | `SettingsContainer`、`ToolboxFragment` |
| 工具栏自定义与排序 | `ToolbarCustomization`、`MenuAdapter` |
| 键盘调节、单手、悬浮 | `BaseContainer`、`InputView`、`EnvironmentSingleton` |
| 字体、次符号、双拼提示、数字行 | 键盘 / 主题偏好、`KeyboardPreviewView` |
| 主题、自定义主题、背景裁剪、深色 | `ThemeFragment`、`ThemeListFragment`、`CustomThemeActivity` |
| 手写与手写设置 | `HandwritingPreviewView`、手写容器 |
| 语音与麦克风权限 | `VoiceContainer`、`OnDeviceVoiceInput` |
| 词库包、用户备份与恢复 | `DataSettingsFragment`、`RimePackManager`、`UserDataManager` |
| 侧栏符号与短语编辑 | `SidebarSymbolFragment`、`PrefixSettingsFragment` |
| 按键声音、触感、长按与气泡 | `InputFeedbacks`、`BaseKeyboardView` |
| 首启、系统选择、权限 | `SetupActivity`、`SetupFragment`、`VoicePermissionActivity` |
| 设置首页、其他、反馈、关于、许可正文 | `ImeSettingsFragment`、`OtherSettingsFragment`、`AboutFragment`、`LegalDocumentFragment` |
| 无障碍、横竖屏、大字体、服务重启 | `KeyboardAccessibilityHelper`、视图与生命周期 |

## 已验证 / 未验证

**已实现并跑过**：候选栏形态、工具箱、剪贴板（含长按菜单、拆分选词、右上角清空）、符号 / 表情面板、设置分组、工具栏草稿与真实保存 / 取消 / 失败重试、手写设置页结构。

**规范覆盖但未逐项验收**：键盘调节的退出策略、候选空结果与继续查找、自定义主题的全部编辑 / 图片取消分支、其余耗时操作的持续失败重试、真实 TalkBack、厂商宿主、物理反馈与性能。跟踪编号 [DEBT-UX-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)。

## 与参考输入法的边界

参考对象是魅族版搜狗输入法 10.32.39.202412161509，只观察**行为与几何**并提炼成轻语自己的约束。参考截图、代码、模型、皮肤与词库都不进仓库、不进发行包。轻语保留自己的品牌色、Rime 候选语义、实际支持的方案与用户自定义能力，让它们共享同一套设计语言。

「没观察到的能力」不推断为「对方没有」；「规范里写了」也不等于「轻语已经做好」。

## 相关

- [Feature-Coverage](Feature-Coverage) — 58 项功能对照与验证状态
- [Input-Pipeline](Input-Pipeline) — 按键与候选的行为细节
- [Testing](Testing) — 设备验收与证据格式
