# AI 与自动驾驶系统安全标准

ISO 26262 与 ISO 21448 回答了"部件坏了怎么办"和"功能不够好怎么办"，却没有回答"一个由数据训练出来的驾驶系统如何证明自己足够安全"。本节梳理 2020–2026 年间为此出现的新一代标准与法规：AI 安全、安全案例、场景化评估、ADS 型式认证以及中国 L3/L4 强制性国标。

功能安全（ISO 26262：ASIL、V 字开发、FMEA/FTA）与预期功能安全（ISO 21448：已知/未知不安全场景、触发条件）的基础内容见 [§2.6 系统安全保障](safety.md)，本节不再重复，只讨论它们**之上**的一层：当被保护的对象是一个 L3/L4 自动驾驶系统、尤其是一个端到端（E2E）或 VLA 模型时，行业用什么框架来组织论证、由谁来认可这套论证。


## 1. 为什么需要"第二代"安全标准

传统汽车安全标准建立在三个隐含前提上：

1. **需求可以完整写出来**——每个功能都有明确的输入输出规格；
2. **失效来自故障**——硬件随机失效或软件系统性错误，可以通过冗余和流程消除；
3. **有一个人类驾驶员兜底**——系统出错时驾驶员能接管。

L3/L4 自动驾驶系统同时打破了这三点：机器学习组件的行为由数据刻画而非规格书定义（前提 1 失效）；即使所有部件都"正常工作"，模型仍可能在训练分布外输出错误结果（前提 2 失效）；L4 没有驾驶员，L3 的驾驶员也只在接管请求后才需要响应（前提 3 失效）。

因此，新一代标准把重心从"流程是否合规"转向**"论证是否可信"**：

| 关注点 | 传统做法 | 新一代标准的回应 |
| --- | --- | --- |
| AI 组件的不确定性 | 无专门要求 | ISO/PAS 8800：AI 安全生命周期、数据集作为安全工作产品 |
| 系统整体是否足够安全 | 以符合 ISO 26262 为主 | UL 4600 / ISO/TS 5083：以安全案例（Safety Case）为核心的整体论证 |
| 测试是否充分 | 里程数、需求覆盖 | ISO 34502 / 34503：基于 ODD 与场景的覆盖论证 |
| 上路后是否仍然安全 | 召回机制 | UL 4600 的 SPI、UN R185 与 GB 44721 的在役监测与事件报告 |

!!! note "标准 ≠ 法规"
    ISO、UL 文件是**自愿性标准**，本身没有法律强制力；UN Regulation（1958 协定）在采用它的缔约方是**型式认证的强制要求**；GTR（1998 协定）是需各国转化的**全球技术法规**；中国 GB（无 /T）为**强制性国家标准**。监管法规往往不直接引用 ISO 条款，但其要求的安全案例、安全管理体系在实践中通常用这些标准的方法来满足。


## 2. 标准与法规全景对比

