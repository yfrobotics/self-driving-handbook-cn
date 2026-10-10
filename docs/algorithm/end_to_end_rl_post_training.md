# 强化学习后训练：从模仿到闭环优化

强化学习后训练是指在模仿学习预训练之后，让端到端驾驶策略在仿真或重建环境中试错，并依据奖励信号继续优化。2025 年以来，它从"研究备选"变成了端到端与 VLA 训练流程中的常规阶段。本页说明为什么需要这一阶段，介绍 PPO、GRPO 与 DPO 三类常用算法，以及奖励设计、训练环境、2024–2026 年代表性工作和工程风险。

!!! info "与相邻页面的分工"
    端到端架构与发展历程见[端到端自动驾驶](end_to_end.md)，数据闭环与预训练见[数据与训练体系](end_to_end_data_training.md)，上线门禁与回滚见[安全与部署体系](end_to_end_safety_deployment.md)。VLA 的动作接口、DAgger 纠偏与奖励失配的基本讨论见[视觉-语言-动作模型](../vlm/vla.md)，世界模型与 3DGS 重建本身见[世界模型与神经场景表示](world_models.md)，闭环评测方法见[闭环仿真与策略评测](../simulation/closed_loop.md)。本页只讨论**用奖励优化策略**这一步。

---

## 1. 为什么模仿学习会遇到瓶颈

行为克隆（Behavior Cloning，BC）把驾驶当作监督学习：给定观测 $o_t$，拟合专家动作 $a_t^{*}$。它简单、稳定、易于扩展，是几乎所有量产端到端方案的起点。但仅靠扩大示范数据，会遇到三类结构性问题。

### 1.1 协变量偏移与误差累积

训练时策略只见过专家访问的状态分布 $d_{\pi^*}$，部署时却在自己诱导的分布 $d_{\pi_\theta}$ 上运行。一个小偏差让车辆进入示范中罕见的状态，后续误差随之放大。Ross 等人的分析表明，若每步模仿误差为 $\epsilon$、时域为 $T$，行为克隆的累计代价上界随 $T^2$ 增长：

$$
J(\pi_\theta) \le J(\pi^*) + \mathcal{O}(\epsilon T^2)
$$

DAgger 让专家在策略实际到达的状态上重新标注，可把上界降到 $\mathcal{O}(\epsilon T)$，但需要可随时查询的专家。强化学习换了一种思路：不要求专家动作，只要求环境能对**策略自己产生的后果**打分。

### 1.2 因果混淆

模仿学习最小化的是与专家动作的距离，而不是驾驶结果的好坏。模型可能学到与专家动作相关、但并非原因的线索。de Haan 等人在 NeurIPS 2019 中把这一现象命名为因果混淆（causal confusion）：给模型更多历史信息，闭环表现反而可能变差。Codevilla 等人（ICCV 2019）在 CARLA 上也观察到，行为克隆存在数据集偏差、动态物体泛化差和训练不稳定等问题。典型例子是模型根据"自车上一时刻在减速"预测"现在继续减速"，而不是根据前方行人。

### 1.3 长尾与"看似合理但不安全"的轨迹

| 问题 | 模仿学习的表现 | 强化学习能提供什么 |
| --- | --- | --- |
| 长尾场景示范稀少 | 损失被常见场景主导，罕见场景欠拟合 | 在仿真中按需重复困难场景 |
| 多模态动作 | 回归到多个模态的平均值，可能落在中间不可行区域 | 只奖励结果，不强迫拟合唯一答案 |
| 安全与相似度不一致 | 偏离专家 0.5 m 但撞车的轨迹，与偏离 0.5 m 但安全的轨迹损失相同 | 碰撞直接产生负奖励 |
| 开环指标与闭环表现脱节 | L2 误差低不代表闭环好 | 直接优化闭环回报 |

Waymo 在 2022 年的研究 *Imitation Is Not Enough* 用超过 10 万英里城市驾驶数据训练策略，按碰撞可能性对测试场景分组。结果显示：模仿学习在示范覆盖充分的低难度场景表现良好；在最困难的场景中，加入简单奖励的强化学习使失败率降低超过 38%。DriveDPO（NeurIPS 2025）也把动机概括为一句话：模仿得到的策略难以区分"像人"与"安全"的轨迹。

!!! note "强化学习不替代模仿学习"
    当前的主流做法是用模仿学习提供可行的初始策略和人类驾驶风格，再用强化学习修正它在闭环与长尾中的缺陷。从随机初始化纯强化学习训练端到端感知-规划模型仍然代价过高。GIGAFLOW 这类纯自博弈方法在特权状态输入（不含原始传感器）的规划器上可行，原因正在于此。

---

## 2. 强化学习基础（驾驶视角）

