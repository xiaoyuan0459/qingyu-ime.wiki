# 性能与内存

> 核对日期：2026-10-28（数据采集于 2026-10-14 ~ 10-21）
> 环境：Android 15（API 35）x86_64 模拟器 `qingyu_test`，2.5 GB RAM，debug 包 `com.qingyu.inputmethod.offline.debug`，软件渲染。

## 先读这一段

- 所有数字都来自**模拟器 + debug 包**。debug 含未 strip 的 x86_64 `.so`、`largeHeap` 与调试符号，**不能**当成 release 或真机承诺。
- `dumpsys gfxinfo` 的样本量小、帧数不可控，只能看趋势，不能当定量结论；埋点不含 GPU 绘制与 vsync 等待。
- 真机基线仍是发行阻断项 [DEBT-DEVICE-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)。

## 结果

| 指标 | 优化后 | 优化前 | 口径 |
| --- | --- | --- | --- |
| 每键处理耗时（均值） | **10.2 ms** | 12.7 ms | 按键进入 → 候选 / 气泡 / 候选栏刷新完成，主线程埋点 |
| 帧耗时 P50 | **20 ms** | 31 ms | `dumpsys gfxinfo`，连续输入 |
| 帧耗时 P90 | **48 ms** | 53 ms | 同上 |
| 稳定态 PSS | **≈100 MB** | 104.6 MB | `dumpsys meminfo`，打开设置页后的稳定态 |
| Native Heap PSS | **21.9 MB** | 25.0 MB | librime + ncnn 分配 |
| 冷启动首屏 PSS | ≈78 MB | — | 词库未映射前 |

内存构成（稳定态，debug）：

| 分类 | 大小 | 说明 |
| --- | --- | --- |
| Native Heap | ≈22 MB | librime 词典结构 + ncnn 运行时 |
| Other mmap | 16.6 MB | 词库 `*.table.bin` / `*.prism.bin` 的私有干净映射 |
| Unknown | ≈17 MB | 未归类私有页，基本是 librime 内部匿名分配 |
| Dalvik + ART | ≈20 MB | 运行时与 Java 堆 |
| 其余 | ≈10 MB | `.so` 代码页、栈、Dalvik Other 等 |

结论很直接：**占用大头是词库 mmap 与 librime 内部结构，不是 UI**。这也解释了为什么「界面优化」对 PSS 影响很小。

## 装包与资产

| 项 | 体积 | 说明 |
| --- | --- | --- |
| debug APK | 74 MB | 双 ABI；x86_64 未 strip |
| `rime-base.zip` | 36 MB | 解包约 83 MB，保留一层回滚版本（升级后可能双份） |
| 手写模型 int8 | 8.4 MB | 随包 |
| 离线语音模型 | 40–42 MB | 不随包，首次开启时下载 |

对 PSS 影响最大的一次改动是把手写模型从「类加载即初始化」改成懒加载：启动阶段不再加载模型，Native Heap 降约 3 MB，整体 PSS 降 4–5 MB。想靠这一项省掉十几 MB 是不成立的——省下的就是那几 MB 权重加运行时。

## 做了什么

### 刷新路径（每键都会跑、结果不变的部分）

- 候选栏**形态缓存**：只在形态切换时重新测量，不再每键 `measure/layout`。
- 候选列表**差量刷新** + `setHasFixedSize`，去掉逐项绑定里重复的 `setTextSize` / `maxWidth` 请求。
- 九宫格左侧栏 **Adapter 复用**；符号表按类型缓存。
- 注音气泡宽度**同值短路**；气泡改为常驻并复用背景。
- 每键**只向 native 取一次** `InputContext`（此前 `processKey` 与候选装配各取一次）；去掉每键都调、却没人读的 `nativeStatus`；缓存当前方案 id。
- 候选过滤的输入串**每页只解析一次**，模糊音归因加同值短路。

### 绘制路径

- 键帽背景整帧共用一个 `Drawable`，不再每个键各建一个。
- 按键高亮只重绘受影响的键（`invalidateKeyRegion` + 脏区过滤），每次触摸的绘制命令从「全部键」降到 1–2 个键。

### 内存

- `HWEngine` 从 `object + init{}` 改为双检锁懒加载 + `@Volatile`，提供 `release()`。
- `ImeService.onTrimMemory(TRIM_MEMORY_UI_HIDDEN)` 与 `onDestroy` 释放手写模型；Rime 引擎与用户词库**不**回收（停止引擎会让下次输入卡顿，且触及用户数据）。
- 数据库移除 `allowMainThreadQueries`，初始化与 DAO 访问进后台有序事务，键盘读隔离快照。

## 没做的、以及为什么

| 项 | 大小 | 现状 |
| --- | --- | --- |
| 词库全量映射 | 16.6 MB | `jni.cc` 把 `prebuilt_data_dir` 指向 `build/`，librime 会 mmap 全部 12 个方案的表。可改成只映射当前启用方案，但要改部署产物布局，未做 |
| librime 匿名页 | ≈17 MB | 需要 `smaps_rollup` 才能进一步定位；该模拟器上 `/proc/<pid>/maps`、`smaps_rollup`、`du /data/data` 都返回空，只能靠 `dumpsys meminfo` |
| Native 碎片 | 6–7 MB | `Native Heap Size` 比 `Alloc` 高 6–7 MB，librime 不归还，属分配器行为 |
| 联想首次延迟 | 225–401 ms | 26 次前缀探测落在主线程；已在做缓存，首次仍可感 |
| `onTrimMemory` 实际回收量 | — | 模拟器上难稳定触发，回收效果**未获得实测确认**，需真机内存压力场景 |

另外，联想候选的 `onUpdateSelection` 分支仍是每次光标变化装配一次（后台查询已异步），没有合并同一前缀的重复请求。

## 怎么复现

```sh
# 内存（脚本内部调用 dumpsys meminfo）
bash tools/measure-ime-memory.sh <package>

# 帧耗时
adb shell dumpsys gfxinfo com.qingyu.inputmethod.offline.debug reset
# 连续输入若干键后
adb shell dumpsys gfxinfo com.qingyu.inputmethod.offline.debug
```

采集时的固定动作序列：冷启动 → 等待首屏 → 打开设置页 → 静置 10 s 采一次 → 返回键盘连续输入 30 键采一次。三次采样取稳定值，单次读数波动可达 ±5 MB。

## 判断改动是否有效的规则

1. 先确认改的是**每键都会执行**的路径，还是一次性路径。一次性路径的收益在启动，不在打字。
2. 改前后必须在同一台设备、同一个包、同一操作序列下对比，否则噪声大于收益。
3. 候选顺序、组合串、上屏结果不能变；性能改动不附带语义变化。
4. 帧耗时与每键耗时分开看：前者受渲染与 vsync 影响，后者是主线程处理成本。

## 相关

- [Input-Pipeline](Input-Pipeline) — 一次按键的完整路径
- [Testing](Testing) — 回归用例与证据格式
- [DEBT-PERF-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md) — 待验收项
