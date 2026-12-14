<div align="center">
  <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/logo-squircle.png" width="92" height="92" alt="PodHours / PodsStats Logo">

  <h1>PodHours / PodsStats — English Wiki Hub</h1>
  <p><strong>See every hour your headphones stay with you.</strong></p>
  <p>Local-first, privacy-respecting headphone listening analytics, 1,777-device acoustic catalog, on-device &amp; custom cloud AI insights, and an interactive listening lab across 12+ platforms.</p>

  <p>
    <a href="https://podhours.daipai.dev/"><strong>🌐 Launch Web App</strong></a> ·
    <a href="https://podhours.daipai.dev/downloads"><strong>📦 Downloads Hub</strong></a> ·
    <a href="Home"><strong>🇨🇳 简体中文 Wiki 首页</strong></a> ·
    <a href="https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/readme/README.en.md"><strong>English README</strong></a>
  </p>
</div>

---

## 1. Core Highlights

- **Zero-Upload Local Privacy**: Raw health exports (Apple Health `export.zip`/`export.xml`, Huawei/HarmonyOS, Samsung Health, Xiaomi/Zepp, OPPO, vivo, Honor, Google Takeout) and live HealthKit / Health Connect / HealthServiceKit reads are parsed **100% on your device** and never leave it.
- **On-Device AI + Custom Cloud AI (6 Protocols · 18 Presets · Conversational Chat)**:
  - Automatically selects local `NPU → GPU → CPU` hardware (Apple Foundation Models, local `llama.cpp` Qwen2.5 GGUF, Windows NPU / Foundry Local, WebNN, WebGPU WGSL Compute Shaders, Android & HarmonyOS NPU probing).
  - Optionally connect your own LLM endpoint across **6 native protocols**: `OpenAI Chat Completions` (with SSE streaming on Web), `OpenAI Responses API`, `Anthropic Messages`, `Google Gemini`, `Azure OpenAI`, and `Ollama Native (/api/chat)` — with **18 built-in presets** plus a **Fully Custom** mode for deep reports and multi-turn conversational Q&A.
  - Only sanitized aggregate stats (never raw health files) are sent directly to your configured endpoint; API keys remain strictly local (Keychain on Apple, private storage on Android, localStorage on Web), and Electron desktop uses a restricted main-process proxy (`podhours-ai:cloud-request`) to avoid browser CORS blocks without weakening renderer CSP.
- **Rich Analytics & Storytelling**: Live wearing card, weekly day-by-day comparison vs. last week, manual session logging, annual heatmap, 8-week WHO hearing health panel with **"Keep Current Volume vs. -3 dB"** simulation, 24h polar listening radar, 6-currency headphone collection valuation, retired-gear archive, BLE GATT (`0x180F`) battery history curves, 5-page Annual Review with native **1080×1920 50fps MP4** video export, Time Machine, **12 Apple Watch-styled embossed achievement medals**, VS Arena, Collector / Text posters, and one-tap direct social sharing (WeChat, Xiaohongshu, Weibo, QQ, Douyin, X, Telegram, Instagram).
- **1,777-Device Acoustic Catalog & Listening Lab**: 19 categories, 53 transparent 512×512 WebP photos, 110 curated full specs, Gear Locker, 3-way side-by-side comparison, daily roulette picker, Apple Vision on-device subject cutout, 5-track winter soundscape mixer, 360° spatial blind-test radar, 6–20 kHz hearing limit sweep, WHO safety budget, ANC rating, ear-tip fit check, and dust care.
- **13 Liquid Glass Themes & 15 Global Holiday Skins**: Auto-switches on holiday dates via offline Gregorian, Chinese Lunar, Islamic Umm al-Qura, and Easter calendars, complete with **Liquid Glass Transparency** controls (`15% / 55% / 88%` presets + slider), Aurora backdrop, winter snowfall enabled by default, per-tab App Lock, display-cutout manual inset controls, and 120 Hz ProMotion FPS tuning.

---

## 2. Multi-Platform Matrix

