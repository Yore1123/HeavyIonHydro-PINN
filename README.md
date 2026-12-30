<h1 align="center">HeavyIonHydro-PINN</h1>

<p align="center">
  <strong>Event-by-event (3+1)D relativistic hydrodynamics in heavy-ion collisions</strong><br>
  重离子碰撞中的逐事件 (3+1) 维相对论流体力学演化
</p>

<p align="center">
  <a href="#manuscripts">Papers · 中英文论文</a> &nbsp;·&nbsp;
  <a href="#ideal-hydrodynamics">Cross-system transfer</a> &nbsp;·&nbsp;
  <a href="#viscous-hydrodynamics">Viscous results</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="papers/ideal-3p1d/atlas-3d-64k-zh.pdf">3D atlas · 三维图集</a>
</p>

## How far can we extrapolate from 0–10% U+U collisions?

We trained separate physics-informed neural networks (PINNs) for ideal and viscous hydrodynamics. For this test, each network saw **only the 0–10% most central U+U collisions at 193 GeV** during training. Each network learned from 1,536 initial conditions and the hydrodynamic equations alone. **No simulated flow histories entered training.** We froze the weights before comparing predictions with MUSIC.

**Across nuclei, beam energies and centralities.** The ideal-fluid network predicted the evolution of **Au+Au at 62.4 and 200 GeV** and **Pb+Pb at 2.76 TeV** without retraining. Of the 864 test events, **720 were at 10–60% centrality**, so all three conditions differed from training. The mean relative energy-density discrepancy from MUSIC was **about 8.22%** for those 720 events. [Results by centrality](#ideal-hydrodynamics)

**Viscous evolution from central to peripheral U+U.** The viscous network predicted all ten fields in U+U events out to 50–60% centrality. The mean energy-density discrepancy rose from **1.138%** at 0–10% to **2.286%** at 20–30% and **10.603%** at 50–60%. [Flow and stress results](#viscous-hydrodynamics)

<p align="center">
  <a href="assets/figures/viscous-centrality.png"><img src="assets/figures/viscous-centrality.png" width="740" alt="Viscous energy-density surfaces in U+U at 6.6 fm/c. Rows show 0–10%, 20–30% and 50–60% centrality. Columns compare MUSIC with the same three trained networks across all rows."></a>
</p>

**Follow the C1 column down the rows.** The same network trained only on 0–10% events predicts all three U+U collisions at 6.6 fm/c. For comparison, we trained W1 on 0–60% and P1 on 50–60%. The percentages in the figure describe individual events at one time. The averages above cover the full evolution. [Viscous study, Fig. 3](papers/viscous-3p1d/manuscript-en.pdf)

## Manuscripts

| Study | Manuscript | Supplementary information |
| --- | --- | --- |
| **Viscous** · Learning viscous relativistic fluid evolution from collision geometry and hydrodynamic equations | [English](papers/viscous-3p1d/manuscript-en.pdf) · [中文](papers/viscous-3p1d/manuscript-zh.pdf) | [English](papers/viscous-3p1d/supplement-en.pdf) · [中文](papers/viscous-3p1d/supplement-zh.pdf) |
| **Ideal** · Direct prediction of relativistic fluid evolution across nuclear collision systems | [English](papers/ideal-3p1d/manuscript-en.pdf) · [中文](papers/ideal-3p1d/manuscript-zh.pdf) | [English](papers/ideal-3p1d/supplement-en.pdf) · [中文](papers/ideal-3p1d/supplement-zh.pdf) |

[**3D field atlas · 理想流体三维演化图集**](papers/ideal-3p1d/atlas-3d-64k-zh.pdf) (中文, 53 MB) follows 24 events at six proper times each, covering four collision conditions and six centrality classes.

<details>
<summary>中文研究简介</summary>

理想流体模型的训练样本仅有 **1,536 个中心度为 0–10% 的 U+U 事件**（193 GeV）。固定权重后，模型直接预测 Au+Au（62.4 和 200 GeV）及 Pb+Pb（2.76 TeV）在 0–60% 中心度范围内的逐事件三维演化。训练只使用初始条件和流体力学方程，MUSIC 演化结果仅用于检验。

- **同时跨中心度、碰撞体系和能量外推。** 864 个 Au+Au 和 Pb+Pb 测试事件中，有 720 个位于训练范围以外的 10–60% 中心度区间。在这 720 个事件上，能量密度相对 MUSIC 的平均偏差约为 **8.22%**。在全部 864 个事件上，0–10% 训练模型的平均偏差为 **7.276%**，将训练样本分布扩展到 0–60% 后为 **5.529%**。
- **粘滞流体的跨中心度外推。** 我们也仅用 0–10% 的 U+U 事件训练了粘滞流体模型。固定权重后，在 20–30%、30–40% 和 50–60% 的 U+U 事件上，能量密度平均偏差分别为 **2.286%、4.101% 和 10.603%**。此外，我们还在 Au+Au 和 Pb+Pb 外周碰撞中检验了模型识别大偏差事件的能力。

</details>

## Ideal hydrodynamics

### What happens when the system, energy and centrality all change?

We compared two training ranges at a fixed budget of 1,536 U+U events and 64,000 updates. We evaluated the frozen models on the same Au+Au and Pb+Pb events. Each centrality class contains **144 events**, with 48 each from Au+Au at 200 GeV, Au+Au at 62.4 GeV and Pb+Pb at 2.76 TeV.

**Mean relative energy-density discrepancy from MUSIC**

| Test centrality | Trained on 0–10% U+U | Trained on 0–60% U+U |
| --- | ---: | ---: |
| 0–10% | **2.551%** | 3.470% |
| 10–20% | **3.320%** | 3.961% |
| 20–30% | **4.369%** | 4.534% |
| 30–40% | 6.261% | **5.376%** |
| 40–50% | 9.868% | **6.913%** |
| 50–60% | 17.284% | **8.921%** |
| All 864 events | 7.276% | **5.529%** |

Only the first row lies within the 0–10% training range. We calculated **8.22%** by averaging the five equally populated classes from 10–20% through 50–60% in the first model column. [Ideal Supplementary Table 4, p. S6](papers/ideal-3p1d/supplement-en.pdf)

**Training only on central events gave smaller mean discrepancies even at 10–20% and 20–30%.** Broader training helped most at 50–60%, where the mean fell from 17.284% to 8.921%. Across all 864 events, the energy-weighted RMS velocity difference was $0.01807\,c$ for central training and $0.01521\,c$ for broad training.

### How does changing nuclei compare with changing centrality?

At 0–10% centrality, the mean energy-density discrepancy was **2.664%** on new U+U events and ranged from **2.401% to 2.678%** on Au+Au and Pb+Pb. Changing only the centrality class within U+U had a larger effect. It reached **19.995%** at 50–60%. [Ideal study, Figs. 3–4](papers/ideal-3p1d/manuscript-en.pdf)

![Mean energy-density and velocity discrepancies for Au+Au and Pb+Pb, grouped by matched training and test centrality ranges.](assets/figures/ideal-transfer.png)

**Read each column vertically.** Here the training and test centrality ranges match. The left column uses 144 central events, the middle column all 864 events, and the right column 144 peripheral events. [Ideal study, Fig. 4](papers/ideal-3p1d/manuscript-en.pdf)

<details>
<summary>Compare 24 events across collision systems and centralities at 6.6 fm/c</summary>

![MUSIC, network and difference surfaces for U+U, two Au+Au energies and Pb+Pb, from the most central to the most peripheral bin tested.](assets/figures/ideal-collision-systems.png)

Each group of three rows shows MUSIC, the same network trained on **0–60% U+U**, and the signed difference. Each column spans ten percentage points of centrality. [Ideal study, Fig. 6](papers/ideal-3p1d/manuscript-en.pdf) · [Full 3D atlas](papers/ideal-3p1d/atlas-3d-64k-zh.pdf)

</details>

## Viscous hydrodynamics

### How far does the central model extrapolate in U+U?

We tested the viscous operator **C**, trained only at 0–10% centrality, on **288 U+U events at 193 GeV**. Of these, 240 were outside its training range. The mean energy-density discrepancy stayed below 2.3% through the 20–30% class. Shear stress showed larger relative discrepancies in every class.

| Test centrality | Energy density | Velocity ($c$) | Shear stress | Bulk pressure |
| --- | ---: | ---: | ---: | ---: |
| 0–10% | 1.138% | 0.00509 | 10.20% | 2.11% |
| 10–20% | 1.403% | 0.00610 | 13.32% | 2.37% |
| 20–30% | 2.286% | 0.00864 | 16.18% | 3.61% |
| 30–40% | 4.101% | 0.01380 | 20.53% | 6.54% |
| 40–50% | 6.469% | 0.02213 | 27.25% | 11.06% |
| 50–60% | 10.603% | 0.03869 | 38.96% | 19.11% |

Each row covers 48 test events. Percentages are relative $L^2$ discrepancies from MUSIC. Velocity is the energy-weighted root-mean-square difference in three-velocity. [Viscous Supplementary Table 4, p. S6](papers/viscous-3p1d/supplement-en.pdf)

<details>
<summary>Follow a central U+U event from 2.6 to 10.6 fm/c</summary>

<p align="center">
  <a href="assets/figures/viscous-energy-density.png"><img src="assets/figures/viscous-energy-density.png" width="660" alt="Energy-density surfaces in one central U+U collision. MUSIC and the network show transverse expansion at three successive times. The right column shows their signed difference."></a>
</p>

**Viscous expansion of a central U+U collision at 193 GeV.** The rows show the same event at 2.6, 6.6 and 10.6 fm/c, from top to bottom. The first two columns compare MUSIC with the first fit of C (C1). Red and blue mark where C1 predicts higher and lower energy densities, respectively. The relative discrepancy over the full volume grows from 0.71% to 1.85% in this event. [Viscous study, Fig. 1](papers/viscous-3p1d/manuscript-en.pdf)

![The x and y components of transverse velocity on a common energy-density surface, with the network minus MUSIC shown at right.](assets/figures/viscous-transverse-flow.png)

**Transverse flow at 6.6 fm/c.** For the central event shown above, the colours give $v_x$ and $v_y$ on the surface where the MUSIC energy density equals 10% of its peak. The difference panels use a narrower scale of $\pm 0.02\,c$. [Viscous study, Fig. 2](papers/viscous-3p1d/manuscript-en.pdf)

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

## Method

For each event we supply the transverse positions and weights of the participating nucleons and the beam rapidity. The ideal operator receives no nuclear species or centrality labels. At a point $(x,y,\eta_s)$, the operator encodes the surrounding geometry and predicts the coefficients of a continuous expansion in proper time. Evaluating this expansion at any $0.6 \leq \tau \leq 10.6$ fm/c requires no time stepping or refitting for a new event.

Both models impose the initial conditions exactly. They preserve transverse rotations and reflections, as well as beam interchange combined with rapidity reversal.

| Model | Ideal fluid · 4 fields | Viscous fluid · 10 fields |
| --- | --- | --- |
| Independent fields | Energy density and three spatial components of the four-velocity | The same four fields, five independent components of shear stress and the bulk pressure |
| Training equations | Energy–momentum conservation | Energy–momentum conservation coupled to shear and bulk relaxation equations |

The viscous operator learns two successive corrections to its initial prediction. The first uses the event geometry and predicted history. The second also uses field derivatives. Both corrections retain the continuous time representation.

## Scope and availability

We compare fields with MUSIC under a fixed initial-condition prescription. Energy-density discrepancies are relative $L^2$ norms over the full three-dimensional comparison grid. For evolution averages we score each prediction separately, then average over 25 post-initial times, three independent fits and the test events. The initial frame is excluded. A single prediction uses one fit.

The full Au+Au and Pb+Pb comparison across six centrality classes is for **ideal hydrodynamics**. In the viscous study, we varied beam rapidity at fixed Au+Au geometry and tested whether energy imbalance could identify large prediction errors in peripheral Au+Au and Pb+Pb events. [Viscous study, Tables 3–4](papers/viscous-3p1d/manuscript-en.pdf) · [Viscous Supplementary Table 8](papers/viscous-3p1d/supplement-en.pdf)

This repository contains the [manuscripts, supplements and atlas](papers/) and the [figures shown above](assets/figures/). It does not include training or inference code, model checkpoints or simulation datasets.

---

<!-- Official marks: https://www.ccnu.edu.cn/xxgk/hdbs.htm | https://admissions.cuhk.edu.cn/page/29 | https://www.gsi.de/en/media-news/mediathek/gsi_corporate_design -->
<p align="center">
  <a href="https://www.ccnu.edu.cn/"><img src="assets/logos/ccnu-footer.svg" width="33.33%" alt="Central China Normal University"></a><a href="https://www.cuhk.edu.cn/en"><img src="assets/logos/cuhk-shenzhen-footer.svg" width="33.33%" alt="The Chinese University of Hong Kong, Shenzhen"></a><a href="https://www.gsi.de/en/start/news"><img src="assets/logos/gsi-footer.svg" width="33.33%" alt="GSI Helmholtz Centre for Heavy Ion Research"></a>
</p>
