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

We predict how the quark–gluon plasma expands in a new collision from the positions and weights of the participating nucleons and the beam rapidity. **The neural operators learn from initial conditions and hydrodynamic equations alone.** We use MUSIC simulations for independent tests. No simulated flow histories enter training.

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

我们从两束原子核中参与碰撞的核子横向位置、权重和束流快度出发，预测夸克胶子等离子体的三维演化。模型严格满足初始条件，训练时只使用流体力学方程提供的物理约束。训练完成后，同一模型可直接预测新事件在指定时空点的流体场，无需针对每个事件重新训练或逐步推进时间。MUSIC 的演化结果仅用于独立检验。

- **粘滞流体**研究同时求解能量动量守恒方程、剪切应力与体粘滞压的弛豫方程。在 16 个配对的外周 U+U 事件中，仅用外周事件训练的模型在每个事件上都有更小的局部守恒残差，但跨中心度训练的模型在每个事件上的末时刻能量密度都更接近 MUSIC。
- **理想流体**研究检验模型能否跨碰撞系统迁移。仅用 U+U 事件训练的模型，无需重新训练即可预测不同能量下 Au+Au 和 Pb+Pb 的流体演化。在 864 个测试事件中，能量密度与 MUSIC 结果之间的平均相对偏差为 5.53%。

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

**Energy density agrees more closely than shear stress.** We tested the central model on 48 held-out U+U collisions at 193 GeV and 0–10% centrality. The values below are mean relative $L^2$ discrepancies from MUSIC. We averaged the discrepancies over 25 post-initial times, three independent fits and the 48 events.

| Energy density | Shear stress | Bulk pressure |
| ---: | ---: | ---: |
| 1.14% | 10.20% | 2.11% |

![The x and y components of transverse velocity on a common energy-density surface, with the network minus MUSIC shown at right.](assets/figures/viscous-transverse-flow.png)

**Transverse flow at 6.6 fm/c.** For the central event shown above, the colours give $v_x$ and $v_y$ on the surface where the MUSIC energy density equals 10% of its peak. The difference panels use a narrower scale of $\pm 0.02\,c$. [Viscous study, Fig. 2](papers/viscous-3p1d/manuscript-en.pdf)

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

<details>
<summary>Compare 24 events across collision systems and centralities at 6.6 fm/c</summary>

![MUSIC, network and difference surfaces for U+U, two Au+Au energies and Pb+Pb, from the most central to the most peripheral bin tested.](assets/figures/ideal-collision-systems.png)

Each group of three rows shows MUSIC, the same network trained on U+U, and the signed difference. Each column spans ten percentage points of centrality. [Ideal study, Fig. 6](papers/ideal-3p1d/manuscript-en.pdf) · [Full 3D atlas](papers/ideal-3p1d/atlas-3d-64k-zh.pdf)

</details>

## Scope and availability

The comparisons quantify agreement with MUSIC under a fixed initial-condition prescription. The two studies use different event samples and training ranges, so their headline discrepancies cannot be compared directly.

This repository contains the [manuscripts, supplements and atlas](papers/) and the [figures shown above](assets/figures/). It does not include training or inference code, model checkpoints or simulation datasets.

---

<!-- Official marks: https://www.ccnu.edu.cn/xxgk/hdbs.htm | https://admissions.cuhk.edu.cn/page/29 | https://www.gsi.de/en/media-news/mediathek/gsi_corporate_design -->
<table align="center">
  <tr>
    <td align="center" valign="middle" width="33%">
      <a href="https://www.ccnu.edu.cn/"><img src="assets/logos/ccnu.png" width="96" alt="华中师范大学校徽"></a>
    </td>
    <td align="center" valign="middle" width="34%">
      <a href="https://www.cuhk.edu.cn/en"><img src="assets/logos/cuhk-shenzhen.png" width="96" alt="香港中文大学（深圳）校徽"></a>
    </td>
    <td align="center" valign="middle" width="33%">
      <a href="https://www.gsi.de/en/start/news"><img src="assets/logos/gsi.png" width="136" alt="德国亥姆霍兹重离子研究中心 GSI 标志"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <strong>华中师范大学</strong><br>
      <a href="https://www.ccnu.edu.cn/">Central China Normal University</a>
    </td>
    <td align="center" valign="top">
      <strong>香港中文大学（深圳）</strong><br>
      <a href="https://www.cuhk.edu.cn/en">The Chinese University of Hong Kong, Shenzhen</a>
    </td>
    <td align="center" valign="top">
      <strong>德国亥姆霍兹重离子研究中心</strong><br>
      <a href="https://www.gsi.de/en/start/news">GSI Helmholtz Centre for Heavy Ion Research</a>
    </td>
  </tr>
</table>