把驾驶建模为马尔可夫决策过程 $(\mathcal{S}, \mathcal{A}, P, r, \gamma)$：状态是传感器观测与自车状态，动作是轨迹或控制量，$P$ 由仿真器或世界模型给出。目标是最大化期望折扣回报：

$$
J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\Big[\sum_{t=0}^{T} \gamma^t r(s_t, a_t)\Big]
$$

后训练场景下几乎总会加上对参考策略 $\pi_{\text{ref}}$（通常是 SFT 模型）的约束：

$$
\max_{\theta}\ \mathbb{E}_{\tau \sim \pi_\theta}\big[R(\tau)\big] - \beta\, \mathbb{D}_{\mathrm{KL}}\big(\pi_\theta \,\|\, \pi_{\text{ref}}\big)
$$

$\beta$ 控制策略可以离开人类驾驶分布多远。这一项是后训练能否稳定的关键，见第 6 节。

### 2.1 PPO：带价值网络的标准做法

近端策略优化（Proximal Policy Optimization，PPO）用重要性比率 $\rho_t = \pi_\theta(a_t \mid s_t) / \pi_{\theta_{\text{old}}}(a_t \mid s_t)$ 和截断防止单步更新过大：

$$
\mathcal{L}^{\text{PPO}}(\theta) = \mathbb{E}_t\Big[\min\big(\rho_t \hat{A}_t,\ \mathrm{clip}(\rho_t, 1-\varepsilon, 1+\varepsilon)\, \hat{A}_t\big)\Big]
$$

优势 $\hat{A}_t$ 通常由价值网络 $V_\phi$ 配合广义优势估计（GAE）得到。PPO 适合多步、稠密奖励的闭环仿真，RAD、CaRL、GIGAFLOW 都采用 PPO。代价是需要额外训练一个价值网络，价值估计不准时训练不稳定。

### 2.2 GRPO：无价值网络的组内相对优势

组相对策略优化（Group Relative Policy Optimization，GRPO）由 DeepSeek 在 2024 年的 DeepSeekMath 中提出，作为 PPO 的节省显存变体。2025 年 1 月 DeepSeek-R1 证明，仅用可验证奖励的强化学习就能激发大模型的推理能力（后发表于 *Nature*），GRPO 随之成为 VLM/VLA 后训练的默认选择。

做法是对同一输入 $q$ 采样一组 $G$ 个输出 $\{o_1, \dots, o_G\}$，用组内统计量做基线：

$$
\hat{A}_i = \frac{r_i - \mathrm{mean}(r_1, \dots, r_G)}{\mathrm{std}(r_1, \dots, r_G)}
$$

然后代入与 PPO 相同的截断目标，并加上对 $\pi_{\text{ref}}$ 的 KL 惩罚。它在驾驶中流行有三个原因：

1. **不需要价值网络**：对数十亿参数的 VLA，省掉同等规模的 critic 能节省大量显存与工程复杂度。
2. **天然适配"一个场景、多条候选轨迹"**：规划本身就是多模态的。AlphaDrive 的作者明确指出，驾驶规划常有多个合理解，组内相对比较正好适合这一特点，并报告 GRPO 比 PPO 和 DPO 更稳定。
3. **适配单步、轨迹级奖励**：在 NAVSIM 这类非反应式评测中，一条完整轨迹只得到一个分数（如 PDMS），等价于一个"老虎机"问题，组内归一化就足以给出可用的优势信号。

!!! warning "GRPO 的局限"
    组内所有样本得分相同时（全对或全错），优势为零，这批数据没有梯度。因此需要挑选难度适中的训练场景。GRPO 也没有逐步的时间信用分配，用于长时域、多步交互的闭环驾驶时，通常不如带价值网络的 PPO 自然。

### 2.3 DPO：直接从偏好对学习

直接偏好优化（Direct Preference Optimization，DPO）跳过显式奖励模型和在线采样，直接在偏好对 $(y_w, y_l)$（较优、较差）上优化：

$$
\mathcal{L}^{\text{DPO}} = -\mathbb{E}_{(x, y_w, y_l)}\Big[\log \sigma\Big(\beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)}\Big)\Big]
$$

DPO 是离线方法，训练像监督学习一样稳定，适合已有大量"人类接管前后"或"规则打分高低"轨迹对的团队。缺点是无法探索数据之外的行为，效果受偏好对质量限制。DriveDPO 用迭代 DPO 缓解这一点：每轮用当前策略重新采样、重新构造偏好对。

### 2.4 三种算法如何选

