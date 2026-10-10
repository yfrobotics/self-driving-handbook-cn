# 商业模式与成本：自动驾驶如何赚钱

自动驾驶行业在 2024–2026 年完成了一次关键转向：讨论的焦点从"技术能不能做到"变成了"做到之后能不能赚钱"。Waymo 以 1 260 亿美元估值完成 160 亿美元融资，小马智行、文远知行、Momenta、地平线、禾赛相继在美股或港股上市，Tesla 把 FSD 从一次性买断改为纯订阅，比亚迪把高速 NOA 下放到 6.98 万元的海鸥——这些事件背后是同一个问题：**自动驾驶的价值最终由谁、以什么形式收取？**

本页从商业模式分类、Robotaxi 单位经济学、乘用车辅助驾驶变现、保险与责任、资本市场五个角度做横向梳理。各家 Robotaxi 的运营现状见 [Robotaxi 商业化](robotaxi.md)，百度的成本拆解见 [Apollo 商业化与运营实践](apollo_operations.md)，Tesla 专用车型的成本目标见 [Tesla Cybercab](tesla_cybercab.md)，本页不再重复。

!!! warning "关于本页数字"
    本页所有数字均标注来源与日期。**公司披露**（财报、招股书、官方新闻稿）与**分析师估算**、**媒体报道**、**本页示意假设**四类口径严格区分。自动驾驶公司普遍不公开"单位经济盈亏平衡（UE breakeven）"的具体口径（是否含折旧、远程协助、总部费用），因此不同公司的"盈利"宣称不可直接横比。

---

## 1. 商业模式分类

### 1.1 六类主流模式

| 模式 | 收入来源 | 资产负担 | 代表企业（截至 2026-10） |
|------|---------|---------|------------------------|
| **自营 Robotaxi 车队** | 乘客车费 | 极重（自持车辆、场站、远程中心） | Waymo、百度萝卜快跑、小马智行（国内）、Tesla Robotaxi |
| **平台合作 Robotaxi** | 与出行平台分成车费 | 中（技术方出车或出系统，平台出流量/车队运维） | Waymo×Uber、百度×Uber/Lyft、文远×Uber、小马×Uber、Wayve×Uber |
| **乘用车辅助驾驶软件** | 买断 / 订阅 / 授权费，或计入整车售价 | 轻（软件），但研发投入极重 | Tesla FSD、华为乾崑 ADS、Momenta、Wayve |
| **Tier-1 / 芯片 / 传感器供应** | 按件销售硬件或软硬一体方案 | 中（制造、车规认证） | 地平线、英伟达、禾赛、速腾聚创、华为 |
| **自动驾驶技术授权** | 授权费 + 里程/车辆分成 | 轻 | Nuro（Nuro Driver 授权给 Lucid/Uber） |
| **数据 / 仿真 / 工具链** | 软件许可、SaaS、项目制 | 轻 | 仿真与工具链厂商（见 [仿真平台](../simulation/platforms.md)） |

```mermaid
flowchart LR
    subgraph Upstream["上游：硬件"]
        Chip["芯片<br/>地平线 / 英伟达"]
        Sensor["激光雷达等传感器<br/>禾赛 / 速腾"]
    end
    subgraph Mid["中游：自动驾驶软件"]
        L2["辅助驾驶方案商<br/>华为 / Momenta / Wayve"]
        L4["L4 技术公司<br/>Waymo / 百度 / 小马 / 文远 / Nuro"]
        Tool["数据与仿真工具链"]
    end
    subgraph Down["下游：变现出口"]
        OEM["整车厂<br/>买断 / 订阅 / 标配"]
        Fleet["自营 Robotaxi 车队"]
        Platform["出行平台<br/>Uber / Lyft / 滴滴"]
    end
    Chip --> L2
    Chip --> L4
    Sensor --> L2
    Sensor --> L4
    Tool --> L2
    Tool --> L4
    L2 --> OEM
    L4 --> Fleet
    L4 --> Platform
    L4 -->|"技术授权"| OEM
    OEM -->|"消费者付费"| User(("终端用户"))
    Fleet -->|"车费"| User
    Platform -->|"车费"| User
```

### 1.2 Robotaxi：自营与平台合作

[Robotaxi 商业化](robotaxi.md) 已介绍直营、技术授权、私家车共享三种形态。2025–2026 年最显著的变化是**"技术方 + 出行平台 + 车队运营商"三方分工**成为主流：

