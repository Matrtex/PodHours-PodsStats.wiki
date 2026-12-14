# 常见问题与故障排查手册

遇到权限、导入、云端 AI 终结点、蓝牙电量或构建问题时，请先对照下表快速定位。如仍未解决，欢迎导出脱敏诊断日志后前往 [GitHub Issues](https://github.com/Matrtex/PodHours-PodsStats/issues) 反馈。

---

## 一、数据读取与文件导入问题

### 1. iPhone 打开 PodsStats 一片空白，读不到耳机时长
- 打开 iPhone **「设置 → 隐私与安全性 → 健康 → 数据访问权限与设备 → PodsStats」**，确认已开启 **「耳机音频暴露」** 的读取权限。
- 回到系统「健康」App →「浏览 → 听力 → 耳机音频暴露」，确认系统本身确实存在记录（部分非 MFi 第三方蓝牙耳机在系统里可能仅在「蓝牙设备类型」设为「耳机」后才会被 iOS 估算记录）。
- 如果你是使用 Release 中的 ad-hoc `.ipa` 自签安装的，请确认重签工具**完整保留了 HealthKit Entitlements**（缺少 HealthKit 权限会导致系统静默返回空数据）。
- 若历史数据特别庞大，可先在 **「个人 → 数据来源 → 健康记录读取范围」** 切换为「近 30 天」快速验证。

### 2. 导入健康压缩包提示找不到 `export.xml` 或格式不支持
- Apple 健康导出请直接拖入完整的 `export.zip` 或解压出的根目录 `export.xml`，**不要只压缩或选取子文件夹**（例如仅打包 `electrocardiograms/`）。
- 如果是从华为、三星、小米、OPPO、vivo、荣耀或 Google Takeout 导出的压缩包，若该厂商归档仅含步数/睡眠/心率而无系统耳机分贝字段，解析器会清晰提示已识别到的体征摘要，建议搭配 Android / 鸿蒙 App 内的 **「开始计时（本机耳机记录）」** 使用。

### 3. 网页版刷新页面后，刚才导入的数据不见了？
- **这是有意设计的隐私保护机制**。网页版默认只在浏览器当前会话内存中解析你的原始健康文件，不向磁盘持久化原始健康明细，刷新或关闭标签页即自动释放。如需留存结果，可在报告页导出每日统计 CSV、聆听海报或保存本地快照。

---

## 二、自定义云端 AI 终结点排查

### 1. 网页端点击「测试连接」报 `Failed to fetch` 或 CORS 错误
- 部分大模型中转站或私有网关默认未配置浏览器跨域响应头（`Access-Control-Allow-Origin`）。
- **解决方式**：
  1. 优先使用官方支持浏览器 CORS 的服务，或在你的 Nginx / Caddy / Cloudflare Worker 网关上补充允许 `https://podhours.daipai.dev`（或你的自建域名）及 `Authorization` / `x-api-key` / `x-goog-api-key` / `api-key` 请求头；
  2. 直接使用 **Electron 桌面端（Windows / Linux）**、**Apple 原生端** 或 **Android 纯原生端**——Electron 桌面端内置主进程受限请求代理，彻底不受浏览器 CORS 限制。

### 2. 报错 `HTTP 401` / `HTTP 403`
- 请检查 API Key 是否多复制了前后空格或 `Bearer ` 前缀（界面只需填纯 Key，客户端会自动按所选协议拼接 `Bearer`、`x-api-key`、`x-goog-api-key` 或 `api-key`）。
- 确认当前所选协议与终结点一致（例如 Claude 选 `Anthropic Messages`，Gemini 选 `Google Gemini`，Azure 选 `Azure OpenAI`，Ollama 原生端口选 `Ollama`）。

### 3. 报错 `HTTP 404` 或模型不存在
- 检查 Base URL 是否填入了正确的版本路径（例如 OpenAI 兼容端点通常以 `/v1` 结尾，智谱为 `/api/paas/v4`，火山方舟为 `/api/v3`；若直接填入含 `/chat/completions`、`/responses` 或 `/messages` 的完整路径，客户端会自动识别避免重复拼接）。
- 核对模型 ID 拼写是否与服务商控制台完全一致（例如 `deepseek-chat`、`gpt-4o-mini`、`gemini-2.5-flash`）。

### 4. 连接本机 Ollama / LM Studio 失败
- 请确认 URL 使用 `http://127.0.0.1:11434`（Ollama）或 `http://127.0.0.1:1234/v1`（LM Studio）而非公网 HTTP；
- 若在浏览器访问本机 Ollama，启动 Ollama 前需设置环境变量 `OLLAMA_ORIGINS=*`（或指定站点来源）放行跨域请求。

---

## 三、蓝牙电量、Apple Watch、小组件与桌面安装

### 1. 为什么某副蓝牙耳机在设备详情里不显示精确电量？
- 跨品牌读取蓝牙外设电量受限于操作系统隐私沙箱，PodHours 仅通过标准 **BLE GATT Battery Service (`0x180F`)** 与系统公开音频路由读取。
- 部分耳机（如部分走私有加密协议或仅通过经典蓝牙 HFP 汇报电量的型号）不向第三方应用广播标准 GATT 电池特征值，因此无法读取精确电量，属于系统与硬件协议限制。

### 2. Apple Watch 或桌面小组件数据没有及时更新
- 确认 Apple Watch 已安装伴侣 App，并在 iPhone 上打开一次 PodsStats 等待数据刷新完成；
- 近 7 天统计需要先把读取范围设为至少「近 7 天」；
- 在 watchOS 10+ 环境下，Apple Watch 也支持在手表端授权只读 HealthKit 独立刷新近期记录。

### 3. macOS 提示“无法验证开发者” / Windows SmartScreen 拦截
- 请先对照 GitHub Releases 附带的 `SHA256SUMS.txt` 校验安装包哈希值确保文件完整未篡改；
- 开源非商用项目未购买高昂的企业 EV 签名证书，macOS 可在 **「系统设置 → 隐私与安全性」** 中点击 **「仍要打开」**，或右键 App →「打开」；Windows 在 SmartScreen 弹窗点击「更多信息 → 仍要运行」。

---

## 四、排行榜、开发者构建与诊断日志

### 1. 提交排行榜报错 `409 period_changed`
- 刚好遇到 UTC 00:00 跨周、跨月或跨年周期切换边界，刷新榜单页面重新拉取最新周期标识后再提交即可。

### 2. 在 Windows 上编译 Android 失败
- Android Gradle 插件对含中文的路径存在兼容性问题，请将仓库克隆到**纯英文路径**（例如 `D:\workspace\podhours-local`）后再运行 `gradle` 命令。

### 3. 如何导出诊断日志与提交高质量反馈？
- **iOS / iPadOS**：前往 **「个人 → 诊断与调试日志」**，可实时查看温控状态、内存占用与最近运行事件，一键复制或导出 `.log` 文件。
- **网页端 / 桌面端**：点击页面底部的 **「诊断日志」** 即可查看与导出，或点击 **「意见反馈」** 一键跳转 GitHub Issue 并自动附带脱敏后的版本号、系统、视口与语言信息（绝不含任何个人健康数据）。
