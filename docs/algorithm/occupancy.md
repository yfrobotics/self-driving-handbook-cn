# 占用网络（Occupancy Network）

## 1. 开篇介绍

占用网络（Occupancy Network）是当前自动驾驶感知领域最前沿的技术范式之一。2022年，特斯拉在 AI Day 上正式发布了基于纯摄像头的三维占用预测系统，引发了业界的广泛关注，并推动了自动驾驶感知从"目标检测"走向"场景理解"的革命性转变。

传统自动驾驶感知系统依赖于对已知类别目标的检测与追踪——用边界框（Bounding Box）来表示行人、车辆、骑行者等障碍物。这种范式存在根本性局限：真实世界的道路上充满了各种非结构化、无法预定义类别的危险障碍物，例如散落在路面的货物、倒下的树木或电线杆、施工隔离墩的异形堆叠等。

占用网络的核心思想是：**将三维空间划分为均匀的体素栅格（Voxel Grid），对每个体素预测其占据状态与语义类别**，从而实现对任意形状障碍物的精确表达。这种方式从根本上摆脱了对类别先验的依赖，是迈向通用场景理解的关键一步。

```
传统感知范式：                         占用网络范式：
┌─────────────────────────┐           ┌─────────────────────────┐
│  摄像头 / LiDAR 输入     │           │  摄像头 / LiDAR 输入     │
│          ↓               │           │          ↓               │
│   目标检测 (已知类别)    │           │   三维体素化场景表达     │
│  [car][ped][cyclist]     │           │  ■■■■□□■□□■■□□          │
│  → 边界框 + 类别 + 置信度│           │  → 每体素: 占用+语义     │
│  × 无法表达异形障碍物    │           │  ✓ 任意形状均可表达      │
└─────────────────────────┘           └─────────────────────────┘
```

---

## 2. 传统3D感知的局限

### 2.1 边界框检测的缺陷

基于边界框（Bounding Box）的三维目标检测方法（如 PointPillars、CenterPoint、FCOS3D 等）是当前自动驾驶感知的主流技术路线。其输出通常为：

$$B = \{(x_i, y_i, z_i, l_i, w_i, h_i, \theta_i, c_i, s_i)\}_{i=1}^{N}$$

其中 $(x, y, z)$ 为中心坐标，$(l, w, h)$ 为长宽高，$\theta$ 为偏航角，$c$ 为类别标签，$s$ 为置信度分数。

该范式存在以下根本性缺陷：

1. **类别封闭性**：只能检测训练集中预定义的类别（如 car、truck、pedestrian 等），对于未见过的障碍物（如散落的建筑材料、倒下的电线杆、异形施工装置）完全无能为力。

2. **形状近似失真**：用长方体近似真实物体形状，对于非规则形状目标（如摩托车、拖挂车转弯时的形态）误差极大。

3. **遮挡处理困难**：当物体被部分遮挡时，边界框的预测精度大幅下降，且无法表达被遮挡区域的不确定性。

4. **固定类别列表限制扩展性**：每增加新类别均需重新标注和训练，维护成本高昂。

### 2.2 点云语义分割的局限

基于 LiDAR 点云的语义分割（如 RandLA-Net、Cylinder3D）虽然可以做到逐点分类，但也存在明显问题：

- **稀疏性问题**：LiDAR 点云天然稀疏，近处点密集、远处点稀疏。在 50 米外，点云密度可能仅有近处的 $\frac{1}{r^2}$ 倍（$r$ 为距离），导致远处障碍物难以准确分割。

- **无法感知空区域**：点云仅表示激光打到的表面，无法区分"空旷可行驶区域"和"未被扫描到的未知区域"。

- **单帧信息有限**：单帧点云无时序信息，难以推断动态物体的运动趋势。

### 2.3 占用网络的解决思路

占用网络将三维空间离散化为均匀体素栅格，并对每个体素预测：

1. **占据概率** $P(\text{occ} | \text{obs})$：该体素是否被实体占据
2. **语义类别** $c \in \mathcal{C}$：该体素属于哪个语义类别（车辆、行人、道路、建筑等）
3. **（可选）运动流向** $\mathbf{v} \in \mathbb{R}^3$：该体素对应实体的运动速度向量

这样，场景中的任意实体——无论其类别是否在训练集中——都可以被体素精确捕捉，从而实现了**对场景几何和语义的全面理解**。

---

## 3. 占用网络基础

### 3.1 体素（Voxel）定义

体素是三维空间中的最小离散单元，类比于二维图像中的像素（Pixel）。给定感知范围和分辨率，体素栅格可以如下定义：

设自动驾驶车辆的感知范围为：

$$x \in [x_{\min}, x_{\max}], \quad y \in [y_{\min}, y_{\max}], \quad z \in [z_{\min}, z_{\max}]$$

