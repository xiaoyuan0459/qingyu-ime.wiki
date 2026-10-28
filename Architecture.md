# 架构

> 核对日期：2026-10-28（对应 `master` 提交「隐私清单与 native 契约对齐自训练手写模型」）
> 适用范围：Android 输入法进程内的模块划分、依赖方向、引擎边界与数据落点。不含构建流水线细节（见 [Build](Build)）。

## 一句话

应用壳只负责打包与入口；输入法服务、键盘视图、输入编排、数据与引擎都在 `imesdk`；原生层只做 JNI 桥接、笔迹预处理和 librime 会话，不做业务判断。

## 模块边界

| 模块 | 职责 | 不该出现的东西 |
| --- | --- | --- |
| `app` | `AndroidManifest.xml`、输入法服务声明、打包 / 签名 / ABI 配置、debug 自检入口 | 输入逻辑、候选排序、持久化 |
| `imesdk` | `ImeService`、键盘与面板 UI、输入编排、词库包管理、数据库、原生引擎绑定 | 与具体发行渠道相关的配置 |

依赖单向：`app → imesdk`。`imesdk` 不反向引用 `app`，也不作为独立 SDK 对外发布。

## 包职责

`imesdk/src/main/java/com/qingyu/` 下分两块：

| 包 | 内容 |
| --- | --- |
| `inputmethod/` | 输入编排与引擎绑定：`core/`（`Kernel`、`RimeSession`、`EngineTypes`、`HanText`）、`RimeEngine`、`AssociatePredictor`、`FuzzySpellingGate`、`SpellingCorrectionGate`、纯 Kotlin 的拼音 / 双拼 / 九键工具 |
| `imemodule/` | 输入法外壳：`service/`（`ImeService`、`EditorContext`、`DecodingInfo`、`ClipboardHelper`）、`keyboard/`（`InputView` 与四类容器）、`view/`、`ui/`（设置与向导）、`prefs/`、`database/`、`data/`（词库包、主题、剪贴板、备份）、`manager/`、`voice/`、`libs/`（移植的 cropper / expression / recyclerview） |

`com/qingyu/handwritten/runtime/` 是手写推理的 Kotlin 侧封装，对应 native 的 `qingyu_hw_jni.cc`。

约束：领域逻辑不进 `app`；`imemodule` 不直接持有 librime 句柄；`inputmethod/core` 不引用 Android View。

## 运行时组件关系

```
系统输入连接
   │  onStartInput / onStartInputView / onUpdateSelection
   ▼
ImeService ──────────────► EditorContext（编辑框语义：类型、标志、包名）
   │                          │
   │  持有                      ▼
   ▼                     InputView（键盘视图、状态机、四类容器）
InputConnection                 │
                                ├─► RimeEngine ──► Kernel ──► RimeSession ──JNI──► librime
                                │        │                        │
                                │        └─► AssociatePredictor   └─► assets/rime/build/*.yaml
                                │            （独立联想会话）
                                ├─► HWEngine / HandwritingKeyboard ──JNI──► ncnn（懒加载）
                                ├─► ClipboardHelper ──► Room(ime_db)
                                └─► VoiceContainer ──► Vosk / 系统端侧识别
```

- `ImeService` 是唯一实现 `InputMethodService` 的类，负责输入连接、生命周期、语音权限申请与崩溃兜底。
- `InputView` 是所有键盘形态的共同宿主：切换方案、展开面板、单手 / 悬浮、候选栏刷新都在这一层收敛。
- `Kernel` / `RimeEngine` 是编排层：把「按键」「候选」「上屏」「方案 / 选项」翻译成 `RimeSession` 调用，并处理候选过滤与联想装配。
- `RimeSession` 是**唯一** native 通道（Kotlin `object`），`start()` 幂等，`stop()` 释放。

## 原生层契约

原生侧共 5 个文件、约 1,440 行 C/C++：

| 文件 | 职责 |
| --- | --- |
| `qingyu_rime/jni.cc` | 14 个 `native*` 导出符号、数据类按构造签名填充、词库部署 |
| `qingyu_rime/association.cc` | 独立联想会话（后台前缀探测） |
| `qingyu_rime/stroke_lookup.cc` | 只读笔画反查（`ReverseDb` 局部映射，不持会话锁） |
| `qingyu_rime/probe.cc` | 调试探针（`qingyu_probe`），仅验证用 |
| `qingyu_hw_jni.cc` + `preprocess.c` | 手写笔迹预处理与 ncnn 推理入口 |

两条硬约束：

