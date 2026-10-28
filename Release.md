# 发行

> 核对日期：2026-10-28
> 当前状态：**没有可发行的正式版本**。版本号 `0.1.0-dev`，只出 debug APK；下列阻断项关闭前，编译通过不等于可发行。

## 发行门槛

| 门槛 | 状态 | 依据 |
| --- | --- | --- |
| 真机覆盖 | ❌ 未完成 | [DEBT-DEVICE-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)：arm64、厂商 ROM、最低版本、横竖屏、升级 |
| 归属与再分发材料 | ⚠️ 部分 | [DEBT-LICENSE-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)：真人手写基准、移植 UI 库与图标来源、JVM 全文、最终 SBOM |
| 可重复构建 | ⚠️ 部分 | [DEBT-BUILD-02](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)：同机连续打包 SHA-256 一致；隔离环境整链重建未做 |
| CI 在全新 runner 通过 | ⚠️ 待确认 | [DEBT-CI-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md) |

## 发行前检查表

### 代码与构建

- [ ] `version.properties` 的 `versionCode` 已提升（高于上一次分发），`versionName` 是语义版本
- [ ] 原生依赖跑过 `bootstrap-native-deps.py --check`
- [ ] `:imesdk:testOfflineDebugUnitTest`、`:app:lintOfflineDebug` 通过
- [ ] `imesdk/schemas/` 无未提交差异
- [ ] 词库包由固定 revision 重建，`--package` 连续两次 SHA-256 相同
- [ ] 引擎自检 15 段全绿（含换包与回滚）
- [ ] 同一 revision 连续构建的 APK SHA-256 一致

### 签名与产物

- [ ] release 签名通过环境变量或本地 `keystore/keystore.properties` 提供，文件不入库
- [ ] `:app:assembleOfflineRelease` 只含 arm64-v8a
- [ ] 校验签名指纹、`versionCode`、包名
- [ ] 保存 APK、mapping、原生符号与运行时依赖 SHA-256 清单

### 许可与材料

- [ ] 应用内《隐私政策》《第三方开源声明》《开放许可》与 `LICENSING.md` 一致
- [ ] `assets/licenses/native/manifest.json` 与锁定文件哈希一致
- [ ] 词库包内 `SOURCE.md` / `LICENSE` / `manifest.json` 齐全
- [ ] 手写模型 `model-manifest.json` 的类别数、字表哈希与启动校验一致
- [ ] 对应源码获取方式可写清（GPL-3.0 要求）
- [ ] SBOM（含 JVM 依赖全文）归档

### 隐私

- [ ] Manifest 权限仍为 5 条，且每条都有对应用途说明
- [ ] 剪贴板默认值、语音模型下载、手写上传三个开关的行为与文案一致
- [ ] 崩溃日志仍只写本机、不上传
- [ ] 新增数据字段已写入[隐私与数据清单](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/imesdk/docs/隐私与数据清单.md)

## 版本号规则

| 项 | 规则 |
| --- | --- |
| `versionCode` | 每次分发必须提升；当前 `2026100799`，保持高于历史日期编码 |
| `versionName` | 语义版本；当前 `0.1.0-dev` |
| 来源 | 根 `version.properties`，两个模块共用 |
| 禁止 | 按构建时钟自动生成版本 |

## 产物清单

| 产物 | 路径 | 备注 |
| --- | --- | --- |
| debug APK | `app/build/outputs/apk/offline/debug/` | 双 ABI，仅供测试 |
| release APK | `app/build/outputs/apk/offline/release/` | 仅 arm64-v8a，未发布 |
| 词库包 | `build/rime-pack/*.zip` | 内置包进 `assets/`；白霜只能独立分发 |
| 依赖清单 | `build/reports/dependency-inventory/` | CI 同款 |
| 手写模型 | `assets/handwriting/<id>/` | 参数 + 权重 + 字表 + manifest |

## 发布后的回滚

- 词库包：设备端保留一层上一版本，安装失败或校验不通过时回滚，用户仍可输入。
- 应用：Android 不允许降级安装，只能靠提升 `versionCode` 发修复版；因此发版前必须在真机覆盖安装验证（含旧 debug 证书不一致的情况）。
- 数据：数据库当前 schema 为 v7，已验证 v1→v6 迁移；v6→v7 与低存储、断电场景仍未单独验证。

## 相关

- [Build](Build) — 工具链、签名与 CI
- [Testing](Testing) — 验收场景与证据格式
- [Data-and-Privacy](Data-and-Privacy) — 权限与数据清单
- 仓库内 [ROADMAP.md](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/ROADMAP.md)、[LICENSING.md](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/LICENSING.md)、[TECHNICAL_DEBT.md](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)
