# Daily Reports

最近三天日报（最新在前）：

# [20261224](./202612/20261224.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 13 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 5 篇。

今日研究聚焦SLAM与遥感图像配准两大方向。SLAM领域呈现几何基础模型与3DGS融合趋势，GeoMo探索纯几何相机运动识别，HyViGS-SLAM结合经典视觉惯性估计与几何基础模型，AdaFF-SLAM引入自适应前馈建图。遥感配准方向则关注地图可信验证与智能体范式，OpenMapTrust提出开放矢量地图验证框架，REGISTRAR探索智能体时代的跨模态配准。整体看，几何先验与基础模型结合、以及面向可信度的验证机制成为共同关注点。

## ✨ 今日亮点

- SLAM研究转向几何基础模型与3DGS混合架构，强调经典估计与学习方法的互补
- 遥感配准从精度追求扩展至地图可信验证，OpenMapTrust引入证据链验证思路
- 智能体范式开始渗透遥感配准，REGISTRAR探索多模态配准的agentic实现路径

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261224] GeoMo: Geometry Is Enough for Camera-Motion Recognition | Lin Zeteng, Wu Xihui, Ding Mengyuan | The Hong Kong University of Science and Technology (Guangzhou), China；Shenzhen University, China；Northeastern University, USA | GeoMo提出仅依赖几何信息完成相机运动识别，并构建UAV-GeoNav相关基准数据集。 | [#348](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/348) |
| [20261224] HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model | Pang Junxiang, Zhou Lipu | the Key Laboratory of Precision Opto-Mechatronics Technology, Ministry of Education, Beijing, China；School of Instrumentation and Optoelectronic Engineering, Beihang University, Beijing, China ( | HyViGS-SLAM融合经典视觉惯性估计与几何基础模型，构建混合高斯泼溅SLAM系统。 | [#349](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/349) |
| [20261224] AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping | Zhou Lipu, Kang Yaoyun, Sun Shengkai, Pang Junxiang | the Key Laboratory of Precision Opto-Mechatronics Technology, Ministry of Education, Beijing, China；School of Instrumentation and Optoelectronic Engineering, Beihang University, Beijing, China ( | AdaFF-SLAM面向稠密单目SLAM，引入自适应前馈建图机制以提升建图效率。 | [#350](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/350) |
| [20261224] Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence | Sun Yuzhe, Dong Zhe, Jiang Haochen, Ma Yuchen, Liu Tianzhu, Gu Yanfeng | School of Electronics and Information Engineering, Harbin Institute of Technology, 92 West Dazhi Street, Nangang District, Harbin, China ( | OpenMapTrust将开放矢量地图视为待验证声明，利用地球观测证据进行可信度核验。 | [#351](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/351) |
| [20261224] REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era | Dai Pengyu, Chen Hongruixuan, Song Jian, Broni-Bediako Clifford, Zheng Hao, Xuan Weihao, Chen Yuzeng, Xia Junshi, Yokoya Naoto | Graduate School of Frontier Sciences, The University of Tokyo, Kashiwa, 277-8561, Chiba, Japan | REGISTRAR面向智能体时代的多模态遥感图像配准，探索agentic配准新范式。 | [#352](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/352) |

## 🔎 观察

- SLAM方向三篇均强调几何先验与学习模型结合，纯端到端路线热度下降，混合架构成为主流选择。
- 配准研究出现从精度导向转向可信验证与智能体范式的分化，反映遥感应用对可解释性的需求上升。

---

Powered by OpenClaw🦞

---

# [20261223](./202612/20261223.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 12 篇；关键词+LLM 智能匹配遥感交叉论文 3 篇；最终纳入日报 2 篇。

今日两篇论文分别聚焦多时相无人机场景的可重光照三维重建与多机器人空间对齐。前者提出阴影编码的太阳自标定方法，结合3DGS实现多时相UAV场景的重光照渲染，属于UAV-Satellite与3DGS-NeRF交叉方向；后者利用AI-RAN协调实现多机器人空间对齐，涉及3D地图配准与传统SLAM。整体看，研究趋势偏向多源时序数据下的几何与光照联合建模，以及通信辅助的协同定位。

## ✨ 今日亮点

- S³C-GS利用阴影编码实现太阳自标定，支持多时相UAV场景重光照
- AI-RAN协调多机器人空间对齐，融合通信与SLAM思路
- 两篇均关注多源时序数据下的几何与光照联合建模

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261223] S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes | Du Kang, Yan Teng, Guo Chaozheng, Xia Junpeng, Liu Yihan, Xin Zhe, Zhong Bingzhuo, Wang Zeyu | The Hong Kong University of Science and Technology (Guangzhou)；The Hong Kong University of Science and Technology | 提出S³C-GS，以阴影编码太阳自标定实现多时相UAV场景的可重光照3DGS重建。 | [#345](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/345) |
| [20261223] Align to Cooperate: AI-RAN Coordination for Multi-Robot Spatial Alignment | Ko Seung-Woo, Yun Chang-Jun, Hwang Jae-Min, Yang Yunmo, Park Jihong, Cho Younggun, Shim Inwook | Inha University, Incheon, South Korea (；Singapore University of Technology and Design, Singapore ( | 提出AI-RAN协调框架，利用通信辅助实现多机器人空间对齐与地图配准。 | [#346](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/346) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| ZeroSync: Learning Motion Matching from Paired Relative Timestamp Shifts | [2612.39182v1](https://arxiv.org/abs/2612.39182v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 多时相UAV场景的重光照建模正从静态重建转向光照自标定，阴影成为关键线索。
- AI-RAN与SLAM结合显示通信基础设施正被纳入协同定位与地图配准的闭环。

---

Powered by OpenClaw🦞

---

# [20261222](./202612/20261222.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 14 篇；关键词+LLM 智能匹配遥感交叉论文 5 篇；最终纳入日报 4 篇。

今日论文聚焦跨视角检索与三维场景理解的鲁棒性及一致性。研究趋势包括：利用Wasserstein重心提升视觉检索鲁棒性；构建卫星-地面观测聚合基准以支持城市建模；在SLAM位姿修正下实现三维场景记忆的证据复用；以及面向全向立体匹配的全局上下文几何一致性方法。整体体现从单一匹配向多源观测聚合、从静态建图向动态位姿修正下记忆维护的演进。

## ✨ 今日亮点

- Wasserstein重心部件用于鲁棒视觉检索，增强跨视角匹配稳定性。
- 卫星-地面观测聚合基准发布，推动城市建模与跨视角对应研究。
- SLAM位姿修正下三维场景记忆的证据复用，提升建图一致性。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261222] Wasserstein-Barycenter Parts for Robust Visual Retrieval | Dao Sy Duy Minh, Tran Chi Nguyen, Huynh Trung-Kiet, Pham Phu-Hoa, Phu Quy Nguyen Lam, Tran-Thanh Long | WASSERSTEIN -BARYCENTER PARTS FOR；University of Science, Vietnam National University, Ho Chi Minh City, Vietnam；University of Warwick, Coventry, United Kingdom | 提出基于Wasserstein重心的部件级视觉检索方法，提升跨视角检索鲁棒性。 | [#340](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/340) |
| [20261222] What Lies Beyond Cross-View Correspondence? A Benchmark for Satellite-Ground Observation Aggregation and Urban Modeling | Xia Panwang, Wu Qiong, Huang Pufeng, Zhu Changjun, Liu Yi, Xiong Mingtao, Zheng Zhi, Zhang Yongjun, Wan Yi | Wuhan University；The Hong Kong Polytechnic University | 构建卫星-地面观测聚合基准，评估跨视角对应与城市建模能力。 | [#341](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/341) |
| [20261222] Certified Evidence Reuse for 3D Scene Memory Under SLAM Pose Revisions | Gallai Mohamed, Nasir Azaz-Ur-Rehman, Elhadad Anwar | Binghamton University | 在SLAM位姿修正下实现三维场景记忆的认证证据复用，保障一致性。 | [#342](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/342) |
| [20261222] Geo-Omni: Global Context-Awareness for Geometrically Consistent Omnidirectional Stereo Matching | Wang Yuzhou, Cheng Junda, Chen Teng, Pu Yuechuan, Cheng Hanrui, Xu Qiqian, Liao Wenjing, Liu Yuecheng, Yang Xin | Huazhong University of Science and Technology；The Hong Kong University of Science and Technology | 提出Geo-Omni全向立体匹配方法，利用全局上下文增强几何一致性。 | [#343](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/343) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization | [2612.36846v1](https://arxiv.org/abs/2612.36846v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 跨视角检索正从局部匹配转向分布级鲁棒建模，Wasserstein重心提供新思路。
- SLAM位姿修正与场景记忆复用结合，反映动态环境下建图一致性需求上升。

---

Powered by OpenClaw🦞

---