| 名称 | 类型 | 发布方 | 适用对象 / 自动化等级 | 核心内容 | 状态（截至 2026-10） |
| --- | --- | --- | --- | --- | --- |
| ISO/PAS 8800:2024 | 公开可用规范（PAS） | ISO TC22/SC32 | 量产道路车辆中使用 AI 的安全相关 E/E 系统（不限等级） | AI 安全生命周期、AI 安全需求、数据、V&V、运行期监测 | 已发布（2024-12，第 1 版） |
| UL 4600 第 3 版 | 自愿性标准 | UL Standards & Engagement | 无人监督运行的自主产品（含 Robotaxi、自动驾驶卡车） | 安全案例的内容与评估准则、SPI | 已发布（2023-03） |
| ISO/TS 5083:2025 | 技术规范（TS） | ISO | L3、L4 ADS（含卡车、客车，不含摩托车） | 安全设计、验证与确认、部署后活动，含网络安全考量 | 已发布（2025-04，第 1 版） |
| ISO 34502:2022 | 国际标准 | ISO | ADS，适用于封闭式高速公路 | 场景化安全评估框架 | 已发布（2022-11） |
| ISO 34503:2023 | 国际标准 | ISO | 主要面向 L3、L4 ADS | ODD 分层分类法与描述规则 | 已发布（2023-08） |
| UN R157（ALKS） | UN 法规（1958 协定） | UNECE WP.29 | L3 高速公路车道保持 | 01 系列修订后支持 130 km/h 与自动变道 | 生效（原版 2021-01，01 系列 2023-01） |
| UN R171（DCAS） | UN 法规（1958 协定） | UNECE WP.29 | L2 驾驶员控制辅助系统 | 驾驶员监测、系统发起机动、安全管理体系 | 生效（原版 2024-09，01 系列 2025-09）；02 系列 2026-06 通过 |
| UN R185 + GTR No. 26（ADS） | UN 法规 + 全球技术法规 | UNECE WP.29 | L3–L5 ADS | 安全管理体系、安全案例、多支柱验证、在役监测与报告 | 2026-06-24 通过 |
| GB/T 44721—2024 | 推荐性国家标准 | 国家标准委 / 工信部 | L3、L4 ADS | ADS 通用技术要求 | 已被 GB 44721—2026 全部代替 |
| GB 44721—2026 | 强制性国家标准 | 市场监管总局、国家标准委（工信部组织起草） | M、N 类车辆的 L3、L4 ADS | 技术要求、安全保障要求、检验方法 | 已批准发布，2027-07-01 实施 |
| EU AI Act（(EU) 2024/1689） | 欧盟法规 | 欧盟 | 作为车辆安全部件的 AI 系统 | 高风险 AI 要求，经型式认证立法间接适用 | 已生效；Annex I 产品类高风险义务推迟至 2028-08-02 |

下图展示这些文件在生命周期中的位置——标准主要支撑"如何做"，法规主要规定"向谁证明"，两者通过安全案例衔接：

```mermaid
flowchart LR
    subgraph DEF["① 定义"]
        ODD["ODD 规格<br/>ISO 34503"]
    end
    subgraph DEV["② 设计与开发"]
        FS["功能安全 / SOTIF<br/>ISO 26262 · ISO 21448"]
        AI["AI 组件安全<br/>ISO/PAS 8800"]
        ADS["ADS 安全设计<br/>ISO/TS 5083"]
    end
    subgraph VV["③ 验证与确认"]
        SC["场景化安全评估<br/>ISO 34502"]
    end
    subgraph ARG["④ 安全论证"]
        CASE["安全案例 + SPI<br/>UL 4600"]
    end
    subgraph REG["⑤ 准入与在役监管"]
        UN["UN R157 / R171 / R185<br/>GTR No. 26"]
        CN["GB 44721—2026"]
        EU["EU 型式认证 + AI Act"]
    end
    ODD --> FS & AI & ADS
    FS & AI & ADS --> SC
    SC --> CASE
    CASE --> UN & CN & EU
    UN & CN & EU -. 在役数据 / 事件报告 .-> CASE
    CASE -. SPI 违例触发改进 .-> ODD
```


## 3. ISO/PAS 8800：道路车辆中的 AI 安全

[§2.6](safety.md) 已经给出 ISO/PAS 8800 各阶段 AI 特有要求的速览表，这里补充其**定位与边界**。

### 3.1 基本信息

- **全称**：ISO/PAS 8800:2024 *Road vehicles — Safety and artificial intelligence*，2024 年 12 月发布，172 页，由 ISO TC22/SC32 负责；
- **文件类型**：PAS（Publicly Available Specification）是 ISO 在技术快速演进时采用的"预标准"形式，成熟度低于正式 IS，定期复审后可能转为国际标准；
- **适用范围**：量产道路车辆（不含轻便摩托车）中**使用 AI 的安全相关 E/E 系统**；特殊用途车辆（如残障人士专用车辆）的特有系统除外；
- **关注的风险**：AI 元素的**输出不足（output insufficiencies）**、系统性错误和随机硬件错误在整车层面导致的非预期安全相关行为；
- **车外 AI**：与车外 AI 元素（如云端模型）的交互也在考虑范围内，但这些车外元素本身的开发不在范围内；
- **技术边界**：以机器学习为主，不针对具体网络结构给出方法，也不涉及基于 AI 的软件工具。