| 合作 | 分工 | 关键信息 |
|------|------|---------|
| **Waymo × Uber**（奥斯汀、亚特兰大） | Waymo 负责自动驾驶系统、路侧救援和部分乘客支持；Uber 负责车队清洁、维护、检查、充电和场站，具体由 Avomo（原 Moove Cars）执行 | 两城 Waymo 车辆**仅能通过 Uber App 叫车**；财务条款未披露（TechCrunch，2025-03） |
| **Waymo × Moove**（凤凰城、迈阿密） | Waymo 自营 Waymo One 品牌，把车队运营外包给 Moove（与上一行的 Avomo 是两家不同的公司） | TechCrunch，2024-12；Waymo 未披露财务条款 |
| **百度 × Uber** | 多年期合作，覆盖美国与中国大陆以外的市场，首批在亚洲与中东 | PhocusWire，2025-07 |
| **百度 × Lyft** | 欧洲市场合作，计划部署萝卜快跑车辆 | 据 InsideEVs 汇总，2026 年计划在伦敦测试 |
| **文远知行 × Uber** | 文远提供车辆与系统，在阿布扎比、迪拜通过 Uber App 运营；Uber 同时是文远的股东 | 见 [Robotaxi 商业化](robotaxi.md) |
| **小马智行 × Uber** | 已签约在欧洲部署 **2 000 辆以上** Robotaxi | 小马智行 2026 Q2 财报（2026-08-18） |
| **Wayve × Uber** | 2026-09-03 在伦敦开通英国首个自动驾驶网约车服务，车上配有持 TfL 执照的安全员，乘客叫 UberX 等车型时可能匹配到 Wayve 车辆且**不加价**；合作计划覆盖 12 个市场 | Wayve 官方新闻稿 |
| **Nuro × Lucid × Uber** | Uber 计划在 6 年内采购并部署 **2 万辆以上**搭载 Nuro Driver 的 Lucid Gravity；Uber 向 Lucid 投资 3 亿美元并对 Nuro 进行与里程碑挂钩的投资 | 2025-07 公告 |

**为什么平台合作会胜出？** 自动驾驶公司最稀缺的是工程资源，而车队运维（清洁、充电、场站）和需求获取（App、定价、调度）恰好是网约车平台和租赁公司的长项。分工后技术方的资产负担下降，但也让出了部分车费与用户关系——这是"重资产换控制权"与"轻资产换扩张速度"之间的经典权衡。

!!! note "Cruise 的教训"
    通用汽车于 2024 年 12 月宣布终止对 Cruise Robotaxi 业务的投入（详见 [Robotaxi 商业化](robotaxi.md)），其根本原因之一是在完全自营、重资产的模式下，单家车企母公司难以长期承担高额亏损。这也是 2025 年后 Robotaxi 公司普遍拥抱平台合作、外包车队运维的背景。

### 1.3 乘用车辅助驾驶软件：三种收费方式

| 收费方式 | 代表 | 特点 |
|---------|------|------|
| **订阅** | Tesla FSD（北美 2026-02-14 后仅订阅，99 美元/月） | 持续性收入、降低尝鲜门槛；收入随订阅数波动 |
| **买断 + 订阅双轨** | 华为乾崑 ADS 高阶功能包（标准价 3.6 万元买断；2024 年订阅价 720 元/月、7 200 元/年） | 车企常以购车补贴抵扣，用户实付远低于标价 |
| **计入整车售价（标配）** | 比亚迪"天神之眼"（2025-02 起全系标配，最低价车型海鸥 6.98 万元） | 软件不单独收费，靠走量摊薄研发成本、拉动整车销量 |

供应商与整车厂之间则有以下几类合作结构：

- **华为 HI 模式（Huawei Inside）**：华为提供智驾、座舱等全栈方案，品牌、销售由车企负责（如阿维塔）。
- **华为鸿蒙智行（智选车）模式**：车企负责生产制造，华为深度参与产品定义、设计、营销和渠道（问界、智界、享界、尊界、尚界）。华为与 Momenta 合计占中国城区 NOA 市场约 72.8%（2026-04，见 [中国自动驾驶企业](chinese_players.md)）。
- **算法供应商 + 车企品牌**：Momenta 向多家车企提供城区 NOA 方案，由车企冠名；Wayve 与 Mercedes-Benz 于 2026-09-22 签署量产协议，Wayve AI Driver 运行在奔驰自有硬件、操作系统和地图接口上，计划"未来两年内"开始搭载（未披露费用条款）。

### 1.4 授权与工具链

**Nuro** 是"技术授权"模式最清晰的样本：它不再自营配送车，而是把 Nuro Driver 授权给车企和出行平台，自称这是"可扩展的 Robotaxi 商业模式"。2025-08 完成 2.03 亿美元 E 轮融资，估值 60 亿美元，投资方包括 Uber 与英伟达；累计融资超过 23 亿美元（Nuro 新闻稿，2025-08-21）。

**数据与仿真工具链**是"卖铲子"的生意：不承担车辆安全责任，按软件许可或项目收费。相关技术见 [仿真平台](../simulation/platforms.md)。

---

## 2. Robotaxi 单位经济学

### 2.1 车辆成本轨迹

车辆（含自动驾驶套件）是 Robotaxi 最大的单项资本开支，也是过去五年下降最快的成本项：

| 车型 / 套件 | 成本 | 口径与来源 |
|------------|------|-----------|
| Waymo 早期测试车 | 传感器成本超过 100 万美元 | 见 [Waymo](waymo.md) |
| 百度 RT5 | 约 48 万元 | 见 [Robotaxi 商业化](robotaxi.md) |
| 百度 RT6（2022 年发布时） | 约 25 万元 | 发布时公布的目标成本 |
| 百度 RT6（2024-05） | **20.46 万元（约 2.83 万美元）** | 百度新闻稿，发布会展示发票价（TechNode，2024-05-15） |
| 小马智行第七代自动驾驶套件 | 2026 年生产批次 BOM 较 2025 年基线再降 20%；媒体报道其较上一代已下降 70% | 20% 为公司 2025 Q3 财报披露（2025-11-25）；70% 来自 SMM/Gasgoo 报道，而小马 2025 年报中的"70%"表述针对第四代 Robotruck 套件，引用时需注意口径 |
| 小马智行第七代整车 | 目标 2027 年降至 23 万元以内 | 见 [Robotaxi 商业化](robotaxi.md) |
| Tesla Cybercab | 目标生产成本 < 3 万美元 | Tesla 目标值，见 [Tesla Cybercab](tesla_cybercab.md) |

