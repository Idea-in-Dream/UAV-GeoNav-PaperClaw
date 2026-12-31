# Daily Reports

最近三天日报（最新在前）：

# [20261230](./202612/20261230.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦于跨视角地理定位与定位鲁棒性。UAV视觉位置识别提出单帧到序列推理的统一框架，结合数据集与基准；地面到卫星定位引入不确定性引导的智能体重排序，应对有限视场挑战。月球车定位探索利用自身行驶高程剖面，并分析天空信息的贡献边界。室内LiDAR惯性里程计则关注结构遮挡下的视点法向不确定性建模。整体呈现从单一检索向序列推理、不确定性量化与多源证据融合演进的趋势。

## ✨ 今日亮点

- UAV视觉位置识别提出单帧到序列统一推理框架，兼顾效率与精度。
- 地面到卫星定位采用不确定性引导的智能体重排序，缓解有限视场问题。
- 室内LiDAR惯性里程计引入视点法向不确定性，提升结构遮挡鲁棒性。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261230] S$^2$VPR: A Universal Framework for UAV Visual Place Recognition through Single to Sequence Inference | Sun Yongzhao, He Mengfan, Shao Xingyu, Li Minglei, Li Chunyu, Meng Ziyang, Shang Kejun | Tsinghua University, Beijing, China；Beijing Institute of Technology, Beijing, China；Beijing Institute of Automatic Control Equipment, Beijing, China. * Equal contribution | 提出S²VPR通用框架，实现UAV视觉位置识别从单帧到序列推理的统一，并配套数据集与基准。 | [#359](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/359) |
| [20261230] Uncertainty-Guided Geo-Evidence Agentic Reranking for Ground-to-Satellite Geo-Localization with Limited Field of View | Zhang Hongyang, Yin Hongrui, Wang Maonan, Wang Ziyi, Man On Pun | School of Science and Engineering, The Chinese University of Hong Kong (Shenzhen)；Department of Mechanical and Automation Engineering, The Chinese University of Hong Kong；research perspective for robust limited-FoV CVGL | 针对有限视场地面到卫星定位，提出不确定性引导的地理证据智能体重排序方法。 | [#360](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/360) |
| [20261230] Locating a lunar rover by the elevation profile of its own drive: how much must the sky contribute? | Ahmet Ertuğrul Arık | Department of Information Systems and Technologies, Cappadocia University, Mustafapaşa, 50420 Ürgüp；purpose, and Pu et al. (2018) located the centre of a partly lit disk to 10-17 arcseconds in laboratory tests；lit part of a planet or moon gives the direction of the Sun, and together with the centre of the disk it fixes the | 研究利用月球车自身行驶高程剖面定位，并量化天空信息对定位精度的贡献边界。 | [#361](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/361) |
| [20261230] VON-LIO: Uncertainty-Aware Viewpoint-Oriented Normals for Indoor LiDAR-Inertial Odometry Under Structural Occlusion | Ryu Jeongsang, Cho Hangyo, Kwon Cheolhyeon | Department of Mechanical Engineering, Ulsan National Institute of Science and Technology, Ulsan, South Korea ( | 提出VON-LIO，在结构遮挡下利用不确定性感知的视点法向提升室内LiDAR惯性里程计鲁棒性。 | [#362](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/362) |

## 🔎 观察

- 跨视角定位研究正从静态检索转向序列推理与不确定性建模，强调有限视场和遮挡下的鲁棒性。
- 多篇工作将不确定性作为核心引导信号，表明定位系统正从确定性匹配向概率化证据融合演进。

---

Powered by OpenClaw🦞

---

# [20261229](./202612/20261229.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 8 篇；关键词+LLM 智能匹配遥感交叉论文 2 篇；最终纳入日报 2 篇。

今日两篇论文聚焦GNSS拒止环境下的定位与高度估计。第一篇提出OSM-VSLAM通用框架，利用OpenStreetMap辅助车载双目视觉SLAM，属于地图辅助VIO与视觉里程计方向。第二篇评估单目高度估计在无人机下视图像跨飞行会话的泛化能力，采用激光测距标签，属于数据集基准与GNSS拒止研究。整体趋势显示，研究正从单一传感器向外部地图先验与跨会话泛化评估延伸。

## ✨ 今日亮点

- OSM-VSLAM将OpenStreetMap作为先验辅助车载双目视觉SLAM，面向GNSS拒止场景。
- 第二篇以激光测距标签评估单目高度估计跨飞行会话泛化，强调基准测试。
- 两篇均关注GNSS拒止下的定位可靠性，分别从地图辅助与跨会话评估切入。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261229] OSM-VSLAM: A General OpenStreetMap-Aided Framework for On-Road Stereo Visual SLAM | Zhong Lingtong, Chen Guoqing | Southeast University, Nanjing, China ( | 提出OSM-VSLAM通用框架，用OpenStreetMap辅助车载双目视觉SLAM，面向GNSS拒止环境。 | [#356](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/356) |
| [20261229] Generalisation of monocular altitude estimation from nadir UAV images across flight sessions: an evaluation with laser rangefinder labels | Ahmet Ertuğrul Arık | Department of Information Systems and Technologies, Cappadocia University, 50420 | 评估无人机下视单目高度估计跨飞行会话泛化，使用激光测距标签构建基准。 | [#357](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/357) |

## 🔎 观察

- 地图先验与跨会话泛化评估成为GNSS拒止定位的两条互补路径，前者补几何约束，后者检验鲁棒性。
- 两篇均属方法或评估类工作，尚未见大规模实车或跨平台验证，结论外推需谨慎。

---

Powered by OpenClaw🦞

---

# [20261228](./202612/20261228.md)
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
