# 其他代表性企业：Mobileye、Wayve、Zoox、小马智行与文远知行

除 Waymo、特斯拉和百度之外，还有一批企业代表着截然不同的自动驾驶路线：Mobileye 的"规则化安全 + 冗余传感"、Wayve 的"纯端到端具身智能"、Zoox 的"专用车 + 直营"，以及小马智行、文远知行的"中国技术 + 全球出海"。

本节按"定位 → 技术路线 → 2025–2026 关键进展"梳理这五家公司，最后用一张对比表收束，并简要介绍 Motional、May Mobility、Aurora 三家值得关注的美国公司。小马智行与文远知行的基本信息已在[中国自动驾驶企业](chinese_players.md)与 [Robotaxi](robotaxi.md) 中介绍，本节只补充其技术与商业模式细节，不再重复。

!!! note "数据口径"
    本页数字均来自公司公告、财报或主流媒体报道，并标注时间。除特别说明外，信息截至 2026 年 10 月。公司自报的成本降幅、单位经济性等数字未经第三方审计，引用时应注意。

---

## 1. 五种路线一览

五家公司的差异首先体现在"卖什么"和"怎么做"两个维度上：

```mermaid
flowchart LR
    subgraph 卖给车企["卖给车企（Tier 1 / 软件授权）"]
        M["Mobileye<br/>芯片 + 系统方案<br/>RSS / REM / True Redundancy"]
        W["Wayve<br/>端到端 AI Driver 软件<br/>硬件无关"]
    end
    subgraph 自营车队["自营或合营 Robotaxi 车队"]
        Z["Zoox<br/>专用无方向盘车<br/>亚马逊直营"]
        P["小马智行<br/>自研系统 + 主机厂造车<br/>直营 + 平台合作"]
        R["文远知行<br/>多产品线 L4<br/>Uber / Grab 平台分发"]
    end
    M -- "Drive 方案用于" --> V["MOIA ID. Buzz AD<br/>Lyft / Marubeni"]
    W -- "与 Uber 合作" --> U["伦敦 Robotaxi 试点"]
    P -- "与 Uber 合作" --> U2["欧洲、中东"]
    R -- "与 Uber 合作" --> U3["阿布扎比、迪拜<br/>马德里、苏黎世"]
```

| 公司 | 起家 | 核心主张 | 主要收入来源（截至 2026 年） |
| --- | --- | --- | --- |
| Mobileye | 以色列，1999 年；英特尔控股 | 可验证的安全（RSS）+ 双通道冗余感知 | EyeQ 芯片与 ADAS 系统，占绝大部分 |
| Wayve | 英国伦敦，2017 年 | AV2.0：一个端到端模型学会驾驶，可迁移到任意车型 | 尚处商业化早期（车企授权 + Robotaxi 合作） |
| Zoox | 美国，2014 年；2020 年被亚马逊收购 | 为无人驾驶从零设计车辆 | 2026 年 8 月起在拉斯维加斯收费 |
| 小马智行 | 中国，2016 年 | 多传感器融合 L4 + 低成本量产 | Robotaxi、Robotruck、技术授权 |
| 文远知行 | 中国，2017 年 | 一套 L4 平台覆盖多种车型与场景 | Robotaxi、Robobus、Robosweeper、L2 方案 |

---

## 2. Mobileye：从 ADAS 霸主到 L4 方案商

### 2.1 定位

Mobileye 是全球出货量最大的 ADAS 视觉芯片供应商，2017 年被英特尔收购，2022 年重新在纳斯达克上市（MBLY），英特尔仍为控股股东。它的产品按自动化程度分层：

| 产品 | 等级 | 内容 | 状态（截至 2026 年 10 月） |
| --- | --- | --- | --- |
| Surround ADAS | L2 | 单颗 EyeQ6H 驱动的全向 ADAS | 2026 年 1 月获一家美国前十车企定点（约 900 万套） |
| SuperVision | L2+（脱手、需监督） | 11 摄像头 + 雷达，基于 EyeQ6H 的 SV62 域控 | 早期客户为极氪、Polestar 等中国品牌；大众集团（保时捷牵头）车型 2026 年底投产、2027 年爬坡 |
| Chauffeur | L3（脱眼） | SuperVision 基础上增加激光雷达与成像雷达 | 由奥迪牵头，计划 2027 年量产 |
| Drive | L4（无人） | 完整无人驾驶系统 + 远程运营工具 | 用于 MOIA ID. Buzz AD 等 Robotaxi 项目，测试中 |