关键传感器同样在快速降价：禾赛 2024 年 11 月宣布新一代 ADAS 激光雷达 **ATX 定价约 200 美元**，为 AT128 的一半，并于 2025 年量产（Reuters 2024-11；Nikkei/KrASIA）。注意 200 美元是乘用车 ADAS 级产品的报价，L4 车辆通常搭载多颗更高线数的激光雷达（RT6 搭载 8 颗），单车传感器成本仍远高于此。另一方面，激光雷达降价也带来行业洗牌——美国激光雷达公司 Luminar 于 2025 年 12 月申请破产保护（见 [传感器](../hardware/sensors.md)）。

### 2.2 成本项构成

| 成本项 | 性质 | 主要驱动因素 |
|--------|------|-------------|
| 车辆折旧 | 固定（按天） | 车辆成本、使用年限、残值 |
| 远程协助与运营人员 | 半固定 | **人车比**（一名远程协助员同时负责的车辆数）、班次覆盖 |
| 保险 | 固定（按年） | 无人驾驶专属保险费率、事故记录 |
| 清洁与维护 | 半固定 | 每日清洁次数、传感器标定与维修 |
| 能源 | 可变（按公里） | 电耗、电价、充电服务费 |
| 场站、云服务、其他 | 半固定 | 车队规模摊薄 |

**远程协助人车比**是公众最关心也最不透明的指标。Waymo 首席安全官 Mauricio Peña 在 2026-02-04 美国参议院商务委员会听证会上确认，其远程协助员分布在包括菲律宾在内的多个地点，只提供"指导"而不远程驾驶车辆；但 Waymo 未公开人车比。国内企业同样未公开精确数字。下文示例因此把人车比作为**敏感性变量**处理。

### 2.3 示例：一辆中国 Robotaxi 的日成本（示意计算）

!!! example "示例假设（除标注来源外，均为本页示意假设，不代表任何公司真实数据）"
    | 参数 | 取值 | 依据 |
    |------|------|------|
    | 车辆成本 $C$ | 20.46 万元 | 百度 RT6 发票价（2024-05） |
    | 使用年限 $L$ | 5 年，残值为 0 | 假设，与 [Robotaxi 商业化](robotaxi.md) 一致 |
    | 日订单数 $N$ | 23 单 | 小马智行第七代车型在广州的日均单量（2025-11 披露） |
    | 平均载客里程 $d$ | 8 km/单 | 假设 |
    | 空驶率 $e$ | 30% | 假设 |
    | 电耗 × 电价 | 0.15 kWh/km × 1.0 元/kWh | 假设（含充电服务费） |
    | 保险 | 3 万元/车/年 | 假设 |
    | 清洁与维护 | 60 元/车/天 | 假设 |
    | 远程协助 | 每班人车比 1:10，2.5 班覆盖，人均综合成本 12 万元/年 | 假设 |
    | 场站、云服务、其他 | 40 元/车/天 | 假设 |

**第一步：日行驶里程**

$$
D = \frac{N \times d}{1-e} = \frac{23 \times 8}{1-0.3} \approx 263\ \text{km/天}
$$

**第二步：逐项日成本**

| 成本项 | 公式 | 元/天 | 元/km |
|--------|------|------:|------:|
| 折旧 | $C / L / 365 = 204\,600/5/365$ | 112.1 | 0.43 |
| 能源 | $263 \times 0.15 \times 1.0$ | 39.4 | 0.15 |
| 保险 | $30\,000/365$ | 82.2 | 0.31 |
| 清洁与维护 | 假设值 | 60.0 | 0.23 |
| 远程协助 | $120\,000 \times 2.5 / 10 / 365$ | 82.2 | 0.31 |
| 场站、云服务、其他 | 假设值 | 40.0 | 0.15 |
| **合计** | | **415.9** | **1.58** |

```mermaid
pie showData
    title 示例日成本构成（元/天，示意假设）
    "车辆折旧" : 112.1
    "保险" : 82.2
    "远程协助" : 82.2
    "清洁与维护" : 60.0
    "场站与云服务" : 40.0
    "能源" : 39.4
```

**第三步：与收入对比**

小马智行披露，2026-03-22 深圳第七代车型单车日**净收入**创下 394 元的峰值，当天单车 25 单（2025 年报，2026-03-26），即每单净收入约 $394/25 \approx 15.8$ 元。在本示例的成本假设下：

$$
N_{\text{盈亏平衡}} = \frac{\text{日成本}}{\text{每单净收入}} = \frac{415.9}{15.8} \approx 26\ \text{单/天}
$$

也就是说，**按本页假设**，单车需要日均约 26 单才能覆盖上表的全部成本，高于小马披露的 23–25 单。这并不意味着公司的盈亏平衡宣称不成立，更可能说明：(1) 公司的 UE 口径未包含上表某些项目（例如部分场站或总部分摊）；(2) 实际保险、人车比等参数比本页假设更低。这正说明**口径透明度**是评估 Robotaxi 盈利宣称的关键。

