# 全平台客户端矩阵与差异对照

PodHours / PodsStats 坚持「**对应端原生体验、全端共享同一套 1,777 款设备目录与统计口径**」，目前已覆盖 Apple、Android、鸿蒙、桌面、网页与轻应用共 **12+ 种运行形态**。

---

## 一、全平台总览矩阵

| 平台 / 形态 | 技术栈与源码目录 | 安装包 / 获取方式 | 数据来源 | 平台专属亮点 |
| --- | --- | --- | --- | --- |
| **iPhone / iPad / iPod touch** | 原生 SwiftUI (`apple/PodsStats/`)<br>iOS 16.0+（含 **iPod touch iOS 15+** 专版） | Release `.ipa`（ad-hoc，需自签保留 HealthKit）或 Xcode 编译 | **HealthKit 直读** + 健康包导入 + 手动补记 | 完整液态玻璃与通透度调节、iPad 全屏分栏布局、iPod touch 15+ 适配、Live Activities、桌面小组件、5 页年度视频导出、Vision 抠图、BLE 电量曲线、120Hz 帧率控制、iCloud 备份 |
| **Apple Watch** | 原生 SwiftUI (`apple/PodsStatsWatch/`)<br>最低 watchOS 10.0 | 随 iOS 应用自动附带安装 | 手表本地只读 HealthKit + iPhone 同步 | 今日 / 近 7 天 4 视图 / 耳机 7·30·全部独立浏览、**14 款表盘复杂功能** |
| **macOS** | 原生 SwiftUI (`apple/PodsStatsPlatform/`)<br>最低 macOS 14.0 | `macos-arm64` / `macos-x86_64` `.dmg` | 拖入 / `⌘O` 导入多厂商健康包 | 原生桌面窗口、Apple Intelligence / 本地 GGUF / 自定义云端 AI、全功能设备库 |
| **visionOS** | 原生 SwiftUI (`apple/PodsStatsPlatform/`)<br>最低 visionOS 1.0 | Xcode 源码编译 | HealthKit + 导出包导入 | 原生空间计算玻璃窗口与设备舞台 |
| **Windows / Linux** | Electron (`clients/desktop/`) | Windows **64 位 (`x64`) & 32 位 (`ia32`)** 安装版/便携版<br>Linux `-x86_64-portable.AppImage` | 拖入多厂商健康导出包 | Windows NPU 探测（Intel/AMD/Qualcomm）、Foundry Local / Ollama、`podhours-ai:cloud-request` 无 CORS 云端 AI 代理、公开音频输出检测 |
| **Web / PWA** | React 19 + Vite 预渲染 (`clients/web/` → `server/web/`) | 访问 [podhours.daipai.dev](https://podhours.daipai.dev/) 或 [`/downloads`](https://podhours.daipai.dev/downloads) | Web Worker 流式解析全厂商健康包 | 零安装即开即用、下载中心自动识别设备架构优先推荐、WebNN/WebGPU 本机 AI + 6 协议云端 AI 流式对话、Clean URL 与 Service Worker 离线防撕裂缓存 |
| **Android（主端）** | **100% 零 WebView 纯原生 Java + C11 JNI** (`clients/android/`)<br>最低 Android 6.0 (API 23) | `arm64-v8a`（64 位）/ `armeabi-v7a`（32 位）/ `universal` `.apk` & `.aab` | 多厂商健康包 + **本机耳机持久化计时** + Android 14+ Health Connect | 32/64 位 C11 JNI 加速（16KB 页对齐）、零 WebView 流畅原生 UI、SoC NPU 探测、6 协议自定义云端 AI 对话、海报直分享至社交平台、1,777 设备库与全部 10 大玩法 |
| **Android Lite** | 零 WebView 极简原生 + C11 JNI (`clients/android/lite/`) | `android-lite` 32/64 位/通用 `.apk` & `.aab` | 多厂商导出包 + 轻量化记录 | 零三方重依赖、启用 R8 与资源极致瘦身，老旧或小内存设备首选 |
| **Wear OS** | 纯原生手表端 (`clients/android/wear/`) | `wearos` `.apk` & `.aab` | 配对 Android 手机一键推送摘要 | 针对圆形/方形表盘优化的轻量化时长与主力耳机卡片（需与手机端同签名） |
| **HarmonyOS NEXT** | 原生 Stage 模型 ArkTS (`clients/harmonyos/`)<br>API 12+ | DevEco Studio 5.0+ 构建 `.hap` | `@kit.AudioKit` 本机耳机记录 + `@kit.HealthServiceKit` + 多厂商健康包 | 麒麟 NPU 能力桥接、原生音频路由监控与离线 `@kit.ArkWeb` 完整工作台 |
| **鸿蒙元服务** | ArkTS Atomic Service (`miniapps/harmonyos-atomic/`) | DevEco Studio 构建免安装元服务 | 共享设备库与示例体验 | 免安装即点即用，提供 2×2 / 2×4 桌面万能卡片 |
| **微信 / 支付宝 / 抖音小程序** | 微信原生主仓 (`miniapps/wechat/`) 自动派生支付宝/抖音 | 各自开发者工具导入 | 共享设备目录（独立分包）与工具 | 主包约 53 KB 极速冷启，随时查设备参数、耳机柜与护耳工具 |
| **安卓快应用** | Quick App Alliance (`miniapps/quickapp/`) | `npm run build` 生成 `.rpk` | 共享设备库与轻工具 | 兼容华为 / 小米 / OPPO / vivo / 荣耀主流国产机型快应用引擎 |

---

## 二、怎么选择最适合你的版本？

- **不知道下哪个架构包？**：访问官网 [**`/downloads` 下载中心**](https://podhours.daipai.dev/downloads)，页面会自动检测您的操作系统与 32/64 位架构并在顶部推荐合适版本。
- **日常主力用 iPhone / AirPods**：首选 **iOS 原生客户端（PodsStats）**，一次授权 HealthKit 即可自动持续追踪，搭配桌面小组件、Apple Watch 表盘与年度 MP4 视频体验最完整；经典小屏旧机可选 **iPod touch (iOS 15+)** 兼容构建。
- **不想安装、偶尔导包复盘**：直接打开网页版 [https://podhours.daipai.dev/](https://podhours.daipai.dev/)，或添加到桌面作为 PWA，跨系统通用。
- **使用 Windows / Linux 且想玩转本机 NPU / Ollama 或自定义云端 AI（免 CORS 困扰）**：推荐下载 **Electron 桌面端**（支持便携版免安装）。
- **Android 手机用户**：推荐安装 **Android 纯原生主端**（同时支持 `.apk` 与 `.aab`），配合本机耳机计时与 Android 14+ Health Connect 持续沉淀自己的听歌档案；追求极致小体积可选 **Android Lite**。
- **华为纯血鸿蒙用户**：编译安装 **HarmonyOS NEXT 原生 `.hap`**，直接通过 `@kit.AudioKit` 记录日常佩戴时长。
- **只想随手查 1,777 款耳机参数或抽签**：网页版、微信小程序或鸿蒙元服务均可秒开使用。

---

## 三、全端多语言覆盖

- **Apple 全端**：支持 33 种系统 `.lproj` 本地化包，其中 10 门核心语言（`zh-Hans` / `zh-Hant` / `en` / `ja` / `ko` / `fr` / `de` / `es` / `pt-BR` / `ru` / `ar`）实现 **100% 全词条覆盖**，支持应用内自由切换或「跟随系统语言」。
- **Web / 桌面 / 鸿蒙**：完整支持全球 **11 种语言**（含阿拉伯语 RTL 布局与下拉语言搜索）。
- **项目文档**：仓库首页 README 已同步提供 11 语版本（位于 `docs/readme/`）。
