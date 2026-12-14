# 本机 AI 与自定义云端 AI 终结点指南

PodHours / PodsStats 坚持 **「本机 AI 零上传默认可用，自定义云端 AI 按需自由扩展」** 的双引擎设计：不开任何 API 也能调用设备本机硬件获得护耳洞察；配置自己的模型终结点后，更能解锁深度智能分析与多轮对话式问答。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-ai-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-ai-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-ai-light.png" width="76%" alt="AI 聆听解读界面">
  </picture>
</div>

---

## 一、全端本机 AI（默认模式 · 100% 离线零上传）

无需联网、无需 API Key，各端自动按 **`NPU → GPU → CPU`** 顺序探测最优本地算力，离线计算护耳健康指数、节律稳定度、沉浸深度与个性化护耳建议：

| 运行平台 | 自动探测的本地推理后端 | 模型 / 运行方式说明 |
| --- | --- | --- |
| **iPhone / iPad / Mac / Vision Pro** | Apple Foundation Models（Apple Intelligence）→ 本机 `llama.cpp`（Metal GPU / CPU）→ 统计规则引擎 | 支持在「统计 → 聆听分析」导入官方 `Qwen2.5-0.5B-Instruct` (`Q4_0` GGUF) 并完成本机校验，可随时移除 |
| **Web / PWA（浏览器）** | WebNN（NPU / GPU / CPU）→ WebGPU WGSL Compute Shader → Chrome / Edge Built-in AI (`LanguageModel`) → 向量化 CPU 引擎 | 纯浏览器端运行，自动展示命中的硬件加速通道 |
| **Windows / Linux（Electron 桌面端）** | Windows NPU 探测（Intel AI Boost / AMD Ryzen AI / Qualcomm Hexagon）→ Microsoft Foundry Local (DirectML / NPU) → Ollama / LM Studio → 本机 `.gguf` / `.onnx` → WebNN / WebGPU | 自动探测本机运行中的本地大模型端口或导入离线权重 |
| **Android（纯原生）** | SoC NPU / Android NNAPI / AICore 能力探测 + 本机轻量化分析引擎 | 零 WebView 纯原生执行，保护电耗与隐私 |
| **HarmonyOS NEXT（鸿蒙）** | 麒麟 NPU / MindSpore Lite 能力探测 + 端侧引擎 | 通过原生 ArkTS 桥接暴露硬件状态 |

---

## 二、自定义云端 AI 终结点（6 大协议 + 18 个预设 + 完全自定义）

当你希望使用更强大的大模型对聆听习惯进行深度解读，或针对自己的数据发起多轮自由追问时，可在以下入口开启并配置自定义 AI 终结点：
- **网页端 / Electron 桌面端 / 鸿蒙**：报告页 → **「AI 聆听解读与对话」** 卡片 → **「配置自定义 AI 终结点」**
- **iPhone / iPad / Mac / Vision Pro**：**「设置 → 自定义云端 AI 终结点」** 或 **「统计 → 聆听分析」** 右上角配置按钮
- **Android 纯原生**：**「报告」** 标签页 → **「AI 智能分析 / 对话」** → **「终结点配置」**

### 1. 支持的 6 大主流 AI 协议

所有平台（Apple、Web、Electron、Android）均统一支持以下 6 种原生协议，**无需第三方中转转译**：

| 协议标识 | 协议名称 | 请求路径约定 | 鉴权方式 | 典型适用服务 |
| --- | --- | --- | --- | --- |
| `openai` | **OpenAI Chat Completions** | `{baseUrl}/chat/completions`（自动兼容已含完整路径；Web 端支持 SSE 流式输出） | `Authorization: Bearer <KEY>` | OpenAI、DeepSeek、OpenRouter、Groq、Mistral、xAI、通义千问、Kimi、智谱、硅基流动、火山方舟、腾讯混元、LM Studio、OneAPI / NewAPI 等 |
| `openai_responses` | **OpenAI Responses API** | `{baseUrl}/responses` | `Authorization: Bearer <KEY>` | OpenAI 新一代 `gpt-4.1` / `o3` / `o4-mini` 等 Responses 端点 |
| `anthropic` | **Anthropic Messages API** | `{baseUrl}/messages`（自动附带 `anthropic-version: 2023-06-01`） | `x-api-key: <KEY>` | Anthropic Claude 官方接口及兼容代理 |
| `gemini` | **Google Gemini GenerateContent** | `{baseUrl}/models/{model}:generateContent` | `x-goog-api-key: <KEY>` | Google AI Studio / Gemini Developer API |
| `azure_openai` | **Azure OpenAI** | 直接填写含 `deployments/<name>/chat/completions?api-version=...` 的完整部署 URL | `api-key: <KEY>` | Microsoft Azure OpenAI Service |
| `ollama` | **Ollama 原生 API** | `{baseUrl}/api/chat`（支持无 Key 本机或局域网服务） | 可选 Bearer | 本机或 NAS/家庭服务器部署的 Ollama |

