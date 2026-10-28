# 手写模型

> 核对日期：2026-10-28（模型构建于 2026-10-23，`qingyu-hw-image-v1`）
> 权威清单：`imesdk/src/main/assets/handwriting/qingyu-hw-image-v1/model-manifest.json`

## 一句话

64×64 灰度单字分类，27,664 类闭集，int8 权重 8.05 MiB（8,444,396 字节），ncnn 端侧推理；训练语料只用 8 款 OFL 字体合成，不含 CASIA / HWDB 派生数据。

## 为什么自己训练

上游 YuyanIme 的手写来自闭源 SDK，权重是 CASIA 派生数据，授权链无法回答「能否随应用商店分发」。抓网图同样不行：没有权利人、口径也对不上（真机输入是 `preprocess.c` 的固定流程，网图带背景、水印、多字）。

字体是最干净的载体：OFL 字体能从上游拿到原始 TTF，许可明确、版本可锁定、可复现渲染。完整论证见 [ADR 0008](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0008-手写识别切换为自训练模型.md)。

## 规格

| 项 | 值 |
| --- | --- |
| 输入 | `[1, 1, 64, 64]` float32，`pixel/255`，笔画≈1、背景≈0 |
| 输出 | `[1, 27664]` logits |
| 类别 | 27,584 汉字（CJK 基本区 + 扩展 A）+ 80 标点 / ASCII，顺序即 `charset.json` |
| 参数量 | 8,245,296 |
| 产物 | `model.ncnn.param` + `model.ncnn.bin`（int8）、`charset.json`、`model-manifest.json` |
| 体积 | 8.05 MiB（fp16 版 15.78 MB，量化后 −49%） |
| 推理 | ncnn 20260526，`opt.use_int8_inference = true` |

## 精度

主指标是**留出字体**（Long Cang 完全不参与训练）上的结果，不是同字体验证集——后者 99.6% 是「记忆分数」，不能当泛化看。

| 口径 | top-1 | top-5 | top-10 | 样本 |
| --- | --- | --- | --- | --- |
| 留出字体（fp16） | 88.8% | 97.1% | 98.3% | 20,526 |
| 留出字体（int8，随包） | 88.4% | 96.7% | 98.0% | 6,000 |
| 同字体验证集 | 99.85% | 99.99% | 99.99% | 20,000 |

分频段看会更清楚：常用字（1–3500）留出字体 top-1 88.3%，中频（3501–8105）90.3%，生僻段（8106+）84.8%。生僻字掉分是因为 6,843 类以后只剩楷体与印刷体可渲染，没有手写风格样本。

## 训练流水线

工具在 `tools/handwriting/`。字体、数据集、模型、Python 环境都在 `.gitignore` 里，不进仓库也不进 APK。

```
fonts.json ──fetch-fonts.py──▶ .cache/fonts/*.ttf (+ fonts.lock.json)
                                     │
charset.json ◀──build-charset.py─────┘   字频排序 + 字体覆盖过滤
     │
     └──render-dataset.py──▶ .cache/dataset/v6/{train,val,test}.npz
                                     │   渲染 → 增强 → preprocess_ref 64×64
                                     └──train.py──▶ .cache/models/v6/model.{pt,onnx}
                                                          │
                                                export-model.py ──▶ ncnn / manifest
```

```bash
PY=tools/handwriting/.venv/Scripts/python.exe
$PY tools/handwriting/fetch-fonts.py
$PY tools/handwriting/build-charset.py            # 默认 cjk_ext：27,584 汉字 + 80
$PY tools/handwriting/verify-preprocess.py        # 必须先全绿
$PY tools/handwriting/render-dataset.py --per-style 3 --weights 400 --out .cache/dataset/v6
$PY tools/handwriting/train.py --data .cache/dataset/v6 --out .cache/models/v6 --epochs 20 --threads 32
$PY tools/handwriting/export-model.py --model .cache/models/v6 --ncnn
$PY tools/handwriting/quantize-int8.py --model .cache/models/v6 --data .cache/dataset/v6 --calib 1000 --method kl
```

### 数据规模

| 项 | 值 |
| --- | --- |
| 训练 | 666,375 张 |
| 验证 | 40,000（上限截断） |
| 留出风格测试 | 20,526 |
| 风格 | 12 种：4 个手写体 + Klee One + 霞鹜文楷 + Noto Sans/Serif × 300/400/700 |
| 增强 | 旋转、切变、缩放、弹性形变、**笔画独立位移/旋转**、笔宽增减、随机断笔、墨水洇染、笔压不均、模糊与浓度抖动 |