1. Kotlin 侧数据类字段全是 `val`（JVM `final`），JNI 只能走**全参构造函数** `NewObject`，签名必须与字段声明顺序一致；改字段就要同步改 `jni.cc`。
2. native 返回的 `char*` 可能是 null，而 Kotlin 字段非空，`jni.cc` 统一用 `MakeString()` 把 null 转空串，避免 `checkNotNullParameter` 抛异常。

详细字段表与历史差异见仓库内 [自研 native 层接口契约](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/imesdk/docs/自研native层接口契约.md)。

## 引擎与上游的边界

- librime 1.11.2 以**固定提交 + 递归子模块**获取，自行编译；不维护 fork 分支。
- 唯一的引擎行为改动是「相邻键纠错切分权重」，以补丁脚本 `tools/patch-librime-correction-type.py` 在 CMake 编译前重放，见 [ADR 0007](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0007-纠错切分权重.md)。升级 librime 必须重放补丁并重跑差分用例。
- 配置与编译产物同处 `assets/rime/build/`：librime 的 `DeployedConfigResourceProvider` 只从 `build/` 找 `.yaml`，所以方案定义必须和 `.bin` 放在一起。这些配置是从旧闭源库内嵌的 `.rodata` 中还原的精简配方，**不是** rime 官方配方，改动等于改输入行为。

## 数据落点

| 数据 | 位置 | 备注 |
| --- | --- | --- |
| 内置词库包 | `assets/rime-base.zip` | 首次启动解包到 `filesDir/rime-data/packs/` |
| 当前 / 上一版词库 | `filesDir/rime-data/packs/<id>/` | 保留一层回滚 |
| Rime 用户词库 | `filesDir/rime-data/user/` | 自学习词频 |
| 剪贴板 / 常用语 / 最近符号 | Room `ime_db` | 用户输入内容，敏感 |
| 设置 | SharedPreferences（设备加密存储） | 含剪贴板联想原文 |
| 崩溃日志 | `filesDir/crash_logs/` | 仅本机，不上传 |
| 导出包 | 用户主动触发的一次性 zip | 全量设置 + 数据库 + 用户词库 |

字段级清单与权限证据见 [Data-and-Privacy](Data-and-Privacy)。

## 线程与生命周期

- 主线程只做视图与输入状态；数据库初始化、DAO 访问、词库解包与编译都在后台有序执行，键盘读隔离快照。
- JNI 调用由 `RimeSession` 内部互斥；联想探测每次单独取锁，允许输入请求插入。
- 手写模型懒加载（双检锁 + `@Volatile`），`onTrimMemory(TRIM_MEMORY_UI_HIDDEN)` 与 `onDestroy` 释放；Rime 引擎与用户词库不参与回收（停止引擎会让下次输入卡顿，且触及用户数据）。
- 异步结果应用前校验请求序号、输入状态与引擎代次；切输入框、按键、切键盘、收起窗口都会让旧结果失效。

## 失败路径

| 场景 | 行为 |
| --- | --- |
| 词库包校验失败 / 安装中断 | 保留上一版本，回滚后仍可输入 |
| 引擎会话建不起来 | `nativeStart` 返回 false，上层提示并保留基础键盘 |
| 手写模型缺失 | 手写键盘给出不可用状态，不影响其他方案 |
| 语音模型缺失 | 提示下载，不采集音频；未启用时回退系统端侧识别 |
| 数据库写入失败 | 事务回滚，界面保留原记录与草稿 |
| 输入连接未建立 | `finishComposingText()` 空安全直接返回（修过冷启动 NPE） |

## 扩展点

- **新增输入方案**：改 `assets/rime/build/*.schema.yaml` 与 `default.yaml` 的 `schema_list`，重编词库包；键表在 `KeyboardLoaderUtil` 注册。
- **新增语言 / 布局**：只动 `imemodule/keyboard/` 与布局资源，不碰引擎。
- **新增手写模型**：替换 `assets/handwriting/<id>/` 四件套（`model.ncnn.param` / `.bin`、`charset.json`、`model-manifest.json`），保持输入 64×64 单通道与类别顺序。
- **换词库上游**：`tools/build-rime-pack.py --upstream {ice,frost}`，方案 id 不变。

## 相关

- [Input-Pipeline](Input-Pipeline) — 按键到上屏的完整状态流
- [Build](Build) — 原生依赖、CMake 与词库包构建
- [Data-and-Privacy](Data-and-Privacy) — 数据结构与权限边界
- [ADR 索引](https://github.com/xiaoyuan0459/qingyu-ime/tree/master/docs/adr)
