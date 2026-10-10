# 远程协助与远程驾驶

"无人驾驶"并不等于"无人参与"。目前所有已商业化的 L4 Robotaxi 和无人配送、港口物流车队，背后都有一个**远程运营中心**：车辆遇到施工改道、交警手势、异常停车等自身无法判断的情况时，会向远端的人类请求帮助。这套"车外人类"的能力统称为**远程运营（Remote Operation / Teleoperation）**。按人类介入的深度，可分为远程监控、远程协助和远程驾驶三类。三类人员的职责、技术要求和监管要求差别很大。

本节先讲术语与标准，再依次介绍系统架构、网络与时延预算、人因与人车比、典型失效模式和各国监管，最后介绍主要的技术供应商。Robotaxi 运营中心的业务流程见 [Robotaxi：自动驾驶商业化的主战场](../casestudy/robotaxi.md)，百度的远程协助体系见 [Apollo 运营体系](../casestudy/apollo_operations.md)。


## 1. 概念与分类

### 1.1 三类远程角色

| 类别 | 人类做什么 | 是否执行动态驾驶任务（DDT） | 介入方式 | 典型人车比 |
| --- | --- | --- | --- | --- |
| **远程监控（Remote Monitoring）** | 盯车队状态、告警、乘客求助，不直接给车辆下指令 | 否 | 持续或抽样监看 | 一对多 |
| **远程协助（Remote Assistance, RA）** | 车辆主动发起请求后，提供信息或建议（如"该障碍物是静止的施工锥桶，可借道绕行"），由自动驾驶系统决定是否采纳并自行执行 | 否 | 事件驱动、异步 | 一对多（数十辆量级） |
| **远程驾驶（Remote Driving / Teledriving）** | 实时操控转向、加减速，人就是"驾驶员" | 是（全部或部分 DDT，或 DDT 后援） | 连续闭环 | 一对一 |

两端之间还有一些中间形态，例如由人在远端划出一条路径、车辆自行跟随（Zoox 称为 TeleGuidance，5GAA 称为间接控制式远程驾驶），或者仅允许人在极低速下把车挪出车道。判断属于哪一类，关键看**控制回路的闭合点在车上还是在人手里**：

- **远程协助**：人只给出高层建议，感知、规划和执行仍然由车辆完成。网络抖动只会让车多等一会儿，不会让车失控。
- **远程驾驶**：人处在控制回路内部，网络时延和丢包直接决定车辆能否安全行驶。

!!! note "为什么这一区分在监管上至关重要"
    远程协助员**不是驾驶员**，交通违法和事故责任通常仍归属自动驾驶系统及其运营方；远程驾驶员**就是驾驶员**，需承担驾驶员的法律义务。德国《远程驾驶条例》（StVFernLV）把远程驾驶员明确视为法律意义上的驾驶员；加州 DMV 2026 年新规也对两类人员分设资质要求（见第 6 节）。

### 1.2 SAE J3016 与相关术语

SAE J3016（2021 版）首次单独定义了两个术语：

- **Remote Assistance（远程协助）**：在无人驾驶运行中，远程人员向配备 ADS 的车辆提供**事件驱动的信息或建议**，帮助车辆在遇到无法处理的情况后继续行程；远程协助员**不接管车辆控制**。
- **Remote Driving（远程驾驶）**：由远程驾驶员**实时**执行部分或全部 DDT 和/或 DDT 后援，包括转向、制动、加速和换挡。J3016 还允许远程驾驶员身处车内，只要不坐在驾驶座、不使用车载操控部件即可。

在 J3016 的框架里，远程驾驶**不属于自动驾驶**，因为执行 DDT 的是人。因此一辆由人远程驾驶的车并不是 L4，而是"人驾驶、只是驾驶员不在车上"。

其他组织的术语大体与 J3016 对应：

| 术语来源 | 与远程协助对应 | 与远程驾驶对应 | 备注 |
| --- | --- | --- | --- |
| SAE J3016:2021 | Remote Assistance | Remote Driving | 基础定义 |
| 5GAA | Indirect Control ToD | Direct Control ToD | ToD = Tele-operated Driving |
| 德国 StVG §1f | 技术监督（Technische Aufsicht） | 远程驾驶（Fernlenkung，另由 StVFernLV 规定） | 技术监督只能"批准/停用"，不能驾驶 |
| 中国交通运输部《自动驾驶汽车运输安全服务指南（试行）》 | 远程安全员 | — | 规定人车比下限 |
| ISO/TS 17691（制定中） | Remote Monitor / Remote Assistant | 不在范围内 | 见下文 |

### 1.3 标准化进展

