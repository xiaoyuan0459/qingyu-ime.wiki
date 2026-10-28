# 轻语输入法 · 技术文档

轻语是一个**本地优先的 Android 中文输入法**：Kotlin 写界面与输入编排，自编译 librime 1.11.2 做拼音 / 双拼 / 笔画引擎，自训练 ncnn 模型做手写识别，全部离线运行。

- 当前版本：`0.1.0-dev`（Pre-Alpha）
- 许可证：GPL-3.0-only
- 源码：[xiaoyuan0459/qingyu-ime](https://github.com/xiaoyuan0459/qingyu-ime)
- 状态口径：功能链路已在模拟器跑通；arm64 真机与厂商 ROM 覆盖、release 发行材料仍是阻断项

本 wiki 只写**可核对的事实**：每条结论都对应仓库里的源码、构建产物或一次实测，并注明测在什么设备、什么包、什么日期上。没有验证过的能力会写成「未验证」，不写成「已完成」。

## 从这里开始

| 想了解 | 页面 | 你会看到 |
| --- | --- | --- |
| 整体怎么搭的 | [Architecture](Architecture) | 模块边界、包职责、依赖方向、关键类与 native 契约 |
| 一次按键发生了什么 | [Input-Pipeline](Input-Pipeline) | 按键 → 引擎 → 候选 → 上屏的状态、线程、取消与降级 |
| 怎么编译出来 | [Build](Build) | 工具链矩阵、原生依赖、CMake 坑、词库包、签名、CI |
| 快不快、占多少内存 | [Performance](Performance) | 每键耗时、帧耗时、PSS 构成、优化清单与未解决大头 |
| 数据去哪了 | [Data-and-Privacy](Data-and-Privacy) | 权限、落盘清单、剪贴板、语音、手写、备份事务 |
| 手写模型怎么来的 | [Handwriting](Handwriting) | 合成语料、27,664 类闭集模型、量化、精度与已知缺陷 |
| 界面与交互遵循什么 | [UI-and-Interaction](UI-and-Interaction) | 层级、状态、返回、编辑、反馈的统一语义 |
| 功能做到哪一步 | [Feature-Coverage](Feature-Coverage) | 58 项对照口径、已验证项、未验证项 |
| 怎么验证改动 | [Testing](Testing) | 自动化命令、15 段引擎自检、设备场景、证据格式 |
| 什么时候能发版 | [Release](Release) | 发行验收清单、签名、许可材料、阻断项 |

## 五分钟了解这个项目

**分层**：`app` 只有壳（Manifest、打包、签名），所有输入法逻辑在 `imesdk`。依赖单向，`app → imesdk`。

**输入链路**：`ImeService` 接系统输入连接 → `InputView` 管键盘视图与状态 → `Kernel` / `RimeEngine` 编排引擎 → `RimeSession`（Kotlin `object`）→ JNI → librime。原生侧只有约 1,280 行 C/C++，不做业务判断。

**词库**：`rime-base.zip`（36 MB，雾凇拼音固定 revision）随包分发，首次启动解包到私有目录；导入第三方 Rime 包前做清单、路径、大小、SHA-256 校验，原子切换，失败回滚上一版本。

**手写**：64×64 单通道输入、27,664 类闭集分类、int8 8.4 MB，ncnn 推理；训练语料只用 8 款 OFL 字体合成，不含 CASIA 派生数据。模型懒加载，`onTrimMemory` 时释放。

**性能**：模拟器 debug 包上每键 10.2 ms、稳定态 PSS ≈100 MB；占用大头是词库 mmap 与 librime 内部结构，不是 UI。

**AI 参与**：实现阶段以 AI 编程助手为主力编码工具，维护者负责产品定义、架构取舍、交互设计、代码评审与真机验收；每个提交都经人工复核。

## 数字速查

| 项 | 值 | 出处 |
| --- | --- | --- |
| Kotlin | 307 文件 / 约 38,400 行 | `imesdk/src`、`app/src` |
| Java（移植的 UI 库） | 22 文件 | 同上 |
| C/C++ | 约 1,280 行 | `imesdk/src/main/cpp` |
| 手写模型 | 27,664 类 / int8 8.4 MB | `assets/handwriting/qingyu-hw-image-v1/` |
| 内置词库包 | 36 MB（解包约 83 MB） | `assets/rime-base.zip` |
| debug APK | 74 MB（双 ABI） | `app/build/outputs/apk/offline/debug/` |
| 引擎自检 | 15 段 | `EngineSelfCheckActivity` |

## 维护约定

- 页面标题与仓库里的链接保持一致：`Architecture`、`Input-Pipeline`、`Build`、`Performance`、`Data-and-Privacy`、`Handwriting`、`UI-and-Interaction`、`Feature-Coverage`、`Testing`、`Release`。
- 改了输入语义、数据格式、性能基线或许可材料时，同步改对应页面，并在页面顶部更新「核对日期」。
- 单次测试截图、设备日志、参考 APK 与个人笔记不进 wiki；需要时在 issue / PR 里附脱敏证据。
- 架构取舍写进仓库的 [ADR](https://github.com/xiaoyuan0459/qingyu-ime/tree/master/docs/adr)，待办写进 [技术债清单](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)；wiki 负责解释「现在是什么样、为什么这样、怎么验证」。
