# 全功能详解

PodHours / PodsStats 致力于把枯燥的音频暴露记录转化为直观、美观且对护耳真正有帮助的长期档案。以下按功能模块详细介绍全平台核心能力。

---

## 一、概览（Overview）与实时佩戴

iPhone / iPad 主界面首位标签页为 **「概览」**（网页与桌面端对应导入后的 **「报告 → 概览」**），主打今日节奏与实时状态一目了然：

- **「正在佩戴」实时卡片**：当系统检测到耳机处于音频输出状态时，概览顶部实时展示当前连接耳机型号、图片、实时估算时长与连接状态。
- **独立今日时长圆环 & 每日目标**：以液态玻璃圆环清晰追踪今日已佩戴时长与自定义每日护耳上限。
- **LED 点阵时钟与音频频谱律动**：将当前时间与音频律动条融入顶栏视觉卡片，支持极简模式一键静默。
- **「本周预览」按天点选与上周同日对比**：点击本周任意一天即可查看当日佩戴时长、时段分布占比以及与上周同日的增减对比。
- **手动补记佩戴**：支持补充记录台式耳放、无蓝牙传感器的有线耳机佩戴时段。
- **聆听地图与天气（Apple 端）**：按城市记录聆听足迹，自动关联当日气温、空气质量与日出日落时间，支持跳转 Apple 地图。
- **实时活动（Live Activities）与灵动岛**：一键开启即可在锁屏与灵动岛实时盯防今日佩戴时长。
- **概览卡片自由整理**：支持自由拖动排序或隐藏任意概览卡片，打造个人专属首页。

---

## 二、统计（Stats）、年度热力图与 8 周 WHO 听力健康

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-overview-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-overview-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-overview-light.png" width="48%" alt="总览趋势与热力日历">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-habits-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-habits-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-habits-light.png" width="48%" alt="24 小时点阵雷达与音量分布">
  </picture>
</div>

- **多周期统计与自定义日期范围**：支持按周、月、年、全部历史及任意自定义日期区间查看总时长、日均时长、最长连续佩戴、单日纪录与单次纪录。
- **年度热力图与单日明细下钻**：全年每日佩戴密度一图总览，点击任意格子可下钻查看当日每一段佩戴的起止时间、使用耳机与音量均值。
- **24 小时极坐标点阵雷达与黄金时段徽章**：精确揭示你属于「清晨唤醒派」「通勤专注派」还是「午夜独行者」。
- **8 周 WHO 听力健康面板（含降 3 dB 对比）**：
  - 连续追踪近 8 周每周声暴露负荷（基于世界卫生组织 80 dB / 40 小时安全基准与每增减 3 dB 时长翻倍/减半的声学能量规律）；
  - 直观呈现 **「保持当前音量 vs 调低 3 dB」** 的安全聆听余量对比，直观感受微小降音带来的巨大护耳收益；
  - 可选展示降噪（ANC）使用提醒卡片，辅助在嘈杂环境中减少盲目调大音量。
- **健康关联分析（Apple 端）**：按日对照步数、睡眠时长、运动时长、静息心率与 HRV，并基于统计相关性自动生成**通俗分析结论**而非仅展示裸数据。
- **自定义统计页布局与「自选耳机」置顶卡片**：支持在统计页自由排列模块顺序，并将自己最常关注的一副或多副主力耳机设为置顶追踪卡片。

---

## 三、设备空间、资产概览与 BLE 真实电量

- **星尘粒子环设备舞台**：3D 感轮播展示你用过的每一副耳机及其占比、首次/最近佩戴时间与 `AUTO-DETECTED` 状态。
- **全新「耳机概览」面板**：
  - 按日 / 按月展示多副耳机的堆叠使用柱图，轻松看出主力耳机更替轨迹；
  - **6 币种耳机总价值统计**（CNY / USD / EUR / JPY / GBP / HKD）：记录每副耳机的购入价格，自动汇总你的音频装备总资产与单小时使用成本；
  - 内置 2 款趣味人物装饰挂件点缀概览头部。
- **默认统计范围与退役折叠分组**：可为设备页设定默认统计周期，并将闲置或已出售的旧耳机标记为「已退役」收起至折叠分组，保留历史记录的同时保持主力列表整洁。
- **每次收听起止记录与型号校正**：在单款设备详情中逐条回看历史收听的起止时刻，支持随时将系统识别混乱的蓝牙名称校正到 1,777 款标准目录型号。
- **BLE 真实电量与电量变化历史曲线**：依托系统音频路由与标准蓝牙低功耗 GATT Battery Service（`0x180F`）读取外设实时电量，并记录与绘制单副耳机的电量变化历史曲线（支持自定义电量条显示样式）。

---

## 四、趣味玩法、5 页年度故事、视频导出与分享海报

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-fun-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-fun-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/report-fun-light.png" width="48%" alt="聆听时光机与 12 枚全彩成就勋章">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/poster-share-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/poster-share-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/poster-share-light.png" width="48%" alt="多风格分享海报">
  </picture>
</div>