| 文件 | 组织 | 状态（截至 2026-10） | 内容 |
| --- | --- | --- | --- |
| SAE J3016:2021 | SAE / ISO | 已发布 | 定义远程协助、远程驾驶 |
| ISO/TS 17691 *Principles for human remote support of ADS* | ISO/TC 22/SC 39 | 2022 年 10 月立项；2026 年 7 月 CD 获准登记为 DIS | 超视距远程监控员和远程协助员的人类能力边界，以及工作交接、感知与执行、乘客管理等交互原则；**不含远程驾驶员**，限于低速自动驾驶 |
| 3GPP TS 22.186 §5.5 | 3GPP | Rel-16 起 | 远程驾驶的网络性能需求（见第 3 节） |
| BSI PAS 1884:2021 | BSI（英国） | 已发布 | 测试与试运行中**安全员**的职责、能力和培训；只覆盖视距内的远程操作，**明确不覆盖**超视距远程操作 |
| T/CTS 33—2025 | 中国交通运输协会（团体标准） | 已发布 | 把运行安全保障人员分为随车、现场、远程安全员三类，并规定能力要求与培训考核 |
| UNECE WP.1 远程驾驶决议 | 联合国道路交通安全全球论坛 | 起草中 | 2022 年恢复起草"远程驾驶员"定义；2024 年芬兰、德国、英国联合提交了无人车远程管理的安全考量文件 |


## 2. 系统架构

### 2.1 端到端组成

```mermaid
flowchart LR
    subgraph V["车端"]
        ADS["自动驾驶系统<br/>感知/规划/控制"]
        TRIG["协助请求触发器"]
        MRM["最小风险策略 MRM<br/>(本地兜底)"]
        TCU["通信单元<br/>多运营商/多链路"]
        ADS --> TRIG
        ADS --> MRM
        TRIG --> TCU
    end
    subgraph N["网络"]
        RAN["4G/5G 基站<br/>切片/QoS"]
        CORE["核心网 / 专线"]
        RAN --> CORE
    end
    subgraph C["远程运营中心 ROC"]
        GW["接入网关<br/>鉴权/会话管理"]
        Q["请求队列与派单"]
        CON["操作员控制台<br/>视频/3D场景/地图"]
        LOG["审计日志与数据回传"]
        GW --> Q --> CON
        CON --> LOG
    end
    TCU <--> RAN
    CORE <--> GW
    CON -. "建议/路径/批准" .-> GW
```

### 2.2 车端：触发条件与本地兜底

远程协助请求一般由车辆**主动发起**，而不是让操作员时刻盯着每辆车。常见的触发条件包括：

| 触发类型 | 示例 | 说明 |
| --- | --- | --- |
| 场景理解不确定 | 施工区临时改道、交警/工作人员手势、无法分类的障碍物 | 感知或预测置信度低于阈值 |
| 长时间无法推进 | 双排停车堵路、路口僵持 | 超时触发 |
| 规则冲突 | 需要越过实线、逆向借道才能绕行 | 车辆需要"许可"而不是"信息" |
| 基础设施异常 | 信号灯熄灭、路段临时封闭 | 2025 年 12 月 Waymo 旧金山停电事件即属此类（见第 5 节） |
| 硬件/系统告警 | 传感器脏污或失效、计算单元降级 | 往往与 MRM 同时触发 |
| 乘客发起 | 车内 SOS 按钮、语音求助 | 由客服或事件响应团队处理 |

**关键原则：车辆在等待远程回复期间必须自己保证安全。**Waymo 称其远程协助只提供"建议"，车载系统可以拒绝，并始终是"首要的实时决策者"。德国法规的要求也一样：技术监督只能评估、批准车辆**自己提出的**替代驾驶动作，或者停用自动驾驶功能。

因此，车端必须具备在**通信完全中断**时独立执行 [最小风险策略（MRM）](hmi.md) 的能力。理想的 MRM 是驶离行车道、靠边停车并开启双闪，而不是原地停车等待指令。2026 年武汉萝卜快跑集体停驶事件正暴露了这一点（见第 5 节和 [§2.8 典型事故与经验教训](incidents.md)）。

### 2.3 远程协助请求时序

```mermaid
sequenceDiagram
    autonumber
    participant AV as 自动驾驶车辆
    participant GW as ROC 接入网关
    participant Q as 派单队列
    participant OP as 远程协助员
    AV->>AV: 检测到无法处理的场景<br/>（如施工区改道）
    AV->>AV: 进入保守状态：减速/安全停车
    AV->>GW: 协助请求（场景快照、候选路径、传感器摘要）
    GW->>Q: 按优先级入队
    Note over AV,Q: 车辆可能在操作员响应前自行解决，<br/>此时请求自动撤销
    Q->>OP: 派单给空闲协助员
    OP->>GW: 拉取实时视频 / 3D 场景
    GW-->>OP: 视频流 + 车辆状态
    OP->>GW: 建议：确认路径 B 可行（借道绕行）
    GW->>AV: 下发建议
    AV->>AV: 车载系统校验建议安全性
    alt 校验通过
        AV->>AV: 自主执行绕行
        AV->>GW: 执行结果回报
    else 校验不通过 / 链路超时
        AV->>AV: 拒绝建议，保持最小风险状态
        AV->>GW: 再次请求或升级至事件响应团队
    end
    GW->>GW: 写入审计日志
```

请求在操作员看到之前就可能被车辆自己解决。Cruise 在 2023 年解释其"每 4–5 英里触发一次远程协助会话"的数据时就强调，许多会话在人介入前已由车辆自行化解；Waymo 2026 年向国会说明时也称"绝大多数"请求在协助员响应前就已由系统解决。

