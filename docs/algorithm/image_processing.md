# 图像感知与处理

视觉感知是自动驾驶系统的核心能力之一。摄像头作为最接近人类视觉的传感器，以低成本、高分辨率和丰富语义信息的优势，在自动驾驶感知栈中扮演着不可替代的角色。本章系统梳理从传统方法到前沿深度学习算法的主要技术路线，涵盖目标检测、语义分割、车道线检测、深度估计、BEV（鸟瞰视角）感知范式，以及 2023 年以来的稀疏查询检测、在线矢量地图、视觉基础模型与开放词汇检测等新进展。


## 1. 视觉感知在自动驾驶中的地位

### 1.1 相机与 LiDAR 的互补性

自动驾驶感知系统通常融合多种传感器。相机与 LiDAR 各有优劣，形成天然互补：

| 维度 | 相机 | LiDAR |
| --- | --- | --- |
| 语义信息 | 丰富（颜色、纹理、文字） | 稀少 |
| 深度精度 | 单目需估计，精度较低 | 直接测量，精度高（cm 级） |
| 分辨率 | 高（百万像素级） | 低（点云稀疏） |
| 恶劣天气 | 受雨雾影响大 | 受影响相对小 |
| 成本 | 低（百至千元） | 高（数万至数十万元） |
| 夜间性能 | 需主动光源辅助 | 主动发射，不受光照影响 |

主流量产方案（如 Tesla FSD）倾向纯视觉路线，依赖大规模数据和强力算法；而 Waymo 等则坚持相机+LiDAR+雷达的多模态融合路线，以追求极致安全冗余。

### 1.2 图像感知的核心任务

```
原始图像
    |
    +---> 目标检测 (2D/3D 框)
    |
    +---> 语义/实例/全景分割
    |
    +---> 车道线检测
    |
    +---> 深度估计
    |
    +---> BEV 特征聚合
             |
             +---> 融合规划决策
```

| 任务 | 输入 | 输出 | 典型应用 |
| --- | --- | --- | --- |
| 目标检测 | 图像 | 2D/3D 边界框 + 类别 + 置信度 | 车辆、行人、交通标志 |
| 语义分割 | 图像 | 逐像素类别标签 | 可行驶区域、道路边界 |
| 实例分割 | 图像 | 逐像素类别 + 实例 ID | 区分同类别不同个体 |
| 全景分割 | 图像 | 语义 + 实例统一输出 | 场景完整理解 |
| 车道线检测 | 图像 | 车道线参数或掩码 | 车道保持、变道辅助 |
| 深度估计 | 单目/双目图像 | 逐像素深度图 | 距离感知、3D 重建 |


## 2. 目标检测

### 2.1 两阶段检测器：Faster R-CNN

Faster R-CNN（Ren et al., NeurIPS 2015）是两阶段检测的里程碑，由区域提议网络（Region Proposal Network，RPN）和 Fast R-CNN 检测头组成。

**RPN 网络原理**

RPN 共享主干特征图，在每个空间位置上预定义 $k$ 个 anchor（不同尺度和长宽比的参考框）。对于特征图上的每个位置，RPN 输出：

- 每个 anchor 的二分类分数（是否含目标）
- 相对于 anchor 的回归偏移量 $(\Delta x, \Delta y, \Delta w, \Delta h)$

**Anchor 机制**

设 anchor 中心为 $(x_a, y_a)$，宽高为 $(w_a, h_a)$，预测的真实框为：

$$x = x_a + w_a \cdot \Delta x, \quad y = y_a + h_a \cdot \Delta y$$

$$w = w_a \cdot e^{\Delta w}, \quad h = h_a \cdot e^{\Delta h}$$

RPN 的训练损失为分类损失与回归损失之和：

$$L_{RPN} = \frac{1}{N_{cls}} \sum_i L_{cls}(p_i, p_i^*) + \lambda \frac{1}{N_{reg}} \sum_i p_i^* L_{reg}(t_i, t_i^*)$$

其中 $p_i^*$ 为 anchor 的真值标签，$t_i$ 为预测的回归量，$L_{reg}$ 为 Smooth L1 损失。

### 2.2 单阶段检测器

#### YOLO 系列（YOLOv8）

YOLO（You Only Look Once）将检测问题转化为单次前向传播的回归问题，速度极快。YOLOv8（2023）是 Ultralytics 推出的代表性版本（此后又迭代出 YOLO11 等后续版本），采用解耦检测头（Decoupled Head），将分类和回归分支分离，并引入 DFL（Distribution Focal Loss）进行边界框精细回归。

YOLOv8 网络结构示意：

```
Input (640x640)
    |
[CSPDarknet Backbone (C2f模块)]
    |
[PANet Neck (多尺度特征融合)]
    |
[Decoupled Head]
    +-- 分类分支 --> 类别概率
    +-- 回归分支 --> bbox坐标 (DFL)
```