### 2.2 技术支柱

**RSS（Responsibility-Sensitive Safety，责任敏感安全）**：2017 年提出的形式化安全模型，把"什么是安全距离、什么情况下谁负责"写成数学规则，用作规划模块之上的安全约束层。其公式与原理见[安全](../system/safety.md)一节。

**REM（Road Experience Management）**：利用量产车摄像头众包采集车道线、路标等语义信息，在云端聚合成轻量级地图（Mobileye 称为 Roadbook），代替昂贵的测绘车高精地图。相关原理见[高精地图](../system/hdmap.md)与[轻量化地图与定位](../system/hdmap_localization_lightweight.md)。

**True Redundancy（真冗余）**：不是把摄像头、激光雷达、雷达的数据早期融合成一个结果，而是让**纯视觉**与**雷达 + 激光雷达**两个子系统各自独立完成全部感知，再在决策层交叉验证。理论依据是两个独立通道的失效概率相乘，可把整体失效率压到单通道难以达到的水平。

!!! tip "与端到端路线的对照"
    Mobileye 刻意保留"可解释的中间层"——RSS 规则、独立感知通道、语义地图——便于向监管和车企证明安全性。其代价是系统更复杂、对新场景的泛化依赖人工设计。Wayve 走的是另一个极端（见第 3 节）。

### 2.3 EyeQ 芯片路线

EyeQ5H、EyeQ6H、EyeQ Ultra 的算力与功耗参数见[计算芯片](../hardware/compute_chips.md)。此后的进展：

- **EyeQ6H**：2024 年底量产，是 SuperVision 和新一代 Surround ADAS 的核心；按公司口径，基于 EyeQ6H 的 Surround ADAS 预计累计交付超过 1 900 万套。
- **EyeQ7 High**：2025 年 10 月，Mobileye 在三季度财报会上宣布首批样片回片且测试顺利；公司计划 2027 年用于"脱眼"（eyes-off）系统量产，更远期的"脱脑"（minds-off）目标则在 2029 年之后，由 EyeQ7 与仍在设计中的 EyeQ8 承担。

### 2.4 Robotaxi：MOIA ID. Buzz AD

大众集团旗下出行公司 MOIA 把 Mobileye Drive 集成进 **ID. Buzz AD**，整车配备 27 个传感器（13 个摄像头、9 个激光雷达、5 个雷达）。

- **汉堡**：2026 年 7 月起在 ALIKE 项目框架下邀请预注册市民免费试乘，车内仍有安全员；
- **洛杉矶**：MOIA 与 Uber 宣布计划在洛杉矶推出 ID. Buzz Robotaxi，截至 2026 年 10 月未见全无人商业运营的报道；
- **Lyft 渠道**：2025 年 Mobileye、Lyft 与丸红（Marubeni，负责持有车队）宣布最早于 2026 年在达拉斯上线 Mobileye 驱动的 Robotaxi。

### 2.5 2025–2026 关键动态

| 时间 | 事件 |
| --- | --- |
| 2025-10 | EyeQ7 High 首批样片回片 |
| 2026-01 | CES 2026 宣布以约 9 亿美元收购创始人 Shashua 创办的人形机器人公司 Mentee Robotics；获美国车企 EyeQ6H 大单 |
| 2026-07 | 二季度营收 5.08 亿美元，与上年同期基本持平；全年营收指引上调至 19.7–20.2 亿美元 |
| 2026-07 | 创始人 Amnon Shashua 宣布将在继任者到任后卸任 CEO，董事会邀请其届时出任董事长 |
| 2026-07 | MOIA 汉堡公众试乘启动 |

!!! warning "商业化的不确定性"
    SuperVision 曾高度依赖少数中国客户，部分客户转向自研或英伟达平台后，Mobileye 的高阶业务一度承压。大众集团项目能否按期在 2026 年底至 2027 年放量，是检验其 L2+/L3 路线的关键。

---

## 3. Wayve：端到端具身智能的代表

### 3.1 定位与 AV2.0

Wayve 由 Alex Kendall 于 2017 年在伦敦创立，提出 **AV2.0** 概念：不依赖高精地图和手写规则，用一个从数据中学习的端到端神经网络直接把传感器输入映射为驾驶行为，并强调同一个模型能**跨城市、跨车型泛化**。这让它的商业模式变成"卖软件"——AI Driver 可以部署在车企选定的传感器与芯片上。端到端方法本身见[端到端自动驾驶](../algorithm/end_to_end.md)。

