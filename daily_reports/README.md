# Daily Reports

最近三天日报（最新在前）：

# [20261218](./202612/20261218.md)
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

# [20261217](./202612/20261217.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 13 篇；关键词+LLM 智能匹配遥感交叉论文 6 篇；最终纳入日报 6 篇。

今日研究聚焦无人机与卫星地图的跨视角定位及三维重建。多篇工作围绕度量尺度地图配准展开，强调从图像到地图的精细对齐与联合重建；同时，点云辅助定位与地球嵌入场等新表征被引入地理定位任务。数据集与基准建设仍是重要支撑，应用场景延伸至海上搜救等自主任务，整体呈现多模态融合与任务导向趋势。

## ✨ 今日亮点

- 多篇工作聚焦无人机图像与卫星地图的度量配准与联合三维重建。
- 点云与地球嵌入场等新表征被用于跨视角图像地理定位。
- 数据集与基准建设持续支撑定位、重建及自主搜救任务评估。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261217] MoM: Metric World Mapping on Maps | Wang Hengyi, Bruns Leonard, Barroso-Laguna Axel, Alan Savio Paul, Chen Shuai, Cavallari Tommaso, Victor Adrian Prisacariu, Brachmann Eric | University College London；University of Oxford | 提出MoM，在地图上进行度量世界建图，面向无GNSS场景的精细地图配准与视觉里程计。 | [#331](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/331) |
| [20261217] Street to Earth: Image Geo-localization with Earth Embedding Fields | Zeng Zichao, Liu Junyuan, Wang Xinglei, Cheng Yitai, Klemmer Konstantin, Cheng Tao, Haworth James, Boehm Jan | University College London, London, United Kingdom | 利用地球嵌入场实现街景图像地理定位，构建跨视角检索与基准评估框架。 | [#332](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/332) |
| [20261217] CloudCLIP: Leveraging Point Clouds for Geolocalization of Images | Oberweis Noah, Fiz Beltran, State Radu | University of Luxembourg | 提出CloudCLIP，借助点云信息进行图像地理定位，并提供可用代码与基准。 | [#333](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/333) |
| [20261217] Autonomous Aerial Man-Overboard Search Operations | Angelis Dimosthenis, Boukas Evangelos | Department of Electrical and Photonics Engineering, Technical University of Denmark | 研究自主空中落水人员搜索操作，涉及目标地理定位与视觉里程计，尚待评审。 | [#334](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/334) |
| [20261217] SkyVGGT:Joint Metric 3D Reconstruction from Aerial Images and Satellite Maps | Wang Jingfeng, Liu Ganchao, Yang Zikang, Bi Cheng, Ma Dandan | Northwestern Polytechnical University, China；University of Chinese Academy of Sciences, China | 提出SkyVGGT，从航拍图像与卫星地图联合进行度量三维重建，含精细配准与基准。 | [#335](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/335) |
| [20261217] Aero3R: Geo-Visibility-Aware Context Construction for Reliable Large-Scale UAV Reconstruction | Wang Wenjie, Zhang Wenbo, Zhuge Yunzhi, Hu Ping, Wang Dong, Zhang Lu | Dalian University of Technology；VinUniversity | 提出Aero3R，构建地理可见性感知上下文，用于可靠的大规模无人机三维重建。 | [#336](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/336) |

## 🔎 观察

- 度量尺度与地图配准成为核心问题，多篇工作强调精细对齐与联合重建，反映对绝对地理精度的需求上升。
- 跨视角检索正从图像匹配转向点云、嵌入场等多模态表征，数据集与基准建设同步推进以支撑评估。

---

Powered by OpenClaw🦞

---

# [20261216](./202612/20261216.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 7 篇；关键词+LLM 智能匹配遥感交叉论文 1 篇；最终纳入日报 1 篇。

今日候选仅一篇，聚焦GNSS拒止环境下的激光惯性里程计。该研究针对道路隧道中动态目标与几何退化并存的难题，提出轴感知的LIO框架，强调在退化方向上的约束处理。整体看，研究趋势从通用SLAM转向特定场景的鲁棒性设计，尤其关注隧道等结构化退化环境的定位可靠性。单篇样本下，趋势判断需谨慎，但可见对几何退化与动态干扰联合建模的关注度上升。

## ✨ 今日亮点

- 针对道路隧道动态与几何退化并存场景提出轴感知LIO方法
- 关注GNSS拒止环境下激光惯性里程计的鲁棒性设计
- 候选仅一篇，反映特定场景SLAM鲁棒性研究持续受关注

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261216] AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels | Yan Danshu, Zhao Zhiguo | College of Automotive and Energy Engineering, Tongji University, Shanghai, China ( | 提出AA-LIO轴感知激光惯性里程计，面向动态与几何退化并存的GNSS拒止道路隧道场景。 | [#329](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/329) |

## 🔎 观察

- 单篇候选难以支撑趋势判断，但隧道退化场景的LIO鲁棒性仍是持续关注点。
- 轴感知思路提示退化方向约束处理正从通用方案转向场景定制化设计。

---

Powered by OpenClaw🦞

---