体素分辨率为 $r$（单位：米），则体素栅格尺寸为：

$$H = \frac{x_{\max} - x_{\min}}{r}, \quad W = \frac{y_{\max} - y_{\min}}{r}, \quad D = \frac{z_{\max} - z_{\min}}{r}$$

常用的体素分辨率配置：

| 分辨率 | 精细程度 | 计算开销 | 典型应用 |
|--------|---------|---------|---------|
| 0.4 m  | 粗粒度  | 低      | Occ3D-nuScenes 基准、车端实时推理 |
| 0.2 m  | 中粒度  | 中      | SemanticKITTI SSC、OpenOccupancy |
| 0.1 m 及以下 | 细粒度  | 高      | nuCraft 等高分辨率数据集、离线建图 |

### 3.2 占用状态建模

每个体素具有三种可能状态：

- **Occupied（占据）**：存在实体（车辆、行人、建筑等）
- **Free（空闲）**：可行驶/可通行的空旷空间
- **Unknown（未知）**：传感器无法观测到的区域（遮挡、超出范围等）

占据概率使用贝叶斯滤波进行递归更新：

$$P(\text{occ}_t | \mathbf{z}_{1:t}) \propto P(\mathbf{z}_t | \text{occ}) \cdot P(\text{occ}_{t-1} | \mathbf{z}_{1:t-1})$$

其中 $\mathbf{z}_t$ 为 $t$ 时刻的传感器观测。对于静态地图，占用概率随时间积累趋于稳定；对于动态场景，需要引入运动模型以处理障碍物的移动。

### 3.3 语义占用输出格式

完整的语义占用网络输出为稠密三维张量：

$$\mathbf{V} \in \mathbb{R}^{H \times W \times D \times C}$$

其中 $C$ 为语义类别数（包含"空闲"类），$H, W, D$ 分别为体素栅格在三个维度上的数量。

对每个体素 $v_{h,w,d}$，通过 Softmax 得到各类别概率分布：

$$P(c | v_{h,w,d}) = \frac{e^{f_{h,w,d,c}}}{\sum_{c'=1}^{C} e^{f_{h,w,d,c'}}}$$

最终预测类别为：

$$\hat{c}_{h,w,d} = \arg\max_{c} P(c | v_{h,w,d})$$

### 3.4 训练损失函数

语义占用网络的训练通常采用加权交叉熵损失，以处理类别不平衡问题（空闲体素远多于占据体素）：

$$\mathcal{L} = -\sum_{h,w,d} \omega_c \cdot \log P(\hat{c}_{h,w,d} = c^*_{h,w,d})$$

其中 $\omega_c$ 为类别权重，$c^*$ 为真实标签。此外，场景几何补全任务中还常引入 Lovász-Softmax 损失以直接优化 IoU 指标。

---

## 4. Tesla Occupancy Network（2022 AI Day）

### 4.1 背景与动机

特斯拉在 2022 年 AI Day 上发布了其占用网络系统，这是自动驾驶感知史上的一个重要里程碑。其核心主张是：**边界框描述已死，体素占用才是未来**。

特斯拉选择纯视觉方案（无 LiDAR）的核心挑战在于：单目/多目摄像头无法直接获得精确深度信息，如何从二维图像中重建三维占用体积是关键技术难题。

### 4.2 系统输入

- **传感器**：车身 8 路摄像头（前向窄角、前向广角、前向主摄、左前、右前、左后、右后、后向）
- **时序信息**：当前帧 + 历史帧（利用视频 BEV 感知提取时序特征，实现类似"运动视差"的深度估计）
- **无高精地图**：完全依赖实时感知

### 4.3 网络架构

```
┌──────────────────────────────────────────────────────────────────┐
│                   Tesla Occupancy Network 架构                    │
│                                                                    │
│  8路摄像头图像 (当前帧 + 历史帧)                                  │
│       │                                                            │
│       ▼                                                            │
│  ┌─────────────┐                                                   │
│  │ 图像编码器   │  ← RegNet / EfficientNet 骨干网络               │
│  │ (per-camera) │    提取每路摄像头的图像特征 F_i ∈ R^{H×W×C}    │
│  └──────┬──────┘                                                   │
│         │                                                          │
│         ▼                                                          │
│  ┌──────────────────────┐                                          │
│  │  视频 BEV 特征融合   │  ← 多摄像头视角投影到统一 BEV 空间      │
│  │  (Video BEV Encoder) │    利用时序信息推断深度                  │
│  └──────────┬───────────┘                                          │
│             │                                                      │
│             ▼                                                      │
│  ┌──────────────────────┐                                          │
│  │  三维体素解码器       │  ← 将 BEV 特征扩展为三维体素表示        │
│  │  (3D Voxel Decoder)  │    (具体分辨率未公开)                   │
│  └──────────┬───────────┘                                          │
│             │                                                      │
│             ▼                                                      │
│  占用体素输出 V ∈ {occupied, free} × 语义类别                     │
│  应用：碰撞规避 / 可行驶空间提取 / 轨迹规划                       │
└──────────────────────────────────────────────────────────────────┘
```

