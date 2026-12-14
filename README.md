# Feedback control of the tilt mode of a compact torus: a rate term, sensor lag, and a grid-refinement caution

Author: Space Ocean Corp
License: Apache-2.0 (see LICENSE and NOTICE)
Version: 2, 14 December 2026. Sections 1 to 4 report finished results; section 4, open in Version 1, is now answered (see the update log at the end). All quantities are normalised.

## Summary

- **Settled.** Adding a rate (derivative) term to a tilt-feedback law creates a fast, non-oscillating, tilt-type mode (2.4 to 5.6 per tau_A) that converges with the grid. A 0.05 tau_A first-order filter on the rate does not remove it. Reversing the sign of the rate term removes the real mode, but the system still grows.
- **Cautionary.** A proportional law that holds on a coarse grid (h 0.08, critical sensor lag 0.027 tau_A) does not hold at any scanned lag on finer grids (h 0.05 and finer). There a fast over-stable mode appears and its growth rises with each refinement (3.99, 6.81, 8.13 per tau_A at h 0.05, 0.04, 0.033).
- **Answered (Version 2).** That fast mode is a resolution effect of the ring's edge, not a converged physical mode: at h 0.025 its growth keeps rising (10.95 per tau_A), and half its kinetic energy sits in a layer under one cell wide that shrinks with the grid. Whether the proportional law holds at zero lag is not shown either way. The slow lag mode does settle, with a critical lag near 0.017 tau_A on the finer grids (section 4).

## 1. Model

