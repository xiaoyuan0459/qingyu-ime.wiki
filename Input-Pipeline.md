# 输入链路

> 核对日期：2026-10-28
> 适用范围：一次按键从进入输入法进程到候选显示、到上屏的完整路径，以及其中的线程、取消与降级规则。

## 全景

```
触摸 / 物理键盘
   │
   ▼
BaseKeyboardView  ──►  InputView（状态机：idle / composing / panel）
   │                        │
   │                        ├─► RimeEngine.processKey()
   │                        │        └─► Kernel ─► RimeSession ─JNI─► librime
   │                        │                                   │
   │                        │        ◄── InputContext（组合串 + 候选页 + 状态）
   │                        │
   │                        ├─► 候选过滤（模糊音闸门 / 纠错归因 / 排序层）
   │                        ├─► CandidatesBar / 展开面板（差量刷新）
   │                        └─► 注音气泡、按键高亮（脏区重绘）
   │
   └─► 上屏：InputConnection.commitText() / setComposingText()
                       │
                       └─► 联想（AssociatePredictor，独立会话，异步）
```

## 按键处理

1. **按键归一**：`BaseKeyboardView` 把触摸事件转成 KeyEvent 或直接回调 `InputView`，区分普通点击、长按、滑动（空格移光标）、重复退格。
2. **状态判断**：`InputView` 维护输入状态。候选展开、面板打开、单手 / 悬浮只改变布局，不改变引擎组合状态。
3. **送引擎**：普通字符走 `RimeEngine.processKey()`；功能键（退格、回车、翻页、切换方案、简繁、Emoji）走对应选项或专用调用。
4. **取上下文**：每键**只向 native 取一次**整页 `InputContext`（组合串、候选页、状态位），候选装配与状态刷新共用这一份结果。这是 2026-10-21 的性能改动，此前 `processKey` 与候选装配各取一次。
5. **候选过滤**：`FuzzySpellingGate` 按注释读音判断候选取自精确拼写还是模糊派生；`SpellingCorrectionGate` 处理相邻键纠错候选；排序层在本页存在精确候选时把纯纠错候选后移。过滤只影响**展示**，选词仍按引擎下标（`engineIndex`）回传。
6. **刷新**：候选栏按形态缓存决定是否重新测量，列表差量刷新；按键只重绘受影响的 1–2 个键。

## 候选与翻页

- 页大小由 schema 的 `menu/page_size` 决定，当前 11 个方案与 `default.yaml` 都设为 **100**（旧闭源库用私有补丁 `setRimePageSize(100)`，上游没有该能力）。
- 上层 `DecodingInfo.nextPageCandidates` 是**累积式**翻页：累积后下标天然等于全局下标，因此页大小只影响首屏数量与翻页次数，不影响正确性。
- 自检实测：`shi` 连翻 4 页得到 378 个不同候选。

## 上屏

`InputConnection` 的三种写入分开：

| 场景 | 调用 |
| --- | --- |
| 组合中 | `setComposingText()`（组合串 + 光标位置） |
| 选词 / 上屏 | `commitText()`，随后清理组合与候选 |
| 取消组合 | `finishComposingText()`；冷启动无连接时空安全直接返回 |

`onStartInputView` / `onUpdateSelection` 都会重置或修正状态；`EditorContext` 用不可变快照比较编辑框语义（类型、标志、包名），语义变化时清理旧组合与候选，同语义重启则保留。

## 联想

联想是唯一需要绕开上游限制的能力：

- 上游 `Dictionary::LookupWords(predictive=true)` 的键是**拼音**，按文字前缀查需要 `*.reverse.bin`，分发包里没有。
- 实测只送整音节（`yuan`）时 828 项候选全是单字、0 项带预测标记；补上「半个后续音节」（`yuanl`）后 completion 才生效。
- 因此 `AssociatePredictor` 取末字 → 无调拼音（`HanziPinyin`，ü 归一为 `v`）→ 对 26 个声母各探测一次 → 按名次轮转合并 → `LruCache` 缓存；用户选过的词按末字 MRU 提到首位。
- 探测走 `assets/rime/build/associate.schema.yaml` 的独立方案（`script_translator` + `enable_completion` + `page_size: 1000`，复用全拼的 `pinyin.table.bin` / `pinyin.prism.bin`，不触发第二次词典装载），不进 `default.yaml` 的 `schema_list`，用户不可选。