### 4.4 关键创新点

1. **视频时序 BEV 感知**：通过多帧时序信息，网络可以利用运动视差推断深度，弥补纯视觉方案缺乏深度传感器的不足。

2. **特征空间的隐式深度估计**：不显式预测每像素深度图，而是在特征空间中完成图像到体素的映射，避免了显式深度估计的误差传播。

3. **端到端可微分训练**：整个系统从图像到体素预测全程可微分，支持端到端优化。

4. **实时推理能力**：借助 Tesla FSD 芯片的专用硬件加速，系统可实现车载实时推理。

### 4.5 应用场景

- **碰撞规避**：无需依赖目标检测，直接基于占用体素进行碰撞检测，可处理任意形状障碍物。
- **可行驶空间提取**：从占用体积中提取空闲空间，为路径规划提供输入。
- **低速泊车场景**：在停车场等结构复杂场景中，占用表示比边界框更精确。

---

## 5. 基于摄像头的占用网络

### 5.1 MonoScene：单目摄像头语义场景补全

MonoScene（2022）是首个基于单目摄像头实现三维语义场景补全的方法，在 SemanticKITTI 和 NYUv2 数据集上达到了接近 LiDAR 方法的性能。

**核心思路**：将二维图像特征通过 2D-3D 特征线投影（Feature Line of Sight Projection）映射到三维体素空间，再通过三维 UNet 解码器完成场景补全。

**2D 到 3D 的特征映射**：对于图像中的每个像素 $(u, v)$，其对应的射线方向为：

$$\mathbf{d}_{u,v} = K^{-1} [u, v, 1]^T$$

沿射线方向的所有体素均分配该像素的图像特征，从而实现二维到三维的特征传播。

### 5.2 TPVFormer：三视角特征融合

TPVFormer（清华大学，2023）提出了三视角（Tri-Perspective View）特征融合框架，是 BEV 感知的重要扩展。

**三个正交视图**：

| 视图 | 平面 | 表达能力 |
|------|------|---------|
| 俯视图（BEV） | $H \times W$ | 平面位置、车道线 |
| 侧视图（Side） | $H \times D$ | 高度分布、立交结构 |
| 前视图（Front） | $W \times D$ | 纵深结构 |

三个视图特征通过交叉注意力机制相互融合：

$$\mathbf{F}_{\text{BEV}} \leftarrow \text{CrossAttn}(\mathbf{F}_{\text{BEV}}, \mathbf{F}_{\text{Side}}, \mathbf{F}_{\text{Front}})$$

相比纯 BEV 方法，TPVFormer 在高空间复杂场景（如立交桥、隧道）中具有明显优势，因为俯视图无法区分多层高度信息。

### 5.3 OccNet 与 OpenOccupancy

**OccNet**（OpenDriveLab / 上海 AI Lab，ICCV 2023，论文名 *Scene as Occupancy*）提出了多摄像头环视占用预测的统一框架，并基于 nuScenes 构建了 **OpenOcc** 基准。其核心贡献包括：

- 把占用作为感知与规划之间的通用场景表示，并验证其对下游规划的作用
- 建立了公开可复现的基准测试套件（后续演进为 OpenOcc v2，加入占用流标注）
- 提出了基于时序 BEV 编码器的级联体素解码方案

**OpenOccupancy**（ICCV 2023）基于 nuScenes 构建了 nuScenes-Occupancy 标注：$512 \times 512 \times 40$ 栅格、0.2 m 体素，比 Occ3D 的 0.4 m 更精细，关注密集占用预测的细节精度。

### 5.4 SurroundOcc：多摄像头环视占用

SurroundOcc（2023）专注于 360° 环视摄像头的占用预测，通过以下设计提升感知精度：

1. **级联体素特征提取**：从粗到细的多分辨率体素特征学习
2. **空间交叉注意力**：每个体素查询通过可变形注意力机制聚合多视角图像特征
3. **密集监督**：利用激光雷达点云对体素进行稠密标注，监督纯视觉网络的训练

---

## 6. 相机-LiDAR融合占用网络

### 6.1 融合策略概述

相机和 LiDAR 传感器具有高度互补性：

- **摄像头**：提供丰富的语义纹理信息（颜色、材质、文字），但无法直接获得精确深度
- **LiDAR**：提供精确的三维几何结构，但语义信息有限

融合策略主要分为两类：

$$\text{融合层次} = \begin{cases} \text{特征空间融合（Feature-level）} & \text{两路特征在中间层concat/相加} \\ \text{预测结果融合（Output-level）} & \text{两路分别预测后融合结果} \end{cases}$$