| 维度 | PPO | GRPO | DPO |
| --- | --- | --- | --- |
| 是否需要价值网络 | 需要 | 不需要 | 不需要 |
| 是否需要在线环境 | 需要（多步交互） | 需要（至少能给轨迹打分） | 不需要（离线偏好对） |
| 奖励形式 | 逐步稠密奖励 | 轨迹级标量奖励 | 成对偏好 |
| 典型驾驶用法 | 3DGS/数据驱动仿真中的闭环训练 | VLA/扩散规划器在 NAVSIM 式评分上的微调 | 用规则或人工标注的轨迹对做安全对齐 |
| 代表工作 | RAD、CaRL、GIGAFLOW | AlphaDrive、AutoVLA、ReCogDrive、Alpamayo-R1、TrajHF | DriveDPO |

---

## 3. 奖励设计

奖励决定策略学到什么。[VLA 页面](../vlm/vla.md)已讨论过奖励失配的基本风险，本节按奖励来源分类介绍。

### 3.1 规则奖励

最直接的奖励由可计算的驾驶规则组成：

$$
r_t = w_p\, \Delta s_t - w_c\, \mathbf{1}_{\text{collision}} - w_o\, \mathbf{1}_{\text{offroad}} - w_l\, \mathbf{1}_{\text{red-light}} - w_j \|j_t\|^2
$$

| 奖励项 | 计算方式 | 常见陷阱 |
| --- | --- | --- |
| 进度 | 沿路线前进距离或路线完成率 | 单独使用会鼓励切弯、超速 |
| 碰撞 | 包围盒重叠；可区分动态/静态障碍物、区分责任方 | 惩罚过大导致策略原地不动 |
| 可行驶区域 | 是否越出车道或道路边界 | 依赖地图质量 |
| 交通规则 | 闯红灯、越停止线、逆行 | 规则需要随地区变化 |
| 舒适性 | 加速度、加加速度、横摆角速度阈值 | 过重会抑制必要的紧急制动 |
| 偏离专家 | 与日志轨迹的位置、航向偏差 | 等价于把模仿目标带回奖励中 |

规则奖励的设计有一个反直觉的经验：**更简单的奖励更容易扩展**。CaRL（图宾根大学，CoRL 2025）发现，在常用的多项加权"塑形奖励"下，增大 PPO 的 mini-batch 后优化会失败。作者改用以路线完成率为核心的奖励：违规时要么终止回合，要么按乘法折减路线完成率。用这个简单奖励，PPO 在单个 8 卡节点上扩展到 CARLA 3 亿样本、nuPlan 5 亿样本。

### 3.2 把评测指标当奖励：PDMS

NAVSIM 的预测驾驶员模型分数（PDM Score，PDMS）把乘法惩罚项与加权平均项组合在一起：

$$
\mathrm{PDMS} = \underbrace{\mathrm{NC} \times \mathrm{DAC}}_{\text{惩罚项}} \times \underbrace{\frac{5\,\mathrm{EP} + 5\,\mathrm{TTC} + 2\,\mathrm{C}}{12}}_{\text{加权平均}}
$$

其中 NC 为无责碰撞，DAC 为可行驶区域合规，EP 为自车进度，TTC 为碰撞时间，C 为舒适性。由于 NAVSIM 是非反应式的（策略与环境互不影响），给一条候选轨迹打分只需在鸟瞰抽象上做短时域展开，成本很低，非常适合作为 GRPO 的轨迹级奖励。ReCogDrive 和 AutoVLA 都直接把 PDMS 作为奖励。

!!! danger "指标即奖励的风险"
    把评测指标直接当奖励，等于在考试题上训练。策略可能学会利用 PDMS 的规则细节（例如只需躲开无责碰撞判定），而不是变得更会开车。至少要做到：训练场景与测试场景（navtrain 与 navtest）严格分离；另用一套**不参与奖励**的指标或人工评审做最终判断。

### 3.3 学习型奖励模型

规则难以表达"开得像老司机"这类主观质量。此时可以用 Bradley-Terry 模型从成对偏好中学习奖励 $r_\phi$：

$$
P(y_w \succ y_l) = \sigma\big(r_\phi(x, y_w) - r_\phi(x, y_l)\big)
$$

TrajHF（理想汽车等，2025）从**驾驶员接管日志**中挖掘偏好场景，人工标注关键帧，用带间隔的 Bradley-Terry 损失训练奖励模型，再用改进的 GRPO 微调扩散轨迹生成器，以对齐不同的驾驶风格。为缓解奖励被钻空子，作者对被拒绝轨迹做了归一化处理，并在 RL 损失中加入行为克隆项，使策略不远离预训练参考模型。

奖励模型也可以由大模型担任。Alpamayo-R1 用 DeepSeek-R1、Cosmos-Reason 等大推理模型作为"推理评审"（reasoning critic），对 VLA 生成的推理链质量打分。Waymo 在 2025 年 12 月的博客中也描述了类似结构：由仿真器与"Critic"驱动的内循环，用强化学习训练驾驶模型。