- **Plasma.** A compact torus in a Taylor (force-free, minimum-energy) state: a ring whose tilt mode (toroidal mode number n = 1) is unstable without control. The ring sits inside an outside region with a fixed resistivity, eta_out = 30 in the model's normalised units, in every case reported here.
- **Units.** Lengths in R_out (the ring's outer radius), time in tau_A (the Alfven time), fields in B_a. Every rate is an amplitude growth rate gamma tau_A (the energy grows at 2 gamma). Each rate is an eigenvalue of the linearised problem, not a bound. A case **holds** when no mode found grows faster than 0.001 per tau_A.
- **Grid.** The linear problem is discretised with grid spacing h, in the code's length unit, in which R_out = 1.05; so h in R_out is h / 1.05 (h 0.05 is 0.048 R_out). h 0.08, 0.05, 0.04, 0.033 and 0.025 are used below.
- **Actuator.** External saddle windings apply a horizontal field B_x and a field gradient dB_z/dx.
- **Control law, with sensor lag.** The sensor lag tau_c is a first-order response acting on the whole law:

  tau_c dB_x/dt + B_x = -|B_a| (g theta + g_d tau_A dtheta/dt),

  with theta the sensed tilt angle, and a second channel of the same form for dB_z/dx with gains g_s and g_sd. The proportional gains g and g_s are fixed and the same in every case. "Rate term on" means g_d = g_sd > 0.
- **The rate.** The rate is the exact time derivative of the sensed state, not a finite difference: in the eigenproblem it is the eigenvalue times the state, placed in the mass matrix.
- **Rate filter (optional).** A second first-order filter with time constant t_f = 0.05 tau_A acts on the rate signal only: t_f dr/dt + r = dtheta/dt, and r replaces dtheta/dt in the law.
- **Tilt overlap.** A 0 to 1 measure, computed by the code, of how much of a mode's displacement is a rigid tilt; its exact definition is not restated here.
- **Eigenvalue search.** Every case: shift-invert at shifts 10, 3, 1, 0.3, 1+2i, 1+5i, 3±15i and 3±30i per tau_A, plus a Schur-complement scan of the real axis from 3 to 600 per tau_A that finds fast real modes (any dip below 0.001 is refined to an eigenvalue). A second shift-invert sweep over all cases (1+7i, 1+8.5i, 1+10i, 1+12i, 5+10i, 5+20i, 0.5+3i) found one mode the first search had missed and nothing else. Every case also has a few near-neutral modes (|gamma| < 0.002, frequency near 0); they are left out of the figures below.

Scan: g_d = g_sd of 0, 0.25, 0.5 and 1; sensor lag tau_c of 0, 0.01, 0.03, 0.1 and 0.3 tau_A, with extra lags near the zero crossing for g_d = 0. Not every combination was run on every grid; the grids used are stated with each result.

## 2. Settled: the rate term

**2.1 A fast real tilt-type mode.** With g_d = g_sd > 0, no scanned lag holds on h 0.05 or on h 0.08. At lags 0 to 0.1 (and 0.3 for g_d = 1) every such case has a fast, non-oscillating mode growing at 2.4 to 5.6 per tau_A, with tilt overlap 0.44 to 0.61. It is absent at g_d = 0. At lag 0.3 with g_d = 0.25 and 0.5 it gives way to over-stable modes (0.45 ± 1.85i and 12.7 ± 9.6i per tau_A). Some cases, mostly at lags 0 and 0.01, also show very fast modes with little or no tilt content (about 43 to 222 per tau_A).

**2.2 It converges with the grid.** g_d = 0.5, lag 0.1:

| h | Real mode, per tau_A |
|---|---|
| 0.08 | 4.40 |
| 0.05 | 3.24 |
| 0.04 | 3.04 |

The rate falls by 26% from h 0.08 to 0.05 and by 6% from 0.05 to 0.04: it is converging, so the mode is not a grid artefact.

**2.3 A 0.05 tau_A first-order filter on the rate does not remove it.** Of the 20 filtered cases (h 0.05: g_d 0.25, 0.5 and 1 at lags 0, 0.01, 0.03, 0.1 and 0.3; h 0.08: g_d 0.5 at the same lags), none holds:

- the real tilt-type mode stays in 16 of the 20 (2.4 to 5.2 per tau_A, tilt overlap 0.53 to 0.60);
- 14 of the 20 gain a new, faster, nearly real mode of 18 to 604 per tau_A with little tilt content (tilt overlap 0.07 to 0.22);
- the remaining four grow through over-stable modes (0.24 ± 6.65i to 6.91 ± 4.58i per tau_A).

**2.4 Reversing the sign of the rate term** (g_d = -0.25 and -0.5, lag 0.1, h 0.05) removes the fast real mode but does not hold: the fastest modes are 0.78 ± 0.87i and 0.95 ± 0.18i per tau_A.

**2.5 One benefit.** At g_d >= 0.25 the rate term does remove the fast over-stable mode that the proportional law shows on fine grids at small lag (section 3). It replaces it with the real mode of section 2.1, so no rate-term case holds.

## 3. Caution: a proportional law that holds on a coarse grid

Proportional law only (g_d = g_sd = 0).

**On h 0.08** it holds at lags 0 and 0.01 tau_A. The critical lag is 0.027 tau_A, set by a slow lag mode with frequency near 2.7 per tau_A (growth -0.027 at lag 0.025, +0.044 at lag 0.03).

**On h 0.05** it does not hold at any scanned lag (0, 0.01, 0.03, 0.1 and 0.3 all grow). Two modes set this:

- a fast over-stable mode: 3.99 ± 14.2i per tau_A at lag 0, 1.28 ± 8.39i at 0.01, 0.75 ± 6.4i at 0.03, damped by lag 0.1;
- the slow lag mode near 2.67i, which crosses zero at lag 0.018 (-0.0024 at 0.0175, +0.034 at 0.02).

**The fast over-stable mode at lag 0 rises as the grid is refined:**

| h | Fast over-stable mode at lag 0, per tau_A |
|---|---|
| 0.08 | none found |
| 0.05 | 3.99 ± 14.2i |
| 0.04 | 6.81 ± 12.8i |
| 0.033 | 8.13 ± 10.9i |

The mode has little tilt content (tilt overlap 0.11 to 0.14 across the three grids) and almost no motion near the axis. Its growth has not converged: it rose by 71% from h 0.05 to 0.04 and by 19% from 0.04 to 0.033.

**What follows.** The statement "the proportional law holds to a sensor lag of 0.01 tau_A" is true on h 0.08 only. On every finer grid tried, nothing holds. A feedback margin found on one grid is not a result until a refinement confirms it, and a mode that grows with refinement has to be shown either converged (physical) or numerical before any margin is claimed. Section 4 shows this mode to be a resolution effect of the ring's edge.

## 4. Answered: the fast mode is a resolution effect of the ring's edge

**Question (Version 1).** Is the fast over-stable mode of section 3 physical, or a resolution effect? It had not converged over h 0.05, 0.04 and 0.033.

**Check.** The same model and matrices, one grid finer (h 0.025, 2,470 cells inside the ring), and on every grid the layer that holds the mode's kinetic energy: the narrowest band of distance from the ring's edge (the separatrix) that holds half the mode's kinetic energy. Each rate is an eigenvalue found by shift-invert Arnoldi with a first-order error bound under 1e-7 per tau_A; the h 0.05 mode reproduces the section 3 value to five digits. On h 0.025 the search was local to this mode (no other mode lies within 13 to 16 per tau_A of the shifts used); the real-axis scan of section 1 was run on the coarser grids.

| h | h in R_out | Fast over-stable mode at lag 0, per tau_A | Change in growth from the previous grid | Half-width of the half-energy layer, R_out | Same, in cells | Layer centre inside the edge, cells | Kinetic energy within two cells of the edge |
|---|---|---|---|---|---|---|---|
| 0.05 | 0.048 | 3.99 ± 14.2i | | 0.041 | 0.86 | 1.46 | 51% |
| 0.04 | 0.038 | 6.81 ± 12.8i | +71% | 0.027 | 0.71 | 0.89 | 59% |
| 0.033 | 0.032 | 8.13 ± 10.9i | +19% | 0.023 | 0.73 | 0.89 | 60% |
| 0.025 | 0.024 | 10.95 ± 7.26i | +35% | 0.016 | 0.67 | 0.87 | 61% |

(The phased feedback makes the operator complex, so "±" marks two distinct modes of nearly equal growth, not a conjugate pair; the faster is given.)

**Reading.**

- **The growth keeps rising.** The step from h 0.033 to 0.025 (+2.82 per tau_A) is as large as the step from 0.05 to 0.04 (+2.82). There is no sign of levelling off, and the frequency falls at the same time (14.2, 12.8, 10.9, 7.3 per tau_A).
- **The mode lives in the last cell inside the edge.** The half-energy layer shrinks with the grid (0.041 to 0.016 R_out) but stays at 0.7 to 0.9 of a cell, about one cell inside the separatrix, where density, resistivity and the velocity condition all jump. Where it peaks also moves with the grid (the outer shoulder of the ring on h 0.05, near the outer midplane on h 0.025).
- **The same mode at lag 0.01 behaves the same way:** 1.28, 2.37, 2.99 and 4.05 per tau_A on h 0.05, 0.04, 0.033 and 0.025, in a layer 1.8 cells wide on every grid.
- **The slow lag mode settles.** Its critical lag is 0.027, 0.018 and 0.0167 tau_A on h 0.08, 0.05 and 0.04.
- **The near-neutral modes decay.** At lag 0.01 on h 0.05 and 0.04 every one decays (least damped -1.5e-5 and -4.3e-6 per tau_A); they carry no flow and almost no field.

**What follows.**

- The fast over-stable mode is **not shown to be physical**: it is a resolution effect of the sharp ring edge in this model.
- The proportional law is **not shown to hold** at zero lag either: with the edge as modelled, every refinement still shows the mode. Settling that needs a model whose edge the grid resolves (a smoothed edge, or a boundary fitted to the separatrix).
- Leaving the edge mode aside, the margin is set by the slow lag mode, whose critical lag settles near 0.017 tau_A on the finer grids, against 0.027 tau_A on h 0.08: the coarse grid overstated the lag margin by about 1.6 times.
- Section 3's caution stands as measured: the coarse-grid margin was not a result until refined.

Update log:

- Version 1, 14 December 2026: question open; h 0.025 not yet run.
- Version 2, 14 December 2026: section 4 answered with the h 0.025 check (the fast mode is a resolution effect of the ring's edge; the slow lag mode settles near 0.017 tau_A). Correction: Version 1 gave the grid spacings h as fractions of R_out; they are in the code's length unit, in which R_out = 1.05, so each h in R_out is h / 1.05 (section 1). The h labels are kept, and no other number changes.