### 3.2 三条技术线

| 方向 | 代表成果 | 作用 |
| --- | --- | --- |
| 驾驶基础模型 | Wayve AI Driver | 车端端到端驾驶策略 |
| 视觉-语言-动作 | LINGO-1（2023，开环解说）→ LINGO-2（2024 年 4 月，首个在公开道路测试的 VLA 模型） | 用自然语言解释决策、接受语言指令，提升可解释性 |
| 生成式世界模型 | GAIA-1（2023，约 90 亿参数）→ GAIA-2（2025）→ GAIA-3（2025 年 12 月，150 亿参数） | 合成训练数据，并从"生成"转向可重复的评测与验证 |

GAIA 系列的技术细节见[世界模型](../algorithm/world_models.md)；LINGO 与 VLA 方法见[视觉-语言-动作模型](../vlm/vla.md)。

硬件方面，Wayve 于 2025 年 9 月宣布第三代（Gen 3）车辆平台将基于 NVIDIA DRIVE AGX Thor，目标是城市道路与高速上的 L3/L4 "脱眼"驾驶。

### 3.3 商业化进展

- **日产 ProPILOT**：2025 年 4 月，日产宣布下一代 ProPILOT 将结合 Wayve AI Driver、自研 Ground Truth Perception 与新一代激光雷达，计划在 2027 财年（截至 2028 年 3 月）于日本部分量产车型上推出；2025 年 9 月起在东京用 Ariya 原型车（11 摄像头、5 雷达、1 激光雷达）公开演示。这是端到端软件进入主机厂量产 ADAS 的标志性合作。
- **Uber 伦敦试点**：2026 年 9 月 3 日，Uber 在伦敦上线由 Wayve 驱动的福特 Mustang Mach-E，首批不到 20 辆，车上有持证安全员监督；用户叫 UberX、Comfort 或 Electric 时可能被派到，无额外费用。伦敦全无人运营仍待监管放行。
- **融资**：2024 年 5 月完成软银领投的 10.5 亿美元 C 轮（英伟达、微软参投）；2026 年 2 月完成 12 亿美元 D 轮，投后估值 86 亿美元，由 Eclipse、Balderton 与软银愿景基金二期领投，英伟达、微软、Uber、梅赛德斯-奔驰、日产、Stellantis 参投；计入 Uber 按里程碑追加的 3 亿美元，本轮总额可达 15 亿美元。

!!! note "Wayve 路线的看点"
    Wayve 的核心赌注是"泛化"：同一模型能否在伦敦、东京、美国道路上都达到可量产水平，并跨传感器配置迁移。日产量产项目（2027 财年）与伦敦去安全员节点，是检验这一主张的两个硬指标。

---

## 4. Zoox：专用车 + 直营的重资产路线

### 4.1 定位

Zoox 2014 年创立，2020 年被亚马逊收购。与改装量产车的 Waymo 不同，Zoox 从一开始就为无人驾驶**设计整车**：无方向盘、无踏板，双向行驶，四座对坐的"车厢式"布局，传感器布置在车身四角以获得 360° 视野。2025 年 6 月，其位于加州海沃德（Hayward）的约 2 万平方米工厂投产，设计年产能约 1 万辆。

### 4.2 监管路径：从自我认证到联邦豁免

无方向盘车辆无法满足多项以"驾驶员"为前提的联邦机动车安全标准（FMVSS），这是专用车路线最大的监管门槛：

```mermaid
timeline
    title Zoox 专用车的联邦监管路径
    2022-07 : Zoox 宣布自我认证合规
    2023-03 : NHTSA 立案调查其自我认证（AQ23001）
    2025-08 : NHTSA 依扩展后的 AVEP 授予演示豁免<br/>首个美国制造车辆获此豁免，调查结案
    2026-07 : NHTSA 授予首个专用 Robotaxi 商业豁免<br/>每年最多 2,500 辆，有效期两年
```

2026 年 7 月 30 日的商业豁免涉及 8 项 FMVSS 的部分条款，附带条件包括：额外上报事故及"不当停车"事件、远程操作员必须位于美国境内、公开运营区域地图。收费运营仍需各州和地方批准。

### 4.3 运营进展