### 3.2 与 ISO 26262 / ISO 21448 的分工

ISO/PAS 8800 不替代前两者，而是在它们之上增加 AI 专用的"插件"：

| 问题 | 由谁回答 |
| --- | --- |
| 运行 AI 模型的 SoC 发生随机硬件故障 | ISO 26262（硬件度量、安全机制） |
| AI 所在系统的整车级功能不足与触发条件 | ISO 21448（SOTIF） |
| AI 安全需求如何从系统需求中导出、数据集如何规格化与验证、模型输出不足如何度量与缓解、运行期如何监测 | ISO/PAS 8800 |

!!! tip "工程含义"
    ISO/PAS 8800 最大的变化是把**数据集提升为与代码同等地位的安全工作产品**：数据集需要有需求、有设计、有验证、有版本和变更管理。这与 [端到端数据与训练](../algorithm/end_to_end_data_training.md) 中的数据闭环工程实践直接对应。


## 4. UL 4600：以安全案例为中心的评估标准

### 4.1 版本演进

| 版本 | 发布时间 | 主要变化 |
| --- | --- | --- |
| 第 1 版 | 2020-04 | 全球首个面向无人驾驶自主产品的整体安全评估标准 |
| 第 2 版 | 2022-03 | 根据早期应用反馈修订 |
| 第 3 版 | 2023-03 | 将自动驾驶卡车纳入范围，补充可自主运行车辆（单车或车队）的安全论证 |

### 4.2 核心思想

UL 4600 与 ISO 26262 的根本区别在于：它**不规定怎么开发**，而是规定**安全案例里必须讨论哪些主题、评估者如何判断论证是否可信**。它是"目标导向"（goal-based）的：

- 开发者可以采用任何技术路线（模块化、端到端、混合），只要安全案例能自洽地论证"不存在不合理风险"；
- 标准给出大量"必须考虑"的主题清单（ODD、感知、预测、规划、车队运营、维护、网络安全等），开发者需要逐条说明如何覆盖、或为何不适用；
- 要求进行**独立评估**（independent assessment）。

### 4.3 安全性能指标（SPI）

SPI（Safety Performance Indicator）是 UL 4600 最具特色的机制：安全案例中的每一条关键**假设**都应配套一个可在运行中度量的指标，当指标越过阈值时，说明假设可能已不成立，必须触发调查和改进。

| 安全案例中的假设 | 可能的 SPI | 违例后的动作 |
| --- | --- | --- |
| 感知对行人的漏检率低于目标值 | 影子模式/离线复核中的漏检事件率 | 启动数据挖掘与模型回归 |
| ODD 内暴雨天气占比很低 | 运营中遇到超出 ODD 降雨强度的频次 | 收紧 ODD 或补充验证 |
| 远程协助响应足够快 | 远程协助请求的响应时间分位数 | 调整人力配置或运营范围 |
| 仿真结果能代表真实道路 | 仿真与实车对同一场景结果的偏差 | 重新标定仿真工具链 |

SPI 让安全案例从一份"上市前文件"变成一个**持续更新的活文档**（living document）。这一思想后来被 UN R185 的在役监测与报告要求以法规形式吸收。


## 5. ISO 34502 / ISO 34503：场景化安全评估与 ODD 规格

[§2.7 系统测试与验证](testing.md) 介绍了场景化测试的工程方法（OpenSCENARIO、场景分类、关键场景挖掘），本节聚焦两项 ISO 标准提供的**论证框架**。两者同属 ISO 3450x 系列，标题均以 *Test scenarios for automated driving systems* 开头。

### 5.1 ISO 34503:2023——ODD 规格

- **全称**：*Road vehicles — Test scenarios for automated driving systems — Specification for operational design domain*，2023 年 8 月发布；
- **内容**：给出描述 ODD 运行条件的**分层分类法（taxonomy）**——包括静态属性（道路、基础设施等）与动态属性（天气、交通参与者等）——以及按该分类法书写 ODD 规格的规则；
- **适用**：主要面向 L3、L4 ADS；
- **不包括**：ODD 属性的测试程序与运行期监测要求。