代价与边界：

- 首次某末字联想 225–401 ms（同型多次实测），缓存命中 0 ms。
- 查询期间临时切方案，切回后重设 `traditionalization` / `emoji` 选项；不修改输入会话的组合串与缓存。
- 26 次探测共用 native 互斥锁，每次单独取锁，输入请求可插入；取消是协作式，2.5 秒超时不强杀 librime。
- 多音字按第一读音查，查不到时该字无联想；首字候选可能混入生僻组合。

## 模糊音与纠错

| 能力 | 机制 | 边界 |
| --- | --- | --- |
| 模糊音（全拼 / 九键） | schema 的 `fuzz` 规则 + `FuzzySpellingGate` 按注释读音归因；九键在字母→键码映射之前插规则 | 双拼 7 套方案未做（缺可用的完整反查表） |
| 模糊音关闭 | 闸门挡掉「读音只能由派生规则解释」的候选 | 非法音节（`i`、`u`）走兜底路径，仍会出候选 |
| 相邻键纠错 | `tools/gen-adjacent-key-algebra.py` 把「错一个相邻键」的变体音节写成棱镜规则（`correct` 类型），`enable_correction` 保持 false | 只纠一步；错码须落在合法音节上（`zhongg` 不纠） |
| 纠错切分权重 | vendored librime 增加 `kCorrectionSpelling`，存在完整音节精确通路时剪掉纠错切分 | 已不是 pristine 上游，升级要重放补丁 |

2026-10-27 还修了一处：没打完的音节（`zhon`）不再被判成模糊拼写。判据是「输入是候选读音的严格前缀且自身不是完整音节」时不算模糊归因，`completeSyllables` 由 `pinyin_table.txt` 408 条首读音 + 4 条 ü 拼法钉住。

## 打字中途的容错

- **未打完音节**：保留组合串与候选，不清空（`zhon` 出「种 中 重 终 众」）。
- **切输入框 / 切方案**：旧请求的联想与笔画反查结果作废，按引擎代次与请求序号丢弃。
- **快速连击**：重复 `updateCandidate()` 的旧调用会自取消，避免后到先覆盖。
- **密码 / 禁止个性化**：关闭联想与剪贴板建议，`IME_FLAG_NO_PERSONALIZED_LEARNING` 下直接字符输入，不进入学习会话。

## 笔画反查（只读）

`RimeSession.strokeCodes(characters)` 批量最多 128 个汉字 / 1024 字节 UTF-8，走 `build/stroke.reverse.bin` 的局部只读映射（`ReverseDb`），不访问会话与用户词库，因此不持会话锁。用于候选面板展示笔画的只读反查，见 [ADR 0003](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0003-候选展示筛选与只读笔画反查.md)。

## 四类键盘的差异

| 键盘 | 送进引擎的码 | 备注 |
| --- | --- | --- |
| 全键拼音 / 双拼 | 拼音码（含 `'` 分词） | 支持简拼、超级简拼、纠错、模糊音 |
| 九宫格 | 键码（字母映射到 8 个数字键） | `pinyin2Key("hao") = "GAM"`；模糊音规则插在映射前 |
| 乱序 17 | 17 声母键 × 17 韵母键拼出的音节 | 415 条 `derive` 由键表生成，自检做闭环校验 |
| 五笔画 | 大写 `HSPNZ` | schema 用 5 条 `xform` 整体转大写（用 `derive` 会炸棱镜）；第 6 键通配当前无效 |

## 相关

- [Architecture](Architecture) — 模块与线程模型
- [Performance](Performance) — 热路径优化与实测数字
- [Testing](Testing) — 15 段引擎自检与设备用例
- [ADR 0003](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0003-候选展示筛选与只读笔画反查.md)、[ADR 0006](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0006-模糊音开关与词库内容版本.md)、[ADR 0007](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0007-纠错切分权重.md)