#### SSD（Single Shot MultiBox Detector）

SSD 在多个特征图层（不同分辨率）上同时预测，天然适应多尺度目标。大目标由浅层大感受野特征图负责，小目标由深层高语义特征图负责。

#### RetinaNet 与 Focal Loss

RetinaNet（Lin et al., ICCV 2017）提出 **Focal Loss** 解决单阶段检测器中正负样本严重不均衡问题。标准交叉熵损失对易分类负样本（大量背景）赋予同等权重，导致训练被背景主导。Focal Loss 对易分类样本降权：

$$FL(p_t) = -\alpha_t (1 - p_t)^\gamma \log(p_t)$$

其中 $p_t$ 为模型对真实类别的预测概率，$\gamma \geq 0$ 为聚焦参数（论文取 2），$\alpha_t$ 为类别平衡权重。当 $\gamma = 0$ 时退化为标准交叉熵。聚焦因子 $(1-p_t)^\gamma$ 使得对于易分类样本（$p_t \to 1$）损失接近 0，训练集中于难分类样本。

### 2.3 Transformer 检测器

#### DETR（Detection Transformer）

DETR（Carion et al., ECCV 2020）首次实现端到端目标检测，彻底去除 anchor 设计和 NMS 后处理。

**二分匹配损失**

DETR 预测固定数量 $N$ 个目标查询（object query），通过匈牙利算法在预测集合与真值集合之间寻找最优二分匹配：

$$\hat{\sigma} = \arg\min_{\sigma \in \mathfrak{S}_N} \sum_{i=1}^{N} \mathcal{L}_{match}(y_i, \hat{y}_{\sigma(i)})$$

匹配代价包含分类代价和框回归代价（L1 + GIoU）。匹配确定后，训练损失为：

$$\mathcal{L}_{Hungarian} = \sum_{i=1}^{N} \left[ -\log \hat{p}_{\hat{\sigma}(i)}(c_i) + \mathbb{1}_{c_i \neq \varnothing} \mathcal{L}_{box}(b_i, \hat{b}_{\hat{\sigma}(i)}) \right]$$

#### DINO（DETR with Improved DeNoising Anchor Boxes）

DINO 在 DETR 基础上引入对比去噪训练（CDN）和混合匹配策略，大幅提升收敛速度和检测精度，在 COCO 上达到 63.3 AP，是 DETR 系列走向实用的关键一步；后文的 StreamPETR、Sparse4D 等稀疏查询式 3D 检测器以及 Grounding DINO 等开放词汇检测器都沿用了这一类查询–匹配框架。

### 2.4 3D 目标检测：BEV 相机方案

#### BEVDet

BEVDet 将各相机的透视特征通过 LSS（Lift-Splat-Shoot）方法投影到统一的 BEV 空间，再在 BEV 特征图上执行 3D 检测。

#### PETR（Position Embedding Transformer）

PETR 将 3D 位置编码注入图像特征，使得 Transformer cross-attention 能够直接在 3D 空间中建立全局上下文关联，无需显式的视图变换。

PETR 的核心思路：对图像特征图的每个像素，生成对应的 3D 位置编码 $PE_{3D}$，并与图像特征拼接后送入解码器：

$$F_{PETR} = F_{img} \oplus \text{MLP}(PE_{3D})$$

其中 $PE_{3D}$ 由相机内外参将图像坐标反投影到 3D 空间中得到，cross-attention 机制使每个 object query 能够聚合来自多视角的相关特征。PETR 不显式构建稠密 BEV 特征图，是"稀疏查询式"路线的起点，其后续发展见下文第 7.2 节。


## 3. 语义分割与实例分割

### 3.1 FCN（全卷积网络）

FCN（Long et al., CVPR 2015）将 VGG 等分类网络的全连接层替换为卷积层，实现逐像素预测。通过上采样（转置卷积或双线性插值）恢复空间分辨率，并引入跳跃连接（skip connection）融合浅层细节信息。

### 3.2 DeepLabV3+

DeepLabV3+ 的核心创新是 **ASPP（Atrous Spatial Pyramid Pooling，空洞空间金字塔池化）**模块。空洞卷积在不增加参数量的前提下扩大感受野，ASPP 以多个不同膨胀率（dilation rate）的空洞卷积并行处理特征，捕获多尺度上下文信息：

```
输入特征图
    |
    +--[1x1 Conv]--+
    |              |
    +--[3x3 Atrous r=6]--+
    |                    |
    +--[3x3 Atrous r=12]-+--> Concat --> 1x1 Conv --> 分割输出
    |                    |
    +--[3x3 Atrous r=18]-+
    |              |
    +--[Global Avg Pool]-+
```

DeepLabV3+ 在 Encoder-Decoder 结构中，将 ASPP 模块的输出与低层特征融合，得到精细的分割边界。