「笔画独立位移」的思路来自 MIT 许可的 [Handwriting-sim-rs](https://github.com/bamboostrip/Handwriting-sim-rs)（4-连通标记 + 每笔画刚体变换），按本项目 uint8 灰度口径重写。全局弹性形变做不到这一点：它的平滑位移场会让相邻笔画一起弯，而真人每一笔的落点和倾角是独立偏的。单张增强 2.8 ms，66 万张只多约 1 分钟。

### 三个必须记住的教训

1. **增强不能碰前景/背景灰度边界。** 早版本的 `tone` 用 `arr * gain` 整图乘增益，`gain` 最低 0.75 会把背景压到 191，而 `preprocess.c` 用 `gray < 220` 判前景 → 整张图被当前景，62.7% 训练样本是畸形图，离线指标虚高。修正为只调笔画浓度（`255 - ink*gain`），并加「灰底像素占比」检查（v6 p50 = 5.6%）。
2. **训练侧预处理必须和真机逐像素一致。** `preprocess_ref.py` 是 `preprocess.c` 的逐行镜像，`verify-preprocess.py` 会把 C 源码真的编成动态库逐像素比对，最大像素差 ≤ 1/255 才算过。
3. **pnnx 的 blob 名不是 ONNX 的。** 导出后是 `in0`/`out0`，要从 param 的 `4 + bottom_count` 位置取 top blob；直接取第 5 个字段会拿到上一层输入，推理结果全是垃圾。

## 量化

走 ncnn 官方三段工具，不自己造量化器：`ncnnoptimize`（fp16→fp32）→ `ncnn2table`（校准表）→ `ncnn2int8`。

- 校准 1000 张，`kl` 方法；校准图直接从训练集抽，像素口径就是 `preprocess.c` 的输出，所以 `mean=[0.0]`、`norm=[1/255]`、`pixel=GRAY`。
- 结果：体积 −49%，top-1 −0.6pp、top-5 −0.3pp。对输入法可接受（用户看的是候选列表）。
- 三种校准配置（kl/400、aciq/800、kl/1000）差异在噪声范围内（±0.4pp）。
- 再往下压只能上 QAT，成本高于收益，暂不做。
- 坑：`ncnn2int8` 参数顺序是 `in.param in.bin out.param out.bin table`，**表在最后**；`ncnn2table` 的 `mean` 必须与 `pixel=GRAY` 通道数一致，写 `[0,0,0]` 会报 `expect 0 means, but got 1`。

## 集成

- **懒加载**：双检锁 + `@Volatile`，第一次真正识别时才在后台线程加载；`HWEngine.release()` 显式释放。
- **回收时机**：`ImeService.onTrimMemory(level >= TRIM_MEMORY_UI_HIDDEN)` 与 `onDestroy` 释放模型；Rime 引擎与用户词库不参与回收。
- **推理入口**：`com/qingyu/handwritten/runtime/` → `qingyu_hw_jni.cc` → `preprocess.c`（bbox → 长边 56 → 居中 64 → 反相归一化）→ ncnn。
- **候选重排**：`HandwritingReranker` 只在本机有选字频次时重排，不改变模型原始排序。
- **上传（可选）**：`HandwritingUploadScheduler` 在用户单独同意后上传笔迹、选中的字与日期，默认仅 Wi-Fi；中转服务在 `server/handwriting-upload/`，不参与 APK 构建。

## 已知缺陷与边界

| 项 | 现状 |
| --- | --- |
| 单根横线被判成 `…` | 首选 `…`（U+2026），「一」第二；属训练分布问题，`HandwritingReranker` 无频次时改不了 |
| 字体风格 ≠ 真人笔迹 | 连笔、倾侧、笔顺错误、笔压变化都没有；最终精度必须用真人样本微调 |
| 生僻字只有规范写法 | 6,843 类以后没有手写风格样本 |
| 扩展 B 做不了 | LXGW 只覆盖 827 字、Noto 54 字，渲染是 `.notdef` |
| 留出字体不全 | Long Cang 只覆盖 6,842 字，扩展区没有跨风格指标 |
| 只做单字分类 | 连续书写 / 词级重排需要带时序的轨迹输入 |

## 相关

- [Data-and-Privacy](Data-and-Privacy) — 样本保存与上传的隐私边界
- [Architecture](Architecture) — 原生契约与线程
- [Performance](Performance) — 懒加载对 PSS 的实际影响
- `tools/handwriting/README.md`、[ADR 0008](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0008-手写识别切换为自训练模型.md)