特征空间融合（前融合）通常优于输出结果融合（后融合），因为网络可以学习到两种模态之间的深层关联。

### 6.2 BEV-Fusion（MIT）

BEV-Fusion（MIT，2022）提出了一种统一的 BEV 特征融合框架，将摄像头 BEV 特征与 LiDAR BEV 特征在鸟瞰图空间进行拼接融合：

```
摄像头图像 → [LSS 深度估计] → 摄像头 BEV 特征 F_cam ∈ R^{H×W×C1}
                                                          ↓
LiDAR 点云 → [体素化+稀疏CNN] → LiDAR BEV 特征 F_lidar ∈ R^{H×W×C2}
                                                          ↓
                              → Concat → F_fused ∈ R^{H×W×(C1+C2)}
                                                          ↓
                              → 下游任务头（检测/分割/占用）
```

BEVFusion 原文主要报告 3D 检测与 BEV 地图分割结果；其统一 BEV 特征可以直接接入占用解码头，因此成为许多相机-LiDAR 融合占用方法的基础结构。

### 6.3 UniOcc：统一模态占用预测

UniOcc 旨在建立一个统一的占用预测框架，可同时支持：

- 纯摄像头输入（部署成本低）
- 纯 LiDAR 输入（精度最高）
- 摄像头 + LiDAR 融合输入（性能最优）

通过模态自适应的特征编码器和共享的体素解码器，UniOcc 实现了一个模型适配多种传感器配置的目标，大幅降低了部署维护成本。

### 6.4 关于跨论文数字对比

占用方法的 mIoU 只能在**同一基准、同一标注版本、同一可见性掩码**下比较。SemanticKITTI SSC（0.2 m，单目）、SurroundOcc 自建的 nuScenes 稠密标注、Occ3D-nuScenes（0.4 m，带相机可见性掩码）与 OpenOccupancy（0.2 m）的类别定义、范围和评估区域都不同，同一方法在不同基准上的数字可相差数倍。例如 MonoScene 在 SemanticKITTI 单目 SSC 测试集上为 11.08 mIoU，SurroundOcc 在其自建 nuScenes 基准上为 20.30 mIoU，这两个数字不能直接比较。引用数字时应同时写明基准与版本。

---

## 7. 3D语义场景补全（3D Semantic Scene Completion）

### 7.1 任务定义

3D 语义场景补全（3D SSC）是占用网络的重要子任务：给定部分观测的稀疏点云（或单目深度图），预测完整的三维语义体素场景，包括被遮挡和未被扫描区域的语义标签。

**输入**：稀疏 LiDAR 点云（或深度图）$\mathbf{X} \in \mathbb{R}^{N \times 3}$

**输出**：稠密语义体素 $\hat{\mathbf{V}} \in \{0, 1, ..., C-1\}^{H \times W \times D}$（其中 $0$ 为空闲类）

### 7.2 技术发展历程

**SSCNet（2017）**：首个端到端 3D SSC 方法，基于三维稀疏卷积网络，奠定了该任务的基础框架。

**Sketch-and-Refine（2018）**：分两阶段处理：先预测几何占用草图（Sketch），再精细化语义标签（Refine），提升了计算效率。

**LMSCNet（2020）**：轻量化多尺度卷积网络，在保持精度的同时大幅降低计算量，适合车载实时部署。

**MonoScene（2022）**：突破性地将输入从 LiDAR 点云扩展到单目 RGB 图像，同时引入了 2D-3D 特征映射和上下文关系增强模块（Context Relation Prior）。

**TPVFormer（2023）**：基于 Transformer 的三视角融合方案，在 SemanticKITTI 单目 SSC 上略超 MonoScene（测试集 11.26 vs 11.08 mIoU）。

### 7.3 SemanticKITTI 基准

SemanticKITTI 是 3D SSC 任务最重要的基准数据集，包含：

- **场景范围**：$[0, 51.2]$ m（前向），$[-25.6, 25.6]$ m（左右），$[-2, 4.4]$ m（高度）
- **体素分辨率**：$0.2$ m，共 $256 \times 256 \times 32 = 2,097,152$ 个体素
- **语义类别**：20 类（包括道路、植被、建筑、行人、车辆等）

SemanticKITTI 单目相机 SSC 测试集结果（数据取自 TPVFormer 论文表 2；LMSCNet 为以单目深度替代 LiDAR 输入的改造版本）：

| 方法 | 输入 | SC IoU (%) | SSC mIoU (%) |
|------|------|-----------|--------------|
| LMSCNet | 单目（伪点云） | 31.38 | 7.07 |
| MonoScene | 单目摄像头 | 34.16 | 11.08 |
| TPVFormer | 单目摄像头 | 34.25 | 11.26 |