| 城市 | 进展 |
| --- | --- |
| 拉斯维加斯 | 2025 年 9 月向公众开放免费乘车；2026 年 8 月 10 日起在拉斯维加斯大道与市中心**收费**，定价接近网约车"舒适型"档位，并开通哈里·里德国际机场接送 |
| 旧金山 | 2025 年 11 月通过 Explorers 计划向候补名单用户开放免费乘车（SoMa、Mission 等区域），2026 年扩大服务区；收费需加州 CPUC 与 DMV 无人驾驶部署许可，截至 2026 年 10 月尚未获批 |
| 奥斯汀、迈阿密 | 已公布的后续目标城市 |

### 4.4 召回记录

专用车路线并未让 Zoox 免于软件缺陷。2025–2026 年间它已提交四次软件召回：

| 时间 | 涉及车辆 | 原因 |
| --- | --- | --- |
| 2025-03 | 258 辆 | 意外急刹 |
| 2025-05 | 270 辆 | 2025 年 4 月拉斯维加斯碰撞后发现对他车运动预测不准 |
| 2025-12 | 332 辆 | 路口附近越过中线或占用人行横道 |
| 2026-07 | 105 辆 | 驶入火灾现场浓烟区域（见[事故案例](../system/incidents.md)） |

---

## 5. 小马智行：深入技术与商业模式

基本信息、城市与出海布局见[中国自动驾驶企业](chinese_players.md)。这里补充三个方面。

### 5.1 第七代系统：把成本做下来

2025 年 4 月上海车展发布的第七代 Robotaxi 有三款车型（与北汽、广汽、丰田合作），按公司口径：

- 自动驾驶套件（ADK）物料成本较上一代**下降 70%**，其中自动驾驶计算单元成本下降 80%，固态激光雷达成本下降 68%；
- 全部采用车规级零部件；
- 传感器配置为 9 个激光雷达、14 个摄像头、4 个毫米波雷达，另有麦克风、涉水和碰撞传感器。

截至 2026 年 6 月 30 日，三款第七代车型均已投入日常运营。

### 5.2 两地上市与财务

- **纽约 + 香港**：2024 年 11 月登陆纳斯达克（PONY）；2025 年 11 月 6 日在港交所主板上市（2026.HK），形成两地双重主要上市，按发行价募资净额约 64.5 亿港元，是 2025 年全球自动驾驶领域规模最大的 IPO。
- **2026 年二季度**：总营收 3 620 万美元（同比 +68.8%）；Robotaxi 营收 1 210 万美元（同比 +691.2%），约占总营收三分之一，其中乘客车费收入同比增长 849.3%；净亏损 4 540 万美元。

### 5.3 车队与出海模式

| 指标 | 数值（截至 2026 年 6 月 30 日） |
| --- | --- |
| 全球 Robotaxi 车队 | 1 975 辆（年底目标超过 3 500 辆） |
| 中国 PonyPilot 注册用户 | 超过 150 万 |
| 广州运营区域 | 2026 年以来扩大 300 多平方公里，覆盖海珠、天河、黄埔、番禺，服务人口超 700 万 |
| 欧洲合同部署 | 与 Uber 签约超过 2 000 辆 |
| 谈判中的海外订单 | 超过 4 000 辆 |

出海普遍采用"**小马提供系统 + 本地伙伴持有/运营车队 + 平台导流**"的三方结构：在萨格勒布，Verne 负责车队与监管审批，Uber 提供叫车入口（2026 年 3 月宣布，Verne 4 月起自营服务）；在卢森堡与 Bolt、Stellantis 合作；在新加坡通过 ComfortDelGro 的 Zig 应用向公众开放。这种结构让小马不必在每个国家重资产建车队。

---

## 6. 文远知行：多产品线 + 平台分发

基本信息与产品线见[中国自动驾驶企业](chinese_players.md)。

### 6.1 技术平台

- **WeRide One**：统一的 L2–L4 技术平台，同一套软件栈支撑 Robotaxi、Robobus、Robovan、Robosweeper 和面向车企的 L2 方案；
- **HPC 3.0**（2025 年 7 月）：与联想合作的计算平台，采用双 NVIDIA DRIVE AGX Thor，算力最高 2 000 TOPS，首发于新一代 Robotaxi GXR——公司称这是首款基于 Thor 量产的 L4 车辆；按公司口径，全生命周期总拥有成本较上一代降低 84%；
- **WRD 3.0**：面向乘用车的辅助驾驶方案，2026 年 4 月随广汽埃安 N60 上市，二季度交付约 3 万套——L2 业务为 L4 研发提供现金流和数据。

