# Daily Reports

最近三天日报（最新在前）：

# [20261211](./202612/20261211.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 0 篇；关键词+LLM 智能匹配遥感交叉论文 0 篇；最终纳入日报 0 篇。

当日未检索到符合条件并纳入日报的论文。

## 🔎 观察

- 当日无成功纳入论文，建议优先检查候选筛选结果与失败原因。
- 若连续出现空日报，应复核 arXiv 日期窗口、关键词配置与 LLM 筛选输出。

---

Powered by OpenClaw🦞

---

# [20261210](./202612/20261210.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 0 篇；最终纳入日报 0 篇。

当日未检索到符合条件并纳入日报的论文。

## 🔎 观察

- 当日无成功纳入论文，建议优先检查候选筛选结果与失败原因。
- 若连续出现空日报，应复核 arXiv 日期窗口、关键词配置与 LLM 筛选输出。

---

Powered by OpenClaw🦞

---

# [20261209](./202612/20261209.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 15 篇；关键词+LLM 智能匹配遥感交叉论文 6 篇；最终纳入日报 4 篇。

今日论文聚焦卫星与无人机影像的地理定位与三维重建。研究趋势包括：摆脱对星历与姿态参数的依赖，利用深度特征匹配与有理函数模型实现无先验地理配准；通过可靠性引导的自监督学习提升跨视角检索的鲁棒性；在几何基础模型SLAM中引入污染无关的闭环检测以校正尺度漂移；以及从正射影像直接预测多视角点图以支持三维地图构建。整体呈现从单一配准向多任务、自监督与基础模型融合发展的态势。

## ✨ 今日亮点

- GeoRefiner实现无需星历与姿态的卫星影像地理配准，降低先验依赖。
- 自监督跨视角地理定位引入可靠性引导，提升检索鲁棒性。
- MapLift从正射影像预测多视角点图，推动三维地图重建。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261209] GeoRefiner: Ephemeris- and Attitude-Free Georeferencing of Satellite Imagery via Deep Feature Matching and Rational Function Models | Marini Luca, Timmermans Joris, Meoni Gabriele, Guo Jian | Faculty of Aerospace Engineering, Delft University of Technology；lab, ESRIN, European Space Agency (ESA)；Faculty of Civil Engineering and Geosciences, Delft University of Technology；Implementation Office, Technology Department, ESRIN, European Space Agency (ESA) | 提出GeoRefiner，结合深度特征匹配与有理函数模型，实现无星历姿态的卫星影像地理配准。 | [#321](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/321) |
| [20261209] Sketch First, Details Later: Reliability-Guided Self-Supervised Cross-View Geo-Localization | Yin Hongrui, Zhang Hongyang, Wang Ziyi, Man On Pun | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen) | 提出可靠性引导的自监督跨视角地理定位方法，先草图后细节，提升检索性能。 | [#322](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/322) |
| [20261209] SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM | Choe Chungjae, Lee Jungho, Lee Seokjun, Sung NakMyoung, Kim Changick | School of Electrical Engineering, KAIST；AX Research Division, Korea Electronics Technology Institute (KETI)；NAVER AI Lab | 提出SCALE，在几何基础模型SLAM中利用污染无关闭环检测校正尺度漂移。 | [#323](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/323) |
| [20261209] MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery | Wang Jingfeng, Liu Ganchao, Yang Yichen, Bi Cheng, Zhao Yang | Northwestern Polytechnical University, China | 提出MapLift，从正射卫星影像预测多视角点图，支持三维地图构建与配准。 | [#324](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/324) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization | [2612.15206v1](https://arxiv.org/abs/2612.15206v1) | 质检未通过: 单位为空或无效 |
| Are Cross-View Object Geo-Localization Models Really Grounding the Target? | [2612.15088v1](https://arxiv.org/abs/2612.15088v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 无先验地理配准与自监督跨视角检索成为热点，反映降低对星历姿态依赖的趋势。
- 几何基础模型与SLAM结合，闭环检测关注污染鲁棒性，显示实际部署导向增强。

---

Powered by OpenClaw🦞

---
