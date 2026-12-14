# 1,777 款音频设备库、耳机柜与听音实验室

无需导入任何健康数据，打开 PodHours / PodsStats 即可免费使用完整的音频设备资料库与随身声学工具箱。

---

## 一、1,777 款音频设备目录与声学档案

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-grid-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-grid-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-grid-light.png" width="48%" alt="1,777 款音频设备目录">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-compare-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-compare-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/catalog-compare-light.png" width="48%" alt="三款旗舰参数并排横评">
  </picture>
</div>

全端共享同一份开源设备元数据（统一维护在 `server/web/data/` 与 `server/web/images/device-photos/`）：

- **19 大设备分类、1,777 款型号**：覆盖真无线入耳、主动降噪头戴、有线 Hi-Fi IEM、开放式 / 骨传导耳机、耳夹式耳机、游戏耳麦、桌面监听音箱、智能音箱与车载音响等主流品牌与型号（内置中英文常见别名如「水月雨 / Moondrop」等精准检索）。
- **53 张 512×512 透明实物图 + 148 项精准型号图片映射**：采用透明背景 WebP 呈现，缺失单品专属图时自动回退至同品牌系列或同分类高清参考图。
- **110 份官方/综合详尽声学档案 + 39 组品牌系列规格规则**：点击任意型号查看 6 大维度参数——驱动单元与声学架构、降噪与通话、蓝牙/接口与编码、续航表现、防护与材质、重量与尺寸。
- **型号校正（修正设备名称）**：针对系统健康库中经常出现的未知蓝牙名称或自定义昵称，支持一键手工绑定至标准设备目录型号，同时完整保留历史时长与音量统计。

### 耳机柜、三款横评与「今天戴哪副」

- **收藏与「我的耳机柜」**：为心仪或已购设备点亮星标、标记「主力在用 / 吃灰备用 / 种草心愿 / 已出退役」状态，记录购入价格（支持 6 币种资产汇总）与私密听感手记。
- **最多 3 款多维参数并排横评**：同时挑选最多 3 款耳机在统一表格中逐项对比驱动单元、降噪、编解码、续航、防护等级与重量。
- **「🎲 今天戴哪副」场景轮盘抽签**：耳机太多选不过来？按通勤、办公、运动、睡前或全库/仅耳机柜模式来一轮趣味抽签。
- **Apple Vision 本机智能抠图（iOS 17+ / macOS）**：在 Apple 原生端进入产品资料页点击 **「编辑设备图片」**，直接调用系统 Apple Vision 前景主体识别算法从相册一键智能抠出透明背景耳机图，支持手势裁剪与浅/深色背景即时预览，全过程离线完成。

---

## 二、随身听音实验室（纯数学实时合成 · 零音频素材体积）

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-lab-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-lab-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-lab-light.png" width="48%" alt="5 轨冬日音景混音台">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-spatial-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-spatial-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/tools-spatial-light.png" width="48%" alt="360 度空间声场盲测雷达">
  </picture>
</div>

所有测试音与氛围白噪音均由浏览器的 **Web Audio API** 或原生 **AVAudioEngine / AudioTrack** 实时数学算法合成，不额外占用安装包体积，也不收集麦克风音频：

| 工具名称 | 核心作用 | 使用要点 |
| --- | --- | --- |
| **5 轨冬日音景与专注混音台** | 自由混合雪夜微风、壁炉劈啪、窗外雨声、粉红噪声、低频温暖氛围等 5 条独立音轨 | 支持独立滑块调节每轨音量与快捷预设，辅助学习、阅读与睡眠放松 |
| **360° 空间声场盲测雷达** | 采用 HRTF / 双耳方位定位算法在水平 360° 方位播放脉冲定位声，测试耳机声场结像与左右平衡 | 闭眼听声后在雷达盘点选方位，即时给出角度误差与声场得分 |
| **6 kHz – 20 kHz 高频听力极限测验** | 线性/对数扫频播放高频正弦波，评估人耳与耳机单元可听高频上限并估算听觉参考年龄 | **请务必先调低音量**，听到声音消失或出现不适立即停止 |
| **WHO 每日安全聆听预算计算器** | 输入当前平均播放分贝与已听时长，依据 WHO 80 dB / 40h 标准与 3 dB 减半公式即时算出剩余安全配额 | 帮助规划高音量下的每日合理收听时长 |
| **降噪效果主观对比** | 保持环境声稳定、暂停音乐，分别在关闭与开启 ANC 模式下进行 0–10 分主观静谧度评分 | **绝不调用麦克风窃听环境音**，直观量化不同耳机隔音差异 |
| **耳塞贴合与左右声道检查** | 向左耳、右耳分别发送低频测试段，辨别是否存在偏音、耳套漏气或低频衰减 | 适合更换海绵套/硅胶套后快速校准佩戴密封度 |
| **除尘护理与低音量振膜扫频** | 记录每次清洁耳机防尘网的护理日期，并提供轻柔短扫频检查单元是否存在破音或异响 | **进行扫频检查时请先摘下耳机并将音量调低** |
| **一分钟静音护耳休息** | 倒计时 60 秒引导摘下耳机让耳膜与听觉神经短暂舒缓 | 适合连续聆听超过 60 分钟后执行护耳间歇 |

> **安全与非医疗提示**：高频测验、空间盲测与 WHO 预算工具均仅作日常趣味测试与护耳参考，**不构成医疗或专业临床听力学诊断**；测试前请始终把设备音量调至温和水平，避免高音量损伤听力。