### 6.2 中东与平台合作

文远知行的出海核心是 **Uber**：

| 时间 | 城市 | 进展 |
| --- | --- | --- |
| 2025-11 | 阿布扎比 | Uber 上线全无人 WeRide Robotaxi（亚斯岛），为 Uber 在该地区首个全无人服务 |
| 2026-02 | 阿布扎比 | 扩展至市中心 |
| 2026-04 | 迪拜 | 与 Uber 推出迪拜首个全无人收费服务 |
| 2026 | 马德里、苏黎世 | 宣布第四、第五个与 Uber 的联合部署 |

双方计划 2027 年前在阿布扎比、迪拜、利雅得部署 1 200 辆 Robotaxi，并在五年内扩展至另外 15 个城市。此外，文远知行与 **Grab** 在新加坡榜鹅（Punggol）开展公众运营；Robosweeper S1 在利雅得法赫德国王医疗城投入付费运营，是中东首个收费的无人环卫项目。

### 6.3 规模与财务

- **两地上市**：2024 年 10 月纳斯达克（WRD），2025 年 11 月 6 日港交所（0800.HK）。
- **车队**（截至 2026 年 7 月 31 日）：全球 L4 车队约 3 400 辆，其中 Robotaxi 超过 1 800 辆，中东约 400 辆；在 13 个国家的 60 多个城市测试或运营，在 8 个市场获得自动驾驶牌照。
- **运营效率**：二季度单车日均订单环比增长 24%，超过 21 单，峰值 28 单。
- **2026 年上半年**：总营收 3.459 亿元人民币（同比 +73.3%），期内亏损 7.898 亿元人民币。

!!! note "小马与文远的模式差异"
    小马智行聚焦 Robotaxi 一个品类，靠第七代降本追求单车盈利；文远知行以多产品线摊薄研发成本，并更深地绑定 Uber、Grab 等平台。两者在海外都选择"系统供应商 + 本地运营方 + 平台"的轻资产结构，与 Zoox 的直营形成鲜明对比。

---

## 7. 其他值得关注的公司

| 公司 | 背景 | 现状（截至 2026 年 10 月） |
| --- | --- | --- |
| **Motional** | 现代汽车与 Aptiv 合资，Aptiv 退出后现代持股约 86% | 2024 年暂停商业运营并裁员约 40%，转向神经网络为主的技术路线；2026 年 3 月 13 日与 Uber 在拉斯维加斯以 IONIQ 5 重启载客（有安全员），目标年底实现全无人 |
| **May Mobility** | 美国密歇根，丰田参投 | 与 Lyft 在亚特兰大、与 Uber 在得州阿灵顿合作推出 Robotaxi，首阶段配安全员；全无人进展尚无确切公开数据 |
| **Aurora** | 美国，专注干线货运 | 2025 年在得州开启无人重卡商业运营，路线扩展至沃斯堡—埃尔帕索—凤凰城；2025 年 12 月无人卡车增至 10 辆，2026 年初为验证新线路与第二代硬件而暂时缩减无人车队 |

---

## 8. 综合对比

```mermaid
timeline
    title 2025–2026 关键里程碑
    2025 : 4月 日产宣布采用 Wayve AI Driver
         : 4月 小马第七代发布，ADK 成本降 70%
         : 7月 文远 HPC 3.0（双 Thor）
         : 9月 Zoox 拉斯维加斯公众开放
         : 11月 小马、文远港股上市
         : 11月 文远与 Uber 阿布扎比全无人
         : 12月 Wayve GAIA-3
    2026 : 1月 Mobileye 收购 Mentee Robotics
         : 2月 Wayve D 轮，估值 86 亿美元
         : 4月 文远与 Uber 迪拜全无人收费
         : 7月 NHTSA 授予 Zoox 商业豁免
         : 8月 Zoox 拉斯维加斯收费运营
         : 9月 Uber 与 Wayve 伦敦试点
```