### 2. 内置 18 个常见预设 +「完全自定义」模式

点击预设按钮即可一键填充对应协议、默认 Base URL 与推荐模型（填写自己的 API Key 或微调模型名即可使用）：

| 分组 | 预设列表（共 18 个） | 默认协议 | 默认 Base URL |
| --- | --- | --- | --- |
| **国际主流** | OpenAI (Chat) | `openai` | `https://api.openai.com/v1` |
| | OpenAI (Responses) | `openai_responses` | `https://api.openai.com/v1` |
| | Claude (Anthropic) | `anthropic` | `https://api.anthropic.com/v1` |
| | Google Gemini | `gemini` | `https://generativelanguage.googleapis.com/v1beta` |
| | OpenRouter | `openai` | `https://openrouter.ai/api/v1` |
| | xAI (Grok) | `openai` | `https://api.x.ai/v1` |
| | Groq | `openai` | `https://api.groq.com/openai/v1` |
| | Mistral | `openai` | `https://api.mistral.ai/v1` |
| | Azure OpenAI | `azure_openai` | `https://YOUR-RESOURCE.openai.azure.com/openai/deployments/...` |
| **国内常用** | DeepSeek | `openai` | `https://api.deepseek.com/v1` |
| | 通义千问 (DashScope) | `openai` | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| | Kimi (Moonshot) | `openai` | `https://api.moonshot.cn/v1` |
| | 智谱 GLM | `openai` | `https://open.bigmodel.cn/api/paas/v4` |
| | 硅基流动 (SiliconFlow) | `openai` | `https://api.siliconflow.cn/v1` |
| | 火山方舟 · 豆包 | `openai` | `https://ark.cn-beijing.volces.com/api/v3` |
| | 腾讯混元 | `openai` | `https://api.hunyuan.cloud.tencent.com/v1` |
| **本机 / 私有部署** | Ollama (原生) | `ollama` | `http://127.0.0.1:11434` |
| | LM Studio (本机) | `openai` | `http://127.0.0.1:1234/v1` |
| **任意自建网关** | **完全自定义** | 任选 6 协议之一 | 任意 `https://` 终结点，或局域网 / 本机 `http://`（`localhost`、`127.0.0.1`、`::1`、`192.168.*`、`10.*`、`*.local`） |

> **安全 URL 校验规则**：为防止明文泄露 API Key，公网地址强制要求 `https://`；仅对本机回环地址与内网私有网段（`192.168.*`、`10.*`、`*.local`）放行 `http://`。

---

## 三、测试连接、流式深度分析与多轮对话式分析

1. **一键「测试连接」**：保存前可先测试连通性，实测并返回响应耗时（如 `12 ms`）或精准的 HTTP / CORS 诊断信息。
2. **智能深度分析**：基于当前筛选日期范围内的聚合统计摘要，一键生成分章节的护耳评估、用耳习惯诊断与可执行改善计划（OpenAI 协议在 Web 端支持实时打字机 SSE 流式输出）。
3. **多轮对话式分析（Listening Chat）**：
   - 内置常用快捷提问胶囊（如「帮我制定未来 7 天降音计划」「对比我最常用的两副耳机习惯」「分析我深夜佩戴对听力的影响」）；
   - 支持自由输入连续追问，完整携带近期对话上下文与当前报告摘要；
   - 未启用云端 AI 时，对话窗口仍可切换至**离线本地问答兜底引擎**，立即回答基础统计问题。

---

## 四、凭证安全、隐私边界与桌面端无 CORS 代理

- **凭证仅留本机**：
  - Apple 端 API Key 加密存入系统 **Keychain**（不写入 iCloud 设置备份）；
  - Android 端存于应用私有安全存储；
  - 网页 / Electron 端存于当前浏览器 `localStorage`，提供「清除配置」一键抹除。
- **绝不发送原始健康文件**：即使你主动开启自定义云端 AI，发送到你指定终结点的也**仅是脱敏后的聚合统计摘要**（如总时长、平均分贝、高低音占比、Top 耳机时长与当前问题），**绝不会上传 `export.zip`、`export.xml` 或完整逐秒明细**。
- **直连你指定的终结点**：请求由你的设备直接发往你配置的 URL，**绝不经过 PodHours 服务器中转**。
- **Electron 桌面端无 CORS 限制**：部分云端或私有网关未在浏览器放开 CORS 响应头；在 Windows / Linux Electron 桌面端使用时，应用通过受限主进程 IPC（`podhours-ai:cloud-request`）代为发起标准 HTTPS / 内网请求，既绕开浏览器 CORS 限制，又不放宽渲染进程 CSP 安全策略。
- **网页端如遇 CORS 拦截**：优先选择支持浏览器直连的厂商（如 OpenRouter、OpenAI、Anthropic、Gemini、DeepSeek 等），或在自建反代（Nginx / Caddy / Cloudflare Worker）添加对应 `Access-Control-Allow-Origin` 头，亦可直接改用桌面端或移动原生端。