设空洞卷积的膨胀率为 $r$，卷积核大小为 $k$，则感受野为：

$$RF = k + (k-1)(r-1)$$

### 3.3 Mask R-CNN 实例分割

Mask R-CNN（He et al., ICCV 2017）在 Faster R-CNN 的基础上增加掩码预测分支。关键改进是引入 **RoIAlign** 替代 RoIPool，通过双线性插值消除量化误差，保留精确的空间对应关系。

三个并行输出分支：

```
RoIAlign 特征
    |
    +--[分类头]--> 类别概率
    |
    +--[回归头]--> 边界框坐标
    |
    +--[掩码头 (FCN)]--> 二值掩码 (28x28)
```

总损失为三项之和：

$$L = L_{cls} + L_{box} + L_{mask}$$

其中 $L_{mask}$ 为逐像素的二元交叉熵损失，仅对真值类别的掩码分支反传梯度。

### 3.4 全景分割（Panoptic Segmentation）

全景分割统一了语义分割（无限类：道路、天空等）和实例分割（可数类：车辆、行人等），每个像素分配唯一的 $(category\_id, instance\_id)$ 对。

**全景质量指标（PQ）**定义为：

$$PQ = \underbrace{\frac{\sum_{(p,g) \in TP} IoU(p,g)}{|TP|}}_{\text{分割质量 SQ}} \times \underbrace{\frac{|TP|}{|TP| + \frac{1}{2}|FP| + \frac{1}{2}|FN|}}_{\text{识别质量 RQ}}$$

### 3.5 行驶区域分割（Drivable Area Segmentation）

行驶区域分割是自动驾驶中最直接的感知输出，判断图像中哪些区域可供车辆行驶。常见方案：

- **二分类语义分割**：将像素分为可行驶 / 不可行驶两类
- **多类别区分**：可行驶区域、停车区域、限制区域等
- **结合 BEV 输出**：在俯视图中输出行驶区域，便于路径规划


## 4. 车道线检测

### 4.1 传统方法：Hough 变换

Hough 变换将图像空间中的直线检测转化为参数空间中的峰值检测。对于图像中的每个边缘点 $(x_i, y_i)$，在参数空间 $(\rho, \theta)$ 中对所有满足

$$\rho = x_i \cos\theta + y_i \sin\theta$$

的参数对进行投票。参数空间中的峰值对应图像中共线的点集，即直线。

传统流程：灰度化 → Canny 边缘检测 → ROI 裁剪 → 霍夫变换 → 直线拟合

局限：仅能检测直线，弯道和复杂场景下效果差。

### 4.2 基于分割的方法：LaneNet

LaneNet（Wang et al., 2018）将车道线检测转化为实例分割问题：

- **二分类分支**：区分车道线像素与背景（语义分割）
- **嵌入分支**：为每条车道线的像素学习区分性嵌入向量，后处理时用聚类算法分离不同车道线

```
输入图像
    |
[共享 Encoder (ENet)]
    |
    +--[二分类分支]--> 前景/背景掩码
    |
    +--[嵌入分支]--> 像素嵌入向量
                         |
                    [DBSCAN 聚类]
                         |
                    分离后的车道线实例
                         |
                    [三次样条拟合] --> 车道线曲线
```

### 4.3 基于参数曲线的方法

**三次多项式**

将车道线建模为以车辆坐标系中 $y$ 为自变量的三次多项式：

$$x(y) = a_0 + a_1 y + a_2 y^2 + a_3 y^3$$

**Bezier 曲线**

$n$ 阶 Bezier 曲线由 $n+1$ 个控制点 $\mathbf{P}_0, \ldots, \mathbf{P}_n$ 定义：

$$\mathbf{B}(t) = \sum_{i=0}^{n} \binom{n}{i} (1-t)^{n-i} t^i \mathbf{P}_i, \quad t \in [0, 1]$$

车道线检测网络直接回归 Bezier 控制点，绕过逐像素分割的繁琐后处理，推理效率高。

### 4.4 基于 Anchor 的方法：LaneATT

LaneATT（Tabelini et al., CVPR 2021）预定义大量从图像底部延伸至顶部的折线锚（lane anchor），网络对每个锚预测：

- 是否包含车道线的分类分数
- 相对于锚的侧向偏移量

通过注意力机制聚合全局特征，解决车道线遮挡问题，实现高精度实时检测。

### 4.5 关键评估指标

| 指标 | 定义 | 说明 |
| --- | --- | --- |
| F1-Score | $\frac{2 \cdot P \cdot R}{P + R}$ | 精准率与召回率的调和平均 |
| IoU | $\frac{TP}{TP + FP + FN}$ | 预测区域与真值区域的交并比 |
| Accuracy | 正确像素/总像素 | 分割像素准确率（受类别不均衡影响） |


