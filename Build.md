# 构建

> 核对日期：2026-10-28
> 适用范围：从干净克隆到可安装 APK 的完整步骤，以及原生编译里几个必须知道的坑。

## 工具链

| 工具 | 版本 |
| --- | --- |
| JDK / 字节码目标 | 21 |
| Gradle Wrapper / AGP | 9.6.0 / 9.4.0 |
| Kotlin 编译器插件 / KSP | 2.2.20 / 2.3.12（AGP 内置 Kotlin + 新 DSL） |
| Android SDK | compile / target 37，minSdk 23 |
| Android NDK | `30.0.14904198`（必须在 `app` 与 `imesdk` 都声明） |
| CMake | 3.22.1+ |
| Python | 3.11+（脚本只用标准库） |
| Git | 需要子模块支持 |

`local.properties` 只存本机 SDK 路径，不入库。代理配置放个人 Gradle / Git 设置或进程环境，不写进项目文件。

API 37 的部分 SDK 以 `android-37.0` 目录分发；若 AGP 仍找 `android-37`，在个人 SDK 目录建别名，**不要**改工程的 `compileSdk` 绕过。

## 第一步：原生依赖

```sh
python tools/bootstrap-native-deps.py
python tools/bootstrap-native-deps.py --check
```

| 依赖 | 安装位置 | 校验方式 |
| --- | --- | --- |
| librime 1.11.2 | `imesdk/third_party/librime` | 固定 Git 提交 + 递归子模块 |
| Boost 1.87.0 头文件 | `imesdk/third_party/boost/include/boost` | 官方归档 SHA-256 + 头文件版本 |
| ncnn Android Vulkan 20260526 | `imesdk/third_party/ncnn-android/<abi>` | 归档 SHA-256 + 静态库 |

下载缓存在 `build/native-deps-cache`；脚本先在仓库内暂存校验，再移动到目标目录。已有目录不会被覆盖，版本不符直接报错。`--check` 只验证已安装依赖的版本与结构，不重新证明归档哈希。

这三个目录都被 `imesdk/.gitignore` 排除，全新克隆必须重新获取。

## 第二步：编译

Windows：

```powershell
.\gradlew.bat :app:assembleOfflineDebug
```

Linux / macOS：

```sh
./gradlew :app:assembleOfflineDebug
```

产物：`app/build/outputs/apk/offline/debug/app-offline-debug.apk`（debug 含 arm64-v8a + x86_64；release 只出 arm64-v8a）。

验证：

```powershell
.\gradlew.bat :imesdk:testOfflineDebugUnitTest :app:lintOfflineDebug
.\gradlew.bat :imesdk:connectedOfflineDebugAndroidTest          # 需要设备
.\gradlew.bat -I tools/dependency-inventory.gradle :app:writeDependencyInventory
```

CI 构建两个 ABI、跑 lint、校验 schema / 许可 / 依赖清单并保存 APK，但**不跑**单元与设备测试（按需手动执行）。更新数据库 schema 后必须提交 `imesdk/schemas/`，工作流会拒绝未提交的 schema 差异。

## 原生编译的四个坑

这些不是风格问题，踩中任意一个都会得到「能编过但行为不对」的产物。

### 1. marisa 只能引入一次

OpenCC 会 `add_subdirectory(deps/marisa-0.2.6)`，librime 的 `deps/marisa-trie` 是同版本的另一份，两者 target 同名 `marisa`。外层**不**引入 librime 那一份，直接复用 OpenCC 的。

### 2. `BUILD_SHARED_LIBS` 必须写成 CACHE 变量

子项目的 `option(BUILD_SHARED_LIBS ...)` 在未设 CMP0077 时会清掉同名普通变量并改用默认值（OpenCC 默认 `ON`），结果编出动态库、进包体积翻倍。

### 3. OpenCC 头文件布局不一致

OpenCC 源码内部用相对包含（`#include "Common.hpp"`），librime 用 `<opencc/Config.hpp>`（期望「已安装」布局）。构建时按安装后布局把 OpenCC 头复制到垫片目录 `opencc-include/opencc/`，不改第三方源码。

### 4. debug 变体也必须开优化，且要能 strip