### 2.4 操作员控制台

控制台的核心任务是**在最短时间内重建态势感知（Situational Awareness）**。协助员是被"临时叫来"的，接单前对该车的情况一无所知。典型组成包括：

- **多路视频**：前视为主，辅以侧后视和车内画面；
- **车辆"所见"的可视化**：把感知结果（目标框、可行驶区域、规划轨迹）叠加在 3D 场景或鸟瞰图上。Zoox 的 TeleGuidance 团队就在开发一个实时 3D 界面，供远程操作员获取态势并向车队下发引导；
- **地图与上下文**：施工信息、历史同类请求、该路口的已知问题；
- **交互工具**：确认/拒绝、在地图上画路径、标注障碍物属性、与乘客和外部人员（交警、救援）语音通话；
- **远程驾驶专用**：方向盘、踏板、低时延视频、时延和链路质量指示（仅限远程驾驶场景）。

HMI 设计原则可参考 [人机交互系统（HMI）](hmi.md) 中关于安全员远程监控界面的部分。


## 3. 网络与时延预算

### 3.1 两类业务的网络需求截然不同

| 维度 | 远程协助 | 远程驾驶 |
| --- | --- | --- |
| 控制回路 | 开环（人给建议，车执行） | 闭环（人直接操控） |
| 时延敏感度 | 秒级可容忍，时延只影响"等多久" | 时延直接转化为车辆"盲开"的距离 |
| 上行带宽 | 场景快照 + 按需视频 | 多路连续高清视频 |
| 链路中断后果 | 车辆继续停在安全状态等待 | 必须立即触发车端紧急停车 |
| 冗余要求 | 建议多链路 | 法规通常强制冗余（如德国 StVFernLV） |

3GPP TS 22.186 为远程驾驶给出的性能需求是：车载终端与 V2X 应用服务器之间**端到端时延最大 5 ms、可靠性 99.999%、上行 25 Mbps、下行 1 Mbps**，支持最高 250 km/h 的绝对速度。这是面向未来 5G V2X 的设计目标，远比当前商用公网的实际表现严苛。今天的商业部署要么只做远程协助，要么在限速、限区域的条件下做远程驾驶。

### 3.2 时延预算

远程驾驶的"眼到手"回路时延，是以下各环节之和：

$$
T_{\text{loop}} = T_{\text{采集}} + T_{\text{编码}} + T_{\text{上行}} + T_{\text{解码显示}} + T_{\text{人反应}} + T_{\text{指令下行}} + T_{\text{执行}}
$$

| 环节 | 主要影响因素 | 工程手段 | 可核实的参考值 |
| --- | --- | --- | --- |
| 图像采集 | 曝光时间、帧率、ISP 处理 | 高帧率相机、低时延 ISP 模式 | — |
| 视频编码 | 编码器类型（H.264/H.265）、GOP 结构、B 帧 | 关闭 B 帧、低时延编码配置、硬件编码 | — |
| 上行传输 | 空口调度、基站负载、切换、核心网路由 | 5G 切片/QoS、多运营商链路聚合（bonding）、边缘接入 | 3GPP 远程驾驶目标：端到端 ≤ 5 ms |
| 解码与显示 | 抖动缓冲、显示器刷新 | 小抖动缓冲、高刷新率显示器 | — |
| 人类感知与反应 | 态势熟悉程度、任务复杂度 | 只用于远程驾驶；协助场景改为异步确认 | 参见 [HMI 接管时间分布](hmi.md) |
| 指令下行 | 下行调度、协议开销 | 小包、高优先级 QoS | 3GPP 下行 1 Mbps 需求 |
| 车辆执行 | 线控底盘响应 | 见 [线控底盘](../hardware/drive_by_wire.md) | — |
| **单向链路实测（远程协助）** | — | — | Waymo（2026-02）：美国本土运营中心中位单向时延约 **150 ms**，海外约 **250 ms** |
| **最坏情况（远程协助）** | — | — | Markey 参议员 2026 年调查：May Mobility 报告的最坏时延 **500 ms**，为七家企业中最长 |

!!! tip "时延换算成距离"
    回路时延 $T$ 期间，车辆以速度 $v$ 行驶的距离为 $d = v \cdot T$。以德国 StVFernLV 允许的普通道路远程驾驶上限 70 km/h（约 19.4 m/s）计算，$T = 300$ ms 时 $d \approx 5.8$ m，$T = 500$ ms 时 $d \approx 9.7$ m。这段距离内操作员看到的是"过去"的画面，这正是远程驾驶通常被限速、限区域的根本原因。

### 3.3 视频与链路工程

- **自适应码率**：根据链路实时带宽动态调整分辨率、帧率和码率，宁可降清晰度也不增加时延。DriveU.auto 的方案即基于动态视频编码与多蜂窝链路聚合，支持 4G/5G，并可纯软件部署。
- **多链路聚合与冗余**：同时使用多张不同运营商的 SIM 卡，按包级调度，降低单一运营商、单一基站故障的影响。
- **分级流**：远程协助只需按需拉流，平时仅上传低带宽的状态与感知摘要。远程驾驶才需要持续高清多路视频。
- **安全**：远程链路是高价值攻击面，需要双向认证、端到端加密、指令签名和防重放，并纳入 [汽车网络安全](cybersecurity.md) 的 TARA 分析。远程运营中心本身也是关键基础设施。