### 3.4 人类偏好作为评测标准：WOD-E2E 的 RFS

长尾场景中"唯一正确轨迹"往往不存在。Waymo 发布的 WOD-E2E 数据集（4,021 个片段，约 12 小时，针对日常驾驶中出现频率低于 0.03% 的长尾场景）为此提出评分者反馈分数（Rater Feedback Score，RFS）：

- 每个片段由人工评分者给出 3 条参考轨迹，每条打 0–10 分。
- 在 3 s 和 5 s 两个时刻，围绕每条参考轨迹定义纵向和横向的"信任区域"，阈值随初速度缩放。
- 预测轨迹落在信任区域内即得该参考轨迹的分数；超出区域后，每多一个阈值倍数的误差，得分衰减为原来的十分之一。最终取 3 条参考中的最高分，在两个时刻上取平均。

RFS 本身是开环评测指标，但它体现的思想对奖励设计很有价值：**奖励应衡量"是否落在人类认可的若干好答案之一附近"，而不是"离某一条日志轨迹有多远"**。AutoVLA 在 Waymo E2E 数据上用负 ADE 作奖励，在 nuPlan 上用 PDMS，这说明奖励的选择很大程度上受限于各数据集能提供什么监督。

### 3.5 推理类奖励（VLA 专属）

对输出推理链的 VLA，奖励还可作用于语言部分：

| 奖励 | 作用 | 代表工作 |
| --- | --- | --- |
| 格式奖励 | 输出必须可解析为合法动作/轨迹 | AlphaDrive |
| 推理长度惩罚 | 简单场景不必长推理，节省时延 | AutoVLA（$r = r_{\text{driving}} - \lambda_r r_{\text{CoT}}$） |
| 推理质量 | 由大推理模型评审推理链 | Alpamayo-R1 |
| 推理-动作一致性 | 说"让行"就必须真的减速 | Alpamayo-R1 |
| 多样性奖励 | 防止组内样本坍缩成同一答案 | AlphaDrive |

---

## 4. 训练环境

强化学习需要能对策略动作做出响应的环境。不同环境在保真度、吞吐量与交互性之间各有取舍，闭环评测语义的区别见[闭环仿真与策略评测](../simulation/closed_loop.md)。

| 环境类型 | 代表 | 输入形式 | 其他交通参与者 | 吞吐量 | 主要短板 |
| --- | --- | --- | --- | --- | --- |
| 非反应式日志评分 | NAVSIM | 真实传感器 | 按日志回放 | 很高（只需打分） | 只能评一步规划，无闭环后果 |
| 数据驱动的状态级仿真 | Waymax、GPUDrive、nuPlan | 结构化状态（无图像） | 回放或规则/学习模型（如 IDM） | 极高（GPU/TPU 批量） | 没有感知，只能训练规划器 |
| 游戏引擎仿真 | CARLA | 渲染图像 | 规则驱动 | 中 | 视觉域差距大 |
| 3DGS / 神经重建 | RAD 的 3DGS 环境 | 真实感渲染图像 | 多为日志回放 | 中 | 偏离原轨迹过远时渲染失真 |
| 生成式世界模型 | 视频/多传感器世界模型 | 生成图像 | 由模型隐式生成 | 低（推理昂贵） | 物理一致性与可控性难保证 |

### 4.1 数据驱动的批量仿真

Waymax（Waymo，2023）基于 JAX，可在 TPU/GPU 上从 Waymo Open Motion Dataset 初始化场景并"在计算图内"仿真；作者报告强化学习策略可能对仿真中的其他智能体过拟合。GPUDrive（ICLR 2025）宣称每秒可生成超过一百万步仿真，可在几分钟内训练出到达目标的智能体，几小时内扩展到数千个场景。这类环境吞吐量极高，但只提供结构化状态，适合训练特权规划器或作为教师策略。

### 4.2 3DGS 重建环境

为了让以图像为输入的端到端模型也能做强化学习，RAD 把 4,305 段真实场景重建为 3DGS 环境，每段 8 秒，其中 3,968 段用于训练、337 段用于闭环评测。策略的动作可以把自车带到日志之外的位置，环境再从新视角渲染图像。代价是：重建场景中其他车辆仍按日志回放，不会对自车做出反应；自车偏离原轨迹过远时渲染质量下降。重建技术本身见[世界模型](world_models.md)。

### 4.3 生成式世界模型作为环境

生成式世界模型可以根据动作生成未来的多视角画面，理论上能提供无限多样、带交互的环境。Waymo、Tesla 与国内厂商都把世界模型或"神经仿真器"定位为闭环训练与评测基础设施（详见[世界模型](world_models.md)的 2025–2026 进展）。但用它做强化学习需要格外谨慎：策略会主动寻找世界模型预测出错的区域（例如生成器"忘记"了一辆车），从而获得虚假的高回报。这本质上是第 6 节奖励作弊问题在环境层面的表现。

