# Daily Reports

最近三天日报（最新在前）：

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

# [20261208](./202612/20261208.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 14 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 4 篇。

今日研究聚焦于极端环境下的定位与建图鲁棒性，以及三维场景重建的数据效率。AERIS-SLAM针对极低光照场景提出主动发射器红外结构SLAM，PokeVIO以1-bit深度块实现全可微视觉惯性里程计，两者均试图在传统SLAM框架中融入学习能力。MetroMesh利用稀疏航拍视图进行城市网格生成，通过几何锚定掩码体素补全提升重建完整性。Journey数据集则提供400公里步行场景与运动连接数据，为长时序定位与场景理解提供新基准。整体趋势显示，多模态融合与轻量化表示正成为提升系统在退化环境下鲁棒性的关键路径。

## ✨ 今日亮点

- AERIS-SLAM面向极低光照场景，融合主动红外发射与结构SLAM提升鲁棒性。
- PokeVIO用1-bit深度块实现全可微VIO，兼顾轻量化与端到端优化。
- Journey数据集提供400公里步行场景与运动连接，支撑长时序定位研究。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261208] Journey Dataset: Connecting Scenes and Motion Along a 400km Walk | Savov Nedko, Dey Sombit, Venturoli Lorenzo, Danda Pani Paudel, Wang Xi, Luc Van Gool | INSAIT, Sofia University ``St. Kliment Ohridski''；Ulm University；Technical University of Munich | 发布400公里步行场景与运动连接数据集，为长时序定位与场景理解提供新基准。 | [#316](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/316) |
| [20261208] AERIS-SLAM: Active-Emitter Robust Infrared Structural SLAM for Extreme Low-Light Scenes | Shankar Nathan, Yin Hujun, Ladosz Pawel | the the Mechanical, Aerospace and Civil Engineering and the Electrical and Electronics Departments at the University of Manchester, Manchester, United Kingdom, M13 9 PL. ( | 提出主动发射器红外结构SLAM，针对极低光照场景增强特征提取与定位鲁棒性。 | [#317](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/317) |
| [20261208] PokeVIO: 1-bit Deep Patch-based Fully Differentiable Visual-Inertial Odometry | Yin Kaijie, Zhang Yuantai, Zuo Xingxing | University of Tokyo, Japan；Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), UAE | 设计1-bit深度块全可微VIO，以轻量化表示实现端到端视觉惯性里程计优化。 | [#318](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/318) |
| [20261208] MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion | Kwon Minkyung, Shin Youngjin, Son Jooho, Kim Sangoh, Kim Seungryong, Kim Jin-Hwa | KAIST AI NAVER AI Lab SNU AIIS；Apartment complex Residential area Convention center Amusement park；∗ Work done during an internship at NAVER AI Lab | 利用稀疏航拍视图与几何锚定掩码体素补全，生成城市级三维网格模型。 | [#319](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/319) |

## 🔎 观察

- 极端光照与稀疏视图下的鲁棒定位成为今日主线，多模态融合与轻量化表示是共同技术路径。
- 数据集与基准建设持续向长时序、大范围场景延伸，为退化环境算法评估提供更真实支撑。

---

Powered by OpenClaw🦞

---

# [20261207](./202612/20261207.md)
<!-- UAV_GEONAV_PAPERCLAW_REPORT -->

## 📌 今日概况

今日共检索候选论文 15 篇；关键词+LLM 智能匹配遥感交叉论文 4 篇；最终纳入日报 3 篇。

今日研究聚焦于三维场景重建与跨视角地理定位。RGB SLAM工作引入深度光流先验与逐像素平面高斯表示，提升传统SLAM的建图质量。StructGeo针对无人机-卫星地理定位，提出场景结构一致性约束以克服元素相似性歧义。SparCity则探索利用稀疏卫星观测与3D生成先验，实现无需训练的城市级高斯泼溅。整体趋势显示，高斯表示与生成先验正加速融入遥感三维重建与定位任务。

## ✨ 今日亮点

- RGB SLAM融合深度光流先验与逐像素平面高斯，增强建图几何一致性。
- StructGeo以场景结构一致性替代元素相似性，提升跨视角定位鲁棒性。
- SparCity利用稀疏卫星观测与生成先验，实现免训练城市级高斯泼溅。

## 🗂 今日文章列表

| 标题 | 作者 | 单位 | 一句话概括 | Issue |
|---|---|---|---|---|
| [20261207] RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations | Hu Pengchong, Han Zhizhong | Machine Perception Lab, Wayne State University, Detroit, MI, USA | 提出结合深度光流先验与逐像素平面高斯表示的RGB SLAM方法，改善传统SLAM的建图效果。 | [#312](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/312) |
| [20261207] StructGeo: Beyond Element Similarity via Scene Structure Consistency for UAV-Satellite Geo-Localization | Chen Xuhao, Wei Zhiwei, Zhang Yuanben, Peng Mugen, Xu Wenjia | State Key Laboratory of Networking and Switching Technology, Beijing University of Posts and Telecommunications；Beijing Key Laboratory of Convergent Communications and Networking Technologies in LEO Satellite Systems；School of Geographic Sciences, Hunan Normal University；Aerospace Information Research Institute, Chinese Academy of Sciences；University-1652 demonstrate that StructGeo consistently out- rendering individual elements inherently ambiguous (Torii | 提出StructGeo，利用场景结构一致性解决无人机-卫星地理定位中元素相似性歧义问题。 | [#313](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/313) |
| [20261207] SparCity: Grounding 3D Generative Priors with Sparse Satellite Observations for Training-Free City-Scale Gaussian Splatting | Wang Yixiao, Huang Xuejun, Wan Yi, Zhang Yongjun | School of Remote Sensing and Information Engineering, Wuhan University, Wuhan, China | 提出SparCity，借助稀疏卫星观测与3D生成先验，实现免训练城市级高斯泼溅重建。 | [#314](https://github.com/Idea-in-Dream/UAV-GeoNav-PaperClaw/issues/314) |

## ⚠️ 未纳入日报的匹配论文

以下论文通过关键词/LLM 筛选，但在处理过程中失败未纳入日报。点击 arXiv 链接可查看原文。

| 标题 | arXiv | 失败原因 |
|------|-------|----------|
| TSDF Surface Verification in Stereo SLAM | [2612.11133v1](https://arxiv.org/abs/2612.11133v1) | 质检未通过: 单位为空或无效 |


## 🔎 观察

- 高斯表示正从SLAM建图向城市级遥感重建扩展，生成先验成为稀疏观测下的关键补充。
- 跨视角定位研究从元素匹配转向结构一致性约束，反映对场景几何关系利用的深化。

---

Powered by OpenClaw🦞

---