---

## 8. 占用流动（Occupancy Flow）

### 8.1 静态占用的局限

静态占用网络仅描述当前时刻的场景几何，无法回答"这个障碍物正在向哪里移动？""未来 2 秒这个区域会被占用吗？"等对规划至关重要的问题。

**占用流动（Occupancy Flow）** 通过为每个体素预测运动向量（Flow Field），将场景的几何表达从静态扩展到动态，实现了一种**隐式的场景动力学建模**。

### 8.2 占用流动定义

占用流动场定义为：

$$\mathbf{F} \in \mathbb{R}^{H \times W \times D \times 3}$$

其中 $\mathbf{F}_{h,w,d} = (v_x, v_y, v_z)$ 表示体素 $(h, w, d)$ 对应实体在三维空间中的瞬时速度向量（单位：m/s）。

对于静止体素（道路、建筑等），$\mathbf{F}_{h,w,d} = \mathbf{0}$；对于运动体素（行驶车辆、行走行人等），$\mathbf{F}_{h,w,d} \neq \mathbf{0}$。

### 8.3 未来占用预测

利用占用流动，可以预测未来 $\Delta t$ 时刻的占用状态：

$$\mathbf{V}(t + \Delta t) \approx \text{Warp}(\mathbf{V}(t), \mathbf{F} \cdot \Delta t)$$

其中 $\text{Warp}$ 为三维空间的体素变形操作。更精确的预测可采用递归神经网络（如 ConvLSTM3D）对时序占用序列进行建模：

$$\mathbf{V}_{t+1} = f_\theta(\mathbf{V}_t, \mathbf{F}_t, \mathbf{h}_t)$$

### 8.4 应用：隐式轨迹预测与规划

占用流动的最大优势在于**不依赖目标检测和轨迹预测的显式两阶段流程**，而是直接在体素空间中完成动态场景建模：

1. **隐式轨迹预测**：不需要显式追踪每个物体，直接从流动场中读取未来位置
2. **规划避障**：规划模块直接查询未来占用体积，规避所有预测被占用的体素
3. **安全边界估计**：通过积分流动场，计算任意物体的可能轨迹分布，用于安全裕度计算

Waymo Open Dataset 曾设立 Occupancy and Flow Prediction 挑战（2022），以 BEV 占用栅格加流场的形式评测未来占用预测；2024 年 CVPR 自动驾驶挑战赛的 Occupancy and Flow 赛道则把这一任务推广到三维体素（见第 11.4 节）。

---

## 9. 世界模型（World Model）与占用

世界模型是对环境动力学的神经网络表示，能够模拟"如果采取动作 $a$，世界将如何演化"。视频生成、神经场景重建与潜在动力学模型的完整介绍见 [世界模型与神经场景表示](world_models.md)，本节只讨论与占用直接相关的部分。

### 9.1 占用为什么适合作为世界模型的状态

像素空间的世界模型（如 Wayve 的 GAIA-1 系列、基于扩散模型的 DriveDreamer）直接生成摄像头画面，视觉上逼真，但几何一致性只能间接约束。占用表示提供了结构化、几何显式的场景状态：

| 世界模型组件 | 占用表示的作用 |
|------------|-------------|
| 场景状态表达 | 体素占用提供显式几何，便于检查碰撞与可通行性 |
| 动力学模型 | 占用流或占用序列生成实现前向时序预测 |
| 规划接口 | 直接查询未来占用体积进行碰撞检测 |
| 生成条件 | 占用或语义体素可作为视频生成模型的几何条件（DriveDreamer 等即以结构化道路信息约束生成） |

基于 NeRF/3DGS 的神经传感器仿真器（如 Waabi 的 UniSim，CVPR 2023）则从日志重建场景并渲染新视角，占用或几何代理在其中用于约束动态物体的插入位置。

### 9.2 占用世界模型（2023–2025）

2023 年底起，一批工作把世界模型直接建立在三维占用空间上：

- **OccWorld**（清华大学，ECCV 2024）：先用重建式场景 tokenizer 把三维占用离散化为场景 token，再用 GPT 式时空生成 Transformer **同时预测未来占用与自车轨迹**；在 nuScenes 上不依赖实例与地图监督即可得到有竞争力的规划结果。
- **OccSora**（2024）：用 4D 场景 tokenizer 加扩散 Transformer，以轨迹为条件生成占用序列，论文报告可生成 16 s 的时序一致 4D 占用，针对自回归方法在长时演化上效率低的问题。

这类模型的价值在于"几何可检查"：生成的未来场景可以直接与规划轨迹做碰撞查询，而不必先从生成视频中再做一次感知。局限也很明显：分辨率受 tokenizer 压缩限制（多为 Occ3D 的 0.4 m），且外观信息缺失，不能直接替代传感器仿真。动作条件世界模型用于评测时的检查方法见 [闭环仿真与策略评测](../simulation/closed_loop.md)。