---

## 5. 代表性工作（2022–2026）

下表只列出经核实的工作和作者本人报告的结果；不同基准、不同设置之间的数字不可直接比较。

| 工作 | 机构 / 时间 | 策略类型 | 算法 | 环境与奖励 | 作者报告的主要结论 |
| --- | --- | --- | --- | --- | --- |
| Imitation Is Not Enough | Waymo，2022 | 状态级规划器 | 模仿 + RL | 真实日志场景，简单奖励 | 最困难场景失败率降低超过 38% |
| RAD | 华中科技大学 & 地平线，2025.02 | 图像输入端到端 | PPO + 交替模仿学习 | 3DGS 环境；动态/静态碰撞、位置/航向偏离 | 相对纯模仿方法碰撞率降低约 3 倍 |
| GIGAFLOW | Apple，2025.02 | 特权状态规划器 | PPO 自博弈 | 自研批量仿真，16 亿 km；随机化权重的极简奖励 | 不使用人类数据，零样本在 CARLA、nuPlan、Waymax 上超过此前专用方法 |
| AlphaDrive | 华中科技大学 & 地平线，2025.03 | VLM（Qwen2-VL-2B）高层规划 | SFT + GRPO | 四项奖励：规划准确、动作加权、多样性、格式 | 称首个将 GRPO 与规划推理结合用于自动驾驶 |
| CaRL | 图宾根大学，2025.04 | 特权状态规划器 | PPO | CARLA、nuPlan；以路线完成率为核心的简单奖励 | CARLA longest6 v2 上 64 DS；nuPlan Val14 非反应式 91.3、反应式 90.6 |
| ReCogDrive | 华中科技大学 & 小米汽车，2025.06 | VLM + 扩散规划器 | DiffGRPO | NAVSIM，PDMS 作奖励，BC 正则代替 KL | NAVSIM navtest PDMS 90.8 |
| AutoVLA | UCLA，2025.06 | 自回归 VLA，离散动作 token | SFT + GRPO | nuPlan 用 PDMS，Waymo E2E 用负 ADE，加推理长度惩罚 | RFT 使 NAVSIM PDMS 提升 10.6%，运行时间减少 66.8% |
| TrajHF | 理想汽车等，2025.03 | 扩散轨迹生成器 | 改进 GRPO（组大小 8）+ BC 正则 | 接管日志挖掘的人类偏好 → 奖励模型 | NAVSIM 上与当时最优方法相当，可按驾驶风格调整 |
| DriveDPO | 中科院自动化所等，2025.09 | 端到端规划器 | 迭代 Safety DPO | 模仿相似度与规则安全分构造偏好 | NAVSIM PDMS 90.0 |
| Alpamayo-R1 | NVIDIA，2025.10 | 推理 VLA | SFT + GRPO（含 KL） | 推理质量（大模型评审）、推理-动作一致性、轨迹质量 | RL 使推理质量提升 45%、推理-动作一致性提升 37% |

从表中可以看出两条路线：

- **闭环仿真路线**（RAD、CaRL、GIGAFLOW）：多步交互，用 PPO 和价值网络，重点是环境的吞吐量与保真度。
- **轨迹打分路线**（AlphaDrive、AutoVLA、ReCogDrive、TrajHF、DriveDPO、Alpamayo-R1）：基本是单步、轨迹级奖励，用 GRPO/DPO，与大模型后训练方法一脉相承，重点是奖励设计。

### 5.1 RAD：3DGS 中的 PPO

RAD 的训练分三阶段：感知预训练 → 规划模仿预训练 → 强化后训练。后训练中 RL 与模仿学习交替进行（每 4 轮 RL 接 1 轮模仿学习），模仿学习起正则作用，保持行为接近人类。动作空间按横向、纵向解耦，各 61 个离散选项（0.5 s 时域），两个方向分别计算优势和价值。任一碰撞或偏离超过阈值（位置 2 m、航向 40°）都会终止回合。作者报告其在多数闭环指标上优于模仿学习方法，碰撞率约为后者的三分之一。

### 5.2 GIGAFLOW：大规模自博弈

GIGAFLOW 让同一个共享策略控制场景中的所有车辆、行人和骑行者，奖励权重按智能体随机化并作为条件输入，从而由一个网络产生多样化的驾驶风格。作者报告其批量仿真器在单个 8 卡节点上每小时可产生相当于 42 年的驾驶经验，总训练里程达 16 亿 km，平均约 17.5 年连续仿真驾驶才发生一次事故。它证明了在状态空间中，**不用人类数据、仅靠自博弈强化学习**也能得到强健的规划器。但它不含感知，不能直接说明图像端到端模型可以同样训练。

