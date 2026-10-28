# 测试与验收

> 核对日期：2026-10-28
> 原则：能在模拟器上用断言证明的，不靠肉眼；只能在真机上判断的，写清设备和日期。结论必须能追溯到命令、包名和日志。

## 三层验证

| 层 | 做什么 | 多久跑一次 |
| --- | --- | --- |
| 单元测试 | 拼写闸门、纠错排序、手写重排 / 样本格式 / 上传计划 | 每次改动相关模块 |
| 引擎自检 | 真引擎、真词库，15 段端到端断言 | 改方案、词库、JNI、候选链路时 |
| 设备回归 | 输入法启用、键盘弹出、跨应用、宿主类型、备份恢复 | 发版前 + 真机适配时 |

## 命令

```powershell
# 单元测试 + lint
.\gradlew.bat :imesdk:testOfflineDebugUnitTest :app:lintOfflineDebug

# 设备用例（需要连接设备）
.\gradlew.bat :imesdk:connectedOfflineDebugAndroidTest

# 运行时依赖清单（CI 同款）
.\gradlew.bat -I tools/dependency-inventory.gradle :app:writeDependencyInventory

# 词库排序差分
python tools/check-dict-order.py
```

单元测试覆盖：`FuzzySpellingGateTest`（前缀放行、完整音节仍挡、九键不受影响、音节表与资产一致）、`CandidateSpellingRankerTest`（精确候选优先）、`SpellingCorrectionGateTest`、`HandwritingRerankerTest`、`HandwritingSampleFormatTest`、`HandwritingUploadClientTest`、`HandwritingUploadPlannerTest`。

## 引擎自检（15 段）

调试包内置 `EngineSelfCheckActivity`，直接驱动真实引擎与内置词库：

```sh
adb shell am start -n com.qingyu.inputmethod.offline.debug/com.qingyu.inputmethod.debug.EngineSelfCheckActivity
adb logcat -s EngineSelfCheck:*
# 追加第 ⑮ 段（换包 + 回滚），需要先 push 一个 pack 到设备
adb shell am start -n com.qingyu.inputmethod.offline.debug/com.qingyu.inputmethod.debug.EngineSelfCheckActivity \
  --es install-pack /sdcard/Download/rime-frost.zip
```

判定：日志无 `!!`，末行「全部通过」。词库包在子线程首装，开头会打印「等待内置词库安装…」。

| # | 检查 |
| --- | --- |
| ① | 启动引擎，schema name 不带 `?` |
| ② | 切换方案 |
| ③ | 打字：组合串、候选数 100、首选正确 |
| ④ / ④b | 上屏 / 区间替换 |
| ⑤ | 简繁切换 |
| ⑦ | 翻页（`shi` 连翻 4 页、378 个不同候选） |
| ⑧ | 英文方案 |
| ⑨ | 九宫格键码映射与候选 |
| ⑩ | 五笔画 `H / HH / HHH / ZPN` |
| ⑪ | 乱序 17 七音节闭环 |
| ⑫ | 中英混输 `Xguang` / `python` |
| ⑬ | 联想取词（含首次 / 缓存耗时、MRU 提升） |
| ⑭ | 联想装配（候选组装、标点联动、前缀剥离） |
| ⑮ | 词库包切换与回滚 |

## 设备回归清单

输入法类应用没有「跑完单测就算过」这回事。下面这些每项都要在真机上走一遍：

| 场景 | 关注点 |
| --- | --- |
| 启用与切换 | 设置里启用、系统选择器切换、默认输入法识别（Android 14+ 无活动连接时的兜底比较） |
| 键盘弹出 | 冷启动首次点击输入框、重设输入法后立刻点击、横竖屏切换 |
| 输入状态 | 中文组合中退格、上屏、切换方案、切双拼、切笔画、切 Emoji |
| 宿主类型 | 普通文本、密码、数字、电话、邮箱、URL、搜索；禁止个性化标志 |
| 跨应用 | 聊天、浏览器、系统设置搜索框、输入法自身设置页 |
| 面板 | 候选展开、符号 / 表情、剪贴板、常用语、文本编辑、工具箱 |
| 键盘形态 | 单手、悬浮、高度调节、位置移动、全面屏手势条避让 |
| 数据 | 词库包导入 / 回滚、用户数据导出 / 导入、剪贴板置顶与清空 |
| 语音 | 权限拒绝、模型缺失、下载失败、识别取消 |
| 手写 | 单字识别、连续两笔、清空时机、切页释放 |
| 生命周期 | 锁屏、切后台再回来、进程被杀后重启、系统回收内存 |
| 无障碍 | TalkBack 读出键名、开关状态、禁用状态 |

## 证据格式

一条可用的验收记录至少包含：

```
场景：<一句话>
设备 / ROM / Android 版本：
包名与版本：com.qingyu.inputmethod.offline.debug / 0.1.0-dev (2026100799)
前置条件：<安装方式、是否首启、词库版本>
步骤：1) … 2) … 3) …
期望：
实际：
证据：logcat 片段 / 截图（脱敏）/ 录屏时间点
结论：通过 / 失败 / 部分通过（未覆盖项写清）
```

**不要**把用户真实输入内容、剪贴板原文、语音识别文本写进证据；用合成输入复现。

## 已知的验证缺口

| 项 | 现状 |
| --- | --- |
| arm64 真机全量 | 未做，绝大多数结论来自 x86_64 模拟器（[DEBT-DEVICE-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)） |
| 厂商 ROM 矩阵 | 未做（魅族 18 Pro / Android 13 有零散验证） |
| 全新 GitHub runner | 工作流已推，整套成功待确认（DEBT-CI-01） |
| `onTrimMemory` 回收效果 | 模拟器难稳定触发，未实测确认 |
| 低存储 / 断电下的备份恢复 | 未验证 |
| 真实 TalkBack | 未验收 |
| 真人手写基准 | 未建立 |

## 相关

- [Feature-Coverage](Feature-Coverage) — 58 项功能与证据编号
- [Performance](Performance) — 性能测量的操作序列
- [Release](Release) — 发行前必须关闭的项