统一的 ODD 语言是所有后续工作的地基：安全案例的 Context、场景库的参数空间、法规要求的"ODD 声明"都依赖它。

### 5.2 ISO 34502:2022——场景化安全评估框架

- **全称**：*Road vehicles — Test scenarios for automated driving systems — Scenario based safety evaluation framework*，2022 年 11 月批准；
- **内容**：为产品开发阶段的 ADS 提供基于场景的安全评估框架指南；
- **适用**：ISO/SAE PAS 22736 定义的 ADS、第 1 类和第 2 类车辆，适用于**封闭式高速公路**（limited access highways）；
- **不包括**：误用、人机界面、网络安全，以及舒适性、能耗、交通效率等非安全问题。

!!! warning "适用边界"
    ISO 34502 当前版本明确限定在封闭式高速公路。把它直接套用到城区 Robotaxi 或城区 NOA 上时，需要在安全案例中说明场景空间的扩展方法及其充分性，而不能简单宣称"符合 ISO 34502"。


## 6. ISO/TS 5083:2025：ADS 安全设计、验证与确认

- **全称**：ISO/TS 5083:2025 *Road vehicles — Safety for automated driving systems — Design, verification and validation*，2025 年 4 月发布；
- **前身**：ISO/TR 4804:2020（基于业界白皮书 *Safety First for Automated Driving*），5083 将其从技术报告升级为技术规范；
- **范围**：为证明 L3、L4 ADS（按 ISO/SAE PAS 22736 定义）的安全性提供指导，覆盖**安全设计（safety by design）、验证与确认、部署后活动**，并包含网络安全考量；适用于乘用车、卡车和客车，不含摩托车和轻便摩托车；
- **不包括**：开发阶段（如道路测试期间）的安全；
- **定位**：如果说 UL 4600 规定"安全案例里要讨论什么"，ISO/TS 5083 则更接近"ADS 的安全工程应该怎么做"——它在 ADS 的整体框架下与 ISO 26262、ISO 21448、ISO/SAE 21434 等既有标准配合使用。

在实践中，ISO/TS 5083 与 UL 4600 常被组合使用：前者指导工程活动、产出证据，后者用于组织论证并接受独立评估。


## 7. UNECE WP.29：从 ALKS 到全球 ADS 法规

[§2.10 政策与法律法规](regulation.md) 已介绍 WP.29 的组织结构及 R155/R156，这里聚焦与自动驾驶直接相关的三条法规线。

### 7.1 UN R157：ALKS（L3）

| 阶段 | 时间 | 内容 |
| --- | --- | --- |
| 原版 | 2020-06 通过，2021-01-22 生效 | 全球首个 L3 型式认证法规，高速公路车道保持，最高 60 km/h |
| 01 系列修订 | 2022-06 通过，2023-01-04 生效 | 最高速度提升至 **130 km/h**，增加**自动变道**等规定，范围扩展到更多 M、N 类车辆 |

R157 是"功能专用"型法规：它只批准一种特定功能（高速车道保持），因此难以覆盖城区 L3 或 L4。这正是后来需要通用 ADS 法规的原因。

### 7.2 UN R171：DCAS（L2）

DCAS（Driver Control Assistance Systems，驾驶员控制辅助系统）是对 L2 组合辅助驾驶的型式认证法规，其核心前提是**驾驶员始终处于控制地位**：

| 阶段 | 时间 | 关键内容 |
| --- | --- | --- |
| 原版 | 2024-09-22 生效 | 建立 DCAS 基本要求，强调驾驶员监测与防误用 |
| 01 系列修订 | 2025-03 通过，**2025-09-26** 起对适用缔约方具有约束力 | 允许在高速公路上由**系统发起机动**（如变道），前提是未暂停手握方向盘请求 |
| 02 系列修订 | **2026-06** WP.29 第 199 次会议通过 | 将系统发起机动扩展到**非高速公路环境**及**暂停手握请求（脱手）**期间；加强驾驶员脱离监测与警告；增加限速辅助、安全车距辅助；要求**多支柱验证、制造商安全管理体系、安全关键事件报告与定期报告**；软件升级与 R156 对齐 |