## 4. 人因与人车比

### 4.1 公开披露的人车比

人车比（一名远程人员对应的车辆数）决定了远程运营的成本结构，也反映了自动驾驶系统的成熟度。下表只收录有公开出处的数据：

| 运营方 | 时间 | 披露内容 | 来源 |
| --- | --- | --- | --- |
| **Cruise**（已停运） | 2023-11 | 每 15–20 辆无人车配约 1 名远程协助员；每 4–5 英里触发一次远程协助会话；远程协助在复杂城区平均占用 2–4% 的时间；协助员只提供寻路信息，不远程驾驶 | Cruise 向 CNBC 的声明 |
| **Waymo** | 2026-02 | 全球任意时刻约 **70 名**远程协助员在岗（含事件响应团队），对应约 **3,000 辆**车队，即约 1:43（按两数相除估算，Waymo 未直接给出比值）；四个中心分别位于亚利桑那、密歇根和菲律宾两座城市，约一半人员在美国 | Waymo 博客及致 Markey 参议员信 |
| **Fernride**（港口牵引车） | 2025 | 1 名远程操作员同时监控 4 辆自动驾驶牵引车，必要时介入 | FreightWaves 报道 |
| **Vay**（远程驾驶） | — | 远程驾驶本质上是 1:1；德国 StVFernLV 明确禁止一人同时远程驾驶多辆车 | 德国法规 |
| **中国**（监管下限） | 2023-12 | 完全自动驾驶出租车使用远程安全员时，**人车比不得低于 1:3** | 交通运输部《自动驾驶汽车运输安全服务指南（试行）》 |

!!! warning "人车比不是越高越好"
    Markey 参议员 2026 年 3 月的调查报告指出，Aurora、May Mobility、Motional、Nuro、Tesla、Waymo、Zoox **七家企业均未披露远程人员的介入频率**，各家对"多大时延构成安全风险"也各自设定阈值，缺乏统一标准。人车比只有和**请求频率、平均处理时长、排队等待时间**放在一起看才有意义。一名协助员可以服务 40 辆车的前提是这些车极少求助。一旦出现全城性的异常（如大面积停电），请求同时涌入，排队时间就会急剧拉长（见第 5 节）。

### 4.2 远程驾驶与远程协助的能力边界

各家对远程人员"能做什么"的划分差异很大：

| 企业 | 远程人员能否直接控制车辆（据 2026 年 Markey 调查及企业声明） |
| --- | --- |
| Waymo | 协助员不直接控制车辆；仅美国本土的事件响应团队在罕见情况下可以让停止的车辆以约 2 mph（3 km/h）前移一小段、驶离行车道，且截至 2026 年 2 月仅在培训中使用过 |
| Tesla | 唯一承认可以直接控制的企业：作为最后升级手段，在试点车队车速 ≤ 2 mph 时可临时接管，接管后车速不超过 10 mph |
| Aurora、Motional、Nuro、Zoox | 称不允许或无法直接远程控制 |

### 4.3 态势感知与工作负荷

远程人员面临的人因问题与车内安全员不同：

- **"冷启动"问题**：协助员在接单前对场景一无所知，需要在数秒内理解车辆位置、周围交通参与者和车辆的意图。界面应优先展示"车辆为什么停下"和"车辆打算怎么做"。
- **缺少体感与声音**：远程人员感受不到加速度、路面振动和环境声音，对速度和距离的判断更差。远程驾驶通常需要额外的速度和距离提示。
- **警觉性下降（vigilance decrement）**：长时间低事件率的监控任务会导致注意力下降；请求激增时又会过载。排班、轮岗和派单算法都需要考虑工作负荷。
- **自动化偏差**：当车辆提出候选方案时，协助员容易"一键确认"。高风险类别的请求（如越线、逆行）应强制二次确认或要求更高权限。
- **资质与背景审查**：Waymo 称其所有协助员需持有并保持有效驾照，并接受驾驶记录审查、犯罪背景调查、入职及持续药检，以及色盲和空间识别能力评估。Markey 的报告则质疑菲律宾员工持当地驾照能否替代美国驾照。

### 4.4 海外远程运营的争议

2026 年 2 月 Waymo 证实约一半远程协助员位于菲律宾后，美国国会议员要求美国交通部和 NHTSA 调查，理由包括国家安全、数据安全和对美国交通规则的熟悉程度。英国法律委员会 2023 年的远程驾驶咨询意见也建议，在缺乏跨境执法手段的情况下**禁止从海外远程驾驶**。中国对车辆数据出境和地理信息安全另有严格规定（见 [政策与法律法规](regulation.md)）。


## 5. 失效模式：当远程链路成为全车队单点

远程运营让一个人能"照看"多辆车，也让一个故障能同时影响整个车队。下面两起事件分别代表**请求过载**和**链路或云端失效**两种模式：