---

## 10. 评估基准

### 10.1 Occ3D（nuScenes / Waymo）

Occ3D（NeurIPS 2023）是目前最主流的摄像头占用预测基准，基于 nuScenes 与 Waymo 扩展语义占用标注：

- **Occ3D-nuScenes 感知范围**：$[-40, 40]$ m（前后），$[-40, 40]$ m（左右），$[-1, 5.4]$ m（高度）
- **体素分辨率**：$0.4$ m，共 $200 \times 200 \times 16 = 640,000$ 个体素
- **语义类别**：16 个常见类别 + 1 个通用物体（General Object, GO）类，再加空闲类
- **传感器配置**：6 路环视摄像头；Occ3D-Waymo 为 5 路（无后视相机），标注体素可细至 0.05 m
- **可见性掩码**：标注同时给出 LiDAR 与相机可见性掩码，评估只统计两者均可观测的体素。这一设定使得"预测得厚一点"也不会在不可见区域被惩罚，是后来 RayIoU 提出的动机之一

### 10.2 SemanticKITTI Semantic Scene Completion

SemanticKITTI SSC 是 LiDAR 场景补全的标准基准：

- **感知范围**：$[-25.6, 25.6]$ m（左右），$[0, 51.2]$ m（前向），$[-2, 4.4]$ m（高度）
- **体素分辨率**：$0.2$ m，共 $256 \times 256 \times 32$ 个体素
- **语义类别**：20 类（含空闲类）
- **输入格式**：单帧 LiDAR 点云（或单目 RGB）

### 10.3 OpenOccupancy、OpenOcc 与更高分辨率数据

- **OpenOccupancy**（nuScenes-Occupancy）：$0.2$ m 体素、$512 \times 512 \times 40$ 栅格，比 Occ3D 精细一倍（体素数为 Occ3D-nuScenes 的约 16 倍），强调物体边界的精确刻画。
- **OpenOcc**（OpenDriveLab）：OccNet 配套基准，v2 版本加入逐体素**占用流**标注，并作为 CVPR 2024 Occupancy and Flow 挑战赛的测试集。
- **nuCraft**（ECCV 2024）：把 nuScenes 占用标注提升到 $1024 \times 1024 \times 80$、0.1 m 分辨率，针对此前基准分辨率上限为 0.2 m 的问题。

### 10.4 评估指标

占用预测的评估指标体系：

$$\text{IoU}_c = \frac{TP_c}{TP_c + FP_c + FN_c}$$

$$\text{mIoU} = \frac{1}{C} \sum_{c=1}^{C} \text{IoU}_c \quad \text{（所有语义类别的均值）}$$

几何 IoU 把所有非空类别合并为"占据"一类，只计算占据类的 IoU；SemanticKITTI 中称为 SC（Scene Completion）IoU，语义 mIoU 称为 SSC mIoU。

| 指标 | 含义 | 适用场景 |
|------|------|---------|
| IoU / SC IoU（几何） | 是否正确预测占据/空闲 | 碰撞安全评估 |
| mIoU / SSC mIoU（语义） | 是否正确预测语义类别 | 场景理解能力 |
| RayIoU | 沿查询射线比较首个占据体素的类别与距离 | 抑制"厚表面"投机、贴近传感器视角 |
| mAVE（占用流） | 占据体素速度向量的平均误差 | 动态场景建模 |

**RayIoU**（随 SparseOcc 提出，2024）：体素级 mIoU 存在两个问题——沿深度方向的不一致惩罚，以及配合可见性掩码时模型可以通过预测更厚的表面来刷分。论文还指出，配合可见性掩码训练的稠密模型借此可把 mIoU 抬高约 5–15 个点。RayIoU 从自车轨迹上的 8 个类 LiDAR 位置向场景投射查询射线，分别在预测与真值中读取射线命中的**第一个占据体素**的类别与距离；类别一致且深度 L1 误差小于阈值才计为真阳性，最终在 1 m、2 m、4 m 三个阈值上取平均。OpenOcc v2 与 CVPR 2024 挑战赛采用了以 RayIoU 为主、结合占用流 mAVE 的综合评分，之后的 Occ3D 结果也越来越多地同时报告 mIoU 与 RayIoU。

!!! note "读数字时的检查清单"
    报告或引用占用结果时，至少写明：基准与标注版本（Occ3D / OpenOcc v2 / OpenOccupancy）、是否使用可见性掩码、指标（mIoU 还是 RayIoU）、历史帧数与输入分辨率、是否使用 LiDAR 监督或深度预训练。缺任何一项，跨论文对比都可能失真。

---

## 11. 2024–2026 研究进展

### 11.1 从稠密体素到稀疏表示