全端（Web / 桌面 / iOS / Android）均已同步覆盖 10 大趣味互动玩法：
1. **聆听时光机**：将累计分钟数换算成黑胶专辑张数、跨洋飞行航次与现场演唱会场次；
2. **12 枚 Apple Watch 浮雕质感全彩成就勋章墙**：按连续打卡、总时长、低音量护耳、多设备收藏等条件自动解锁，呈现桂冠与圆环立体浮雕光影；
3. **双耳机 PK 对决台**：任选两副耳机从总时长、日均活跃度、音量表现与陪伴天数进行同台对决，并可一键导出 PK 战报图；
4. **5 页年度故事回顾 + 1080×1920 50fps 竖屏 MP4 导出（Apple 端）**：沉浸式 5 页卡片回顾年度总时长、年度主力耳机、黄金时段、峰值单日与护耳总结，内置原生 `AVAssetWriter` 渲染导出 **1080×1920 50fps 高清竖屏 MP4 视频**，可直接发布朋友圈、小红书或短视频；
5. **多元分享海报体系 & 全社交平台直分享**：涵盖经典玻璃、点阵霓虹、冬日霜雪、黑胶唱片机、**收藏卡（完整保留耳机本体原色）** 与 **极简文字海报**，支持多画幅一键导出高清 PNG 并直分享至 **微信 / 小红书 / 微博 / QQ / 抖音 / X / Telegram / Instagram**；
6. **公开聆听时长排行榜（可选）**：支持周 / 月 / 年榜单与按大版本主号筛选更新日志，参与后可自主开关 **「每次自动更新榜单」**，亦可随时一键退出并从服务器彻底删除自己的记录。

---

## 五、13 套液态玻璃皮肤、全球 15 大节日与外观精调

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-festival-menu-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-festival-menu-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-festival-menu-light.png" width="48%" alt="配色与全球 15 大节日二级菜单">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-christmas-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-christmas-light.png">
    <img src="https://raw.githubusercontent.com/Matrtex/PodHours-PodsStats/main/docs/images/screenshots/web/theme-christmas-light.png" width="48%" alt="圣诞夜主题与圣诞树">
  </picture>
</div>

- **13 套基础液态玻璃主题**：包含跟随系统及 12 套浅/深色配色，支持下拉框关键字实时检索；新增 **「极光流彩」** 动态光影背景。
- **全端「液态玻璃通透度」与染色强度调节**：提供 `凝实 15%` / `均衡 55%` / `通透 88%` 预设及精确滑块（Apple / Android 主端与 Lite / Wear OS / Electron / Web 全端覆盖），兼顾玻璃折射通透感与文字可读性。
- **全球 15 大节日主题与自动触发**：收纳于可折叠二级菜单，内置离线公历、中国农历（精确避开闰月并覆盖除夕）、伊斯兰乌姆库拉历与复活节算法，开启 **「按节日日期自动切换」** 即可在节日当天自动切换专属配色与独立动效：
  - 圣诞夜（覆雪冷杉树、可点击彩灯、徽标圣诞帽）、元旦跨年（烟花）、冬日星夜、农历春节（红包灯笼）、情人节 / 七夕、元宵灯会（天灯）、圣帕特里克节、樱花花见季（飘樱）、复活节 / 地球日、国际音乐日（飘浮音符）、端午节、中秋节（孔明灯与明月）、万圣夜（蝙蝠与新月）、感恩节（落枫）、开斋·星月夜。
- **冬日细节控制与极简省电模式**：网站与默认主题现默认全局开启冬日雪花氛围，同时可独立控制雪花飘落、边缘冰裂纹、外层卡片贴合圆弧的 10 款差异化顶雪；一键开启「极简省电」或 iOS/Android 帧率档位显著降低能耗。

---

## 六、桌面小组件、Apple Watch、应用锁与异形屏适配

- **全系列 iOS 桌面与锁屏小组件**：
  - 涵盖日 / 周 / 累计 / 时段分布小组件；
  - 新增 **圆表、柱状图、列表** 三款「今日时间线」小组件；
  - 新增 **「本月留声」** 中号小组件与 **「自选耳机」** 小/中号小组件（透明外观保留耳机原色，并支持独立设置背景风格与实时预览）；
  - 锁屏小组件实时展示今日与近 7 天时长。
- **Apple Watch 独立伴侣体验**：
  - 支持直接浏览今日、近 7 天（4 种视图模式）以及各款耳机 7 天 / 30 天 / 全部统计；
  - 内置手表本地只读 HealthKit 支持，脱离手机也能独立刷新近期暴露记录；
  - 提供 **14 款表盘复杂功能**（覆盖圆形、角落、矩形与内联等表盘位）。
- **按标签页细粒度应用锁**：支持 4 位数字 PIN 与 Face ID / Touch ID / 生物识别 / WebAuthn 通行密钥；可按标签页自由勾选仅锁「概览/报告」或全应用锁定，支持自定义单次解锁有效期与切后台自动重锁时长。
- **异形屏与大 R 角安全区适配**：自动识别刘海、灵动岛、挖孔与超大圆角，并提供像素级上下左右安全边距滑块与安全框可视化预览，适配各类折叠屏与曲面屏设备。
- **全端在线更新中心、隐私声明与诊断日志**：优先读取服务端代理的 GitHub Releases 更新日志（直连 GitHub 兜底），支持设置进入 App 自动检查更新、自动按当前架构直连探测 GitHub Release 安装包下载（直连不通再降级跳转 Release 页面）、一键脱敏环境 GitHub Issue 反馈，以及查看热控/内存并导出 `.log` 诊断日志。