**第四步：敏感性分析**（其余参数保持基准值）

| 变量变化 | 日成本（元） | 元/km | 盈亏平衡单量 |
|---------|------:|------:|------:|
| 基准 | 415.9 | 1.58 | 26.4 |
| 车辆成本升至 30 万元 | 468.2 | 1.78 | 29.7 |
| 车辆成本降至 15 万元 | 386.0 | 1.47 | 24.5 |
| 日订单降至 15 单 | 402.2 | 2.35 | 25.5 |
| 日订单升至 30 单 | 427.9 | 1.25 | 27.2 |
| 人车比放宽至 1:30 | 361.1 | 1.37 | 22.9 |
| 人车比收紧至 1:3 | 607.7 | 2.31 | 38.6 |
| 保险降至 1 万元/年 | 361.1 | 1.37 | 22.9 |

几点结论：

1. **人车比的影响与车辆成本同等重要。** 人车比从 1:10 收紧到 1:3，日成本增加近 50%；车辆成本从 20 万降到 15 万，日成本只降约 7%。车辆降本的边际收益正在递减，远程协助效率成为下一阶段的主战场。
2. **利用率决定"元/km"。** 日订单数对日成本总额影响很小（多数成本按天固定），但对单公里成本影响巨大。这也是各家同时披露"日均单量"的原因。
3. **保险是被低估的变量。** 在本示例中保险与远程协助同为第二大成本项；随着安全数据积累和专属保险产品成熟，这一项有较大下降空间。

### 2.4 与人类司机网约车对比

**中国（示意）**：若假设网约车司机月收入 8 000 元、每月出车 26 天、日行驶 300 km（均为假设），仅司机人力成本就约为 $8\,000 / (26 \times 300) \approx 1.03$ 元/km。对照 2.3 节示例，Robotaxi 中替代司机的远程协助成本只有约 0.31 元/km，但它的车辆更贵（折旧 0.43 元/km）、保险更高、日行驶里程更低，抵消了大部分人力节省。换言之，Robotaxi 的成本优势只有在**车辆溢价 + 保险溢价 + 远程协助成本**之和低于司机人力成本时才成立，而利用率是放大或抵消这一优势的杠杆。

**美国（分析师估算）**：

| 指标 | Waymo | Tesla Robotaxi | 来源与日期 |
|------|------:|------:|-----------|
| 运营成本（美元/英里） | 约 1.36 | 约 0.74 | 摩根士丹利估算，Sherwood News 2026-04-20 转引；含折旧、清洁、维护、充电、移动运维、保险、停车，**不含**安全员工资和前期研发 |
| Tesla Cybercab 运营成本（美元/英里） | — | 约 0.81 | 摩根士丹利 2025-12 估算，见 [Tesla Cybercab](tesla_cybercab.md) |
| 实际车费（美元/英里） | 约 9.58 | 约 4.35 | Obi 数据，Sherwood News 2026-04-20 |
| 湾区平均每单车费（美元） | 19.69 | — | Obi，2025-11-27 至 2026-01-01；同期 Uber 17.47、Lyft 15.47（TechCrunch 2026-01-27） |

据 Benzinga 2026-09 转引，法国巴黎银行（BNP Paribas）认为当前 Robotaxi 运营成本约 1 美元/英里，与 Uber 有人驾驶模式的成本大致相当，最大成本项是折旧，长期有望降至 0.16–0.42 美元/英里。

!!! tip "读懂车费与成本的差距"
    Waymo 车费（约 9.58 美元/英里）是分析师估算运营成本（约 1.36 美元/英里）的约 7 倍。这一差额要覆盖的不只是运营成本，还有研发、地图、远程中心建设与扩张投入——这也是 Waymo 需要持续融资的原因。Tesla 的低价则部分来自定价策略：Obi 数据显示其每英里价格在 2026 年 4 月较 2025 年底上涨了 34%。

### 2.5 盈亏平衡宣称核查

| 公司 | 宣称 | 时间与来源 | 核查说明 |
|------|------|-----------|---------|
| **百度萝卜快跑** | 2024-05 预计 2024 年 Q4 在武汉实现 UE 平衡、2025 年盈利；2025 年 Q2 财报电话会上表示已在武汉率先实现 UE 盈亏平衡，并指出武汉出租车价格比一线城市低 30% 以上 | 百度新闻稿（TechNode，2024-05-15）；2025 Q2 财报电话会 | 公司口径；未公开 UE 定义及单车收入、成本明细 |
| **小马智行** | 第七代车型在广州商业运营约两周后实现"城市级 UE 盈亏平衡"（日均 23 单）；随后在推出第七代车型四个月内于广州、深圳相继实现 UE 平衡 | 2025 Q3 财报（2025-11-25）；2025 年报（2026-03-26） | 公司口径，未定义 UE 是否含折旧与远程协助；2026 Q2 财报仅称在一线城市实现"正向单位经济"，未再披露单车数据 |
| **全公司层面** | 小马智行 2025 年总收入 9 000 万美元、Robotaxi 收入 1 660 万美元，Non-GAAP 净亏损 1.74 亿美元；2026 Q2 总收入 3 620 万美元、Robotaxi 收入 1 210 万美元（同比 +691%），净亏损 4 540 万美元 | 小马智行财报 | **单车 UE 打平 ≠ 公司盈利**：研发和总部费用仍远超运营毛利 |