| 维度 | Waymo 旧金山停电（2025-12-20） | 萝卜快跑武汉集体停驶（2026-03-31） |
| --- | --- | --- |
| 诱因 | PG&E 变电站火灾导致旧金山约三分之一用户停电，大量信号灯熄灭 | 警方通报"初步判断为系统故障"，外界推测为云端通信链路中断，官方调查结论截至本文未公布 |
| 失效机理 | 车辆按设计把熄灭的信号灯当作全向停车路口处理，但在部分路口会请求远程协助做"确认检查"；确认请求集中激增造成**排队积压**，车辆在路口长时间停滞 | 大量车辆在二环线、长江大桥等主干道上**同时原地停车**，部分乘客被困车内，SOS 未能接通 |
| 影响 | 多处路口拥堵；Waymo 当晚暂停旧金山服务，次日下午恢复 | 数小时交通拥堵，无人员伤亡 |
| 后续 | Waymo 发布全车队软件更新，让车辆获得停电情境信息、更果断地通过熄灭路口，并修订应急预案；加州公用事业委员会（CPUC）启动审查 | 见 [§2.8 典型事故与经验教训](incidents.md) 及 [Apollo 运营体系](../casestudy/apollo_operations.md) |

Waymo 称当天其车辆共处理了超过 7,000 个熄灭的信号灯。可见单车逻辑本身并没有失效，失效的是**远程协助容量与车辆对远程确认的依赖程度**之间的匹配。

```mermaid
flowchart TD
    E["全局性事件<br/>停电 / 网络中断 / 云端故障"] --> A{"车辆能否联系上 ROC?"}
    A -- "能" --> B["大量车辆同时请求协助"]
    B --> C{"协助员容量够吗?"}
    C -- "够" --> OK["正常处理"]
    C -- "不够" --> D["排队积压<br/>车辆停滞等待"]
    A -- "不能" --> F{"车端默认行为"}
    F -- "原地停车等待指令" --> G["大面积道路阻塞<br/>(武汉 2026-03 模式)"]
    F -- "自主 MRM：驶离行车道并靠边" --> H["影响可控"]
    D --> I["改进：降低对远程确认的依赖<br/>为全局事件预置车端策略"]
    G --> J["改进：车端通信降级自治<br/>超时自动执行 MRM"]
```

**设计要点：**

1. **容量规划要按峰值而非均值**：协助员数量应按"全城性事件下的同时请求数"做压力测试，而不是按日常平均请求率配置。
2. **车端应对全局事件的预案**：停电、断网等可预见的全局事件，应在车端预置专门的处理策略，而不是每辆车分别求助。
3. **通信丢失时的默认行为**：失联超时后自动执行 MRM，驶离行车道后再停车；高架、桥梁、隧道等无法靠边的路段需要专门策略。
4. **乘客自救通道**：远程链路中断时，车内求助应有不依赖同一条链路的备份通道，例如独立的蜂窝语音或本地应急指引。
5. **与应急部门的接口**：加州 2026 年新规要求运营方在 30 秒内响应急救人员的呼叫，并在收到紧急地理围栏指令后 2 分钟内让车辆驶离指定区域（见第 6 节）。这类要求实际上是对远程运营中心响应能力的硬性约束。


## 6. 监管要求

| 法域 | 法规 | 远程相关要求（已核实部分） |
| --- | --- | --- |
| **美国加州** | DMV 自动驾驶新规（2026-04-28 通过，部分条款分阶段生效） | 为"远程驾驶员"和"远程协助员"分别规定资质与培训要求：远程驾驶员需单独申领许可，远程协助员需持有效驾照；运营方须在 30 秒内通过双向通信响应急救人员呼叫；收到地方应急官员的紧急地理围栏指令后 2 分钟内让车队驶离；警方可自 2026-07-01 起向运营方开具"自动驾驶违规通知" |
| **美国联邦** | 尚无专门规定 | Markey 参议员于 2026-03-31 发布调查报告，要求 NHTSA 调查远程协助做法，并表示正在起草立法 |
| **德国** | 《道路交通法》StVG §1f + AFGBV | L4 车辆须有**技术监督（Technische Aufsicht）**：评估并批准车辆提出的替代驾驶动作，按系统提示停用自动驾驶功能，评估车辆功能状态信号，车辆进入风险最小状态时立即联系乘客。技术监督须具备相应资质（AFGBV §14） |
| **德国** | 《远程驾驶条例》StVFernLV（2025-07-16 颁布，**2025-12-01 生效，有效期至 2030-11-30**） | 允许在批准区域内对 M 类、N 类车辆远程驾驶；远程驾驶员即法律意义上的驾驶员，须年满 21 岁、持对应驾照满 3 年、受雇于车辆持有人并接受车辆专项培训；**一人只能控制一辆车**；控制部件和数据链路须冗余，断链时车辆须自动安全停车并开启双闪；普通道路限速 70 km/h、高速 80 km/h；运营区域需审批，每辆车需单独取得 KBA 运行许可 |
| **英国** | 《自动驾驶汽车法》（Automated Vehicles Act 2024） | 第 12–13 条授权建立"无用户负责"（No-User-in-Charge, NUIC）运营者许可制度，由持证 NUIC 运营者对无驾驶员车辆实施监督；第 53 条规定在既无驾驶员也无持证监督的情况下使用车辆属违法。**远程驾驶不在该法范围内**。法律委员会 2023-02-20 的咨询意见建议：短期内禁止超视距远程驾驶（可通过安全案例申请特别许可），长期建立远程驾驶运营实体（ERDO）许可制度，并禁止从海外远程驾驶 |
| **中国（国家）** | 交通运输部《自动驾驶汽车运输安全服务指南（试行）》（2023-12） | 有条件和高度自动驾驶出租车须随车配 1 名安全员；完全自动驾驶出租车经设区市政府同意、在指定区域运营时可使用远程安全员，**人车比不得低于 1:3**；安全员须具备紧急情况下接管车辆的能力 |
| **中国（北京）** | 《北京市自动驾驶汽车条例》（2025-04-01 施行） | 使用"安全员""平台安全监控人员"两类角色：开展道路应用试点须按规定配备安全员和平台安全监控人员（第 37 条）；发生事故时，安全员或平台安全监控人员须采取安全处置措施并报告交管部门（第 31 条）；未按规定配备的须承担法律责任（第 46 条） |
| **中国（武汉）** | 《武汉市智能网联汽车发展促进条例》（2025-03-01 施行） | 共七章四十八条，约四分之一篇幅为安全保障内容 |
| **中国（深圳）** | 《深圳经济特区智能网联汽车管理条例》（2022-08-01 施行，2026 年修正） | 完全自动驾驶车辆在无驾驶人期间发生交通违法的，由车辆所有人或管理人承担 |