### 5.3 VLA 的 GRPO 后训练

AlphaDrive、AutoVLA 和 Alpamayo-R1 的共同模式是：先用 SFT 教会模型输出合法的推理和轨迹，再用 GRPO 优化。AutoVLA 的一个实用发现是：用推理长度惩罚让模型在简单场景中切到"快思考"（只输出轨迹），在复杂场景中保留"慢思考"，在提升 PDMS 的同时大幅降低时延。Alpamayo-R1 则把推理链本身作为优化对象，用奖励强制"说的"与"做的"一致，这对可解释性至关重要（见[基于 VLM 的决策与规划](../vlm/decision_planning.md)）。

### 5.4 工业界公开表态

以下只列出可找到出处的公开信息。厂商宣传口径未经第三方验证，具体算法细节一般未披露。

| 公司 | 公开信息 | 来源与性质 |
| --- | --- | --- |
| Waymo | 2025 年 12 月博客称，由仿真器与 Critic 驱动的内循环"使用强化学习训练 Driver"；大教师模型经蒸馏后部署到车端 | 官方博客 |
| Tesla | Ashok Elluswamy 在 X 上分享 ICCV 2025 演讲节选（2025 年 10 月），介绍神经世界仿真器用于闭环评测、对抗场景生成，媒体转述其可用于大规模强化学习 | 演讲节选 + 媒体转述 |
| 小鹏 | CVPR 2026 上介绍"物理世界基座模型"（第二代 VLA + 世界模型）；媒体报道其 X-World 世界模型用于闭环仿真测试与在线强化学习 | 媒体报道 |
| 理想 | 2025 年 5 月 AI Talk 发布 VLA 司机大模型，媒体报道其训练流程最后一步为强化学习，按人类标准对驾驶表现打分；其研究团队参与了 TrajHF | 媒体报道 + 论文 |
| 蔚来 | 世界模型 NWM 与闭环强化学习结合，见[世界模型](world_models.md) | 本站已有条目 |

---

## 6. 风险与约束

### 6.1 奖励作弊

策略会最大化你**写下的**奖励，而不是你**想要的**行为。驾驶中常见的作弊形式：

- **原地不动**：碰撞惩罚远大于进度奖励时，停车是局部最优。
- **钻评分规则空子**：例如利用"无责碰撞"的判定逻辑，让被追尾的碰撞不扣分。
- **利用仿真缺陷**：3DGS 视角外渲染失真、世界模型"遗忘"障碍物、日志回放车辆不会避让。
- **奖励模型过度优化**：学习型奖励在分布外区域给出虚高分数，策略专门往这些区域走。

应对手段包括：训练奖励与评测指标分离；定期人工观看高回报回合；对学习型奖励做集成，并在不确定性高时惩罚；在多个独立仿真器中交叉验证。

### 6.2 KL 与行为克隆正则

第 2 节的 KL 项是后训练的"安全绳"，它限制策略偏离 SFT 模型的程度。实践中有两种实现：

| 方式 | 形式 | 使用者 |
| --- | --- | --- |
| KL 惩罚 | $-\beta\, \mathbb{D}_{\mathrm{KL}}(\pi_\theta \,\|\, \pi_{\text{ref}})$ | AutoVLA（$\beta = 0.04$）、Alpamayo-R1 |
| 行为克隆损失 | $\lambda\, \mathcal{L}_{\text{BC}}$，在参考策略样本或专家数据上计算 | ReCogDrive（$\lambda = 0.001$）、TrajHF（$\alpha = 0.1$） |
| 交替模仿学习 | 每隔若干轮 RL 插入一轮监督训练 | RAD（RL : IL = 4 : 1） |

扩散策略的似然难以精确计算，KL 不易估计，因此扩散规划器多改用行为克隆正则。$\beta$ 或 $\lambda$ 过小会导致奖励作弊和驾驶风格"非人化"；过大则 RL 几乎不起作用。

### 6.3 仿真到现实的差距

在仿真中学到的"技巧"可能依赖仿真特有的规律，例如回放车辆从不加塞、某种光照下渲染噪声与障碍物相关。Waymax 的作者也报告了强化学习对仿真智能体过拟合的现象。缓解手段与一般仿真迁移相同（见[仿真到现实](../simulation/sim2real.md)），但对强化学习尤为重要，因为它会主动探索并利用仿真器的弱点，而模仿学习只是被动拟合数据。

### 6.4 安全约束不能只靠奖励

奖励中的碰撞惩罚只是"软约束"，不能保证部署时零碰撞。后训练模型仍需外部安全层（RSS、CBF、规则否决）和完整的上线验证流程，见[安全与部署体系](end_to_end_safety_deployment.md)。若要在训练中显式处理约束，可以用约束马尔可夫决策过程（CMDP）的拉格朗日形式：

