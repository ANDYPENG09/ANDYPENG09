# Y. Peng · Applied AI for Science

[中文介绍](#中文介绍) · [Reproduce the examples](https://github.com/ANDYPENG09/ANDYPENG09/blob/main/WORKFLOWS.md)

I’m a materials and process engineer focused on experimental materials development, process scale-up and industrial technical applications. My work spans electrocatalysts for fuel cells and water electrolysis, functional membranes, and materials characterization. I use AI and scientific software to connect material design, process data, experimental validation and the next engineering decision. **When a process changes, which measurements explain the change in performance?**

**Try it in the browser.** [Open the electrochemistry workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/), select **Load Example Data** and **Calculate ECSA**. Open **Advanced Integration Settings**, change the upper limit from 0.40 to 0.35 V and recalculate. The same cyclic voltammogram (CV) gives a different estimate of electrochemically active surface area. Keep the limits and baseline with the result. [Methods and exports](https://github.com/ANDYPENG09/PEMFC-Electrocatalyst-Activity-Analyzer/blob/main/docs/methods-and-exports.md)

**Follow a published experiment.** PtNi nanowires annealed for 24 h at 350 °C had less accessible Pt area than those treated at 150 °C, yet higher oxygen reduction activity per unit Pt area. [Compare the reported TEM, XRD and electrode results](https://github.com/ANDYPENG09/catalyst-search-skill/blob/main/examples/ptni-annealing.md) or [replay the two withheld 250 °C results](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/ptni_annealing/README.md).

## Research workflow

```mermaid
flowchart LR
    D["Material &<br/>mechanism"] --> S["Design &<br/>synthesis"]
    S --> C["Structure &<br/>performance"]
    S --> P["Process &<br/>production"]
    P --> C
    C --> Q["Trace data<br/>& check units"]
    Q --> B["Rank next<br/>experiments"]
    B -->|Lab test| S
    style D fill:#e1ebf5,stroke:#6686a3,color:#20384c
    style S fill:#f4e9d4,stroke:#a48a58,color:#493b22
    style P fill:#eeeef2,stroke:#848495,color:#393b48,stroke-width:2px
    style C fill:#e0efe5,stroke:#668f77,color:#203f33
    style Q fill:#eae5f4,stroke:#8d7ca7,color:#3c3155
    style B fill:#dceeed,stroke:#598986,color:#1d403f
```

**Lab process data.** [Nine published CO₂ activation runs](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/examples/co2_activation/README.md) pair BET area with char loss. **Process & production data.** The [activation record](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/data/templates/activation_runs.csv) defines gas flow, temperature, hold time and dry mass in/out. The next software integration step is to compare yield and batch variation across scales using matched runs.

### Core projects

| Engineering question | What you can use today |
| --- | --- |
| Which mechanism is worth testing? | [Screen papers](https://github.com/ANDYPENG09/catalyst-search-skill) by test conditions, separate [electrode and cell evidence](https://github.com/ANDYPENG09/catalyst-search-skill/blob/main/examples/acidic-oer.md), then [design a matched control](https://github.com/ANDYPENG09/catalyst-design-skill). |
| Did the carbon support change? | [Compare synthetic CO₂ etching cases](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering#60-second-case-co-etched-carbon-supports) by BET area and pore distribution. Review [XPS N 1s fits](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/tree/main/xps) and [sample identity checks](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/docs/research-cases.md). |
| What changed in the crystal structure? | [XRD toolkit demos](https://andypeng09.github.io/xrd-toolkit/) are pinned snapshots. Use the standalone [converter](https://github.com/ANDYPENG09/XRD-FileConventor), [domain size](https://github.com/ANDYPENG09/XRD-Scherrer) and [PtCo ordering](https://github.com/ANDYPENG09/XRD-PtCoOrdering) tools for analysis. |
| Can I compare performance? | [Compare CV and background-corrected ORR](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/#workbench) by sample ID. For [mixed-gas membranes](https://github.com/ANDYPENG09/membrane-gas-separation-support), check GC composition and pressure before comparing permeance. [Two incomplete literature runs](https://github.com/ANDYPENG09/membrane-gas-separation-support/blob/main/examples/literature-cases.md) show when to stop. |
| Which experiment comes next? | [Validate by synthesis batch](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/irox_screening/README.md) and review uncertainty in the [Bayesian planner](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst). The [recorded AnythingLLM + MCP demo](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/demo/PORTFOLIO.md) uses 9 synthetic observations to propose 3 tests. |

### Materials R&D Agent Skills

[Materials R&D Engineering Skills](https://github.com/ANDYPENG09/materials-rd-engineering-skills) adds four stand-alone, prompt-based decisions to the calculation tools: [choose the next experiment](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-next-experiment), [reconcile characterization reports](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-characterization-review), [assess lab-to-pilot transfer](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-pilot-transfer), and [evaluate independent batch evidence](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-batch-evidence). Each includes an illustrative case and a reusable decision workflow.

### Supporting tools

[Quality and troubleshooting workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/technical-support/) · [Zotero sync](https://github.com/ANDYPENG09/zotero-ima-sync)

<details>
<summary>Analysis methods and software utilities</summary>

The analyzer supports Pine AfterMath `.paax` and multi-speed Koutecký–Levich fitting. The planner supports a Matérn 5/2 Gaussian process, constraints and several acquisition rules.

[Hermes cache analytics](https://github.com/ANDYPENG09/hermes-cache-hit-rate) · [Dashboard theme](https://github.com/ANDYPENG09/hermes-gpt-light-theme) · [Concurrent sessions](https://github.com/ANDYPENG09/hermes-multi-task-concurrency-solution) · [API compatibility bridge](https://github.com/ANDYPENG09/opencode-responses-bridge-skill)

</details>

---

## 中文介绍

我是材料与工艺工程师，专注于实验材料研发、工艺放大与工业技术应用，涉及燃料电池和电解水催化剂、功能膜与材料表征。我用 AI 和科学软件串联材料设计、工艺数据、实验验证与研发决策。**工艺调整后，哪些表征结果能解释性能变化？**

**动手算一次。** 打开[电化学工作台](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/)，点「载入示例数据」和「计算 ECSA」。展开「高级积分设置」，把上限从 0.40 V 改为 0.35 V 再算一次。同一条 CV 得到的铂活性面积会变，比较样品时要一起核对基线和积分区间。[计算方法](https://github.com/ANDYPENG09/PEMFC-Electrocatalyst-Activity-Analyzer/blob/main/docs/methods-and-exports.md)

**看一组公开实验。** PtNi 纳米线分别在 150 和 350 °C 退火 24 小时。高温组的铂活性面积更小，单位铂活性面积上的氧还原活性却更高。[核对形貌、晶格和电化学数据](https://github.com/ANDYPENG09/catalyst-search-skill/blob/main/examples/ptni-annealing.md) · [用 250 °C 的两项实测值检查预测](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/ptni_annealing/README.md)

### 研发流程与核心项目

[流程图](#research-workflow) · [数据字段与复现步骤](https://github.com/ANDYPENG09/ANDYPENG09/blob/main/WORKFLOWS.md#中文说明)

| 实验问题 | 现在可以做什么 |
| --- | --- |
| 怎样验证机理？ | [查阅文献](https://github.com/ANDYPENG09/catalyst-search-skill)，区分电极和整槽结果，再[设计对照实验](https://github.com/ANDYPENG09/catalyst-design-skill)。 |
| 工艺改变了哪些材料特征？ | 用 [CO₂ 刻蚀模拟数据](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering#60-second-case-co-etched-carbon-supports)比较 BET 比表面积与孔径分布，用 [XPS 工具](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/tree/main/xps)核对表面氮含量与 N 1s 分峰占比。 |
| 晶体结构怎么变？ | [XRD 在线演示](https://andypeng09.github.io/xrd-toolkit/)保留了旧版本。实际分析请用独立版[格式转换](https://github.com/ANDYPENG09/XRD-FileConventor)、[相干衍射畴尺寸估算](https://github.com/ANDYPENG09/XRD-Scherrer)和 [PtCo 有序度分析](https://github.com/ANDYPENG09/XRD-PtCoOrdering)。 |
| 性能能直接比较吗？ | [电化学分析](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/#workbench)先核对背景和铂载量。[膜分离工作台](https://github.com/ANDYPENG09/membrane-gas-separation-support)可下载后离线运行，先核对气相色谱组成和分压，再比较渗透性能。[两组文献数据](https://github.com/ANDYPENG09/membrane-gas-separation-support/blob/main/examples/literature-cases.md)展示了哪些缺项会让计算暂停。 |
| 下一轮做哪组？ | [按合成批次验证模型](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/irox_screening/README.md)，再看[贝叶斯优化](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst)给出的候选与不确定性。[文献检索与优化演示](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/demo/PORTFOLIO.md)用 9 条模拟观测提出 3 组待验证实验。 |

**实验室工艺数据。** [九组公开 CO₂ 活化实验](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/examples/co2_activation/README.md)可同时比较比表面积与烧失率。**工艺与生产数据。** [活化记录模板](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/data/templates/activation_runs.csv)已列出气体流量、温度、保温时间和进出料干重。后续软件集成将进一步支持不同规模的配对批次、收率及批间波动比较。

### 材料研发 Agent Skills

[材料研发与工程验证技能集](https://github.com/ANDYPENG09/materials-rd-engineering-skills)：从[选择下一组实验](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-next-experiment)、[多方法表征互证](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-characterization-review)到[小试、中试工艺转移](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-pilot-transfer)和[独立批次稳定性评价](https://github.com/ANDYPENG09/materials-rd-engineering-skills/tree/main/skills/materials-batch-evidence)。四个方法可独立使用，与计算工具互补。

### 辅助工具

电化学工具支持 Pine AfterMath `.paax` 文件和多转速 Koutecký–Levich 拟合。优化器可在约束条件下比较候选方案。

[质量与技术支持工作台](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/technical-support/) · [Zotero 同步](https://github.com/ANDYPENG09/zotero-ima-sync)