## 5. 深度估计

### 5.1 单目深度估计：MonoDepth2

单目深度估计从单张图像预测深度图，是高度欠定的问题（同一图像可能对应无数深度方案）。MonoDepth2（Godard et al., ICCV 2019）采用**自监督学习**方案，利用视频帧间的视图合成损失代替昂贵的深度标注。

**自监督损失**

给定目标帧 $I_t$ 和相邻帧 $I_{t'}$，通过预测的深度 $D_t$ 和相对位姿 $T_{t \to t'}$ 将 $I_{t'}$ 重投影合成 $\hat{I}_t$：

$$\hat{I}_t = I_{t'} \langle \text{proj}(D_t, T_{t \to t'}, K) \rangle$$

重投影损失结合 L1 损失与 SSIM（结构相似性）：

$$L_{re} = \alpha \frac{1 - \text{SSIM}(I_t, \hat{I}_t)}{2} + (1 - \alpha) \| I_t - \hat{I}_t \|_1$$

论文取 $\alpha = 0.85$。此外，MonoDepth2 引入最小化重投影损失（min reprojection loss）处理遮挡问题。

### 5.2 双目立体匹配：SGM 算法

双目相机通过两个水平基线对齐的相机获取同一场景的两幅图像，基于视差 $d$ 计算深度：

$$Z = \frac{f \cdot B}{d}$$

其中 $f$ 为焦距，$B$ 为基线长度，$d = x_L - x_R$ 为同名点的水平像素差。

**SGM（Semi-Global Matching）算法**

SGM 在代价聚合阶段从多方向（通常 8 或 16 个方向）累积匹配代价，平衡精度与效率：

$$S(p, d) = C(p, d) + \min \begin{cases} L_r(p-r, d) \\ L_r(p-r, d-1) + P_1 \\ L_r(p-r, d+1) + P_1 \\ \min_{d'} L_r(p-r, d') + P_2 \end{cases}$$

其中 $C(p,d)$ 为像素 $p$ 在视差 $d$ 下的匹配代价（如 Census 变换），$P_1$、$P_2$ 为惩罚系数，$P_2 > P_1$ 以惩罚大的视差变化。

### 5.3 深度补全（Sparse-to-Dense）

LiDAR 点云投影到图像平面后得到稀疏深度图（通常仅 5% 像素有效），深度补全任务将稀疏深度与 RGB 图像融合输出稠密深度图。

```
RGB 图像  + 稀疏深度图
    |              |
[RGB Encoder]  [深度 Encoder]
    |              |
    +----[Concat]--+
          |
    [Decoder + 跳跃连接]
          |
    稠密深度图输出
```

常用方法包括 FuseNet、CSPN（Convolutional Spatial Propagation Network）等，CSPN 通过学习传播系数在邻域像素间迭代更新深度估计，显著改善边界处的深度质量。


## 6. BEV 感知范式

### 6.1 IPM（逆透视变换）

逆透视变换（Inverse Perspective Mapping）基于**平坦地面假设**，将透视图像变换为俯视图：

设图像平面点 $\mathbf{u} = (u, v, 1)^T$，相机内参矩阵 $K$，相机到地面的外参矩阵（旋转 $R$、平移 $t$），地面点 $\mathbf{X} = (X, Y, 0)^T$，则变换关系为：

$$\lambda \mathbf{u} = K [R | t] \mathbf{X}$$

令 $Z=0$，可解出地面点坐标。IPM 计算简单，适合结构化道路，但在坡道、起伏路面上会产生较大误差。

### 6.2 BEVFormer：时空注意力机制

BEVFormer（Li et al., ECCV 2022）引入可变形注意力（Deformable Attention）从多相机特征中聚合 BEV 特征，支持时序信息融合。

**空间注意力**

对 BEV 查询位置 $q$ 对应的 3D 参考点，投影到各相机图像平面采样特征：

$$\text{SCA}(Q_p, F_t) = \frac{1}{|V_{hit}|} \sum_{i \in V_{hit}} \sum_{j=1}^{N_{ref}} \text{DeformAttn}(Q_p, \mathcal{P}(p, i, j), F_t^i)$$

其中 $V_{hit}$ 为能看到该 3D 点的相机集合，$\mathcal{P}(p, i, j)$ 将 3D 参考点投影到第 $i$ 个相机的 2D 位置。

**时序注意力**

BEVFormer 保留前一时刻的 BEV 特征 $B_{t-1}'$，通过自车位姿变换对齐后与当前 BEV 查询融合：

$$\text{TSA}(Q_p, \{Q, B_{t-1}'\}) = \sum_{V \in \{Q, B_{t-1}'\}} \text{DeformAttn}(Q_p, p, V)$$

时序融合使 BEVFormer 能够推断被遮挡目标的存在，并估计速度信息。

### 6.3 LSS（Lift, Splat, Shoot）