- AGP 给 debug 变体传 `-DCMAKE_BUILD_TYPE=Debug`（`-O0`）。librime 的工作是上千万词条的表 / 棱镜查找，未优化版本慢到没有验证意义。`CMakeLists.txt` 因此把构建类型固定为 `RelWithDebInfo`：拿 `-O2 -DNDEBUG`，同时保留 `-g` 与帧指针供 `ndk-stack` 使用。
- `app/build.gradle.kts` 必须声明 `ndkVersion`，否则 AGP 用它内置的默认 NDK 找 strip 工具，找不到就把**所有** `.so` 以未剥离状态打进包。补上这一行曾让 APK 少约 63 MB（`libqingyu_rime.so` 从 63 MB 降到 2.4 MB）。

其他已知设置：glog 固定 `WITH_UNWIND=none`（避免交叉编译时链进主机 libunwind），librime 日志 `ENABLE_LOGGING=OFF`，导出符号只留 14 个 `Java_com_qingyu_inputmethod_core_RimeSession_native*`（`-fvisibility=hidden`、`--gc-sections`、`--exclude-libs,ALL`）。

## 词库包

```sh
# 组装 + 编译 + 封装（默认雾凇上游）
python tools/build-rime-pack.py

# 只封装已编译产物（复现同一份 pack）
python tools/build-rime-pack.py --package

# 白霜上游（只能独立分发，不允许输出到 assets/）
python tools/build-rime-pack.py --upstream frost --archive-out build/rime-pack/rime-frost.zip
```

要点：

- 上游按 pin 的 revision **真克隆**（带 `.git`），`verify_inputs` 会原样校验，不允许手工补文件或占位词库。
- 行尾一律 LF：校验走 `sha256_text()`（先折 CRLF→LF），组装与封装用 `copy_normalized()`，克隆用 `git -c core.autocrlf=false`。曾因 Windows `core.autocrlf=true` 导致同一内容算出两个哈希。
- 编译在真机跑：`qingyu_deployer --build <src> <src> <out>`，**先删 `src/build` 与 `out`**，否则复用旧产物；`stroke.dict.yaml` 放 src 根目录。
- 归档写入固定 `ZipInfo` 时间戳（1980-01-01），连续两次 `--package` 得到相同 SHA-256；词库这一层已字节级可复现。
- 非默认上游有硬卡：`--archive-out` 落在 `assets/` 下直接退出。
- `tools/check-dict-order.py` / `eval-dict-order.py` 用于核对词表排序，`--strength` 当前为 0.3（见 [ADR 0009](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/adr/0009-词表继承上游排序自维护.md)）。

## 版本与签名

- 版本由根 `version.properties` 控制，两个模块共用：当前 `versionCode=2026100799`、`versionName=0.1.0-dev`。每次分发提高 versionCode，版本名用语义版本，不再按构建时钟生成。
- debug 使用 Android 标准开发签名，不需要 `keystore`。注意旧本地 debug 曾用 release 签名，新 debug 证书可能覆盖不了旧安装。
- release 读环境变量 `RELEASE_STORE_FILE` / `RELEASE_STORE_PASSWORD` / `RELEASE_KEY_ALIAS` / `RELEASE_KEY_PASSWORD`，或本地 `keystore/keystore.properties`（不入库）。

## CI

`.github/workflows/build.yml` 在 Ubuntu 24.04 上：清理未用预装工具链腾空间 → 装 JDK 21 / Python 3.12 / 固定版本 cmdline-tools 与 NDK → ccache 恢复（1 GB 上限，按编译器内容 + 源码 + 参数校验）→ 构建两个 ABI → lint、schema、许可与依赖校验 → 上传 APK 与运行时依赖 SHA-256 清单。

已知待验收项：[DEBT-CI-01](https://github.com/xiaoyuan0459/qingyu-ime/blob/master/docs/TECHNICAL_DEBT.md)——全新 runner 的整套成功仍以 PR 最新检查为准。

## 相关

- [Architecture](Architecture) — 模块与原生契约
- [Performance](Performance) — 测量方法与基线
- [Release](Release) — 发行前还要做什么