稠密 $H \times W \times D$ 体素中绝大多数是空闲体素，计算与显存浪费严重。2024 年起的主线是**只在非空区域计算**：

**SparseOcc**（南京大学 / 上海 AI Lab，ECCV 2024）：

- 先由粗到细重建稀疏三维表示，再用稀疏查询预测语义与实例掩码（类 Mask2Former 结构）
- 掩码引导的稀疏采样让查询只与相关的二维图像特征交互，避免稠密体积与全局注意力
- 论文在 Occ3D-nuScenes 上报告：7 帧历史时 34.0 RayIoU、17.3 FPS（A100，PyTorch FP32）；15 帧时 35.1 RayIoU
- 同时提出 RayIoU 指标（见 10.4 节）

### 11.2 三维高斯作为占用表示

借鉴 3D 高斯泼溅（3DGS），用一组带语义的三维高斯 $\{(\boldsymbol{\mu}_i, \boldsymbol{\Sigma}_i, \mathbf{f}_i)\}$ 代替稠密体素，再通过高斯到体素的泼溅得到占用（3DGS 原理见 [世界模型与神经场景表示](world_models.md)）：

- **GaussianFormer**（清华大学，ECCV 2024）：以稀疏三维语义高斯描述场景，通过注意力聚合图像信息并迭代更新高斯的位置、协方差与语义，再以"高斯到体素"泼溅只聚合邻近高斯得到占用；论文报告在 nuScenes 与 KITTI-360 上精度与当时最优方法相当，显存仅为对比方法的 17.8%–24.8%。
- **GaussianFormer-2**（CVPR 2025）：把每个高斯解释为其邻域"被占据"的概率分布，多个高斯以概率乘法叠加得到几何；语义用精确的高斯混合模型，减少高斯间无效重叠；用基于分布的初始化把高斯放到非空区域。论文在 nuScenes 与 KITTI-360 上报告了更高精度，所需高斯数量不到前作的十分之一。

高斯表示的吸引力在于：同一套基元既可用于感知（占用预测），也可用于重建与渲染（神经仿真），为"感知—仿真共享场景表示"提供了一条路径。

### 11.3 占用 + 世界模型、占用 + 规划

- **占用世界模型**：OccWorld、OccSora 等把占用当作世界模型的状态（见第 9.2 节）。
- **占用作为端到端模型的中间监督**：许多端到端方案保留占用头作为辅助任务——它不直接输出给规划，而是在训练时为共享特征提供稠密几何监督，同时在部署时提供可视化与安全校验的接口（见 [端到端自动驾驶](end_to_end.md)）。

### 11.4 基准状态（截至 2026 年）

- **Occ3D-nuScenes** 仍是相机占用论文的默认基准，但单纯 mIoU 的提升已越来越难说明问题，RayIoU 与速度（FPS）成为常规并列指标。
- **OpenOcc v2** 增加了占用流，使任务从"现在哪里被占"扩展为"被占区域怎么动"；CVPR 2024 Occupancy and Flow 挑战赛（OpenDriveLab 组织，2024 年 3 月—6 月）规定仅用相机推理、不得使用未来帧。
- **高分辨率与长距离**：nuCraft（0.1 m）等工作指出 0.4 m 体素无法表达路沿、细杆等细小结构，但更高分辨率的计算代价目前主要在离线标注与仿真侧承担。

---

## 12. 量产系统中的占用：保留、内化还是被取代

2022–2023 年，"上占用网络"几乎是国内外高阶辅助驾驶的标配宣传点；2024 年起，随着端到端架构普及，显式占用在量产栈中的角色发生分化。以下仅列出厂商公开表述，未经独立验证。

| 厂商 | 占用相关模块（公开名称） | 2024–2026 演进 |
|------|------------------------|----------------|
| Tesla | Occupancy Network（2022 AI Day） | FSD V12 起改为单一端到端神经网络，用视频片段训练替代了 30 万行以上的 C++ 规则代码；Tesla 未公开占用是否仍作为显式中间输出 |
| 华为乾崑 | GOD（General Obstacle Detection，通用障碍物识别）网络，ADS 2.0（2023）引入，在 BEV 白名单障碍物之外识别异形障碍物，号称首个激光融合 GOD 网络 | ADS 3.0（2024）以 "GOD 感知网络 + PDP 预测决策规划网络" 组成分段式端到端架构，GOD 由识别障碍物扩展为理解道路结构与场景 |
| 小鹏 | XNet 感知网络，含纯视觉占用网络（官方称以超过 200 万个网格重建可通行空间） | 2024 年发布 "XNet + XPlanner + XBrain" 端到端大模型，占用作为 XNet 的一部分保留在感知侧 |