!!! warning "DCAS 与 ADS 的边界之争"
    在 GRVA 讨论 02 系列时，挪威提出：脱手与系统发起机动的扩展可能让 DCAS "过于接近 ADS"。这一争议值得关注——当 L2 系统能脱手并自主变道时，驾驶员的实际监控能力是否还能支撑"驾驶员负责"的法律前提，正是 [§2.8 典型事故](incidents.md) 中多起 L2 事故暴露的问题。值得注意的是，02 系列首次把**安全管理体系与多支柱验证**这类原本属于 ADS 的要求引入了 L2 法规。

### 7.3 UN R185 与 GTR No. 26：全球 ADS 法规

经过约十年的工作，WP.29 于 **2026 年 6 月 24 日**通过了首个全球 ADS 法规框架，包括两个并行文件：

- **UN Regulation No. 185**（1958 协定）：ADS 车辆型式认证法规，在采用它的缔约方具有强制力；
- **UN GTR No. 26**（1998 协定）：ADS 全球技术法规，由各国（包括美国、中国等非 1958 协定型式认证体系国家）通过本国立法转化。

同次会议还通过了约 90 项现有 UN 法规的修订，使其能适用于没有方向盘或踏板的车辆。

据公开解读，该框架的主要要求包括：

| 要素 | 要求 |
| --- | --- |
| 适用范围 | 能在 ODD 内执行全部动态驾驶任务的 ADS，涵盖 L3 至 L5 |
| 安全水平 | 不低于"称职且谨慎的人类驾驶员"，不存在不合理风险 |
| 安全管理体系（SMS） | 覆盖全生命周期、接受审核，义务延伸至供应商与服务提供方 |
| 安全案例 | 技术中立、基于性能，以安全案例论证不存在不合理风险 |
| 验证方法 | 虚拟仿真、封闭场地与真实道路多支柱验证；虚拟测试工具链需满足可信度要求 |
| 动态驾驶任务 | 避免与安全相关物体碰撞、遵守交通法规、管理人机转换、执行安全回退并应对可预见误用 |
| 在役监测与报告 | 配备 ADS 数据存储系统（DSSAD），关键事件及时报告，年度提交安全性能数据 |
| 车载学习 | 框架假设不存在会改变驾驶行为的实时车载学习 |

!!! note "配套文件仍在完善"
    与 R185/GTR 26 配套的《指南与解释文件》（Guidance and Interpretation Document）计划于 2026 年下半年完成。欧盟已有自己的 ADS 型式认证法规 (EU) 2022/1426；第三方机构预计制造商在欧盟可在两者之间选择，二者在 ODD、数据记录和定期核查方面的具体要求存在差异。


## 8. 中国：从推荐性标准到 L3/L4 强制性国标

### 8.1 GB/T 44721—2024 → GB 44721—2026

| 文件 | 性质 | 时间 | 说明 |
| --- | --- | --- | --- |
| GB/T 44721—2024《智能网联汽车 自动驾驶系统通用技术要求》 | 推荐性 | 2024-09-29 发布并实施 | 首个 ADS 通用技术要求国标 |
| 《智能网联汽车 自动驾驶系统安全要求》征求意见稿 | 强制性（草案） | 2026-02-12 起公开征求意见（与另四项强标同批） | 工信部组织起草，TC114/SC34 归口 |
| **GB 44721—2026《智能网联汽车 自动驾驶系统安全要求》** | **强制性** | 2026-07-30 批准发布（2026-08-04 公布），**2027-07-01 实施** | 全部代替 GB/T 44721—2024 |

GB 44721—2026 是中国**首个针对 L3、L4 自动驾驶系统的强制性国家标准**，适用于搭载 L3 和/或 L4 ADS 的 M 类、N 类车辆。根据工信部征求意见时的说明，标准内容包括：

