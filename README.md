# FakeKernelSU

[![CI](https://github.com/FIOIU8/FakeKernelSU/actions/workflows/ci.yml/badge.svg)](https://github.com/FIOIU8/FakeKernelSU/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![minSdk 31](https://img.shields.io/badge/minSdk-31%20(Android%2012)-green.svg)](https://developer.android.com/)
[![Platform](https://img.shields.io/badge/Platform-Android-lightgrey.svg)](https://www.android.com/)

**中文** | [English](#english)

> 基于官方 [KernelSU](https://github.com/tiann/KernelSU) 管理器界面做的纯演示 / 娱乐版。
> 长得像、点起来像，但不碰你的内核，也拿不到任何真实 root 权限。
> 适合拍照、录屏、讲解 Root 原理、做 UI 二次创作。

---

## ⚠️ 免责声明

先把要紧的说清楚：

- **不改内核**。整个 APK 没有一个自带的 `.so`，没有 ioctl，没有分区写入，CI 每次构建都会校验这一点。
- **没有真 root**。所有"授权"只是 App 内部的一个标记文件。
- **不会重启手机**。`reboot()` 被永久改成了空操作。
- **不写 `/data/adb`**。数据全部存在 App 私有目录 `Android/data/com.fake.kernelsu/files/adb/`，卸载即清除。
- **不联网上传**。没有任何遥测。仅有的两种可选网络行为：浏览"模块仓库"（继承自上游，可以不用）；更新检查（默认关闭，开启后只请求本仓库 `FIOIU8/FakeKernelSU` 的 Releases 接口）。

FakeKernelSU 是娱乐 / 教学性质的界面模拟演示，与官方 KernelSU 项目无隶属关系。
请勿用它绕过任何设备的安全机制，使用者需自行遵守所在地法律法规。

---

## 功能特性

- **完整的安装流程**：还原了官方安装页（直接安装 / 安装到备用槽位 / 选择镜像文件 / 下载 boot 镜像，含高级选项与 KMI 选择）。点「直接安装」会播放一段仿真的 ksud 刷写日志，结束后写入"已安装"标记，回首页显示「工作中」。
- **双 UI 皮肤**：KernelSU 自带的 Material 3 和 Miuix（类 MIUI / HyperOS 毛玻璃）两套界面都在，设置里一键切换，功能完全一致。
- **超级用户授权**：应用列表走 PackageManager（已声明 `<queries>`，Android 11+ 能看到全部带 launcher 的应用），可以主动弹出高仿 root 授权框（允许 / 拒绝 / 记住）。授权过的应用挂 ROOT 徽标，并写入 su 日志。列表只含主用户（userId 0），多用户和工作资料不展示。
- **模块管理**：模块 ZIP 会真的解压到本地目录，可以启用、禁用、卸载；上游的模块仓库浏览也保留。
- **su 日志**：授权事件按官方 `sulog` 格式写进本地日志，App 内可查。
- **越狱模式**：一个独立的持久化演示模式（late-load 语义，重启失效），在未安装且 SELinux 为 Permissive 时出现在首页。
- **实验室控制面板**：屏幕上几乎所有内容都能改，见下文。
- **4 种桌面图标名**：`FakeKernelSU` / `KernelSU` / `KSU Manager` / `KSU`，用 `activity-alias` 动态切换。
- **47 种语言**：fork 新增的字符串全部补齐了翻译。
- 临时 / 永久卸载两种语义，演示数据随时可以重置。

---

## 实验室（控制面板）

FakeKernelSU 里几乎所有显示内容都由实验室驱动：首页状态、版本号、机型、内核信息、品牌名、桌面图标名，等等。

### 入口

`设置` → 「FakeKernelSU 实验室」（Material 和 Miuix 两套界面都有）。

### 隐藏入口

打开实验室里的「隐藏入口」开关后，设置页的入口会自动消失。实验室本身不会被删：

- 长按首页标题（约 0.5 秒，有振动反馈）随时能回去，关于页标题同样支持；
- 进实验室关掉开关，设置页入口立即恢复，无需重启。

适合现场演示、录屏，或者单纯不想让人一眼看出是模拟版。

### 能调什么

| 分区 | 可调项 |
|---|---|
| 运行状态 | Root 可用性开关（关掉后首页显示"已安装但 root 获取失败"的混合状态）、内嵌 LKM 更新提示开关、模拟 su 请求模式（每次手选 / 随机弹一个应用） |
| 功能状态 | 覆盖 `featureStatus`（supported / managed / unsupported），修复"功能灰显" |
| 版本号 | KSU 版本、管理器 versionCode / versionName、更新比较值。随便填，可以避免误报更新 |
| 模式 | 无 / GKI / LKM / 越狱（越狱是持久化模式） |
| 系统信息 | 机型、内核版本、指纹覆盖（留空显示真机真实值）、SELinux 模式、Seccomp 状态 |
| 命名 | 品牌名（应用内显示名）、应用内名称、桌面图标名（4 种预设） |
| 隐藏入口 | 开关 + 长按提示 |
| 危险区 | 重置演示状态 / 一键清除全部数据 |

---

## 快速上手

1. 首次打开，首页显示「未安装」。不需要 GKI 内核，任何设备都显示"未安装"而不是"不支持"。
2. 点「安装」，选「直接安装」（或其他方式），看刷写日志，提示完成。
3. 回到首页，状态卡显示「工作中」，版本号是模拟值。
4. 想看授权弹窗：「超级用户」页 → 三点菜单 → 「模拟 su 请求」→ 选一个应用 → 允许或拒绝。选「允许 + 记住」后该应用挂 ROOT 徽标，并写进 su 日志。
5. 想玩模块：「模块」页装个 ZIP 试试，禁用、卸载都行（卸载要"重启"才生效，跟真机一个脾气）。
6. 想换皮肤：`设置` → `UI 模式` → Material / Miuix，立即生效并记住。

---

## 下载与安装

- 从 [Releases](../../releases) 下载 APK。正式包由 Release 工作流自动构建并提交草稿，维护者审阅后发布，保证是正式签名、可以直接覆盖安装升级。
- 要求 Android 12+（minSdk 31），架构不限（APK 内没有 native 库）。
- 想删干净就直接卸载 App。数据都在它的私有目录里，卸载即消失。

---

## 从源码构建

### 环境要求

| 组件 | 版本 |
|---|---|
| JDK | 21+ |
| Gradle | 用仓库自带的 wrapper（9.7.1） |
| Android SDK | `platforms;android-37.0`、`build-tools;36.0.0` |
| NDK / Rust | 不需要（native 代码已全部移除） |

### 构建与测试

```bash
# Debug 包
./gradlew assembleDebug

# Release 包（R8 混淆 + 资源压缩；没配密钥时回退 debug 签名）
./gradlew assembleRelease

# 上游 12 个测试 + fork 的 fake 层测试（原子写、模块 id、解压上限、sulog 序号）
./gradlew test

# 只跑 fork 自己的 fake 层
./gradlew test --tests "me.weishu.kernelsu.fake.*"
```

> Windows 主机上有个已知噪声：`DownloadStoreTest` / `FileRegistryCacheTest` / `ScriptPackageTest`
> 里有 4 条断言依赖 POSIX 语义（`/` 分隔符、文件可执行位、`renameTo` 能覆盖已存在文件），
> 在 Windows 上会红，在 Android 运行时和 Linux CI 上都正常。这 4 条属于上游测试，按约定不改。

### 包名 / 应用名 / 版本号

- 包名和应用名由 Gradle 属性控制，已固化在 `gradle.properties`：
  `KSU_PACKAGE_NAME=com.fake.kernelsu`、`KSU_NAME=FakeKernelSU`。
  也可以临时覆盖：`./gradlew assembleDebug -PKSU_PACKAGE_NAME=com.example.fake -PKSU_NAME=MyFake`。
- 版本号依赖 git：`versionCode = 30000 + git 提交数`（`git rev-list --count HEAD`），
  `versionName = git describe --tags --always`。所以构建目录必须是一个有提交历史的 git 仓库，
  tarball 解压出来的目录会失败。带 tags 时 versionName 更好看，没有 tags 会回落到短 SHA（`--always` 兜底）。
  CI 用 `fetch-depth: 0`。

### 发布签名

本地 `assembleRelease` 不传密钥就回退 debug 签名，日常自测够用；也可以显式传入：

```bash
./gradlew assembleRelease \
  -PKEYSTORE_FILE=/path/to/release.jks \
  -PKEYSTORE_PASSWORD=xxx \
  -PKEY_ALIAS=xxx \
  -PKEY_PASSWORD=xxx
```

但 Release 工作流**强制要求**以下 4 个仓库密钥，缺任何一项都会在创建 tag 之前直接失败——
debug 签名的包永远无法被正式签名的包覆盖更新，不允许混进正式发布：

- `KEYSTORE_BASE64`：jks 文件的 base64（`base64 -w0 release.jks`）
- `KEYSTORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD`

密钥库只需生成一次，务必永久保管，丢了就再也无法更新已发布的版本：

```bash
keytool -genkeypair -alias fakekernelsu -keyalg RSA -keysize 2048 \
  -validity 10000 -keystore release.jks \
  -dname "CN=FakeKernelSU, OU=Release, O=FIOIU8, C=CN"
```

---

## 这个 Fork 改了什么

上游基线是 `tiann/KernelSU` 的 main 分支（2026-10 导入，只取 manager 模块）。
改造原则就一条：**保留 UI 外壳，把数据层全部换成本地文件 / SharedPreferences。**
截至目前涉及 155 个文件（+16007 / −3191），当前数字随时可以用 `git diff --shortstat 1f70e46 HEAD` 复核。

### 删掉的（上游的内核通信链）

| 删除内容 | 原作用 |
|---|---|
| `app/src/main/cpp/`（`jni.cc` / `ksu.cc` / `adbroot.cc` / CMakeLists） | JNI：libkernelsu.so 与内核 ioctl 通信 |
| `KsuCli` 中对 `libksud.so` 的全部调用 | ksud（Rust 编译的 so）：模块安装/启停、boot-patch |
| `ui/KsuService.kt` + `IKsuInterface.aidl` | AIDL RootService：以 root 身份枚举全部进程/包名 |
| `magica/`（AppZygotePreload / BootCompletedReceiver / MagicaService） | 越狱式 late-load 基础设施 |
| `proto/update_metadata.proto`、`core/tasks/ExtractImage.kt` / `Payload.kt` | 镜像解析相关 |
| NDK / Rust 构建依赖 | —— |

### 重写的（接口签名不变，数据源换本地）

| 重写内容 | 现在的行为 |
|---|---|
| `Natives.kt` | 纯 Kotlin 实现（删掉 `System.loadLibrary`），数据来自 SharedPreferences + `filesDir/adb/ksu/profiles.json` |
| `KsuCli.kt` | `listModules()` 读本地模块目录，返回同格式 JSON；安装/刷写改为合成一段假日志后返回成功 |
| `SuperUserRepositoryImpl` | 应用列表改用 PackageManager |
| 首页状态机 | 「未安装」= `!ksuActive`（去掉上游的 GKI 条件，老设备不再误显示"不支持"） |

### 新增的（fork 自己的代码）

fork 自有的文件一律放在上游不存在的包 / 目录下，上游更新时不会撞车。

| 新增内容 | 作用 |
|---|---|
| `fake/`（`FakeState` / `FakeFeatures` / `FakeProfiles` / `FakeModules` / `FakeSu` / `JsonStore`） | 全部演示状态的单一数据源 |
| `fake/repository/AppCatalog.kt` | 统一取包源（超级用户 / su 选择器共用） |
| `ui/screen/fakepanel/`（Material + Miuix 双实现） | 实验室控制面板 |
| `ui/screen/fakepanel/FakeSuRequest*` | 模拟 su 授权弹窗 |
| `ui/screen/fakepanel/EditSystemInfoDialog` | 首页设备信息长按编辑 |
| `ui/fake/FakeBrand` / `FakeNames` / `FakeUnlock` | 品牌名替换、启动器别名同步、长按解锁手势 |
| `res/values*/fake_strings.xml` | fork 自己的字符串（`fake_*`）+ 对上游资源的补充翻译 |
| `tools/`（同步 / 校验脚本）+ `docs/upstream-sync.md` | 上游同步流程与防冲突守卫 |

### 存储映射（和原版语义一一对应）

| 原版路径 | 演示版路径 |
|---|---|
| `/data/adb/ksu/` | `filesDir/adb/ksu/` |
| `/data/adb/modules/` | `filesDir/adb/modules/` |
| 内核里的 App Profile（ioctl） | `filesDir/adb/ksu/profiles.json` |
| ksud 管理的 su 日志 | `filesDir/adb/ksu/sulog.log` |

### 已知妥协

- 没有真 root，模块的 action 脚本和 WebUI 执行不了，只能模拟输出。
- 没有 ksud 开机钩子，模块的 `service.sh` / `post-fs-data.sh` 永远不会执行，"开机自启"只是文案。
- 第三方 App 调 `su` 感知不到，只能在 App 内做"模拟请求"。
- 重启 / 软重启按钮不会真的重启（最好也别真重启）。
- 管理器"检查更新"沿用上游实现，可用实验室的版本号覆盖避免误报；不需要的话在设置里关掉。

### 上游同步策略

本仓库的仓库根就是上游 [tiann/KernelSU](https://github.com/tiann/KernelSU) 的 `manager/` 子树，路径 1:1 对应，
同步时冲突都落在同名同路径的文件上。为了让合并尽量不手工解冲突，仓库做了四件事：

**0）接通了 git 血缘。**
导入是 squash 快照，本来和上游没有共同祖先，做不了 3 路合并。
提交 `07c335d` 把上游导入源 `4663610` 记录为第二个父提交（树完全不变），于是可以：

```bash
git fetch --no-tags upstream main
git merge -X subtree=manager upstream/main     # 真 3 路合并，冲突可见，可 --abort
```

**1）共享文件里只放上游的东西。**
`app/src/main/res/values*/strings.xml` 与上游逐字节一致（`git diff` 为零差异）；
fork 自己的字符串全部住在同目录的 `fake_strings.xml` 里，上游没有这个文件，永远不撞车。

> 这么较真是有原因的：这 47 个 locale 文件只要留下一行本地改动，上游每补一条翻译，
> 就可能在全部 47 个文件里同时冒出冲突。

**2）fork 的资源名统一带 `fake_` 前缀。**
上游不可能用同样的名字，也就不会出现"同名资源挤进同一个 configuration → aapt2 duplicate resource → 构建直接失败"这种事。

**3）偏离上游的地方全部登记在册。**
`tools/upstream/allowlist.txt` 列出 fork 改过或删掉的每一个上游文件并写明原因；
`tools/verify-divergence.ps1` 是 CI 里的守卫，检查 allowlist 覆盖、资源重复和同步漂移。

日常操作：

```bash
# 首选：git 3 路合并（国内网络先 export https_proxy=http://127.0.0.1:7897）
git fetch --no-tags upstream main
git merge -X subtree=manager upstream/main
```

```powershell
# 备选：上游大改（挪目录 / 批量重命名）时，文件级覆盖 + MANUAL 清单更省事
./tools/verify-divergence.ps1 -UpstreamRef upstream/main              # 守卫（CI 每次 push 都跑）
./tools/sync-upstream.ps1 -UpstreamRef upstream/main                  # 预演上游同步
./tools/sync-upstream.ps1 -UpstreamRef upstream/main -Apply           # 真正同步
```

完整流程、规则说明和排错见 [`docs/upstream-sync.md`](docs/upstream-sync.md)。

---

## 目录结构

```
FakeKernelSU/
├── app/
│   └── src/main/
│       ├── java/me/weishu/kernelsu/
│       │   ├── fake/            # 演示数据层（FakeState 等，fork 新增）
│       │   │   └── repository/  # AppCatalog（fork 新增）
│       │   ├── data/            # repository / registry（模块仓库 HTTP）/ script
│       │   ├── ui/
│       │   │   ├── screen/      # home / install / flash / superuser / module /
│       │   │   │               # modulerepo / sulog / settings / about / fakepanel …
│       │   │   ├── fake/        # fork 自带的 UI 工具（品牌名 / 启动器别名 / 解锁手势）
│       │   │   ├── component/   # 双 UI 共用组件
│       │   │   └── theme/       # Material / Miuix 主题
│       │   └── Natives.kt       # 重写为纯 Kotlin 的"内核通信" facade
│       └── res/                 # 47 个 locale + 双 UI 资源
│                             #   values*/strings.xml       与上游逐字节一致
│                             #   values*/fake_strings.xml  fork 自己的字符串
├── .github/
│   ├── workflows/ci.yml        # 构建 + 上游分歧守卫 + 每周同步巡检
│   └── workflows/release.yml   # 手动发布 → 提交 Releases 草稿
├── tools/                      # 上游同步 / 分歧校验 / 翻译批量处理脚本
│   └── upstream/               # allowlist.txt + upstream-ref.txt
├── docs/                       # upstream-sync.md、开发指南.md、改造方案.md
├── gradle.properties           # KSU_PACKAGE_NAME / KSU_NAME 在此固化
└── LICENSE                     # GPL-3.0（与上游非 kernel 部分一致）
```

---

## 贡献指南

欢迎 Issue 和 PR，提交前请读几条约定。

### 提交 Issue

- 先搜一下有没有重复的。
- Bug 报告请用模板，写清设备型号、Android 版本、App 版本、复现步骤、期望 / 实际行为，
  以及**是否在实验室里改过状态**——很多"异常"其实是实验室配置导致的。
- 功能请求请说明动机和期望的交互。

### 提交 PR

1. Fork 本仓库，从 `main` 切特性分支。
2. 双 UI 约定：新增或修改的页面，Material 与 Miuix 两套实现必须同步改，不允许只做一半。
3. 翻译约定：新增字符串必须一次补齐全部 **47 个 locale**（`values/` 英文 + 46 种翻译）。
   用 `tools/apply-translations.ps1` 批量写入、`tools/report-missing-translations.ps1` 查漏，
   漏翻会被 `tools/verify-divergence.ps1` 的规则 6 直接判红。上游存量字符串跟随上游，不要随手改。
4. Commit 走 [Conventional Commits](https://www.conventionalcommits.org/)（`feat:` / `fix:` / `refactor:` / `chore:` / `docs:`），一个 PR 只做一件事。
5. PR 模板里的自测清单请逐项确认：双 UI 都看过、实验室开关测过、卸载语义测过。
6. CI（自动构建 + "无 native so"校验）必须通过；建议在 `main` 上开启分支保护并要求状态检查。
7. UI 改动请附上截图。

### 安全相关问题

请勿公开提交安全 Issue，先私下联系维护者。

---

## 致谢与许可

- 界面与交互设计来自 [tiann/KernelSU](https://github.com/tiann/KernelSU) 及其贡献者。
- Miuix 皮肤来自 [Miuix](https://github.com/MiUI-Kernel-Resources/Miuix) 系列库。
- 模块系统、模块仓库等逻辑继承自上游，一并致谢。

本仓库采用 **GNU GPL-3.0**（`LICENSE`，与上游 KernelSU 非 kernel 部分相同；上游 `kernel/` 目录是 GPL-2.0-only，本仓库不含该部分）。
FakeKernelSU 与官方 KernelSU 项目无隶属关系。

---
---

# English

> [!IMPORTANT]
> **Disclaimer:** FakeKernelSU is a pure UI demo / entertainment build. It looks and feels like the
> official KernelSU manager, but it does **not** touch your kernel and grants **no real root access**.
> There are no native libraries in the APK (enforced by CI), no ioctl, no partition writes, no telemetry.
> The only network feature is the upstream module-repository browser, which you can simply not use.
> FakeKernelSU is **not affiliated** with the official KernelSU project. Do not use it to bypass any
> device security mechanism, and comply with your local laws and regulations.

## Features

- **Full install flow**: the official install page is restored (direct install / install to inactive
  slot / select image / download boot image, advanced options, KMI selection). "Direct install" plays
  a synthetic ksud flashing log and flips the home screen to Working.
- **Dual UI themes**: both Material 3 and Miuix (MIUI/HyperOS-style blur) are preserved; switch in
  Settings → UI mode. Functionality is identical.
- **Superuser**: package list via PackageManager, simulated root-request dialog (allow / deny /
  remember), ROOT badge, sulog entries. Main user (userId 0) only.
- **Modules**: ZIP install really extracts; enable / disable / uninstall; upstream module repo
  browsing kept.
- **Jailbreak mode**: a persistent demo mode (late-load semantics, lost on reboot) that appears on
  the home screen when not installed and SELinux is Permissive.
- **Fake control panel ("lab")**: nearly everything on screen is configurable.
- **4 launcher labels** via `activity-alias`; 47 languages; temporary vs. permanent uninstall.

## Opening the lab (control panel)

- Normal: Settings → FakeKernelSU lab (present in both themes).
- After enabling Hide entry, the settings entry disappears — but the lab itself is never deleted.
  Long-press the home screen title (~0.5 s, haptic feedback) to get back in; the About page title
  works too. Turn the switch off and the entry comes back immediately, no restart needed.

Lab sections: runtime state (root availability, LKM update hint, su-request mode), feature status
override, version overrides (KSU version, manager versionCode/versionName, compare value), mode
(None / GKI / LKM / Jailbreak), system info overrides (model, kernel version, fingerprint, SELinux,
seccomp), naming (brand, in-app name, launcher label), hide entry, danger zone (reset / wipe).

## Quick start

1. First launch shows Not installed on any device (no GKI requirement).
2. Install page → Direct install → synthetic flashing log → Working.
3. Superuser page → overflow menu → Simulate su request → allow / deny. "Allow + remember" puts a
   ROOT badge on the app and writes a sulog entry.
4. Modules page → install a ZIP → enable / disable / uninstall.
5. Settings → UI mode to switch Material / Miuix.

## Download

- Grab APKs from [Releases](../../releases). Published builds are drafted automatically by the
  Release workflow and reviewed by a maintainer before publishing, so they are always properly
  signed and update in place cleanly.
- Requires **Android 12+ (minSdk 31)**; no ABI restrictions (no native code in the APK).
- To remove everything, just uninstall the app — all data lives in its private storage.

## Building from source

| Component | Version |
|---|---|
| JDK | 21+ |
| Gradle | Bundled wrapper (9.7.1) |
| Android SDK | `platforms;android-37.0`, `build-tools;36.0.0` |
| NDK / Rust | Not needed (all native code removed) |

```bash
./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # R8 + resource shrinking; debug-signed without a keystore

./gradlew test                                        # upstream tests + the fork's fake-layer tests
./gradlew test --tests "me.weishu.kernelsu.fake.*"    # fake layer only
```

> Known noise on Windows: 4 assertions in `DownloadStoreTest` / `FileRegistryCacheTest` /
> `ScriptPackageTest` rely on POSIX semantics (`/` separators, the executable bit, `renameTo`
> replacing existing files). They fail on Windows hosts but pass on the Android runtime and Linux
> CI. These are upstream tests and are left untouched by convention.

- Package / app name: `KSU_PACKAGE_NAME` / `KSU_NAME` Gradle properties (pinned in
  `gradle.properties`: `com.fake.kernelsu` / `FakeKernelSU`); override ad hoc with `-P`.
- Versioning depends on git: `versionCode = 30000 + commit count`,
  `versionName = git describe --tags --always`. Build from a real clone with history (CI uses
  `fetch-depth: 0`); a tarball checkout will fail. Tags are optional — without them the version
  falls back to a short SHA.
- Local `assembleRelease` falls back to debug signing when no keystore is configured; you can also
  pass `-PKEYSTORE_FILE=... -PKEYSTORE_PASSWORD=... -PKEY_ALIAS=... -PKEY_PASSWORD=...` directly.
- **Release signing is mandatory for the Release workflow**: configure the repo secrets
  `KEYSTORE_BASE64` + `KEYSTORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD`, or the workflow fails
  before creating anything (no tag, no draft). A debug-signed APK could never be updated in place
  by a properly signed one, so unsigned builds stay out of releases.
- Generate the keystore once and back it up forever (losing it means you can never update published
  releases):
  `keytool -genkeypair -alias fakekernelsu -keyalg RSA -keysize 2048 -validity 10000 -keystore release.jks -dname "CN=FakeKernelSU, OU=Release, O=FIOIU8, C=CN"`

## What this fork changed

Baseline: `tiann/KernelSU` **main** (imported Oct 2026, manager module only). One principle:
**keep the UI shell, replace the entire data layer with local files / SharedPreferences.**
Currently 155 files changed (+16007 / −3191) — check the live numbers with
`git diff --shortstat 1f70e46 HEAD`.

- **Removed** (upstream kernel-communication chains): `cpp/` (JNI `libkernelsu.so` / `libadbroot.so`),
  all `libksud.so` calls (Rust ksud), `KsuService.kt` AIDL RootService, the whole `magica/` package,
  `update_metadata.proto`, image-extraction tasks, and the NDK / Rust build chain.
- **Rewritten** (same API surface, local data): `Natives.kt` as pure Kotlin (SharedPreferences +
  `profiles.json`), `KsuCli.kt` (local module JSON, synthetic flash logs), `SuperUserRepositoryImpl`
  (PackageManager), home state machine (not installed = `!ksuActive`, no GKI condition).
- **Added**: `fake/` data layer (plus `fake/repository/AppCatalog`), `fakepanel/` (both themes),
  simulated su-request dialogs, `EditSystemInfoDialog`, `ui/fake/FakeBrand` / `FakeNames` / `FakeUnlock`,
  and `res/values*/fake_strings.xml` holding the fork's own strings for all 47 locales. Fork-owned
  files always live in packages/directories that don't exist upstream, so upstream updates never collide.
- **Kept in sync with upstream**: `res/values*/strings.xml` is byte-identical to upstream, every
  divergence from upstream is declared in `tools/upstream/allowlist.txt`, and
  `tools/verify-divergence.ps1` (plus a weekly CI job) guards both. See
  [`docs/upstream-sync.md`](docs/upstream-sync.md).
- **Storage mapping**: `/data/adb/ksu` → `filesDir/adb/ksu`, `/data/adb/modules` → `filesDir/adb/modules`,
  kernel app profiles → `profiles.json`, ksud sulog → `sulog.log`.
- **Known compromises**: no real root (module action scripts / WebUI are simulated), no ksud boot
  hooks, third-party `su` calls are invisible to the app, reboot buttons are no-ops, and the
  upstream update check can be silenced with the lab's version override.

## Contributing

- Search before opening an issue. Bug reports: device, Android version, app version, repro steps,
  expected vs. actual, and **whether the lab state was modified** — many "anomalies" are just lab config.
- PRs: one thing per PR; **every UI change must be implemented in both Material and Miuix themes**;
  new strings must land in all 47 locales (`values/` English + 46 translations — batch-write with
  `tools/apply-translations.ps1`, audit with `tools/report-missing-translations.ps1`; missing
  translations fail CI via rule 6 of `tools/verify-divergence.ps1`). Upstream strings follow upstream;
  use Conventional Commits.
- CI (build + "no native libraries" check) must pass; branch protection on `main` is recommended.
- UI changes: attach screenshots.
- Security issues: contact maintainers privately instead of filing a public issue.

## Credits & License

- UI and interaction design: [tiann/KernelSU](https://github.com/tiann/KernelSU) and contributors.
- Miuix theme: [Miuix](https://github.com/MiUI-Kernel-Resources/Miuix) libraries.
- Licensed under **GNU GPL-3.0** (`LICENSE`), same as the non-kernel parts of upstream KernelSU
  (upstream `kernel/` is GPL-2.0-only and is not included here).