LSS（Philion & Fidler, ECCV 2020）提供了一种优雅的相机到 BEV 变换方式：

**Lift（提升）**：对每个图像像素，预测其在各离散深度箱 $d \in D$ 上的概率分布 $\alpha_d$，将 2D 图像特征"提升"为 3D 特征云：

$$c_d(u, v) = \alpha_d \cdot f(u, v)$$

**Splat（溅射）**：将所有相机的 3D 特征云通过体素化（Voxel Pooling）投影到 BEV 平面，使用 Cumsum trick 高效实现：

$$BEV(x, y) = \sum_{d, u, v: \Pi(u,v,d) \in (x,y)} c_d(u, v)$$

**Shoot（射击）**：在 BEV 特征图上完成下游任务（目标检测、分割等）。

LSS 的核心优势是深度预测完全由数据驱动，可以端到端训练，无需 LiDAR 监督信号。

### 6.4 多任务统一 BEV 输出

现代 BEV 感知框架（如 BEVFusion、UniAD）在同一 BEV 特征图上联合输出多任务结果（相机–LiDAR 的 BEV 融合详见[传感器融合](sensor_fusion.md)）：

```
多相机图像 [N x C x H x W]
        |
[视图变换（LSS / BEVFormer）]
        |
BEV 特征图 [C x X x Y]
        |
        +--[3D 目标检测头]--> 车辆/行人/障碍物 3D 框
        |
        +--[车道线检测头]--> BEV 车道线多段线
        |
        +--[可行驶区域头]--> BEV 分割掩码
        |
        +--[地图元素头]--> 道路边界、人行横道
```

多任务共享 BEV 特征，大幅降低计算开销，且各任务之间的特征共享有助于相互约束和提升。


## 7. BEV 之后：稀疏化、时序化与基础模型（2023–2026）

2022 年的 BEVFormer、BEVDet 确立了"多相机 → BEV"范式。此后三年，相机感知主要沿四条主线演进：**稀疏查询替代稠密 BEV**、**长时序融合**、**在线矢量地图替代离线高精地图**，以及**通用视觉基础模型进入骨干网络**。2025–2026 年，这些模块又被大规模并入端到端模型。

```mermaid
flowchart LR
    A[多相机图像序列] --> B[图像骨干<br/>ResNet / VoVNet<br/>DINOv2 / DINOv3 预训练]
    B --> C1[稠密 BEV 路线<br/>LSS / BEVFormer v2]
    B --> C2[稀疏查询路线<br/>StreamPETR / Sparse4D]
    C1 --> D[时序融合<br/>BEV 对齐叠加 / 查询逐帧传递]
    C2 --> D
    D --> E1[3D 检测与跟踪]
    D --> E2[在线矢量地图<br/>MapTR / StreamMapNet]
    D --> E3[占用网络]
    E1 --> F[预测与规划<br/>或端到端规划头]
    E2 --> F
    E3 --> F
```

### 7.1 BEVFormer v2：让 BEV 检测器用上现代图像骨干

早期 BEV 检测器高度依赖经过深度任务预训练的特定骨干（如 VoVNet），直接换成更大的通用骨干往往收敛困难。BEVFormer v2（Yang et al., CVPR 2023）引入**透视视角监督（Perspective Supervision）**：在图像平面增加一个 3D 检测头直接监督骨干，并把透视头产生的候选框作为 BEV 头的查询输入，形成两阶段检测器。这样骨干的优化不再只依赖经过视图变换后的稀疏梯度，收敛更快，也能适配各种传统与现代图像骨干。它的意义在于打通了"大规模预训练图像骨干 → BEV 感知"的通道，为后文视觉基础模型的接入铺路。

### 7.2 稀疏查询式 3D 检测

稠密 BEV 特征图的计算量随感知范围平方增长（$X \times Y$ 网格），而场景中真正需要关注的目标只有几十到几百个。**稀疏查询式（Sparse Query-based）**方法沿用 DETR 思路：维护一组 3D 查询（或 3D 锚框），每个查询直接到多视角图像特征中采样，完全不构建稠密 BEV。

| 方法 | 年份 / 出处 | 核心思想 |
| --- | --- | --- |
| PETR / PETRv2 | ECCV 2022 / ICCV 2023 | 3D 位置编码注入图像特征；v2 加入时序并统一检测、分割与 3D 车道线 |
| StreamPETR | ICCV 2023 | 以目标为中心的时序建模：查询逐帧传递长时历史，加入运动感知 LayerNorm |
| Sparse4D | arXiv 2022 | 3D 锚框 + 多视角、多尺度、多时刻的可变形关键点采样 |
| Sparse4D v2 | arXiv 2023 | 递归式时序融合，时序计算复杂度从 $O(T)$ 降为 $O(1)$ |
| Sparse4D v3 | arXiv 2023 | 时序实例去噪 + 质量估计 + 解耦注意力，并在推理时直接分配实例 ID，把检测器扩展为跟踪器 |
| Far3D | AAAI 2024 | 用 2D 检测先验生成 3D 自适应查询，面向 150 m 远距离检测 |

