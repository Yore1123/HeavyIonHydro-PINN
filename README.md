<h1 align="center">HeavyIonHydro-PINN</h1>

<p align="center">
  <strong>Event-by-event (3+1)D relativistic hydrodynamics in heavy-ion collisions</strong><br>
  重离子碰撞中的逐事件 (3+1) 维相对论流体力学演化
</p>

<p align="center">
  <a href="#manuscripts">Papers · 中英文论文</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#viscous-hydrodynamics">Viscous results</a> &nbsp;·&nbsp;
  <a href="#ideal-hydrodynamics">Ideal results</a> &nbsp;·&nbsp;
  <a href="papers/ideal-3p1d/atlas-3d-64k-zh.pdf">3D atlas · 三维图集</a>
</p>

Given the positions and weights of the participating nucleons and the beam rapidity, we predict how the quark–gluon plasma expands in each collision. **Our neural operators learn from initial conditions and hydrodynamic equations alone.** They predict the fluid fields at a requested position and time without stepping through the preceding evolution. No simulated flow histories enter training. We use MUSIC simulations for independent tests.

The [viscous study](#viscous-hydrodynamics) follows the coupled evolution of energy density, flow and dissipative stresses. The [ideal study](#ideal-hydrodynamics) tests predictions across collision systems, beam energies and centralities, as well as at new spatial coordinates.

<p align="center">
  <a href="assets/figures/viscous-energy-density.png"><img src="assets/figures/viscous-energy-density.png" width="660" alt="Energy-density surfaces in one central U+U collision. MUSIC and the network show transverse expansion at three successive times. The right column shows their signed difference."></a>
</p>

**Viscous expansion of a central U+U collision at 193 GeV.** The rows show the same event at 2.6, 6.6 and 10.6 fm/c, from top to bottom. The first two columns compare MUSIC with a network trained on central events (C1). Red and blue mark where C1 predicts higher and lower energy densities, respectively. The relative discrepancy over the full volume grows from 0.71% to 1.85% in this event. [Viscous study, Fig. 1](papers/viscous-3p1d/manuscript-en.pdf)

## Manuscripts

| Study | Manuscript | Supplementary information |
| --- | --- | --- |
| **Viscous** · Learning viscous relativistic fluid evolution from collision geometry and hydrodynamic equations | [English](papers/viscous-3p1d/manuscript-en.pdf) · [中文](papers/viscous-3p1d/manuscript-zh.pdf) | [English](papers/viscous-3p1d/supplement-en.pdf) · [中文](papers/viscous-3p1d/supplement-zh.pdf) |
| **Ideal** · Direct prediction of relativistic fluid evolution across nuclear collision systems | [English](papers/ideal-3p1d/manuscript-en.pdf) · [中文](papers/ideal-3p1d/manuscript-zh.pdf) | [English](papers/ideal-3p1d/supplement-en.pdf) · [中文](papers/ideal-3p1d/supplement-zh.pdf) |

[**3D field atlas · 理想流体三维演化图集**](papers/ideal-3p1d/atlas-3d-64k-zh.pdf) (中文, 53 MB) follows 24 events at six proper times each, covering four collision conditions and six centrality classes.

<details>
<summary>中文研究简介</summary>

我们根据参与碰撞的核子在横平面上的位置、权重以及束流快度，预测夸克胶子等离子体的逐事件三维演化。模型严格满足初始条件，仅依靠流体力学方程训练。训练完成后，同一模型可直接给出新事件在指定时空点的流体场，无需逐步推进时间或针对每个事件重新训练。MUSIC 的演化结果仅用于独立检验。

- **粘滞流体**研究能量密度、流速、剪切应力和体粘滞压的耦合演化。我们比较了不同中心度下各物理量与 MUSIC 的偏差。在 16 个配对的外周 U+U 事件中，仅用外周事件训练的模型局部守恒残差更小，但跨中心度训练的模型在每个事件上预测的末时刻能量密度都更接近 MUSIC。
- **理想流体**研究模型在不同碰撞体系、能量、中心度和空间分辨率下的预测能力。仅用 193 GeV、0–10% 中心度的 U+U 事件训练，模型就能直接预测不同能量下 Au+Au 和 Pb+Pb 碰撞从中心到外周的演化。在相同的 864 个测试事件上，将 U+U 训练样本的中心度范围从 0–10% 扩展到 0–60% 后，能量密度相对 MUSIC 的平均偏差从 7.28% 降至 5.53%。

</details>

## Method

Each physics-informed neural network (PINN) learns a map from collision geometry to fluid evolution that it can reuse across events. At a point $(x,y,\eta_s)$, the operator encodes the surrounding geometry and predicts the coefficients of a continuous expansion in proper time. Evaluating this expansion at any $0.6 \leq \tau \leq 10.6$ fm/c requires no time stepping or refitting for a new event.

Both models impose the initial conditions exactly. They preserve transverse rotations and reflections, as well as beam interchange combined with rapidity reversal.

| Model | Ideal fluid · 4 fields | Viscous fluid · 10 fields |
| --- | --- | --- |
| Independent fields | Energy density and three spatial components of the four-velocity | The same four fields, five independent components of shear stress and the bulk pressure |
| Training equations | Energy–momentum conservation | Energy–momentum conservation coupled to shear and bulk relaxation equations |

The viscous operator learns two successive corrections to its initial prediction. The first uses the event geometry and predicted history. The second also uses field derivatives. Both corrections retain the continuous time representation.

## Viscous hydrodynamics

### How closely do the fields agree with MUSIC?

**Energy density agrees more closely than shear stress.** We trained on 0–10% U+U collisions at 193 GeV and tested on 48 held-out events in the same class. The values below are mean relative $L^2$ discrepancies from MUSIC. We averaged the discrepancies over 25 post-initial times, three independent fits and the 48 events.

| Energy density | Shear stress | Bulk pressure |
| ---: | ---: | ---: |
| 1.14% | 10.20% | 2.11% |

![The x and y components of transverse velocity on a common energy-density surface, with the network minus MUSIC shown at right.](assets/figures/viscous-transverse-flow.png)

**Transverse flow at 6.6 fm/c.** For the central event shown above, the colours give $v_x$ and $v_y$ on the surface where the MUSIC energy density equals 10% of its peak. The difference panels use a narrower scale of $\pm 0.02\,c$. [Viscous study, Fig. 2](papers/viscous-3p1d/manuscript-en.pdf)

We also applied the same model, trained only on 0–10% U+U events, to five more centrality classes without retraining. The mean energy-density discrepancy was 2.29% at 20–30% and rose to 10.60% at 50–60%.

<details>
<summary>Compare the viscous fields across six U+U centrality classes</summary>

| Test centrality | Energy density | Velocity ($c$) | Shear stress | Bulk pressure |
| --- | ---: | ---: | ---: | ---: |
| 0–10% | 1.138% | 0.00509 | 10.20% | 2.11% |
| 10–20% | 1.403% | 0.00610 | 13.32% | 2.37% |
| 20–30% | 2.286% | 0.00864 | 16.18% | 3.61% |
| 30–40% | 4.101% | 0.01380 | 20.53% | 6.54% |
| 40–50% | 6.469% | 0.02213 | 27.25% | 11.06% |
| 50–60% | 10.603% | 0.03869 | 38.96% | 19.11% |

Each row covers 48 test events. Percentages are relative $L^2$ discrepancies from MUSIC. Velocity is the energy-weighted root-mean-square difference in three-velocity. [Viscous Supplementary Table 4, p. S6](papers/viscous-3p1d/supplement-en.pdf)

<p align="center">
  <a href="assets/figures/viscous-centrality.png"><img src="assets/figures/viscous-centrality.png" width="740" alt="Viscous energy-density surfaces in U+U at 6.6 fm/c. Rows show 0–10%, 20–30% and 50–60% centrality. Columns compare MUSIC with the same three trained networks across all rows."></a>
</p>

**Three U+U events at 6.6 fm/c.** The first column shows MUSIC. Each of the other columns follows one network across the three events. C1, W1 and P1 were trained on 0–10%, 0–60% and 50–60% U+U collisions, respectively. The percentages in the figure refer to individual events at this time. [Viscous study, Fig. 3](papers/viscous-3p1d/manuscript-en.pdf)

</details>

### Does a smaller conservation residual predict a better final state?

On **all 16 matched peripheral U+U events** (50–60% centrality), the model trained only on peripheral collisions had a smaller local conservation residual. The model trained across 0–60% centrality nevertheless predicted the final energy density more accurately in every event.

| Training centrality | Mean local conservation residual $R$ | Mean energy-density discrepancy at 10.6 fm/c |
| --- | ---: | ---: |
| 0–60% | 0.04700 | **4.070%** |
| 50–60% | **0.03587** | 13.605% |

The table reports paired comparisons on the standard grid. A local residual measures the size of a violation. Its sign and location also affect how much energy imbalance accumulates over the evolution. [Viscous study, Table 1](papers/viscous-3p1d/manuscript-en.pdf)

![Energy density at 6.6 and 10.6 fm/c in a peripheral U+U event. The broadly trained network W1 agrees more closely with MUSIC than the peripheral model P1.](assets/figures/viscous-peripheral-event.png)

**A single peripheral event on a finer grid.** The panels compare MUSIC with the first fits trained on 0–60% (W1) and 50–60% (P1) centrality at a transverse resolution of $225 \times 225$ cells. The two rightmost columns show each prediction minus MUSIC. [Viscous study, Fig. 6](papers/viscous-3p1d/manuscript-en.pdf)

## Ideal hydrodynamics

### Can a network trained on uranium collisions predict gold and lead collisions?

We trained on U+U at 193 GeV and froze the network weights before testing on Au+Au at 62.4 and 200 GeV and Pb+Pb at 2.76 TeV. For the models trained across 0–60% centrality, the mean relative $L^2$ discrepancy in energy density was **5.53%** across **864 events**. The energy-weighted root-mean-square difference in three-velocity was $0.0152\,c$.

![Energy-density and velocity discrepancies by collision system for three matched training and test centrality ranges.](assets/figures/ideal-transfer.png)

**Transfer across nuclei and beam energies.** Each column matches the training and test centrality ranges. The middle column covers all 864 events. The outer columns cover the central and peripheral subsets. [Ideal study, Fig. 4](papers/ideal-3p1d/manuscript-en.pdf)

A network trained **only on 0–10% U+U collisions** also predicted all 864 Au+Au and Pb+Pb events without retraining. For the 720 events at 10–60% centrality, the network had to extrapolate across centrality, nuclear species and beam energy simultaneously.

<details>
<summary>Compare training on 0–10% and 0–60% U+U using the same 864 test events</summary>

Both training sets contained 1,536 U+U events. Each test class combines 48 events from each of the three Au+Au and Pb+Pb collision conditions. The table gives mean relative energy-density discrepancies from MUSIC.

| Test centrality | Trained on 0–10% U+U | Trained on 0–60% U+U |
| --- | ---: | ---: |
| 0–10% | **2.551%** | 3.470% |
| 10–20% | **3.320%** | 3.961% |
| 20–30% | **4.369%** | 4.534% |
| 30–40% | 6.261% | **5.376%** |
| 40–50% | 9.868% | **6.913%** |
| 50–60% | 17.284% | **8.921%** |
| All 864 events | 7.276% | **5.529%** |

The 0–10% model gave smaller mean discrepancies through 20–30% centrality. Broader training helped most at 50–60%. For the model trained only on 0–10% events, the mean discrepancy across the 720 events outside its training centrality range was about 8.22%. We calculated this by averaging the five equally populated classes from 10–20% to 50–60% in the first model column. [Ideal Supplementary Table 4, p. S6](papers/ideal-3p1d/supplement-en.pdf)

</details>

<details>
<summary>Compare 24 events across collision systems and centralities at 6.6 fm/c</summary>

![MUSIC, network and difference surfaces for U+U, two Au+Au energies and Pb+Pb, from the most central to the most peripheral bin tested.](assets/figures/ideal-collision-systems.png)

Each group of three rows shows MUSIC, the same network trained on 0–60% U+U, and the signed difference. Each column spans ten percentage points of centrality. [Ideal study, Fig. 6](papers/ideal-3p1d/manuscript-en.pdf) · [Full 3D atlas](papers/ideal-3p1d/atlas-3d-64k-zh.pdf)

</details>

### Can the same network predict fields on a finer grid?

We queried the model trained on 0–60% U+U events at three transverse resolutions, $75 \times 75$, $150 \times 150$ and $225 \times 225$. The network evaluated each coordinate directly from the participating nucleons, without interpolating a coarse prediction.

On the finest grid, we compared 44,104 new points per rapidity layer with the 5,625 points shared with the coarse grid, all within the same transverse region. Across 24 U+U events, the mean energy-density discrepancy from the fine-grid MUSIC solution was **6.4678% at the new points** and **6.4680% at the shared points**. [Ideal study, Fig. 5 and accompanying text](papers/ideal-3p1d/manuscript-en.pdf)

## Scope and availability

We compare fluid fields with MUSIC under a fixed initial-condition prescription. The ideal study covers six centrality classes in all four collision conditions. The viscous study reports the full six-class comparison for U+U, with separate tests of beam rapidity in Au+Au and of peripheral event ranking in Au+Au and Pb+Pb. [Viscous study, Tables 3–4](papers/viscous-3p1d/manuscript-en.pdf)

This repository contains the [manuscripts, supplements and atlas](papers/) and the [figures shown above](assets/figures/). It does not include training or inference code, model checkpoints or simulation datasets.

---

<!-- Official marks: https://www.ccnu.edu.cn/xxgk/hdbs.htm | https://admissions.cuhk.edu.cn/page/29 | https://www.gsi.de/en/media-news/mediathek/gsi_corporate_design -->
<p align="center">
  <a href="https://www.ccnu.edu.cn/"><img src="assets/logos/ccnu-footer.svg" width="33.33%" alt="Central China Normal University"></a><a href="https://www.cuhk.edu.cn/en"><img src="assets/logos/cuhk-shenzhen-footer.svg" width="33.33%" alt="The Chinese University of Hong Kong, Shenzhen"></a><a href="https://www.gsi.de/en/start/news"><img src="assets/logos/gsi-footer.svg" width="33.33%" alt="GSI Helmholtz Centre for Heavy Ion Research"></a>
</p>
