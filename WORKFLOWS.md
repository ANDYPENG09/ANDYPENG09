# Reproduce four materials R&D workflows

[Profile](https://github.com/ANDYPENG09/ANDYPENG09) · [中文说明](#中文说明)

These examples answer different questions. The first two replay published measurements. The third tests a browser export with synthetic curves. The fourth follows pilot-coated battery electrodes into half-cell measurements. Each uses its own identifiers.

For the commands below, place the [planner](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst), [literature search](https://github.com/ANDYPENG09/catalyst-search-skill) and [carbon project](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering) in sibling directories. Start in `bayesian-optimization-electrocatalyst` with a Python environment and run `python -m pip install -r requirements.txt`. The examples run locally without an agent or API key.

## 1. Does a change in Pt surface area explain ORR activity?

[Evidence and units](https://github.com/ANDYPENG09/catalyst-search-skill/blob/main/examples/ptni-annealing.md) · [Replay method](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/examples/ptni_annealing/README.md)

[Mardle & Du, Figs. 1, 2 and 4](https://pmc.ncbi.nlm.nih.gov/articles/PMC6120042/) report Pt and PtNi nanowires after thermal treatment. The CSV key combines `source_doi` with `condition_id`. For example, `MD18-PtNi-250-24` means PtNi at 250 °C for 24 h. These labels identify published conditions. The paper describes a common parent batch and gives no electrode IDs for this join.

```bash
python examples/ptni_annealing/replay.py ../catalyst-search-skill/examples/ptni-annealing.csv
```

Only `material` and `anneal_C` enter the model. It learns ECSA (m²/g Pt) from the 150 and 350 °C rows. The two 250 °C cases are the only designs left. Check the prediction errors against 7.6 for Pt and 4.8 for PtNi. The near-equal forecasts miss a real difference in the reported values.

For PtNi at 250 °C inspect the reported TEM diameter (8.58 nm), lattice parameter (3.908 Å) and ORR specific activity (855 µA/cm² Pt). Each describes a different property. They are post-treatment observations. To test the coarsening hypothesis, [plan matched controls](https://github.com/ANDYPENG09/catalyst-design-skill/blob/main/templates/design_proposal.md) across independent parent batches and check surface composition as well as morphology.

## 2. What does more BET area cost in char loss?

[Phothong et al., Table A1](https://pmc.ncbi.nlm.nih.gov/articles/PMC8469776/) · [Measured rows, conditions and split](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/examples/co2_activation/README.md)

```bash
case_dir=../ai4ms-porous-carbon-engineering/examples/co2_activation
python scripts/bo_pipeline.py --data "$case_dir/train.csv" --config "$case_dir/config.yaml" --batch 1 --seed 0 --out carbon.json --no-trace
```

Use `source_doi` + `table_run` for traceability. On the C400-90 bamboo-char series, `temperature_c` and `hold_time_min` define a nine-point grid. The planner fits `bet_m2_g` and `burnoff_pct` on six rows. The illustrative ceiling of 50% loss refers to the original **char** mass. Look up the chosen temperature and time in `held_out.csv` and compare all three reported outcomes.

**Next test.** Repeat the 900 and 950 °C conditions at 120 min on independent char preparations, retaining starting and recovered dry masses. A scale-up comparison would also need reactor loading, bed temperatures and gas flow reference conditions. The paper supplies no link to the nanowires in case 1.

## 3. Can a browser result survive a CSV join?

1. Open the [Analysis Workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/#workbench) in a fresh browser profile and select **Load two-sample demo** once. Check only `Demo-A-1` and `Demo-B-1`. Existing history can change the suffix.
2. Save **results.csv** in the planner root and retain **analysis.json**. Check schema `1.0.0` and `metadata.synthetic` for each sample. The CSV omits the origin and full settings. [Export schema](https://github.com/ANDYPENG09/PEMFC-Electrocatalyst-Activity-Analyzer/blob/main/docs/methods-and-exports.md)
3. Import that same CSV into the [quality workbench](https://andypeng09.github.io/PEMFC-Electrocatalyst-Activity-Analyzer/technical-support/) to review test context, or run the [design join](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst#import-electrochemistry-results).

```bash
python scripts/import_analyzer_results.py --design examples/analyzer_demo_design.csv --results results.csv --out joined.csv
```

Expect two rows with unique `sample_id`, `evidence_type=synthetic` and preserved `qc_status`. The design columns describe the curve generator. The example stops before optimization. The planner requires at least three accepted observations.

| Analyzer field | Check |
| --- | --- |
| `ecsa_m2_g` | m²/g Pt. Keep the integration limits, baseline and loading with the data. |
| `ma_0_9V_A_mg` | A/mg Pt at 0.9 V vs RHE. Check background correction and the diffusion plateau. |
| `sa_0_9V_mA_cm2_Pt` | mA/cm² Pt. When both inputs are valid, compare with `100 × mass activity / ECSA`. The [published unit check](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/docs/electrochemistry.md#published-orr-unit-check) uses separate Pt/C samples. |

For a future measured campaign, use the [measured ORR run importer](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/measured-runs.md) to enforce reviewed batch–electrode–run ownership, units and accepted QC, and keep the [support → catalyst → electrode lineage](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/docs/data-lineage.md). Bind each analysis ID to its test run and protocol. Summarize repeated scans before fitting, keep independent preparations distinct and hold out whole batches. Record a selected proposal as pending until a new experiment supplies a result.

## 4. Which calendering condition merits a repeat?

[Warwick NMC622 manufacturing data (CC0 1.0)](https://doi.org/10.17632/wwhm2frfmy.1) · [Reproducible case and source trace](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/tree/main/examples/nmc622_calendering)

```bash
python examples/nmc622_calendering/compare.py
```

Nine high-loading settings link to 27 distinct electrode discs and half-cells. At 120 °C, the medium density setting gave 33.21% mean disc porosity and 68.25 mAh/g at 5C, compared with 29.27% and 59.95 mAh/g for the dense setting. The medium target led all three retrospective temperature/date-block comparisons.

**Next test.** Repeat medium and dense on independent coating batches, retaining process settings, disc properties, crack inspection and paired discharge measurements. The source reports cracks and does not provide per-cell acceptance or independent batch IDs. This is a descriptive battery manufacturing case, not additional ORR training data.

## 中文说明

把三个仓库并排放置，在优化器根目录安装依赖，按上面对应的小节运行。前两条路线是独立的公开实验，第三条使用模拟曲线，第四条是独立的锂电制造实测案例。

1. **退火与活性。** 用 DOI 和条件编号核对 [Pt/PtNi 文献数据](https://github.com/ANDYPENG09/catalyst-search-skill/blob/main/examples/ptni-annealing.md)。只用材料和温度拟合 ECSA。比较 250 °C 的留出结果时，再查看 TEM 直径、晶格参数与比活性。条件编号不能代替批次或电极编号。
2. **工艺与收率。** [竹炭活化案例](https://github.com/ANDYPENG09/ai4ms-porous-carbon-engineering/blob/main/examples/co2_activation/README.md)按 DOI 和表中序号回查。把模型选出的温度、时间与留出表逐项对照。50% 是示例设定的烧失率上限，分母为活化前的炭重。放大验证还要记录装料量、床层温度和气体流量基准。
3. **分析与质控。** 用干净的浏览器环境点击一次「载入双样品示例」，下载 `results.csv` 和 `analysis.json`。运行第 3 节命令，检查编号、单位与质控是否保留。两条模拟记录只验证接口。真实实验要保留载体、催化剂、电极和测试记录的对应关系。下一轮候选经实验验证后，再把新结果纳入分析。
4. **生产与性能。** [NMC622 辊压案例](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/tree/main/examples/nmc622_calendering)对应9组工艺条件和27个电极片/半电池，将辊压设置、孔隙率、倍率容量连起来。三组回顾性温度区组比较均支持优先复测中等密度。独立批次仍需实验验证，不混入催化剂数据。真实 ORR 实验另有[批次、样品与测试编号校验接口](https://github.com/ANDYPENG09/bayesian-optimization-electrocatalyst/blob/main/docs/measured-runs.md)。