几个值得记住的结论（均来自论文自报的 nuScenes 结果）：

- **StreamPETR** 是首个在 nuScenes 上达到与 LiDAR 方法相当水平的在线多视角方法（67.6% NDS、65.3% AMOTA），轻量版在 45.0% mAP 下达到 31.7 FPS。
- **Sparse4D v3** 最佳模型在 nuScenes test 上达到 71.9% NDS 和 67.7% AMOTA；以 ResNet50 为骨干时，mAP / NDS / AMOTA 分别为 46.9% / 56.1% / 49.0%。
- 查询天然携带身份信息，**检测与跟踪可以在同一个网络里完成**，省去传统"检测 + 卡尔曼滤波 + 匈牙利匹配"的后处理（对比[传感器融合](sensor_fusion.md)中的多目标跟踪流程）。

稀疏表示随后被直接用于端到端规划：SparseDrive 就是在 Sparse4D 式的稀疏实例与地图表示上接预测与规划头（见[端到端自动驾驶](end_to_end.md)）。

### 7.3 时序融合的两种范式

时序信息对估计速度、补全遮挡目标至关重要。目前主要有两种做法：

| 范式 | 代表方法 | 做法 | 特点 |
| --- | --- | --- | --- |
| BEV 级（稠密）时序 | BEVFormer、BEVDet4D、SOLOFusion | 用自车位姿把历史 BEV 特征对齐到当前帧后融合 | 实现直观；历史帧越多，显存与计算越大 |
| 查询级（以目标为中心）时序 | StreamPETR、Sparse4D v2/v3 | 只把上一帧的少量目标查询（或实例特征）传递到当前帧 | 每帧开销基本恒定，可融合很长的历史；需处理目标自身运动 |

!!! tip "工程上的选择"
    查询级的递归时序融合每帧只需传递少量实例特征，计算和显存都不随历史长度增长，更适合车端部署；但它对查询的初始化、目标进出视野和自身运动建模更敏感。Sparse4D v2 论文明确把"从 $O(T)$ 到 $O(1)$"作为递归融合的首要收益。

### 7.4 在线矢量地图构建

高精地图成本高、更新慢，2023 年起"重感知、轻地图"成为国内量产方案的主流叙事，其技术基础就是**在线矢量化地图构建（Online Vectorized HD Map Construction）**：由车端网络实时输出车道线、道路边界、人行横道等矢量元素（有序点集 / 折线），而不是栅格分割掩码。

- **MapTR**（Liao et al., ICLR 2023）：把每个地图元素建模为**带一组等价排列的点集**（例如一条闭合的人行横道多边形，从任一顶点出发、任一方向遍历都是同一个元素），配合层级查询和层级二分匹配，实现端到端矢量地图输出。
- **MapTRv2**（IJCV 2024）：加入一对多辅助匹配与稠密监督以加快收敛，在 nuScenes 和 Argoverse 2 上实时运行。
- **StreamMapNet**（WACV 2024）：引入长序列流式时序建模，提升遮挡场景和大范围建图的稳定性；论文同时指出 nuScenes / Argoverse 2 的原始划分存在训练集与验证集地理位置重叠的问题，提出按地理区域重新划分的评测协议。

在线地图的输出可直接作为规划输入，也被 UniAD、VAD 等端到端模型作为中间任务（见[端到端自动驾驶](end_to_end.md)）。

### 7.5 视觉基础模型骨干

自监督或大规模弱监督预训练的**视觉基础模型（Vision Foundation Model）**正在取代 ImageNet 分类预训练，成为感知骨干和数据工具链的起点：

| 模型 | 发布方 / 时间 | 能力 | 在自动驾驶中的典型用法 |
| --- | --- | --- | --- |
| DINOv2 | Meta，2023 | 自监督学习的通用图像特征，无需微调即可用于分类、分割、深度 | 作为 BEV / 占用 / 端到端模型的预训练骨干；特征蒸馏到车端小模型 |
| DINOv3 | Meta，2025 | 进一步扩大数据与模型规模，提出 Gram anchoring 解决长时间训练中稠密特征退化问题 | 高质量稠密特征，适合分割、深度、3D 对应等稠密任务 |
| SAM | Meta，2023 | 可提示分割（点 / 框提示） | 离线自动标注、掩码生成 |
| SAM 2 | Meta，2024 | 扩展到视频，带记忆模块的可提示分割与跟踪 | 视频序列的标注传播 |
| SAM 3 | Meta，2025 | 以短名词短语或示例图像为"概念提示"，检测、分割并跟踪所有匹配实例 | 按文字检索长尾目标（如"施工锥桶""倒地的自行车"） |
| Depth Anything V2 | 2024 | 通用单目相对深度估计 | 伪深度标签、深度先验 |