---

## 3. 乘用车辅助驾驶变现

### 3.1 Tesla FSD：从买断到纯订阅

| 时间 | 事件 | 来源 |
|------|------|------|
| 2026-02-14 之前 | 北美可一次性买断（约 8 000 美元）或按月订阅 | 多家媒体报道 |
| 2026-02-14 之后 | 北美取消买断，**仅保留 99 美元/月订阅**；Model S/X 顶配和 Cyberbeast 仍可通过高级套装获得终身 FSD（不可转移）；FSD 转移计划于 2026-03-31 结束 | News18a、Not a Tesla App 等 |
| 2026 Q1 | 活跃订阅 476 100 个，买断用户 823 900 个，合计约 130 万 | Tesla 2026 Q1 财报材料（Not a Tesla App 转引） |
| 2026 Q2 | 付费 FSD 用户约 148 万，其中约 45% 为订阅；北美 Q2 交付中约 55% 在交付时开通了订阅 | Tesla 2026 Q2 财报（Not a Tesla App，2026-07-23） |

媒体据此推算 FSD 渗透率约为 Tesla 累计交付量的 15%（第三方推算，非 Tesla 披露）。马斯克多次表示订阅价格会随能力提升而上调。改为纯订阅的商业逻辑是：用较低的月费换取更高的开通率，把一次性收入变成可预测的经常性收入，并为将来"无监督"版本单独提价留出空间。Tesla 的技术路线见 [Tesla FSD](tesla.md)。

### 3.2 华为乾崑 ADS：标价、优惠与补贴

| 时间 | 一次性买断 | 订阅 | 来源 |
|------|-----------|------|------|
| 2024-07-01 至 2024-12-31 | 由 3.6 万元限时降至 3 万元 | 720 元/月、7 200 元/年（不变） | 华为公告（投资界，2024-07-03） |
| 2026 年上半年 | 标准价 3.6 万元，长期限时优惠 3.2 万元；叠加车企约 2 万元购车补贴，用户实付约 1.2 万元 | — | IT 之家，2026-06-18 |
| 2026-07-01 起 | 限时优惠取消；官方口径恢复 3.6 万元标准价，经销商口径为 3.5 万元，补贴后实付约 1.5 万元 | — | IT 之家等，2026-06 |

华为的定价揭示了一个行业现实：**智驾软件的标价与实付价之间存在大量由车企承担的补贴**，软件收入在车企和供应商之间如何分配，并不能从标价直接看出。

### 3.3 "智驾平权"：NOA 变成标配

2025 年 2 月 10 日，比亚迪发布"天神之眼"，宣布 21 款车型标配高阶辅助驾驶且**不加价**，最便宜的海鸥售价 6.98 万元。体系分为三档：

| 档位 | 硬件 | 搭载车型 |
|------|------|---------|
| 天神之眼 C | 前挡三目摄像头，DiPilot 100 平台（约 100 TOPS） | 比亚迪主流车型 |
| 天神之眼 B | 增加 1 颗激光雷达 | 腾势与部分高端比亚迪车型 |
| 天神之眼 A | 3 颗激光雷达 | 仰望 |

（来源：CarNewsChina、TechNode，2025-02）

"智驾平权"对商业模式的冲击在于：当最大的车企把高速 NOA 免费标配后，**单独收费的空间被压缩到城区 NOA 及更高阶功能**。这迫使供应商把竞争焦点转向单车硬件成本（芯片、激光雷达）和城区能力差异。

### 3.4 单车硬件成本

- **激光雷达**：禾赛 ATX 约 200 美元（2025 年量产），较早年动辄上万美元的车载激光雷达下降了两个数量级。传感器技术见 [主动传感器](../hardware/sensors_active.md)。
- **计算芯片**：车企自研芯片（小鹏图灵、蔚来神玑、理想马赫）与地平线等国产芯片正对英伟达形成替代压力（见 [中国自动驾驶企业](chinese_players.md)）。芯片采购价属商业机密，本页未找到可靠的公开单价；选型与成本权衡见 [计算芯片](../hardware/compute_chips.md)。

---

## 4. 保险与责任模式

商业模式最终要回答"出了事谁赔"。责任主体决定了谁需要购买保险、保费计入谁的成本。

| 等级 / 场景 | 法律责任主体 | 典型安排 |
|------------|------------|---------|
| **L2 辅助驾驶** | 驾驶人 | 中国最高人民法院 2026-02 指导性案例（第 271 号）明确 L2 阶段驾驶人仍是驾驶主体；车企的"兜底"赔付是**商业承诺**而非法律责任转移（见 [政策与法律法规](../system/regulation.md)） |
| **L3 有条件自动驾驶** | 系统激活期间为制造商 | 德国奔驰 DRIVE PILOT 激活期间由系统承担责任；中国 2025-12 发放首批 L3 生产准入（长安深蓝 SL03、北汽极狐阿尔法 S6），但现行交强险以驾驶员为主体，L3 产品责任险尚无专门条款（见 [政策与法律法规](../system/regulation.md)） |
| **L4 Robotaxi** | 运营商 / 技术方 | 运营商承担全部车辆责任与保费；保费是 Robotaxi 第二梯队的成本项（见 2.3 节示例） |
| **英国《自动驾驶汽车法》（Automated Vehicles Act 2024）** | 授权自动驾驶实体（ASDE）/ 无人运营商 | 2024-05-20 获御准；车辆处于自动驾驶模式时，车内"负责用户"（user-in-charge）不对驾驶方式承担责任（第 47 条，例外见第 48 条），责任转移到授权实体；配套二级立法仍在推进 |

