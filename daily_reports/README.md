# Daily Reports

最近三天日报（最新在前）：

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

# [20261204](./202612/20261204.md)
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