$$
\max_{\theta}\ \mathbb{E}\big[R(\tau)\big] \quad \text{s.t.} \quad \mathbb{E}\big[C(\tau)\big] \le d
\;\;\Longrightarrow\;\;
\min_{\lambda \ge 0}\ \max_{\theta}\ \mathbb{E}\big[R(\tau)\big] - \lambda\big(\mathbb{E}[C(\tau)] - d\big)
$$

其中 $C$ 为碰撞、越界等代价，$d$ 为允许的上限，$\lambda$ 随约束违反程度自动增大。

---

## 7. 整体流程

```mermaid
flowchart TB
    subgraph S1["阶段一：预训练"]
        A["大规模驾驶日志<br/>视频 / 图文语料"] --> B["基座模型<br/>感知编码器 + 规划头 / VLM"]
    end
    subgraph S2["阶段二：监督微调 SFT"]
        B --> C["模仿学习<br/>专家轨迹 + 推理标注"]
        C --> D["参考策略 π_ref"]
    end
    subgraph S3["阶段三：强化学习后训练"]
        D --> E["策略 π_θ<br/>每个场景采样 G 条轨迹"]
        E --> F{"环境"}
        F -->|"日志回放 / 反应式仿真"| G["规则奖励<br/>碰撞·进度·舒适·交规 / PDMS"]
        F -->|"3DGS 重建 / 生成式世界模型"| G
        E --> H["学习型奖励模型<br/>人类偏好 / Critic"]
        G --> I["优势估计<br/>GAE 或组内相对优势"]
        H --> I
        I --> J["策略更新<br/>PPO / GRPO / DPO"]
        J -->|"KL 或 BC 正则 → π_ref"| E
    end
    J --> K["闭环评测 + 安全门禁"]
    K -->|"失败场景回流"| F
    K --> L["蒸馏 / 部署"]
```

---

## 8. 实践配方

下表是根据上述工作整理的起步建议，不是经过统一实验验证的最优配置。

| 决策点 | 建议起点 | 理由 / 注意事项 |
| --- | --- | --- |
| 初始策略 | 充分训练的 SFT 模型 | 从随机初始化做 RL，在图像输入下成本过高 |
| 算法 | 轨迹级奖励用 GRPO；多步闭环用 PPO；只有离线偏好对时用 DPO | 见 2.4 节 |
| 奖励 | 先用少量规则项（路线完成 + 违规终止/折减），再逐步添加 | CaRL 的经验：复杂塑形奖励不易扩展 |
| 正则 | 保留 KL 或 BC 项，从较大系数开始逐步减小 | 观察驾驶风格是否"非人化" |
| 场景选择 | 选择 SFT 模型"有时成功、有时失败"的场景 | GRPO 组内得分全同时没有梯度 |
| 组大小 | 从 8 左右起步，资源允许时增大 | AutoVLA 报告组越大效果越好；TrajHF 使用 8 |
| 环境 | 先在非反应式评分或状态级仿真中验证奖励，再迁移到 3DGS/世界模型 | 高保真环境昂贵，奖励问题应在便宜环境中暴露 |
| 评测 | 训练奖励之外至少一套独立指标 + 人工评审 + 留出场景 | 防止"在考试题上训练" |
| 监控 | 记录奖励各分项、KL 值、停车率、平均速度、推理长度 | 奖励上升但停车率同步上升，通常意味着作弊 |
| 部署 | 蒸馏后重新做闭环评测与安全层测试 | RL 收益可能在蒸馏中丢失 |

!!! tip "一个常见误区"
    看到论文中 RL 后 PDMS 提升几个点，就认为真实道路表现会同等提升。NAVSIM 是非反应式的短时域评分，PDMS 提升只说明策略更会"答这张卷子"。真实收益必须经过反应式闭环仿真、影子模式和分阶段上线验证。

---

## 参考资料

