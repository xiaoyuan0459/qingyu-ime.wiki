# 数据与隐私

> 核对日期：2026-10-28（初始审计 2026-09-20，权限与构建配置 2026-10-07 复核，手写模型 2026-10-26 对齐）
> 仓库内的权威清单：[imesdk/docs/隐私与数据清单.md](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/imesdk/docs/隐私与数据清单.md)。本页是面向读者的摘要，字段级证据以该文件为准。

## 结论

- **核心输入链路不联网**：没有云输入、账号、同步、广告、统计 SDK、崩溃上报。崩溃日志只写本机文件。
- Manifest 共 5 条权限：`VIBRATE`、`RECORD_AUDIO`、`POST_NOTIFICATIONS`、`INTERNET`、`ACCESS_NETWORK_STATE`。后两条只服务于用户主动开启的功能。
- 不申请存储、相册、通讯录、通话记录、位置、电话。选图走 SAF，拍照委托系统相机。
- 收集内容最多的一项是**剪贴板历史**，默认开启，保留最近 50 条，可关闭、可一键清空。

## 权限逐条

| 权限 | 用途 | 证据 |
| --- | --- | --- |
| `VIBRATE` | 按键触感；自定义三档按设备能力选择原语 / 短包络 / 可控振幅 / 短时长 | `prefs/InputFeedbacks.kt` |
| `RECORD_AUDIO` | 仅语音输入，首次长按空格时申请，未授予直接退出 | `service/ImeService.kt`、`ui/activity/VoicePermissionActivity.kt` |
| `POST_NOTIFICATIONS` | 首启向导未完成时的提醒；Android 13+ 未授权则跳过 | `AndroidManifest.xml`、`ui/setup/SetupActivity.kt` |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 下载 Vosk 离线语音小模型；在构建者配置了上传地址且用户明确同意后上传手写样本 | `voice/OfflineVoiceModel.kt`、`inputmethod/HandwritingUploadScheduler.kt` |

`<queries>` 只有三条可见性查询：是否有（离线）语音识别服务、`GET_CONTENT`、`IMAGE_CAPTURE`。

## 落盘清单

| 数据 | 位置 | 含用户输入内容 |
| --- | --- | --- |
| 剪贴板历史 | Room `ime_db` | **是** |
| 常用语 / 最近符号 | Room `ime_db` | 是 |
| Rime 用户词库（自学习词频） | `filesDir/rime-data/user` | 是 |
| 词库 pack 解包与编译产物 | `filesDir/rime-data/packs/...` | 否 |
| 引擎日志 | `filesDir/rime-log` | 可能含调试信息 |
| 崩溃日志 | `filesDir/crash_logs/crash-*.log` | 堆栈 + 设备信息，仅本机 |
| 设置 | SharedPreferences（设备加密存储） | 含剪贴板联想原文 |
| 自定义主题图片与裁剪缓存 | `getExternalFilesDir(null)/theme`、`cacheDir` | 是（用户图片） |
| 用户数据导出 zip | 一次性，用户主动触发 | 全量（设置 + 数据库 + 用户词库） |

全部位于应用私有目录，卸载即清除；没有任何一项写入公共外部存储。

## 剪贴板：最需要说清的一项

- `Launcher.currentInit()` 阶段就注册 `OnPrimaryClipChangedListener`，此后每次复制都会被记录——这是**后台读取**。
- 记录 `primaryClip` 首条文本，单条 `take(20000)` 字，写入 Room。
- 保留条数默认 **50**，可调 10–110。
- `clipboard_enable` 默认 **true**，`clipboard_suggestion` 默认 **true**（开启时把原文写进 prefs 供候选栏提示）。
- Android 12+ 对剪贴板读取有系统级提示与限制；「复制即记录」是用户最容易误解的行为，因此隐私政策单独写明，并提供关闭与清空入口。

## 语音

- 开启「离线语音」且模型就绪时，音频只在识别线程处理，识别结果只写入当前输入框，音频与文本都不落盘。
- 模型首次从 alphacephei.com 下载（中文约 42 MB、英文约 40 MB），可删除。
- 未启用离线语音时回退 Android 12+ 系统端侧识别，其行为由设备厂商负责。
- 已启用但模型缺失时提示下载，**不采集音频**。

## 手写

- 默认模型 `qingyu-hw-image-v1`：27,664 类闭集分类，int8 8.4 MB，随包，ncnn 本地推理。
- 训练语料仅 8 款 OFL 字体离线合成，**不含** CASIA / HWDB 派生数据，因此模型可随包分发（见 [ADR 0008](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0008-手写识别切换为自训练模型.md)）。
- 保存样本默认关闭，只在明确选字时写入本机。
- 自动上传默认关闭，必须单独同意，默认仅 Wi-Fi，且仅在构建配置了上传地址时可用。上传内容为笔迹、选中的字、采集日期；不含账号、设备标识、其他输入或截图。
- 中转服务代码在 `server/handwriting-upload/`，不参与 APK 构建；自建者需要自己承担该端点的隐私责任。

## 备份与恢复

- 导出是一次性 zip，由用户主动触发，包含设置、数据库与真实 Rime 用户目录（版本 2 归档）。
- 导入先完整校验，再替换目录；异常或进程中断可回退到旧数据，成功后要求新进程加载。
- 哈希用于发现损坏，**不是**来源签名或加密。

## 不做什么

- 不做云输入、联想词云、账号、多端同步。
- 不接入广告、统计、推送、第三方崩溃平台。
- 不在日志、错误响应、测试夹具或截图中写入用户输入内容。
- 不把参考输入法的截图、素材、反编译产物带进仓库或发行包。

## 已知缺口

| 项 | 状态 |
| --- | --- |
| 真人笔迹基准集 | 未建立；当前精度只在「未见过的字体」上验证 |
| 真实设备语音识别质量 | 未验收；下载失败路径未覆盖 |
| 低存储 / 断电 / OEM 文件系统下的备份恢复 | 未验证 |
| 剪贴板默认值是否符合预期 | 产品层面待复核（技术上已写明并给开关） |
| 移植 UI 库、图标来源、JVM 完整版权、SBOM | 见 [DEBT-LICENSE-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md) |

## 相关

- [Architecture](Architecture) — 数据落点与模块边界
- [Handwriting](Handwriting) — 模型来源与训练语料
- [Release](Release) — 发行前的隐私与许可验收
- 仓库内 [隐私与数据清单](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/imesdk/docs/隐私与数据清单.md)、[LICENSING.md](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/LICENSING.md)
