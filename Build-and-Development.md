# 全端编译构建、工程规范与发版指南

本指南面向希望从源码自行编译、二次开发或向主仓库贡献代码的开发者。全仓所有端共用同一版本号、同一套 1,777 款设备目录与统一门禁校验脚本。

---

## 一、仓库六大顶层目录架构

仓库根目录严格划分为以下 **6 个业务顶层目录**（详见仓库根目录 `AGENTS.md` 与 `docs/CONVENTIONS.md`）：

| 顶层目录 | 职责与内部结构 |
| --- | --- |
| `apple/` | Apple 全端原生工程：`PodsStats/{App,Models,Services,Theme,Views/{Overview,Stats,Devices,Settings},Resources}`、`Shared/{Audio,Catalog,Insights,Security,System}`、`PodsStatsPlatform/`、`PodsStatsWatch/`、`PodsStatsWidgets/`、`Config/`、`OfflineModel/`、`Tests/` |
| `clients/` | 非 Apple 客户端：`android/`（纯原生主端 + `shared/` + `lite/` + `wear/`，零 WebView）、`desktop/`（Electron）、`harmonyos/`（ArkTS Stage 模型）、`web/`（React 19 + Vite 源码） |
| `miniapps/` | 全系小程序与轻应用：`wechat/`（微信小程序主仓）、`alipay/` 与 `douyin/`（自动派生，**禁止手改**）、`quickapp/`（安卓快应用）、`harmonyos-atomic/`（鸿蒙元服务） |
| `server/` | Python WSGI 排行榜/版本代理服务（`leaderboard.py`、`releases.py`）与静态网页工作台 `server/web/{styles,scripts,data,images}` |
| `tools/` | 工程生成、资产同步、小程序派生、Pages 构建与静态门禁脚本 |
| `docs/` | 11 语 README（`docs/readme/`）、操作/部署/构建/规范手册与双模截图（`docs/images/`） |

---

## 二、各端源码编译命令

### 1. Apple 全端（iOS / iPadOS / watchOS / macOS / visionOS）

环境要求：**macOS + Xcode 26.3+ + CMake 3.28+**（最低系统兼容 iOS 16.0 / watchOS 10.0 / macOS 14.0 / visionOS 1.0）。

```bash
# 生成 Xcode 工程（自动拉取并校验锁定版本的 XcodeGen 与 llama.cpp）
bash tools/prepare_project.sh
open PodsStats.xcodeproj

# 无签名 Release 编译校验（与 CI 一致）
xcodebuild -project PodsStats.xcodeproj -scheme PodsStats \
  -configuration Release -destination 'generic/platform=iOS' \
  -derivedDataPath build/DD CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGNING_IDENTITY="" build

# 运行统计核心引擎单元测试
mkdir -p build
swiftc -O apple/PodsStats/Models/Stats.swift apple/Tests/StatsCheck/main.swift -o build/statscheck
./build/statscheck
```

> **真机自签提醒**：用个人 Apple Developer 账号真机编译时，请将 `PodsStats`、`PodsStatsWidgets`、`PodsStatsWatch`、`PodsStatsWatchWidgets` 四个目标修改为同一开发团队与自己的 Bundle ID 前缀，并同步更新 `apple/Shared/Insights/ListeningSnapshot.swift` 中的 App Group ID；改动 `apple/Shared/` 文件时务必核对 `project.yml` 中 `PodsStatsWatch`、`PodsStatsWidgets`、`PodsStatsMac` 与 `PodsStatsVision` 的白名单文件列表。

### 2. React 19 Web 前端

环境要求：**Node.js 22+**。

```bash
npm --prefix clients/web ci
npm --prefix clients/web run dev     # 本地热更新开发（自动代理 /api 与静态资源至 127.0.0.1:8765）
npm --prefix clients/web run build   # 构建并预渲染产出 server/web/index.html 与 server/web/scripts/react-*.js
```

### 3. Windows / Linux Electron 桌面端

```bash
npm --prefix clients/desktop ci
npm --prefix clients/desktop start           # 本地调试运行
npm --prefix clients/desktop run package:win   # 产出 Windows 安装版 + 便携版 EXE
npm --prefix clients/desktop run package:linux # 产出 Linux 便携 AppImage
```

打包产物位于 `clients/desktop/dist/`。

### 4. Android 纯原生主端、Lite 与 Wear OS（`.apk` & `.aab`）

环境要求：**JDK 17 + Android SDK 36 + Gradle 8.13**。

> **Windows 重要提示**：在 Windows 上编译 Android 时，请务必将仓库放在**纯英文路径**（如 `D:\workspace\podhours-local`），否则 Android Gradle 插件会拒绝构建。

```bash
cd clients/android

# 调试 APK（100% 零 WebView 纯原生 Java）
gradle :assembleDebug :lite:assembleDebug :wear:assembleDebug

# 正式 Android App Bundle（用于 Google Play / 应用商店分发）
gradle :bundleRelease :lite:bundleRelease :wear:bundleRelease
```

说明：
- Wear OS 同步手机报告要求手机与手表由**同一套签名证书**签署；
- GitHub Actions 正式发版使用 `PODHOURS_ANDROID_KEYSTORE_BASE64` 与 `PODHOURS_ANDROID_KEYSTORE_PASSWORD` 同时产出并签名校验 `.apk` 与 `.aab`。

### 5. HarmonyOS NEXT（鸿蒙原生 `.hap` 与元服务）

环境要求：**DevEco Studio 5.0+**（HarmonyOS SDK API 12+）+ Node.js。

```bash
# 先将最新网页工作台与设备目录同步至鸿蒙工程
node clients/harmonyos/scripts/sync-web-assets.mjs
```