1. Ross, S., Gordon, G., & Bagnell, J. A. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning.* AISTATS 2011. [PMLR](https://proceedings.mlr.press/v15/ross11a.html)
2. de Haan, P., Jayaraman, D., & Levine, S. *Causal Confusion in Imitation Learning.* NeurIPS 2019. [arXiv:1905.11979](https://arxiv.org/abs/1905.11979)
3. Codevilla, F., et al. *Exploring the Limitations of Behavior Cloning for Autonomous Driving.* ICCV 2019. [arXiv:1904.08980](https://arxiv.org/abs/1904.08980)
4. Lu, Y., et al. (Waymo). *Imitation Is Not Enough: Robustifying Imitation with Reinforcement Learning for Challenging Driving Scenarios.* 2022. [arXiv:2212.11419](https://arxiv.org/abs/2212.11419)
5. Schulman, J., et al. *Proximal Policy Optimization Algorithms.* 2017. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347)
6. Shao, Z., et al. (DeepSeek). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.*（提出 GRPO）2024. [arXiv:2402.03300](https://arxiv.org/abs/2402.03300)
7. DeepSeek-AI. *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* *Nature* 645, 633–638 (2025). [DOI:10.1038/s41586-025-09422-z](https://doi.org/10.1038/s41586-025-09422-z) / [arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
8. Rafailov, R., et al. *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* NeurIPS 2023. [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)
9. Dauner, D., et al. *NAVSIM: Data-Driven Non-Reactive Autonomous Vehicle Simulation and Benchmarking.* NeurIPS 2024 Datasets & Benchmarks. [arXiv:2406.15349](https://arxiv.org/abs/2406.15349)
10. Xu, R., et al. (Waymo). *WOD-E2E: Waymo Open Dataset for End-to-End Driving in Challenging Long-tail Scenarios.* 2025. [arXiv:2510.26125](https://arxiv.org/abs/2510.26125)
11. Gulino, C., et al. (Waymo). *Waymax: An Accelerated, Data-Driven Simulator for Large-Scale Autonomous Driving Research.* 2023. [arXiv:2310.08710](https://arxiv.org/abs/2310.08710)
12. Kazemkhani, S., et al. *GPUDrive: Data-driven, multi-agent driving simulation at 1 million FPS.* ICLR 2025. [arXiv:2408.01584](https://arxiv.org/abs/2408.01584)
13. Gao, H., et al. (HUST & Horizon Robotics). *RAD: Training an End-to-End Driving Policy via Large-Scale 3DGS-based Reinforcement Learning.* 2025. [arXiv:2502.13144](https://arxiv.org/abs/2502.13144)
14. Cusumano-Towner, M., et al. (Apple). *Robust Autonomy Emerges from Self-Play.*（GIGAFLOW）2025. [arXiv:2502.03349](https://arxiv.org/abs/2502.03349)
15. Jiang, B., et al. (HUST & Horizon Robotics). *AlphaDrive: Unleashing the Power of VLMs in Autonomous Driving via Reinforcement Learning and Reasoning.* 2025. [arXiv:2503.07608](https://arxiv.org/abs/2503.07608)
16. Jaeger, B., et al. (University of Tübingen). *CaRL: Learning Scalable Planning Policies with Simple Rewards.* CoRL 2025. [arXiv:2504.17838](https://arxiv.org/abs/2504.17838)
17. Li, Y., et al. (HUST & Xiaomi EV). *ReCogDrive: A Reinforced Cognitive Framework for End-to-End Autonomous Driving.* 2025. [arXiv:2506.08052](https://arxiv.org/abs/2506.08052)
18. Zhou, Z., et al. (UCLA). *AutoVLA: A Vision-Language-Action Model for End-to-End Autonomous Driving with Adaptive Reasoning and Reinforcement Fine-Tuning.* NeurIPS 2025. [arXiv:2506.13757](https://arxiv.org/abs/2506.13757)
19. Li, D., et al. (Li Auto et al.). *Learning Personalized Driving Styles via Reinforcement Learning from Human Feedback.*（TrajHF，初版题为 *Finetuning Generative Trajectory Model with Reinforcement Learning from Human Feedback*）2025. [arXiv:2503.10434](https://arxiv.org/abs/2503.10434)
20. Shang, S., et al. *DriveDPO: Policy Learning via Safety DPO For End-to-End Autonomous Driving.* NeurIPS 2025. [arXiv:2509.17940](https://arxiv.org/abs/2509.17940)
21. NVIDIA. *Alpamayo-R1: Bridging Reasoning and Action Prediction for Generalizable Autonomous Driving in the Long Tail.* 2025. [arXiv:2511.00088](https://arxiv.org/abs/2511.00088)
22. Waymo. *Demonstrably Safe AI For Autonomous Driving.* 2025-12. [Waymo Blog](https://waymo.com/blog/2025/12/demonstrably-safe-ai-for-autonomous-driving)
23. Humanoids Daily. *Tesla AI Chief Details Unified World Simulator for FSD and Optimus.* 2025-10-24.（Elluswamy ICCV 2025 演讲节选转述）[链接](https://www.humanoidsdaily.com/feed/tesla-ai-chief-details-unified-world-simulator-for-fsd-and-optimus)
24. 界面新闻. 小鹏在 CVPR 2026 展示世界模型技术图谱. 2026-06. [链接](https://m.jiemian.com/article/14534030.html)
25. 光锥智能（澎湃号）. 理想闯入智驾"无人区". 2025-05-10. [链接](https://m.thepaper.cn/newsDetail_forward_30796472)