- **技术要求**：动态驾驶任务执行能力、最小风险策略、人机交互（L3 需监测驾驶员接管能力）等；
- **安全保障要求**：覆盖设计、生产到使用的全生命周期，包括安全方针、风险管理、安全保障与持续改进等企业能力；
- **同一型式判定**规则；
- **检验方法**：安全保障要求检验、**安全档案审查**和**确认试验**（场地、道路与仿真）。

据媒体报道，新申请型式批准的车型自实施之日起执行，已获批车型自实施之日起第 13 个月开始执行。中国参与牵头了 UN ADS GTR 的起草，官方表示该强标与 GTR 核心技术内容保持一致，并对 L3、L4 提出了更细化的要求。

!!! tip "与 L2 强标的关系"
    同期发布的 GB 47955—2026《智能网联汽车 组合驾驶辅助系统安全要求》规范 L2（详见 [§2.10](regulation.md)）。两项强标共同划定了"辅助驾驶"与"自动驾驶"的法定边界——这与 UNECE 层面 R171（L2）和 R185（ADS）的分工相对应。

### 8.2 "安全档案"与安全案例

GB 44721 的"安全档案审查 + 企业安全保障能力检验"在结构上与 R185 的"安全案例 + 安全管理体系"相呼应：监管机构不再只看样车测试结果，而是审查企业**如何论证**系统安全、以及**是否具备持续保障安全的组织能力**。对国内企业而言，按 ISO/TS 5083 与 UL 4600 的方法组织论证，可以较好地同时服务国内准入与海外认证。


## 9. EU AI Act 与车辆型式认证的衔接

欧盟《人工智能法》（Regulation (EU) 2024/1689）对汽车的影响常被误读为"所有车载 AI 都要单独做 AI Act 合规"。实际机制更为间接：

1. **车辆属于 Annex I Section B**：车辆型式认证框架 (EU) 2018/858 与通用安全法规 (EU) 2019/2144 被列入 AI Act Annex I 的 Section B；
2. **Article 2(2) 限定适用条款**：对 Section B 产品中的高风险 AI 系统，AI Act 只有少数条款直接适用（主要是 Article 6(1) 的高风险分类及修订各行业立法的条款），而**不直接适用**第三章的大部分高风险义务；
3. **通过型式认证立法落地**：AI Act 修订了相关车辆法规，要求委员会今后在型式认证框架下制定涉及 AI 安全部件的授权/实施法案时，**考虑** AI Act 对高风险 AI 系统的强制要求（数据治理、技术文档、记录、透明度、人类监督、准确性与鲁棒性等）；
4. **时间表**：2026 年 7 月 27 日生效的《数字综合法案（AI 部分）》(Regulation (EU) 2026/1744) 将嵌入受监管产品（Annex I）的高风险 AI 系统义务适用日推迟至 **2028 年 8 月 2 日**；对 Section B 中的车辆而言，具体要求仍取决于型式认证立法下的后续授权/实施法案。

!!! note "实践含义"
    对车企而言，AI Act 的要求最终会以**型式认证技术要求**的形式出现，而非另起一套 AI 合规认证。ISO/PAS 8800 覆盖的数据集管理、AI 安全需求和运行期监测，正好是将来满足这些要求的自然证据来源。


## 10. 如何为端到端 / VLA 系统构建安全案例

端到端与 VLA 模型把感知、预测、规划合并进一个网络，导致传统"按模块分配安全需求"的论证结构失效。上述标准并未禁止端到端架构——UL 4600、ISO/TS 5083 和 R185 都是**技术中立**的——但都要求开发者**自己证明**论证是充分的。工程侧的安全层、OOD 检测、影子模式与分阶段发布见 [安全与部署体系](../algorithm/end_to_end_safety_deployment.md)，评估指标见 [算法评估与验证指标](../algorithm/metrics_validation.md)。下面给出一个可行的顶层论证结构：