随后用 DevEco Studio 打开 `clients/harmonyos/` 配置签名编译 `.hap`；如需构建免安装鸿蒙元服务与 2×2 / 2×4 桌面万能卡片，请打开 `miniapps/harmonyos-atomic/`。

### 6. 小程序（微信 / 支付宝 / 抖音）与安卓快应用

```bash
# 同步 1,777 款设备目录与示例生成器至全部轻应用
python tools/sync_light_clients.py

# 由微信小程序主仓自动派生支付宝与抖音小程序（严禁手改 alipay / douyin）
python tools/build_miniapp_targets.py
```

- **微信小程序**：微信开发者工具导入 `miniapps/wechat/`（主包约 53 KB，设备库位于独立分包 `subpkg/catalog`）；
- **支付宝 / 抖音小程序**：分别打开 `miniapps/alipay/`、`miniapps/douyin/`；
- **安卓快应用**：在 `miniapps/quickapp/` 目录执行 `npm install && npm run build` 生成 `.rpk`。

---

## 三、强制工程规范与格式化标准

所有贡献代码必须遵守根目录的 `AGENTS.md`、`.editorconfig`、`.gitattributes`、`.prettierrc.json` 与 `pyproject.toml`：

1. **编码与缩进**：全仓文本文件强制 **UTF-8 + LF（`\n`）+ 末尾单换行 + 无行尾空格**；Swift / Java / Python / Gradle 为 4 空格缩进，JS / JSX / CJS / MJS / CSS / HTML / JSON / YAML / ETS 为 2 空格缩进。
2. **命名大小写铁律**：
   - Swift (`apple/`)：`PascalCase.swift`，属性一律 `camelCase`（通过 `CodingKeys` 映射下划线 JSON）；
   - Java (`clients/android/`)：包目录小写，`PascalCase.java`；
   - React JSX (`clients/web/src/`)：组件 `PascalCase.jsx`，Hook `camelCase.js`；
   - Web JS / Electron / 小程序：`kebab-case.js` / `.cjs` / `.mjs`，严禁新增 ES5 `var`；
   - Python (`server/`, `tools/`)：`snake_case.py`。
3. **单文件体积红线**：所有业务源码文件**严禁超过 600 行**（不含编译产物、多语言词典与三方 vendor）。
4. **中文注释规范**：每个业务源码文件顶部需有 1 行简洁简体中文职责说明；新代码注释使用简体中文，克制精炼。
5. **一键格式化命令**：
   ```bash
   npx --yes prettier@3.5.3 --write <前端或小程序目标文件>
   ruff format server tools && ruff check server tools
   ```

### 衍生产物联动同步链（改上游必跑下游）

- 修改 `clients/web/src/` → 运行 `npm --prefix clients/web run build`
- 修改 `server/web/` → 运行 `node clients/harmonyos/scripts/sync-web-assets.mjs` 与 `python tools/sync_light_clients.py`
- 修改 `miniapps/wechat/` → 运行 `python tools/build_miniapp_targets.py`

---

## 四、设备目录扩展与提交前强制门禁

全端设备库统一维护在以下文件：
- 型号主表：`server/web/data/headphone-models.txt`（19 类、1,777 款设备）
- 别名字典：`server/web/data/headphone-aliases.txt`
- 照片索引：`server/web/data/device-photos.json` 与 `server/web/images/device-photos/`（53 张透明 WebP）
- 声学规格：`server/web/data/device-specs.json`（110 款详尽规格 + 39 组品牌系列规则）

每次提交代码前**必须零报错通过仓库门禁**：

```bash
# 日常提交校验（版本号一致性、JS/Python 语法、设备目录、i18n 与文件规范）
python tools/check_repo.py

# 发版前校验期望版本号
python tools/check_repo.py --expected-version X.Y.Z
```

---

## 五、GitHub Actions 自动化与正式发版流程

| 工作流文件 | 触发条件 | 职责 |
| --- | --- | --- |
| `.github/workflows/check.yml` | 推送 `main` 或发起 PR | 运行 `check_repo.py` 并按变更路径触发对应平台增量语法/编译检查 |
| `.github/workflows/android-emulator-smoke.yml` | 改动 Android 代码合入 `main` / PR / 手动 | 构建 Debug 与带 R8 签名 Release 包，在 Android API 28（无 GMS）与 API 35 模拟器真实启动验证零闪退 |
| `.github/workflows/pages.yml` | 网页前端改动或发版 | 构建并发布静态工作台至 GitHub Pages（含 `/downloads` 独立页面，支持自定义域名） |
| `.github/workflows/release.yml` | 推送 `v*.*.*` 标签或手动触发 | 全端并行打包 iOS `.ipa`（含 iPod touch 15+ 专版）、macOS `.dmg`、Android/Lite/Wear 32/64 位 `.apk` & `.aab`、Windows `x64`/`ia32` `.exe`、Linux `.AppImage`、生成 `SHA256SUMS.txt` 并发布 Release |
| `.github/workflows/cleanup-artifacts.yml` | 每周日定时 / 手动 | 自动清理过期构建产物与缓存 |
| `.github/workflows/codeql.yml` | 定期 / 触发 | Actions / Python / Swift 安全扫描 |

正式发版三步走：
1. 同步更新全仓版本号（`project.yml`、`clients/desktop/package.json` & `package-lock.json`、`server/web/index.html`、`clients/android/build.gradle`、`clients/harmonyos/AppScope/app.json5` & `entry/oh-package.json5`）并在 `RELEASE_NOTES.md` 顶部写入 `## PodsStats X.Y.Z` 日志；
2. 本地执行 `python tools/check_repo.py --expected-version X.Y.Z` 确认零报错；
3. 推送 `main` 待检查全绿后打标签 `git tag vX.Y.Z && git push origin vX.Y.Z` 触发自动全端打包发布。