更完整的各国自动驾驶监管框架见 [§2.10 政策与法律法规](regulation.md)。

!!! info "监管趋势"
    各法域虽然路径不同，但正在收敛到几条共识：（1）**区分远程协助与远程驾驶**，后者按驾驶员管理；（2）**对远程人员设资质与培训门槛**；（3）**限制一人多车的远程驾驶**；（4）**要求断链后车辆能自主进入安全状态**；（5）**对海外远程运营持审慎态度**。人车比和请求频率的强制披露尚未成为主流要求，但已有立法动议。


## 7. 主要企业与产品

| 企业 | 定位 | 已核实的要点 |
| --- | --- | --- |
| **Ottopia**（以色列） | 远程运营软件平台 | 推出高级远程运营（ATO）平台，同时支持直接与间接远程控制；与 DENSO 合作；为 Serve Robotics 的配送机器人车队提供远程协助与控制软件 |
| **DriveU.auto**（以色列） | 远程运营连接平台 | 基于母公司 LiveU 的技术，采用动态视频编码与多蜂窝链路聚合，支持 4G/5G，可纯软件部署；EasyMile 无人小巴、Coco 配送机器人等曾集成其平台；DENSO 曾验证其平台 |
| **Vay**（德国） | 远程驾驶（Teledriving）出行服务 | 远程驾驶员把车开到用户面前，由用户自己驾驶，用完后再由远程驾驶员开走；2024 年初在拉斯维加斯开始商业运营，据报道 2026 年车队从约 100 辆增至约 175 辆；在汉堡 Bergedorf 区以特别许可开展远程驾驶汽车共享 |
| **Fernride**（德国） | 港口/物流场站的远程运营加自动驾驶牵引车 | 2025 年成为首家按欧盟机械指令（2006/42/EC）获得 TÜV SÜD 自动驾驶牵引车认证的企业，并获爱沙尼亚交通管理局批准；2025 年 7 月起在塔林附近的 HHLA TK Estonia 码头向无安全员运营过渡；车辆为加装 Fernride 套件的 Terberg 牵引车 |
| **Zoox**（Amazon） | Robotaxi 自研远程引导 | TeleGuidance 团队负责车载规划集成、网络基础设施和远程操作员 3D 界面，让车辆把人类的情境引导融入运动规划 |

!!! note "两条商业路线"
    - **"远程驾驶作为产品"**（Vay、Fernride 早期）：今天就能落地，不依赖成熟的 L4 能力，但人车比天然是 1:1，规模经济有限，且受限于网络质量和法规限速。
    - **"远程协助作为 L4 的安全网"**（Waymo、萝卜快跑等）：人车比可达数十比一，但前提是车辆本身已高度成熟；远程协助是长尾场景的兜底，而非日常运营的依赖。

    两条路线正在合流：Fernride 从 1:1 远程驾驶走向 1:4 远程监控下的自动驾驶，L4 运营方则在研究有限的远程挪车能力。


## 8. 工程实践清单

- [ ] 车端在**完全失联**时能否独立完成 MRM（驶离行车道 → 靠边 → 双闪 → 解锁/求助）？
- [ ] 协助请求是否有**超时 → 自动降级**路径？车辆会不会无限期原地等待？
- [ ] 协助员容量是否按**全城性事件峰值**做过压力测试？
- [ ] 远程建议是否经过车载系统的**独立安全校验**后才执行？
- [ ] 越线、逆行、闯红灯放行等高风险指令是否需要**更高权限或二次确认**？
- [ ] 远程链路是否**多运营商冗余**，并做过端到端加密、认证和防重放？
- [ ] 每一次远程介入是否都有**完整审计日志**（视频、指令、操作员身份、时间戳），能否用于事故复盘和监管报告？
- [ ] 乘客 SOS 是否有**独立于主链路**的备份通道？
- [ ] 是否满足当地对**远程人员资质、人车比、响应时限**的要求？


