# Y. Peng

[中文介绍](#中文介绍)

I develop electrocatalysts for PEM fuel cells and water electrolysis, and I have worked on membranes for gas separation. My software starts with questions I run into in the lab. Can two catalyst measurements be compared fairly? Which experiment is worth running next?

## Featured demos

### Electrochemistry workbench

Load the example cyclic voltammogram (CV) and change the baseline or integration limits. You can see how the hydrogen-desorption charge affects the calculated electrochemically active surface area (ECSA). For oxygen reduction, the workbench also handles nitrogen-background correction, mass activity and multi-sample comparisons. It runs locally in a browser. [Open the workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/) · [Calculation methods](https://github.com/ANDYPENG09/PEMFC-Electrocatalyst-Activity-Analyzer/blob/main/docs/methods-and-exports.md)

### Porous carbon supports for fuel cells

Compare BET area and pore-size distribution in a synthetic CO₂-etching example, trace each support by sample ID, and see how I would plan the subsequent Pt dispersion and MEA checks. [See the 60-second case](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering#60-second-case-co-etched-carbon-supports)

### Scientific literature and experiment planning

My cloud research assistant uses AnythingLLM to retrieve papers and their test conditions. A separate Python Bayesian optimizer connects through MCP. In the recorded demo it uses **9 synthetic observations to recommend 3 candidate experiments**. I use the papers to interpret the candidates and experimental checks to evaluate them. [Walk through the demo](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/demo/PORTFOLIO.md) · [Code and model](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst) · [IrOₓ batch-validation case](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/irox_screening/README.md)

<details>
<summary>Analysis and model details</summary>

The electrochemistry tools include multi-speed Koutecký–Levich fitting and Pine AfterMath `.paax` data handling. The experiment planner uses a Matérn 5/2 Gaussian process and supports expected improvement, probability of improvement and upper confidence bound, with constraints and uncertainty estimates.

</details>

## Research workflow

```mermaid
flowchart TD
    H["`**Propose a mechanism**
Zotero + AnythingLLM
What should change?`"]
    S["`**Design and synthesize**
DoE with matched controls`"]
    X["`**Which features changed?**
XPS · BET · XRD · TEM`"]
    A["`**Did performance change?**
CV/LSV or mixed-gas tests`"]
    V["`**Test on held-out batches**
Match sample IDs
Ridge vs. Gaussian process`"]
    P["`**Select the next run**
Bayesian optimization
Weigh gain and uncertainty`"]
    H --> S
    S --> X
    S --> A
    X --> V
    A --> V
    V --> P
    P -.->|Test in lab| S

    style H fill:#C7DFFF,stroke:#346899,stroke-width:2px,color:#162C49
    style S fill:#FFE3A1,stroke:#936309,stroke-width:2px,color:#3F2C0A
    style X fill:#C4EAC2,stroke:#417642,stroke-width:2px,color:#1D3924
    style A fill:#E3D3FF,stroke:#7956A5,stroke-width:2px,color:#36244F
    style V fill:#AEE5E2,stroke:#23756F,stroke-width:2px,color:#123C3B
    style P fill:#FFCBCD,stroke:#A34C5C,stroke-width:2px,color:#49232D
```

For example, before relating nitrogen treatment to catalyst activity, I check the carbon support’s surface nitrogen content, compare the fitted N 1s components, and trace the measurements back to the same sample. [XPS workbench](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/tree/main/xps) · [Research cases](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/docs/research-cases.md)

## More work

| Area | What you can explore |
| --- | --- |
| Membrane applications | Check test conditions and GC composition, then compare permeance and separation factor in a synthetic mixed-gas case. [Workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/membrane-gas-support/) · [Methods](https://github.com/ANDYPENG09/membrane-gas-separation-support) |
| Technical support | Review test conditions and specifications, record possible causes and produce a traceable report. [Quality workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/technical-support/) |
| Carbon supports | Recalculate BET area, review pore-size distributions and inspect fitted XPS spectra. [Porous carbon project](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering) |
| Diffraction | Convert XRD files, estimate crystallite size and evaluate PtCo L1₀ ordering. [Toolkit](https://andypeng09.github.io/xrd-toolkit/) · [Size analysis](https://github.com/ANDYPENG09/XRD-Scherrer) · [Ordering analysis](https://github.com/ANDYPENG09/XRD-PtCoOrdering) |
| Literature and research tools | Search electrocatalysis literature, develop a testable catalyst hypothesis and organize sources. [Search](https://github.com/ANDYPENG09/catalyst-search-skill) · [Design](https://github.com/ANDYPENG09/catalyst-design-skill) · [Zotero sync](https://github.com/ANDYPENG09/zotero-ima-sync) |

<details>
<summary>Other engineering projects</summary>

[Hermes cache analytics](https://github.com/ANDYPENG09/hermes-cache-hit-rate) · [Dashboard theme](https://github.com/ANDYPENG09/hermes-gpt-light-theme) · [Concurrent sessions](https://github.com/ANDYPENG09/hermes-multi-task-concurrency-solution) · [API compatibility bridge](https://github.com/ANDYPENG09/opencode-responses-bridge-skill)

</details>

---

## 中文介绍

我做电催化剂和功能膜研发，研究过燃料电池的铂基催化剂、电解水的铱基催化剂，也做过气体分离膜。这里的个人工具主要回答两个实验问题。**已有样品能不能直接比较？下一轮实验优先做哪一组？**

### 用电化学工作台从一条曲线算出活性面积

打开内置 CV 示例，移动积分边界或调整基线，可以看到氢脱附电荷和铂的电化学活性面积（ECSA）随之变化。做氧还原反应（ORR）对比时，还可以扣除氮气背景、核对铂载量，再比较样品的质量活性。计算在浏览器本地完成。 [打开工作台](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/) · [查看计算方法](https://github.com/ANDYPENG09/PEMFC-Electrocatalyst-Activity-Analyzer/blob/main/docs/methods-and-exports.md)

### 用 BET 和孔径分布比较燃料电池碳载体

用一组 CO₂ 刻蚀合成示例比较处理前后的比表面积和孔径分布，按样品编号追溯，再说明下一步怎样验证铂分散和膜电极表现。 [看 60 秒案例](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering#60-second-case-co-etched-carbon-supports)

### 用云端科研助手核对文献、选择下一轮实验

我用 AnythingLLM 搭了个人文献知识库。比如比较两种 IrO₂ 催化剂，可以先查论文里的电解液、参比电极和测试电流密度，再回到引文核对。另一个 Python 工具通过 MCP 调用贝叶斯优化器。公开演示中，**9 条合成观测生成了 3 个待验证实验**。论文用于解释推荐结果，候选方案还要回到实验中检验。 [看演示截图和过程](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/demo/PORTFOLIO.md) · [查看模型与代码](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst) · [IrOₓ 按合成批次验证的案例](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/irox_screening/README.md)

<details>
<summary>测试与建模方法</summary>

电化学工具可处理 Pine AfterMath `.paax` 数据，也支持多转速 Koutecký–Levich 拟合。实验规划器采用 Matérn 5/2 高斯过程，可以结合候选方案的预期改善、约束和不确定性选下一组实验。

</details>

### 我怎样把工具用回研发

我通常先从文献提出假设，设计有对照的实验，再用表征和性能测试分别回答“结构变了吗”和“性能也变了吗”。例如碳载体做了氮改性，我会同时看表面氮含量和 N 1s 分峰比例，核对样品批次，再讨论它与催化活性的关系。做模型验证时，我把同一合成批次放在一起，避免把同批重复测试当成独立新样品。 [研究流程图](#research-workflow) · [XPS 分峰查看工具](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/tree/main/xps)

### 其他项目

| 方向 | 可以演示的工作 |
| --- | --- |
| 膜与气体分离 | 用混合气示例核对气相色谱组成、透过速率和分离因子。 [打开膜分离工作台](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/membrane-gas-support/) |
| 应用与技术支持 | 核对测试条件和规格，记录异常原因及验证步骤，生成可追溯报告。 [打开质量工作台](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/technical-support/) |
| 碳载体与孔结构 | 复算 BET 比表面积，查看孔径分布和 N 1s 拟合结果。 [多孔碳项目](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering) |
| XRD 表征 | 转换衍射文件，估算晶粒尺寸，评估 PtCo 合金的 L1₀ 有序度。 [打开 XRD 工具箱](https://andypeng09.github.io/xrd-toolkit/) |
| 科研资料与实验设计 | 整理电催化文献，把机理假设写成有对照的实验，管理文献来源。 [文献检索](https://github.com/ANDYPENG09/catalyst-search-skill) · [催化剂设计](https://github.com/ANDYPENG09/catalyst-design-skill) · [Zotero 同步](https://github.com/ANDYPENG09/zotero-ima-sync) |
