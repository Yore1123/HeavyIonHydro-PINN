# HeavyIonHydro-PINN

**Event-by-event (3+1)D relativistic hydrodynamics in heavy-ion collisions**  
重离子碰撞中的逐事件 (3+1) 维相对论流体力学演化

Can we predict how a quark–gluon plasma expands from the positions and weights of the participating nucleons? We train symmetry-preserving neural operators using **initial conditions and hydrodynamic equations alone**. Once trained, each operator predicts the space–time evolution of a new collision without refitting. We use independent MUSIC simulations to evaluate the predictions.

## Manuscripts and figures

| Study | Manuscript | Supplementary information |
| --- | --- | --- |
| **Viscous** · Learning viscous relativistic fluid evolution from collision geometry and hydrodynamic equations | [English](papers/viscous-3p1d/manuscript-en.pdf) · [中文](papers/viscous-3p1d/manuscript-zh.pdf) | [English](papers/viscous-3p1d/supplement-en.pdf) · [中文](papers/viscous-3p1d/supplement-zh.pdf) |
| **Ideal** · Direct prediction of relativistic fluid evolution across nuclear collision systems | [English](papers/ideal-3p1d/manuscript-en.pdf) · [中文](papers/ideal-3p1d/manuscript-zh.pdf) | [English](papers/ideal-3p1d/supplement-en.pdf) · [中文](papers/ideal-3p1d/supplement-zh.pdf) |

**[3D field atlas · 理想流体三维演化图集](papers/ideal-3p1d/atlas-3d-64k-zh.pdf)** (中文, 53 MB) covers 24 events across four collision conditions and six centrality classes, each shown at six proper times. For a single viscous event, see Figures 1 and 2 of the viscous manuscript for the energy density and transverse flow.

## From collision geometry to fluid fields

We extend the physics-informed neural network (PINN) approach to learn a map shared across collision events. The inputs are the transverse positions and weights of the participating nucleons from both nuclei and the beam rapidity. At a spatial point $(x,y,\eta_s)$, the network uses the surrounding collision geometry to predict coefficients of a continuous expansion in proper time. This lets us query the fields over the interval $0.6 \leq \tau \leq 10.6$ fm/c without evolving the fluid step by step.

Both operators impose the initial fields exactly and respect transverse rotations, reflections and beam interchange accompanied by rapidity reversal.

| Model | Ideal fluid | Viscous fluid |
| --- | --- | --- |
| Independent fields | Energy density and three spatial components of the four-velocity | The same four fields plus five independent shear-stress components and the bulk pressure |
| Equations used in training | Energy–momentum conservation, $\nabla_\mu T^{\mu\nu}=0$ | Energy–momentum conservation coupled to shear and bulk relaxation equations |

## Selected results

### Viscous fluid · How well are the stresses reproduced?

On 48 held-out U+U events at 193 GeV and 0–10% centrality, the model trained on central collisions reproduced the energy density more closely than the shear stress. The table gives the mean relative $L^2$ discrepancy from MUSIC for each field, averaged over 25 post-initial times, three independent fits and the 48 events.

| Energy density | Shear stress | Bulk pressure |
| ---: | ---: | ---: |
| 1.14% | 10.20% | 2.11% |

**Local conservation and final-state agreement can rank models differently.** On all 16 matched peripheral U+U events (50–60%), the model trained only on peripheral collisions had a smaller local conservation residual. Yet the model trained across 0–60% centrality agreed more closely with MUSIC on the final energy density in every event. At $\tau=10.6$ fm/c, the mean discrepancy was **4.070%** for broad training and **13.605%** for peripheral-only training (Table 1).

### Ideal fluid · Does the model transfer to other nuclei?

We trained on U+U at 193 GeV across 0–60% centrality and applied the frozen networks to Au+Au at 62.4 and 200 GeV and Pb+Pb at 2.76 TeV. Across **864 events** in these three test conditions, the mean relative $L^2$ discrepancy in energy density was **5.53%**. The energy-weighted RMS difference in three-velocity was $0.0152\,c$ (Figure 4).

These comparisons use a fixed initial-condition prescription. They measure agreement with a numerical solver under the stated physics assumptions. The two studies use different evaluation samples, so the percentages above do not directly compare ideal and viscous model accuracy.

## Repository contents

This repository currently contains the manuscripts, supplementary information and 3D atlas in PDF format. Training and inference code, model checkpoints and simulation datasets are not included.