!!! note "趋势判断"
    - **分段式端到端**（如华为 GOD + PDP、小鹏 XNet + XPlanner）通常保留占用或通用障碍物网络作为感知输出，便于规则兜底与问题定位。
    - **一体化端到端**（如 FSD V12 之后）不再把占用作为规划的必要输入，但占用仍可作为训练辅助任务、可视化与安全监控的接口存在。
    - 无论哪种架构，"不依赖类别白名单的通用障碍物表示"这一占用网络的核心思想都被继承了下来；区别只在于它是显式输出还是内化在网络特征中。安全论证方面的讨论见 [端到端自动驾驶的安全与部署](end_to_end_safety_deployment.md)。

---

## 13. 参考资料

1. **Tesla AI Day 2022** - Tesla. "Occupancy Networks"（AI Day 2022 演讲）, 2022.

2. **MonoScene** - Cao, A., & de Charette, R. (2022). "MonoScene: Monocular 3D Semantic Scene Completion". *CVPR 2022*. [arXiv:2112.00726](https://arxiv.org/abs/2112.00726)

3. **TPVFormer** - Huang, Y., et al. (2023). "Tri-Perspective View for Vision-Based 3D Semantic Occupancy Prediction". *CVPR 2023*. [arXiv:2302.07817](https://arxiv.org/abs/2302.07817)

4. **BEV-Fusion** - Liu, Z., et al. (2022). "BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation". *ICRA 2023*. [arXiv:2205.13542](https://arxiv.org/abs/2205.13542)

5. **SurroundOcc** - Wei, Y., et al. (2023). "SurroundOcc: Multi-Camera 3D Occupancy Prediction for Autonomous Driving". *ICCV 2023*. [arXiv:2303.09551](https://arxiv.org/abs/2303.09551)

6. **GAIA-1** - Hu, A., et al. (2023). "GAIA-1: A Generative World Model for Autonomous Driving". *Wayve Technical Report*. [arXiv:2309.17080](https://arxiv.org/abs/2309.17080)

7. **Occ3D** - Tian, X., et al. (2023). "Occ3D: A Large-Scale 3D Occupancy Prediction Benchmark for Autonomous Driving". *NeurIPS 2023*. [arXiv:2304.14365](https://arxiv.org/abs/2304.14365)

8. **OpenOccupancy** - Wang, X., et al. (2023). "OpenOccupancy: A Large Scale Benchmark for Surrounding Semantic Occupancy Perception". *ICCV 2023*. [arXiv:2303.03991](https://arxiv.org/abs/2303.03991)

9. **SparseOcc / RayIoU** - Liu, H., et al. (2024). "Fully Sparse 3D Occupancy Prediction". *ECCV 2024*. [arXiv:2312.17118](https://arxiv.org/abs/2312.17118)，代码 [MCG-NJU/SparseOcc](https://github.com/MCG-NJU/SparseOcc)

10. **GaussianFormer-2** - Huang, Y., et al. (2025). "GaussianFormer-2: Probabilistic Gaussian Superposition for Efficient 3D Occupancy Prediction". *CVPR 2025*. [arXiv:2412.04384](https://arxiv.org/abs/2412.04384)，代码 [huang-yh/GaussianFormer](https://github.com/huang-yh/GaussianFormer)

11. **OccWorld** - Zheng, W., et al. (2024). "OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving". *ECCV 2024*. [arXiv:2311.16038](https://arxiv.org/abs/2311.16038)

12. **OccSora** - Wang, L., et al. (2024). "OccSora: 4D Occupancy Generation Models as World Simulators for Autonomous Driving". [arXiv:2405.20337](https://arxiv.org/abs/2405.20337)

13. **OpenOcc / CVPR 2024 Occupancy and Flow 挑战赛** - OpenDriveLab. [github.com/OpenDriveLab/OccNet](https://github.com/OpenDriveLab/OccNet)

14. **nuCraft** - "nuCraft: Crafting High Resolution 3D Semantic Occupancy for Unified 3D Scene Understanding". *ECCV 2024*. [ECCV 2024 论文页](https://eccv2024.ecva.net/virtual/2024/poster/246)

15. **华为 ADS 3.0（GOD + PDP）** - 虎嗅. [华为 ADS 3.0 技术解读](https://www.huxiu.com/article/2962051.html)；爱范儿. [华为 ADS3.0 智驾体验：「端到端」是新的技术墙](https://www.ifanr.com/1596306)

16. **华为 ADS 2.0（GOD 网络）** - Huawei Central. [Huawei ADS 2.0 powered Avatr 11 launched](https://www.huaweicentral.com/huawei-ads-2-0-powered-avatr-11-harmonyos-car-launched/amp/)

17. **Tesla FSD V12** - Not a Tesla App. [First Look at Tesla's FSD Beta v12.1](https://www.notateslaapp.com/news/1842/first-look-at-teslas-fsd-beta-v12-1-video)