| 维度 | Mobileye | Wayve | Zoox | 小马智行 | 文远知行 |
| --- | --- | --- | --- | --- | --- |
| **技术路线** | 模块化 + RSS 规则层 + 双通道冗余 | 端到端基础模型 + VLA + 世界模型 | 专用车全栈自研 | 多传感器融合 L4，持续降本 | 统一 L2–L4 平台 WeRide One |
| **传感器** | SuperVision 以视觉为主；Chauffeur/Drive 增加激光雷达与成像雷达 | 以摄像头为主，可适配车企配置（日产方案含激光雷达） | 摄像头 + 激光雷达 + 雷达，车身四角布置 | 第七代：9 激光雷达 + 14 摄像头 + 4 毫米波雷达 | 激光雷达 + 摄像头 + 雷达 |
| **计算平台** | 自研 EyeQ6H / EyeQ Ultra，EyeQ7 2027 年量产 | Gen 3 平台基于 NVIDIA Thor | 自研整车计算 | 车规级计算单元（成本较上代降 80%） | HPC 3.0：双 NVIDIA Thor，2 000 TOPS |
| **商业模式** | 芯片 + 系统卖给车企；Robotaxi 由 MOIA、Lyft 等伙伴运营 | 软件授权给车企；与 Uber 合作 Robotaxi | 亚马逊直营，自造车、自运营 | 直营 + 本地伙伴 + Uber 等平台 | 平台分发（Uber、Grab）+ 多产品线 + L2 方案 |
| **ODD / 状态** | L2+ 量产；L3/L4 测试中（汉堡有安全员试乘） | 伦敦有安全员试点；日产量产 2027 财年 | 拉斯维加斯全无人收费；旧金山免费试乘 | 京广沪深全无人运营 + 欧洲、新加坡、中东等 | 阿布扎比、迪拜全无人收费 + 广州等国内城市 |

---

## 9. 启示

- **路线没有收敛，但在相互靠拢**：Mobileye 在保留 RSS 的同时引入更多学习式模块；Wayve 用 LINGO 和 GAIA 补足可解释性与可验证性；小马、文远也在新一代系统中加大数据驱动比例。
- **"谁拥有车"决定了资本强度**：Zoox 一体化最彻底，也承担最重的造车与监管成本；中国公司在海外普遍采用三方结构，把重资产留给本地伙伴。
- **Uber 成为全球分发枢纽**：Wayve、小马智行、文远知行、Motional、May Mobility 都把 Uber 作为至少一个市场的需求入口，平台方的议价权正在上升。
- **专用车的监管门槛正在松动**：Zoox 获得首个专用 Robotaxi 商业豁免，为无方向盘车辆规模化开了先例，但附带的上报与远程操作要求也说明监管仍在"边放行、边加码"。

---

## 参考资料