**保险公司的新角色：**

- **按驾驶数据定价**：Tesla 在美国部分州自营 Tesla Insurance，依据车辆采集的实时驾驶行为数据定价。车企掌握数据，使其天然具备做保险的优势。
- **从车险转向产品责任险**：L3/L4 场景下事故责任从驾驶员转向制造商或运营商，保险标的从"人"变为"系统"，这要求保险公司能够评估软件版本、ODD 与安全记录——这正是 [安全论证](../system/safety.md) 的交付物之一。

---

## 5. 资本市场：2024–2026 融资与上市

| 公司 | 时间 | 事件 | 金额 | 估值 / 市值 | 来源 |
|------|------|------|------|------------|------|
| **Waymo** | 2024-10 | 新一轮融资（Alphabet 领投） | 56 亿美元 | 超过 450 亿美元（Bloomberg 援引知情人士） | Bloomberg，2024-10-31 |
| | 2026-02 | 新一轮融资（Dragoneer、DST Global、红杉领投） | 160 亿美元 | 投后 1 260 亿美元 | 见 [Waymo](waymo.md) |
| **小马智行** | 2024-11-27 | 纳斯达克 IPO（PONY） | 2.6 亿美元 IPO + 1.534 亿美元同步私募，合计约 4.13 亿美元 | 首日约 50 亿美元 | Reuters；CnEVPost |
| | 2025-11-06 | 港交所双重主要上市 | 净募资 64.5 亿港元（约 8.3 亿美元），发行价 139 港元 | — | CarNewsChina |
| **文远知行** | 2024-10-25 | 纳斯达克 IPO（WRD） | IPO + 同步私募约 4.405 亿美元 | — | Reuters |
| | 2025-11-06 | 港交所上市 | 净募资 22.6 亿港元（约 2.91 亿美元），发行价 27.10 港元 | — | CarNewsChina |
| **地平线** | 2024-10-24 | 港交所 IPO（9660.HK） | 54.07 亿港元（含超额配售 62.2 亿港元），发行价 3.99 港元 | 上市时市值超 500 亿港元 | 中证网、澎湃新闻 |
| **禾赛科技** | 2025-09-16 | 港交所二次上市（2525.HK） | 约 41.6 亿港元（约 5.3 亿美元） | — | CnEVPost、SCMP |
| **Nuro** | 2025-08 | E 轮 | 2.03 亿美元 | 60 亿美元 | Nuro 新闻稿，2025-08-21 |
| **Wayve** | 2024-05 | C 轮（软银领投，英伟达、微软参与） | 10.5 亿美元 | 未披露 | Wayve 新闻稿，2024-05-07 |
| | 2026-02 | D 轮（Eclipse、Balderton、软银愿景基金二期领投） | 12 亿美元股权 + Uber 里程碑资金，合计 15 亿美元；2026-04 AMD、Arm、高通追加 6 000 万美元 | 投后 86 亿美元 | Wayve 新闻稿，2026-02-25 / 2026-04-15 |
| **Momenta** | 2026-07-08 | 港交所 IPO（6880.HK），此前赴美上市申请已失效 | 约 58.9 亿港元（约 7.51 亿美元），发行价 295.60 港元 | 发行价对应约 696 亿港元 | CnEVPost、Caproasia |
| **Aurora** | 2024-08 | 增发 | 约 4.83 亿美元 | — | Aurora 新闻稿 |
| | 2026 H1 | ATM 增发计划 | 毛额 2.36 亿美元；2026-06-30 现金及短期投资约 12 亿美元 | — | Aurora 2026 Q2 10-Q |

**几条观察：**

1. **头部集中**：Waymo 一家 2026 年的单轮融资（160 亿美元）超过表中其余公司 2024–2026 年募资总和，资本向"已证明可规模化运营"的头部集中。
2. **中概公司回流港股**：小马、文远在美上市一年后即赴港双重上市，Momenta 放弃美股直接选择港股，反映中美关系下的上市地选择变化。
3. **出行平台成为战略投资者**：Uber 同时出现在 Nuro、Wayve、文远知行、小马智行的股东或合作名单中，以"投资 + 运力采购"的方式押注多条技术路线，而非自研。
4. **上市不等于盈利**：表中上市公司截至 2026 年中仍普遍处于亏损状态，资本市场为"规模化前景"而非当期利润定价。

---

## 6. 小结

```mermaid
flowchart TD
    A["车辆与传感器降本<br/>RT6 20.46 万元 · 激光雷达约 200 美元"] --> B["单车日成本下降"]
    C["远程协助效率提升<br/>人车比放宽"] --> B
    D["保险费率随安全数据下降"] --> B
    B --> E{"日成本 < 日净收入？"}
    F["利用率提升<br/>日订单数 · 空驶率"] --> G["日净收入"]
    G --> E
    E -->|"是"| H["单车 UE 盈亏平衡"]
    H --> I{"运营毛利 > 研发 + 总部费用？"}
    I -->|"是"| J["公司层面盈利"]
    I -->|"否"| K["继续依赖融资扩张"]
```