```mermaid
flowchart TD
    G0["G0：端到端/VLA 驾驶系统在声明的 ODD 内<br/>不存在不合理风险"]
    C0["C0：ODD 规格（ISO 34503 分类）<br/>+ 风险接受准则"]
    S1["S1：按危害来源分解论证"]
    G1["G1：安全架构兜底<br/>运行时监控 + 规则化安全层 + MRM"]
    G2["G2：AI 组件的性能不足<br/>已降至可接受水平"]
    G3["G3：场景化 V&V 覆盖充分<br/>且仿真工具链可信"]
    G4["G4：部署后持续有效<br/>SPI 监控 + 变更管理"]
    E1["证据：ISO 26262 安全层开发<br/>FMEA/FTA、HIL"]
    E2["证据：ISO/PAS 8800 数据集规格<br/>AI 安全需求、OOD 测试"]
    E3["证据：ISO 34502 场景库<br/>闭环仿真 + 场地 + 道路"]
    E4["证据：UL 4600 SPI 仪表板<br/>事件报告、OTA 回归门禁"]
    G0 --- C0
    G0 --> S1
    S1 --> G1 & G2 & G3 & G4
    G1 --> E1
    G2 --> E2
    G3 --> E3
    G4 --> E4
```

各分支的要点：

| 分支 | 论证思路 | 主要依据 |
| --- | --- | --- |
| G1 安全架构 | 不试图证明大模型"永远正确"，而是证明一个**可验证的安全层**（规则化轨迹检查、RSS 类安全包络、独立的 MRM 通道）能拦截危险输出；安全层本身按 ISO 26262 开发 | ISO 26262、ISO/TS 5083 |
| G2 AI 组件 | 把模型输出不足当作 SOTIF 危害处理：定义 AI 安全需求（如特定目标类别的漏检率上限）、规格化训练与测试数据集、按 ODD 子域分项报告性能、在分布外输入上验证置信度与 OOD 检测 | ISO/PAS 8800、ISO 21448 |
| G3 验证充分性 | 以 ODD 分类法定义场景参数空间，用场景覆盖而非里程数论证充分性；对仿真（尤其是神经渲染、世界模型生成的场景）给出可信度论证 | ISO 34502、ISO 34503、R185 多支柱验证 |
| G4 运行持续性 | 每条关键假设配一个 SPI；任何模型更新都视为新版本，重跑回归并更新安全案例；不在车端进行改变驾驶行为的在线学习 | UL 4600、R185 在役监测、UN R156、GB 44721 安全保障要求 |

!!! warning "端到端系统的三个论证难点"
    1. **需求可追溯性**：模块化系统可以把"不闯红灯"追溯到交通灯识别模块；端到端模型中这条需求分散在整个网络里，只能通过**行为级测试**与**安全层兜底**间接证明。
    2. **版本漂移**：一次重训可能改变成千上万个场景中的行为。安全案例必须说明，哪些证据在模型更新后可以复用、哪些必须重新生成。
    3. **语言模态引入的新危害**（VLA 特有）：语言推理链可能产生看似合理但错误的解释，指令输入可能成为新的攻击面。这些危害需要在 HARA/SOTIF 分析中显式列出，并与 [网络安全](cybersecurity.md) 的 TARA 联动。


## 11. 小结

- ISO 26262 / 21448 仍是地基，但已不足以单独支撑 L3/L4 与端到端系统的安全论证；
- ISO/PAS 8800 解决 **AI 组件**层面，ISO 34502/34503 解决**场景与 ODD** 层面，ISO/TS 5083 与 UL 4600 解决**系统整体论证**层面；
- 法规层面，UNECE 在 2026 年形成了 R171（L2）+ R157（高速 L3）+ R185/GTR 26（通用 ADS）的完整谱系；中国以 GB 47955（L2）+ GB 44721（L3/L4）两项强标形成对应结构；
- 所有新框架的共同点是：**安全案例 + 安全管理体系 + 在役监测**——安全不再是一次性的认证，而是贯穿运营全过程的持续论证。


## 参考资料