需要注意，这类模型参数量大，**很少直接部署在车端**。更常见的做法是：(1) 用作云端自动标注和数据挖掘工具（见[数据管线](data_pipeline.md)）；(2) 作为教师模型，通过特征蒸馏把表征能力迁移到车端骨干；(3) 作为预训练初始化。这与 BEVFormer v2 要解决的"BEV 检测器能否吃到现代骨干红利"是同一个问题。

### 7.6 开放词汇检测

传统检测器只能识别训练时定义的固定类别（nuScenes 的 10 类），而道路上的长尾目标（掉落的货物、异形工程车、动物）无穷无尽。**开放词汇检测（Open-Vocabulary Detection）**借助图文对齐，让检测器按任意文本描述检测目标：

- **Grounding DINO**（Liu et al., ECCV 2024）：在 DINO 检测器中融合语言，实现按文本提示的开放集检测。
- **YOLO-World**（Cheng et al., CVPR 2024）：把开放词汇能力带到 YOLO 系列，强调实时性。
- **SAM 3**（2025）：把检测、分割、跟踪统一在"概念提示"之下。

在自动驾驶中，开放词汇检测目前主要用于**离线**场景：按文字检索海量路采数据中的长尾片段、生成候选标注、构建 corner case 测试集。车端的长尾处理则更多依赖不区分类别的[占用网络](occupancy.md)，以及引入语言推理的 [VLM / VLA 方案](../vlm/index.md)。

### 7.7 产业趋势：感知被并入端到端模型

2025–2026 年，量产方案普遍从"感知 → 预测 → 规划"的模块化流水线转向端到端或 VLA 架构（Tesla FSD V14、Waymo 基础模型、国内多家车企的 VLA 方案，详见[端到端自动驾驶](end_to_end.md)）。这对视觉感知的影响主要有三点：

1. **感知输出从"接口"变成"中间表征"**：3D 框、矢量地图、占用不再是下游模块的唯一输入，而是作为辅助监督任务，帮助端到端网络学到可解释的中间特征。
2. **稀疏、时序化的表示更受青睐**：查询级表示便于与预测、规划头共享注意力，这也是 SparseDrive 等方法沿用 Sparse4D 思路的原因。
3. **通用几何表示取代封闭类别**：[占用网络](occupancy.md)用"是否被占用"统一处理已知与未知障碍物，弥补了 3D 框在长尾目标上的不足。

因此，本章介绍的检测、分割、深度与 BEV 技术并没有过时——它们仍是端到端模型的组成部分、训练信号和安全校验手段，只是不再以独立模块的形式出现。


## 8. 评估指标

### 8.1 指标汇总

| 指标 | 全称 | 计算公式 | 适用任务 |
| --- | --- | --- | --- |
| mAP | mean Average Precision | $\frac{1}{C} \sum_c \text{AP}_c$ | 目标检测 |
| mIoU | mean Intersection over Union | $\frac{1}{C} \sum_c \frac{TP_c}{TP_c + FP_c + FN_c}$ | 语义分割 |
| F1 | F1-Score | $\frac{2PR}{P+R}$ | 车道线检测 |
| ATE | Average Translation Error | $\frac{1}{N}\sum_i \|\hat{t}_i - t_i\|_2$ | 3D 目标检测 |
| NDS | nuScenes Detection Score | 综合 mAP + 5 项属性误差 | 3D 目标检测（nuScenes） |
| PQ | Panoptic Quality | $SQ \times RQ$ | 全景分割 |

### 8.2 指标说明

**mAP（目标检测）**：对每个类别计算 Precision-Recall 曲线下面积（AP），再对所有类别取平均。COCO 数据集在 IoU 阈值 0.5 至 0.95（步长 0.05）上取平均，记为 $\text{AP}^{COCO}$。

**mIoU（语义分割）**：交并比（Intersection over Union）衡量预测掩码与真值掩码的重叠程度。对 $C$ 个类别取平均得到 mIoU，是语义分割最主要的评测指标。

**ATE（3D 检测）**：衡量预测 3D 框中心与真值中心的欧氏距离，单位为米。nuScenes 还定义了 ASE（尺寸误差）、AOE（方向误差）、AVE（速度误差）、AAE（属性误差）。

**NDS（nuScenes 检测分数）**：综合多项误差的归一化评测分数：

$$NDS = \frac{1}{10} \left[ 5 \cdot mAP + \sum_{mTP \in \mathbb{TP}} (1 - \min(1, mTP)) \right]$$


## 9. 参考资料

1. S. Ren, K. He, R. Girshick, J. Sun. **Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks**. NeurIPS, 2015.