1. Mobileye. *Mobileye Releases Second Quarter 2026 Results, Updates Guidance, and Provides Business Overview*. 2026-07-23. https://ir.mobileye.com/news-releases/news-release-details/mobileye-releases-second-quarter-2026-results-updates-guidance
2. Mobileye. *Mobileye Announces Planned Leadership Transition*. 2026-07-23. https://mobileye.com/news/mobileye-announces-planned-leadership-transition/
3. Mobileye. *Mobileye at CES 2026*. https://www.mobileye.com/press-kit/mobileye-at-ces-2026/
4. Mobileye. *Porsche and Mobileye SuperVision Collaboration*. https://www.mobileye.com/news/porsche-mobileye-supervision-collaboration/
5. MarketBeat. *Mobileye Global Q3 2025 Earnings Call Transcript*（EyeQ7 High 样片）. 2025-10-23. https://www.marketbeat.com/earnings/reports/2025-10-23-mobileye-global-inc-stock/
6. Global Fleet. *MOIA to deploy robotaxis in Europe and U.S. next year*. https://www.globalfleet.com/en/node/780950
7. Nissan. *Nissan to launch next-generation ProPILOT with Wayve AI Driver*. 2025-04-10. https://global.nissannews.com/en/releases/250410-01-e
8. Nissan. *Nissan unveils next-generation ProPILOT featuring AI ahead of FY27 launch*. 2025-09. https://global.nissannews.com/en/releases/next-gen-propilot-technology
9. Sifted. *Wayve raises funding from Nvidia, SoftBank, Microsoft and Uber*. 2026-02. https://sifted.eu/articles/wayve-nvidia-softbank-microsoft-uber-funding-round
10. The Star / Reuters. *Uber and AI-firm Wayve launch London's first robotaxis*. 2026-09-03. https://www.thestar.com.my/tech/tech-news/2026/09/03/uber-and-ai-firm-wayve-launch-london039s-first-robotaxis
11. ADAS & Autonomous Vehicle International. *Wayve launches multimodal driving model LINGO-2*. 2024-04. https://www.autonomousvehicleinternational.com/news/ai-sensor-fusion/wayve-launches-multimodal-driving-model-lingo-2.html
12. ADAS & Autonomous Vehicle International. *Wayve Gen 3 robot vehicle platform to be built on Nvidia Drive Thor*. 2025-09. https://www.autonomousvehicleinternational.com/news/software/wayve-gen-3-robot-vehicle-platform-to-be-built-on-nvidia-drive-thor.html
13. NHTSA. *NHTSA Issues First-Ever Demonstration Exemption for American-Built Automated Vehicles*. 2025-08. https://www.nhtsa.gov/press-releases/nhtsa-issues-first-ever-demonstration-exemption-american-built-automated-vehicles
14. InsideEVs. *In A First, U.S. Clears Zoox's Steering Wheel-Free Robotaxis For Paid Rides*. 2026-07. https://insideevs.com/news/803262/zoox-robotaxi-pod-cleared-for-paid-rides-nhtsa/
15. The Next Web. *Zoox will start charging for robotaxi rides in Las Vegas on August 10*. 2026-08. https://thenextweb.com/news/zoox-paid-robotaxi-las-vegas-august-10-fares
16. TechCrunch. *Zoox to begin offering robotaxi rides to public in San Francisco*. 2025-11-18. https://techcrunch.com/2025/11/18/zoox-to-begin-offering-robotaxi-rides-to-public-in-san-francisco
17. TechCrunch. *Zoox issues software recall over lane crossings*. 2025-12-23. https://techcrunch.com/2025/12/23/zoox-issues-software-recall-over-lane-crossings/
18. NHTSA. *Recall Report 25E029*（Zoox, 2025-05）. https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25E029-4731.PDF
19. Pony AI Inc. *Form 6-K: Second Quarter 2026 Financial Results*. 2026-08-18. https://www.sec.gov/Archives/edgar/data/0001969302/000110465926098113/tm2623382d1_ex99-1.htm
20. Automotive World. *Pony AI Inc. unveils seventh-generation Robotaxi lineup*. 2025-04. https://www.automotiveworld.com/news/pony-ai-inc-unveils-seventh-generation-robotaxi-lineup-targets-mass-production-from-mid-2025/
21. CarNewsChina. *China's L4 autonomous driving companies Pony.ai and WeRide go public in Hong Kong*. 2025-11-06. https://carnewschina.com/2025/11/06/chinas-l4-autonomous-driving-company-pony-ai-and-weride-go-public-in-hong-kong-shares-dip-over-10/
22. electrive. *Verne robotaxi service partners with Uber and Pony.ai for launch*. 2026-03-30. https://www.electrive.com/2026/03/30/verne-robotaxi-service-partners-with-uber-and-pony-ai-for-launch
23. WeRide Inc. *Form 6-K: Interim Results for the Six Months Ended June 30, 2026*. https://www.sec.gov/Archives/edgar/data/0001867729/000110465926094852/tm2622690d1_ex99-1.htm
24. WeRide. *WeRide Teams Up With Lenovo to Launch 100% Automotive-Grade HPC 3.0 Platform Powered by NVIDIA DRIVE AGX Thor Chips*. 2025-07. https://ir.weride.ai/news-releases/news-release-details/weride-teams-lenovo-launch-100-automotive-grade-hpc-30-platform
25. CleanTechnica. *Uber Expands Robotaxi Service to Downtown Abu Dhabi with WeRide*. 2026-02-12. https://cleantechnica.com/2026/02/12/uber-expands-robotaxi-service-to-downtown-abu-dhabi-with-weride/
26. TechCrunch. *Motional robotaxis join the Uber app in Vegas two years after major reset*. 2026-03-13. https://techcrunch.com/2026/03/13/motional-robotaxis-join-the-uber-app-in-vegas-two-years-after-major-reset/
27. TechCrunch. *May Mobility to launch robotaxis on Uber platform this year in Texas*. 2025-05-01. https://techcrunch.com/2025/05/01/may-mobility-to-launch-robotaxis-on-uber-platform-this-year-in-texas/
28. Aurora Innovation. *Q4 2025 Shareholder Letter*（Form 8-K）. https://www.sec.gov/Archives/edgar/data/1828108/000182810826000014/finalaurora25q4sharehold.htm