1. ISO. *ISO/PAS 8800:2024 Road vehicles — Safety and artificial intelligence*. 2024-12. <https://www.iso.org/standard/83303.html>
2. ISO. *ISO/TS 5083:2025 Road vehicles — Safety for automated driving systems — Design, verification and validation*. 2025-04. <https://www.iso.org/standard/81920.html>
3. ISO. *ISO 34502:2022 Road vehicles — Test scenarios for automated driving systems — Scenario based safety evaluation framework*. <https://www.iso.org/standard/78951.html>
4. ISO. *ISO 34503:2023 Road vehicles — Test scenarios for automated driving systems — Specification for operational design domain*. <https://www.iso.org/standard/78952.html>
5. UL Standards & Engagement. *2023 in Review*（UL 4600 第 3 版发布）. <https://ulse.org/wp-content/uploads/2025/05/UL_Standards__Engagement_2023_in_Review.pdf>
6. D. Ratiu, T. Rohlinger, T. Stolte, S. Wagner. *Towards an Argument Pattern for the Use of Safety Performance Indicators*. arXiv:2410.00578, 2024. <https://arxiv.org/abs/2410.00578>
7. GlobalAutoRegs. *UN R157 (ALKS) — Modifications*. <https://globalautoregs.com/rules/247/modifications>
8. United Nations. *C.N.539.2025.TREATIES-XI.B.16.171：UN Regulation No. 171 修订生效通知*. 2025-10. <https://treaties.un.org/doc/Publication/CN/2025/CN.539.2025-Eng.pdf>
9. GlobalAutoRegs. *UN R171 (DCAS) 02 Series of Amendments*. <https://globalautoregs.com/rules/269/modifications/2631>
10. GlobalAutoRegs. *GRVA-25-05：ADAS Task Force Status Report*. 2026-05. <https://globalautoregs.com/documents/42464>
11. UNECE. *UNECE adopts first-ever global rules allowing fully autonomous vehicles*. 2026-06. <https://unece.org/sustainable-development/press/unece-adopts-first-ever-global-rules-allowing-fully-autonomous>
12. Bennett Jones. *First Global Regulatory Framework For Autonomous Vehicles: Key Takeaways For Canada And The Auto Industry*. 2026-08. <https://www.bennettjones.com/Insights/Blogs/2026/08/First-Global-Regulatory-Framework-For-Autonomous-Vehicles>
13. TÜV Rheinland. *Globally Harmonized Regulations for Automated Driving Systems*. 2026-07. <https://www.tuv.com/press/en/press-releases/new-un-regulation-for-automated-driving-systems.html>
14. 工业和信息化部. *公开征求《智能网联汽车 自动驾驶系统安全要求》等五项强制性国家标准的意见*. 2026-02. <https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_84f95e0c2e664ca0b2be8d37360fbd45.html>
15. 新华网. *规范提升自动驾驶系统安全 工业和信息化部公开征求意见*. 2026-02-13. <https://www.news.cn/politics/20260213/52c7f57af7514014b6d2d12bc6c20f70/c.html>
16. 全国标准信息公共服务平台. *智能网联汽车 自动驾驶系统安全要求（计划号 20256778-Q-339）*. <https://std.samr.gov.cn/gb/search/gbDetailed?id=473DB2F0DC56BDA1E06397BE0A0AB1B7>
17. IT之家. *GB 44721—2026《智能网联汽车 自动驾驶系统安全要求》发布*. 2026-08. <https://www.ithome.com/0/985/665.htm>
18. Automotive World. *China issues mandatory standard for automated driving*. 2026-08. <https://www.automotiveworld.com/news/china-issues-mandatory-standard-for-automated-driving/>
19. Regulation (EU) 2024/1689（AI Act）Article 2. <https://artificialintelligenceact.eu/article/2/>
20. Regulation (EU) 2024/1689（AI Act）Recital 49. <https://artificialintelligenceact.eu/recital/49/>
21. Hunton Andrews Kurth. *EU Digital Omnibus on AI Enters into Force*. 2026-07. <https://www.hunton.com/privacy-and-cybersecurity-law-blog/eu-digital-omnibus-on-ai-enters-into-force>