## 延伸阅读

- [§2.8 典型事故与经验教训](incidents.md)：Cruise 2023 远程处置不当、萝卜快跑武汉集体停驶；
- [人机交互系统（HMI）](hmi.md)：接管请求、最小风险条件与安全员监控界面；
- [V2X 通信与路侧架构](v2x_comm_rsu.md)：通信时延预算的拆解方法；
- [汽车网络安全](cybersecurity.md)：远程链路的威胁分析与防护；
- [Robotaxi：自动驾驶商业化的主战场](../casestudy/robotaxi.md)：远程运营中心在 Robotaxi 运营中的角色；
- [Apollo 运营体系](../casestudy/apollo_operations.md)：萝卜快跑的远程协助体系（RAS）。


## 参考资料

1. SAE International. *J3016: Taxonomy and Definitions for Terms Related to Driving Automation Systems for On-Road Motor Vehicles*, 2021. [https://www.sae.org/standards/content/j3016_202104/](https://www.sae.org/standards/content/j3016_202104/)
2. ISO. *ISO/TS 17691 Road vehicles — Principles for human remote support of automated driving systems*（制定中）. [https://www.iso.org/standard/85037.html](https://www.iso.org/standard/85037.html)
3. 3GPP. *TS 22.186 Enhancement of 3GPP support for V2X scenarios*, §5.5 Requirements to support Remote Driving. [https://www.itecspec.com/3gpp/22.186/s/5.5](https://www.itecspec.com/3gpp/22.186/s/5.5)
4. BSI. *PAS 1884:2021 Safety operators in automated vehicle testing and trialling – Guide*. [https://bsigroup.com/fr-FR/CAV/pas-1884](https://bsigroup.com/fr-FR/CAV/pas-1884)
5. Shi E. et al. *Towards a Joint Understanding of Remote Operation for Vehicles in Public Road Traffic*. arXiv:2606.11336, 2026. [https://arxiv.org/abs/2606.11336](https://arxiv.org/abs/2606.11336)
6. Waymo. *Advice, not control: the role of Remote Assistance*, 2026-02-17. [https://blog.waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance](https://blog.waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance)
7. CNBC. *Cruise confirms robotaxis rely on human assistance every 4 to 5 miles*, 2023-11-06. [https://www.cnbc.com/2023/11/06/cruise-confirms-robotaxis-rely-on-human-assistance-every-4-to-5-miles.html](https://www.cnbc.com/2023/11/06/cruise-confirms-robotaxis-rely-on-human-assistance-every-4-to-5-miles.html)
8. Office of Sen. Edward J. Markey. *Markey Investigation into Autonomous Vehicle Companies' Use of Remote Assistance Operators Reveals Serious Safety Gaps, Lack of Transparency*, 2026-03-31. [https://www.markey.senate.gov/news/press-releases/markey-investigation-into-autonomous-vehicle-companies-use-of-remote-assistance-operators-reveals-serious-safety-gaps-lack-of-transparency](https://www.markey.senate.gov/news/press-releases/markey-investigation-into-autonomous-vehicle-companies-use-of-remote-assistance-operators-reveals-serious-safety-gaps-lack-of-transparency)
9. TechCrunch. *Robotaxi companies refuse to say how often their AVs need remote help*, 2026-03-31. [https://techcrunch.com/2026/03/31/robotaxi-companies-refuse-to-say-how-often-their-avs-need-remote-help/](https://techcrunch.com/2026/03/31/robotaxi-companies-refuse-to-say-how-often-their-avs-need-remote-help/)
10. Engadget. *A San Francisco power outage left Waymo's self-driving cars stranded at intersections*, 2025-12. [https://engadget.com/transportation/a-san-francisco-power-outage-left-waymos-self-driving-cars-stranded-at-intersections-172316970.html](https://engadget.com/transportation/a-san-francisco-power-outage-left-waymos-self-driving-cars-stranded-at-intersections-172316970.html)
11. Bloomberg Law. *Waymo to Update Software Across Fleet After Major Power Failure*, 2025-12. [https://news.bloomberglaw.com/tech-and-telecom-law/waymo-to-update-software-across-fleet-after-major-power-failure](https://news.bloomberglaw.com/tech-and-telecom-law/waymo-to-update-software-across-fleet-after-major-power-failure)
12. 澎湃新闻. 武汉多辆萝卜快跑停在路中，警方通报, 2026-04-01. [https://www.thepaper.cn/newsDetail_forward_32869860](https://www.thepaper.cn/newsDetail_forward_32869860)
13. California DMV. *New Autonomous Vehicle Regulations Strengthen Oversight and Enforcement, Authorize Trucks and Transit*, 2026-04. [https://www.dmv.ca.gov/portal/?p=321530](https://www.dmv.ca.gov/portal/?p=321530)
14. Sidley Austin. *California Finalizes a New Regulatory Regime for Testing and Deploying Autonomous Vehicles*, 2026-05-08. [https://environmentalhealthsafetybrief.sidley.com/2026/05/08/california-finalizes-a-new-regulatory-regime-for-testing-and-deploying-autonomous-vehicles/](https://environmentalhealthsafetybrief.sidley.com/2026/05/08/california-finalizes-a-new-regulatory-regime-for-testing-and-deploying-autonomous-vehicles/)
15. Straßenverkehrsgesetz (StVG) §1f Pflichten der Beteiligten beim Betrieb von Kraftfahrzeugen mit autonomer Fahrfunktion. [https://www.buzer.de/1f_StVG.htm](https://www.buzer.de/1f_StVG.htm)
16. AFGBV §14 Anforderungen an die Technische Aufsicht. [https://lxgesetze.de/afgbv/14](https://lxgesetze.de/afgbv/14)
17. auto motor und sport. *Tele-Fahrer erlaubt: Jetzt dürfen Pkw, Lkw und Busse per Fernsteuerung fahren*（StVFernLV 解读）. [https://www.auto-motor-und-sport.de/verkehr/tele-fahrer-erlaubt-jetzt-duerfen-pkw-lkw-und-busse-per-fernsteuerung-fahren/](https://www.auto-motor-und-sport.de/verkehr/tele-fahrer-erlaubt-jetzt-duerfen-pkw-lkw-und-busse-per-fernsteuerung-fahren/)
18. StVFernLV §10 Anforderungen an die fernlenkende Person. [https://lxgesetze.de/stvfernlv/10](https://lxgesetze.de/stvfernlv/10)
19. UK Parliament. *Automated Vehicles Act 2024*. [https://www.legislation.gov.uk/ukpga/2024/10/contents](https://www.legislation.gov.uk/ukpga/2024/10/contents)
20. Law Commission. *Remote driving*（advice to government, 2023-02-20）. [https://lawcom.gov.uk/project/remote-driving/](https://lawcom.gov.uk/project/remote-driving/)
21. 交通运输部办公厅.《自动驾驶汽车运输安全服务指南（试行）》, 2023-12（IT之家全文转载）. [https://www.ithome.com/0/737/067.htm](https://www.ithome.com/0/737/067.htm)
22. 《北京市自动驾驶汽车条例》全文（京报网）, 2025-01-04. [https://news.bjd.com.cn/2025/01/04/11024852.shtml](https://news.bjd.com.cn/2025/01/04/11024852.shtml)
23. 第一财经.《武汉市智能网联汽车发展促进条例》获批. [https://www.yicai.com/news/102422535.html](https://www.yicai.com/news/102422535.html)
24. 深圳市人民政府.《深圳经济特区智能网联汽车管理条例》, 2022. [https://www.sz.gov.cn/zfgb/2022/gb1250/content/post_9967816.html](https://www.sz.gov.cn/zfgb/2022/gb1250/content/post_9967816.html)
25. CLEPA. *UNECE adopted resolution on the deployment of automated vehicles in road traffic*（WP.1 远程驾驶决议进展）. [https://www.clepa.eu/?p=15549](https://www.clepa.eu/?p=15549)
26. DriveU.auto. *Teleoperation Connectivity Platform*. [https://driveu.auto/teleoperation/teleoperation-connectivity-platform/](https://driveu.auto/teleoperation/teleoperation-connectivity-platform/)
27. OEM Off-Highway. *Ottopia Announces Collaboration with DENSO*. [https://www.oemoffhighway.com/electronics/smart-systems/automated-systems/news/21072969/ottopia-announces-collaboration-with-denso](https://www.oemoffhighway.com/electronics/smart-systems/automated-systems/news/21072969/ottopia-announces-collaboration-with-denso)
28. Popular Science. *What is teledriving? Remotely operated cars offer an alternative to 'driverless' taxis in Las Vegas*. [https://www.popsci.com/technology/what-is-teledriving/](https://www.popsci.com/technology/what-is-teledriving/)
29. Hoodline. *Remote drivers invade downtown as Vay supercharges Vegas fleet*, 2026-04. [https://hoodline.com/2026/04/remote-drivers-invade-downtown-as-vay-supercharges-vegas-fleet/](https://hoodline.com/2026/04/remote-drivers-invade-downtown-as-vay-supercharges-vegas-fleet/)
30. FreightWaves. *Fernride launches first driverless terminal tractor operations in Europe*, 2025. [https://www.freightwaves.com/news/fernride-launches-first-driverless-terminal-tractor-operations-in-europe](https://www.freightwaves.com/news/fernride-launches-first-driverless-terminal-tractor-operations-in-europe)
31. tech.eu. *FERNRIDE becomes first in Europe to earn TÜV SÜD certification for autonomous terminal trucking*, 2025-07-10. [https://tech.eu/2025/07/10/certified-safe-proven-real-fernride-becomes-first-to-achieve-tuv-sud-approval-for-autonomous-terminal-tractors/](https://tech.eu/2025/07/10/certified-safe-proven-real-fernride-becomes-first-to-achieve-tuv-sud-approval-for-autonomous-terminal-tractors/)