2. T.-Y. Lin, P. Goyal, R. Girshick, K. He, P. Dollár. **Focal Loss for Dense Object Detection (RetinaNet)**. ICCV, 2017.

3. N. Carion, F. Massa, G. Synnaeve et al. **End-to-End Object Detection with Transformers (DETR)**. ECCV, 2020.

4. Z. Li, W. Wang, H. Li et al. **BEVFormer: Learning Bird's-Eye-View Representation from Multi-Camera Images via Spatiotemporal Transformers**. ECCV, 2022.

5. J. Philion, S. Fidler. **Lift, Splat, Shoot: Encoding Images from Arbitrary Camera Rigs by Implicitly Unprojecting to 3D**. ECCV, 2020.

6. C. Godard, O. Mac Aodha, M. Firman, G. J. Brostow. **Digging Into Self-Supervised Monocular Depth Estimation (MonoDepth2)**. ICCV, 2019.

7. C. Yang, Y. Chen, H. Tian et al. **BEVFormer v2: Adapting Modern Image Backbones to Bird's-Eye-View Recognition via Perspective Supervision**. CVPR, 2023. [arXiv:2211.10439](https://arxiv.org/abs/2211.10439)

8. Y. Liu, J. Yan, F. Jia et al. **PETRv2: A Unified Framework for 3D Perception from Multi-Camera Images**. ICCV, 2023. [arXiv:2206.01256](https://arxiv.org/abs/2206.01256)

9. S. Wang, Y. Liu, T. Wang et al. **Exploring Object-Centric Temporal Modeling for Efficient Multi-View 3D Object Detection (StreamPETR)**. ICCV, 2023. [arXiv:2303.11926](https://arxiv.org/abs/2303.11926)

10. X. Lin, T. Lin, Z. Pei et al. **Sparse4D: Multi-view 3D Object Detection with Sparse Spatial-Temporal Fusion**. [arXiv:2211.10581](https://arxiv.org/abs/2211.10581); **Sparse4D v2: Recurrent Temporal Fusion with Sparse Model**. [arXiv:2305.14018](https://arxiv.org/abs/2305.14018); **Sparse4D v3: Advancing End-to-End 3D Detection and Tracking**. [arXiv:2311.11722](https://arxiv.org/abs/2311.11722)

11. X. Jiang, S. Li, Y. Liu et al. **Far3D: Expanding the Horizon for Surround-view 3D Object Detection**. AAAI, 2024. [arXiv:2308.09616](https://arxiv.org/abs/2308.09616)

12. B. Liao, S. Chen, X. Wang et al. **MapTR: Structured Modeling and Learning for Online Vectorized HD Map Construction**. ICLR, 2023. [arXiv:2208.14437](https://arxiv.org/abs/2208.14437)

13. B. Liao, S. Chen, Y. Zhang et al. **MapTRv2: An End-to-End Framework for Online Vectorized HD Map Construction**. IJCV, 2024. [arXiv:2308.05736](https://arxiv.org/abs/2308.05736)

14. T. Yuan, Y. Liu, Y. Wang et al. **StreamMapNet: Streaming Mapping Network for Vectorized Online HD Map Construction**. WACV, 2024. [arXiv:2308.12570](https://arxiv.org/abs/2308.12570)

15. M. Oquab, T. Darcet, T. Moutakanni et al. **DINOv2: Learning Robust Visual Features without Supervision**. 2023. [arXiv:2304.07193](https://arxiv.org/abs/2304.07193)

16. O. Siméoni, H. V. Vo, M. Seitzer et al. **DINOv3**. 2025. [arXiv:2508.10104](https://arxiv.org/abs/2508.10104)

17. A. Kirillov, E. Mintun, N. Ravi et al. **Segment Anything**. ICCV, 2023. [arXiv:2304.02643](https://arxiv.org/abs/2304.02643)

18. N. Ravi, V. Gabeur, Y.-T. Hu et al. **SAM 2: Segment Anything in Images and Videos**. 2024. [arXiv:2408.00714](https://arxiv.org/abs/2408.00714)

19. N. Carion, L. Gustafson, Y.-T. Hu et al. **SAM 3: Segment Anything with Concepts**. 2025. [arXiv:2511.16719](https://arxiv.org/abs/2511.16719)

20. L. Yang, B. Kang, Z. Huang et al. **Depth Anything V2**. 2024. [arXiv:2406.09414](https://arxiv.org/abs/2406.09414)

21. S. Liu, Z. Zeng, T. Ren et al. **Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection**. ECCV, 2024. [arXiv:2303.05499](https://arxiv.org/abs/2303.05499)

22. T. Cheng, L. Song, Y. Ge et al. **YOLO-World: Real-Time Open-Vocabulary Object Detection**. CVPR, 2024. [arXiv:2401.17270](https://arxiv.org/abs/2401.17270)