| Platform | Tech Stack & Directory | Distribution | Key Capabilities |
| --- | --- | --- | --- |
| **iOS / iPadOS / iPod touch** | Native SwiftUI (`apple/PodsStats/`) — iOS 16.0+ & **iPod touch (iOS 15+)** | `.ipa` (ad-hoc; re-sign with HealthKit) or Xcode | Direct HealthKit read, full-screen iPad layout, iPod touch 15+ build, Live Activities, Widgets, Annual MP4 export, Vision cutout, BLE battery curves, iCloud backup |
| **watchOS (10.0+)** | Native SwiftUI (`apple/PodsStatsWatch/`) | Bundled with iOS | Today / 7-day 4-view / per-headphone 7·30·All stats, standalone read-only Watch HealthKit, **14 watch complications** |
| **macOS (14.0+) & visionOS (1.0+)** | Native SwiftUI (`apple/PodsStatsPlatform/`) | `.dmg` (arm64 / x86_64) / Xcode | Native desktop & spatial windows, local & custom cloud AI |
| **Windows / Linux** | Electron (`clients/desktop/`) | Windows **64-bit (`x64`) & 32-bit (`ia32`)** installer/portable & Linux `.AppImage` | Windows NPU detection (Intel / AMD / Qualcomm), Foundry Local, Ollama, CORS-free custom AI proxy |
| **Web / PWA** | React 19 + Vite (`clients/web/` → `server/web/`) | [podhours.daipai.dev](https://podhours.daipai.dev/) · [`/downloads`](https://podhours.daipai.dev/downloads) | Auto-detecting platform downloads hub, zero-flash theme boot, Web Worker ZIP/XML parser, WebNN/WebGPU local AI, 6-protocol streaming cloud AI, offline PWA |
| **Android / Lite / Wear OS** | 100% Native Java + C11 JNI, Zero WebView (`clients/android/`) | `arm64-v8a` / `armeabi-v7a` / `universal` `.apk` & `.aab` (API 23+) | 32/64-bit C11 JNI acceleration (16KB page aligned), persistent local headphone meter, Android 14+ Health Connect, 6-protocol cloud AI chat, Watch sync |
| **HarmonyOS NEXT & Atomic Service** | Native ArkTS Stage Model (`clients/harmonyos/`, `miniapps/harmonyos-atomic/`) | DevEco Studio 5.0+ (API 12+) | `@kit.AudioKit` live recording, `@kit.HealthServiceKit`, Kirin NPU bridge, 2×2 / 2×4 desktop cards |
| **WeChat / Alipay / Douyin Mini Programs & Quick App** | `miniapps/{wechat,alipay,douyin,quickapp}/` | Respective DevTools / `.rpk` | Ultra-lightweight ~53 KB main package with 1,777-device catalog subpackage & audio tools |

---

## 3. Quick Local Run & Repository Checks

```bash
# 1. Preview Web Workbench + Leaderboard locally (http://127.0.0.1:8765)
python -c "from pathlib import Path; from tempfile import TemporaryDirectory; from wsgiref.simple_server import make_server; from server import leaderboard; tmp = TemporaryDirectory(prefix='podhours-'); leaderboard.DATABASE = Path(tmp.name) / 'leaderboard.sqlite3'; leaderboard.initialize(); make_server('127.0.0.1', 8765, leaderboard.application).serve_forever()"

# 2. Run the mandatory repository gatekeeper (versions, syntax, catalog, i18n, line limits)
python tools/check_repo.py

# 3. Build React 19 Web UI & sync light clients
npm --prefix clients/web ci && npm --prefix clients/web run build
node clients/harmonyos/scripts/sync-web-assets.mjs
python tools/sync_light_clients.py
python tools/build_miniapp_targets.py
```

---

## 4. Detailed Documentation Links

- **English Repo Docs**: [README.en.md](https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/readme/README.en.md) · [USAGE.en.md](https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/USAGE.en.md) · [BUILD.en.md](https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/BUILD.en.md) · [DEPLOYMENT.en.md](https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/DEPLOYMENT.en.md) · [PRIVACY.en.md](https://github.com/Matrtex/PodHours-PodsStats/blob/main/docs/PRIVACY.en.md)
- **Full Wiki Pages (Simplified Chinese)**:
  - [Quick Start & Multi-Vendor Import](Quick-Start)
  - [Complete Features Overview](Features-Overview)
  - [On-Device AI & Custom Cloud AI Endpoints](AI-and-Custom-Endpoints)
  - [1,777-Device Catalog & Listening Lab](Catalog-and-Audio-Lab)
  - [Metrics & Acoustic Methodology](Metrics-and-Methodology)
  - [All-Platform Client Matrix](Platforms-and-Clients)
  - [Self-Hosting & GitHub Pages Deployment](Self-Hosting-and-Deployment)
  - [Build Guide & Engineering Conventions](Build-and-Development)
  - [Privacy Whitepaper & Non-Commercial License](Privacy-and-License)
  - [FAQ & Troubleshooting](FAQ-and-Troubleshooting)

---

## 5. Strict Non-Commercial License & Disclaimer

Original contributions by **Matrtex** are licensed under the **[PodHours / PodsStats Non-Commercial License](https://github.com/Matrtex/PodHours-PodsStats/blob/main/LICENSE)** — free for personal study, research, and private non-commercial use only. **Any direct or indirect commercial use** (paid distribution, IAP/subscriptions, ads, commercial SaaS hosting, enterprise production deployment, or closed-source commercial bundling) is **strictly prohibited** without prior written permission. All listening charts and audio tests are for personal awareness only and do not constitute medical or clinical audiological advice.