- **商业模式正从"自营一切"走向分工**：技术方专注 Driver，出行平台提供需求，租赁 / 车队公司承担运维。
- **Robotaxi 的车辆成本已不再是唯一瓶颈**：远程协助人车比、保险和利用率对单车经济性的影响同样巨大，而这些恰恰是公开披露最少的数字。
- **乘用车辅助驾驶正分化**：高速 NOA 走向免费标配，城区 NOA 与更高阶功能仍可收费，订阅制成为海外主流。
- **单车 UE 打平只是起点**：从"每辆车赚钱"到"公司赚钱"之间，还隔着巨大的研发和扩张投入。

---

## 参考资料

1. TechNode. *Baidu expects robotaxi unit to break even by 2024, profit by 2025*, 2024-05-15. https://technode.com/2024/05/15/baidu-expects-robotaxi-unit-to-break-even-by-2024-profit-by-2025/
2. CarNewsChina. *Baidu launches 6th generation robotaxi – costs less than a Xiaomi SU7*, 2024-05-15. https://carnewschina.com/2024/05/15/baidu-launches-6th-generation-robotaxi-costs-less-than-a-xiaomi-su7/
3. Nasdaq / Zacks. *Can Apollo Go's Global Expansion Power Baidu's Next Growth Phase?*（引述百度 2025 Q2 财报电话会）. https://www.nasdaq.com/articles/can-apollo-gos-global-expansion-power-baidus-next-growth-phase
4. Pony AI Inc. *Third Quarter 2025 Unaudited Financial Results*（Form 6-K Exhibit 99.1）, 2025-11-25. https://www.sec.gov/Archives/edgar/data/0001969302/000110465925115594/tm2532036d1_ex99-1.htm
5. Pony AI Inc. *Fourth Quarter and Fiscal Year 2025 Unaudited Financial Results*（Form 6-K Exhibit 99.1）, 2026-03-26. https://www.sec.gov/Archives/edgar/data/1969302/000110465926034888/tm269906d1_ex99-1.htm
6. Pony AI Inc. *Second Quarter 2026 Unaudited Financial Results*（Form 6-K Exhibit 99.1）, 2026-08-18. https://www.sec.gov/Archives/edgar/data/1969302/000110465926098113/tm2623382d1_ex99-1.htm
7. SMM / Gasgoo. *Pony.ai Gen-7 Robotaxi Achieves Major Profitability Milestone, Targets Tripling Fleet Next Year*, 2025-11-25. https://news.metal.com/newscontent/103639265
8. TechCrunch. *Uber users in Austin are getting matched with Waymo robotaxis*, 2025-03-04. https://techcrunch.com/2025/03/04/uber-users-in-austin-are-getting-matched-with-waymo-robotaxis
9. TechCrunch. *Waymo outsources fleet operations to African fintech Moove in Phoenix and Miami*, 2024-12-05. https://techcrunch.com/2024/12/05/waymo-outsources-fleet-operations-to-african-fintech-moove-in-phoenix-and-miami
10. PhocusWire. *Uber, Baidu partner to deploy robotaxis in Asia, Middle East*, 2025-07. https://www.phocuswire.com/uber-baidu-partner-deploy-robotaxis-asia-middle-east
11. InsideEVs. *Uber Wants To Win The Autonomous Vehicle Race. So It's Betting On All Of The Horses*. https://insideevs.com/news/787935/how-uber-plans-to-win-the-autonomous-vehicle-race/
12. BNN Bloomberg. *Uber to invest US\$300 million in EV maker Lucid as part of robotaxi deal*, 2025-07-17. https://www.bnnbloomberg.ca/business/2025/07/17/uber-to-invest-us300-million-in-ev-maker-lucid-as-part-of-robotaxi-deal/
13. Nuro. *Nuro Closes \$203 Million Series E Financing*, Business Wire, 2025-08-21. https://www.businesswire.com/news/home/20250821665495/en/
14. Wayve. *Wayve and Uber Launch First-Ever Autonomous Rides in the UK*, 2026-09-03. https://wayve.ai/press/wayve-uber-launch-autonomous-rides/
15. Wayve. *Wayve and Mercedes-Benz Partner to Bring the Wayve AI Driver to Future Mercedes-Benz Vehicles*, 2026-09-22. https://wayve.ai/press/wayve-mercedes-benz-announce-production-agreement/
16. Wayve. *Wayve secures \$1.5B to deploy its global autonomy platform*（Series D）, 2026-02-25. https://wayve.ai/press/series-d/
17. Wayve. *Series D extension*, 2026-04-15. https://wayve.ai/press/series-d-extension/
18. Wayve. *Series C*, 2024-05-07. https://wayve.ai/press/series-c/
19. Sherwood News. *Robotaxis are the new millennial lifestyle subsidy*（摩根士丹利成本估算与 Obi 车费数据）, 2026-04-20. https://www.sherwood.news/tech/robotaxis-are-the-new-millennial-lifestyle-subsidy/
20. TechCrunch. *The price gap between Waymo and Uber is narrowing*, 2026-01-27. https://techcrunch.com/2026/01/27/the-price-gap-between-waymo-and-uber-is-narrowing
21. Benzinga. BNP Paribas 关于 Robotaxi 运营成本的报道, 2026-09. https://www.benzinga.com/markets/tech/26/09/62058447
22. CleanTechnica. *Waymo's Remote Operations Strategy Highlights Why the Philippines is a Critical Hub*, 2026-02-17. https://cleantechnica.com/2026/02/17/waymos-remote-operations-strategy-highlights-why-the-philippines-is-a-critical-hub/
23. Not a Tesla App. *Tesla FSD Reaches 1.48 Million Active Subscriptions*, 2026-07-23. https://notateslaapp.com/news/4483/tesla-fsd-reaches-148-million-active-subscriptions
24. Not a Tesla App. *Tesla FSD adoption hits 14% as subscriptions soar in Q1*. https://www.notateslaapp.com/news/4030/tesla-fsd-adoption-hits-14-as-subscriptions-soar-in-q1
25. News18a. *Tesla Shifts FSD to Subscription-Only, Buyout Option Remains for Model S/X and Cyberbeast*. https://english.news18a.com/m/news/english_232483.html
26. 投资界. 华为 ADS 高阶功能包降价报道, 2024-07-03. https://news.pedaily.cn/202407/536358.shtml
27. IT 之家. 华为乾崑 ADS 高阶功能包 7 月 1 日起优惠收窄, 2026-06-18. https://www.ithome.com/0/965/744.htm
28. IT 之家. 华为乾崑 ADS Max/Ultra 高阶功能包价格调整, 2026-06-18. https://www.ithome.com/0/966/266.htm
29. CarNewsChina. *BYD released the new God's Eye driving assistance system*, 2025-02-10. https://carnewschina.com/2025/02/10/byd-released-the-new-gods-eye-driving-assistance-system/
30. TechNode. *BYD says its \$10,000 EV can drive automatically without intervention*, 2025-02-11. https://technode.com/2025/02/11/byd-says-its-10000-ev-can-drive-automatically-without-intervention/
31. KrASIA（转载 Nikkei）. *China LiDAR maker Hesai looks to prove Musk wrong with USD 200 model*. https://kr-asia.com/china-lidar-maker-hesai-looks-to-prove-musk-wrong-with-usd-200-model
32. LEDinside（转载 Reuters）. *China's Hesai to Halve Lidar Prices Next Year, Sees Wide Adoption in Electric Cars*, 2024-11. https://www.ledinside.com/node/34820
33. GOV.UK. *Self-driving vehicles set to be on roads by 2026 as Automated Vehicles Act becomes law*, 2024-05-20. https://www.gov.uk/government/news/self-driving-vehicles-set-to-be-on-roads-by-2026-as-automated-vehicles-act-becomes-law
34. legislation.gov.uk. *Automated Vehicles Act 2024*. https://www.legislation.gov.uk/ukpga/2024/10/contents/enacted
35. Bloomberg. *Alphabet's Waymo Valued at More Than \$45 Billion After Funding*, 2024-10-31. https://www.bloomberg.com/news/articles/2024-10-31/alphabet-s-waymo-valued-at-more-than-45-billion-after-funding
36. CnEVPost. *Pony AI debuts on Nasdaq at \$5 billion valuation*, 2024-11-28. https://cnevpost.com/2024/11/28/pony-ai-debuts-on-nasdaq/
37. CarNewsChina. *China's L4 autonomous driving company Pony.ai and WeRide go public in Hong Kong*, 2025-11-06. https://carnewschina.com/2025/11/06/chinas-l4-autonomous-driving-company-pony-ai-and-weride-go-public-in-hong-kong-shares-dip-over-10/
38. 中证网. 地平线港股上市报道, 2024-10-25. https://cs.com.cn/gppd/ggzx/202410/t20241025_6448800.html
39. 澎湃新闻. 地平线登陆港交所, 2024-10. https://www.thepaper.cn/newsDetail_forward_29344014
40. CnEVPost. *LiDAR maker Hesai surges on Hong Kong stock market debut*, 2025-09-16. https://cnevpost.com/2025/09/16/hesai-surges-hk-stock-market-debut/
41. CnEVPost. *Momenta opens books for Hong Kong IPO, seeking \$750 million*, 2026-06-29. https://cnevpost.com/2026/06/29/momenta-hk-ipo-seeking-750-million/
42. Caproasia. *Momenta Global Hong Kong IPO*, 2026-07-08. https://caproasia.com/2026/07/08/china-autonomous-driving-company-momenta-global-hong-kong-ipo-share-price-unchanged-on-day-1-trading-8-7-26-ipo-price-hkd-295-60-closing-hkd-295-60-with-8-9-billion-market-value-raised-751-mil
43. Aurora Innovation. *Aurora Announces Closing of \$483 Million Upsized Public Offering*, Business Wire, 2024-08-02. https://www.businesswire.com/news/home/20240802625548/en/
44. Aurora Innovation. *Form 10-Q for the quarter ended June 30, 2026*. https://www.sec.gov/Archives/edgar/data/0001828108/000182810826000077/aur-20260630.htm
