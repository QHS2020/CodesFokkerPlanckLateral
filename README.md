# CodesFokkerPlanckLateral

This repository contains the codes in the manuscript **"Neural Fokker-Planck optimal control of the autonomous vehicle lateral distribution for pavement fatigue compensation"**, submitted to **IEEE Transactions on Intelligent Transportation Systems (IEEE T-ITS)**. The repository will be made public upon acceptance.

## Repository layout

```text
CodesFokkerPlanckLateral/
├── codes/   # reserved; currently empty
├── docs/    # reserved; currently empty
├── figs/    # manuscript figures
└── README.md
```

The `codes/` and `docs/` folders are intentionally left empty in this private
figure-release version. The three manuscript figures are stored in `figs/`.

## Figures

### 1. `figs/fig_complementary_stable_distributions_q2.png`

![q2 complementary stable distributions](figs/fig_complementary_stable_distributions_q2.png)

Stable lateral-error distributions for the five wheel-aware q2 complementary
targets at the nominal evaluation speed `Vx = 18 m/s`, obtained from the
speed-conditioned neural Fokker-Planck lateral SDE after `t = 300 s` (5 min).
Each panel compares the q2 target density (dashed black) with the stable
kernel-density estimate (solid colored) and histogram at the final time; panel
titles report the realized and target standard deviations of `e1`.

### 2. `figs/fig_trajectories_distributions_q2.png`

![q2 simulated trajectories and distributions](figs/fig_trajectories_distributions_q2.png)

Simulated `e1(t)` trajectories and terminal `e1` histograms for the five q2
controllers evaluated at `Vx = 18 m/s` over `t = 300 s` (`N = 1000` paths).
Each subplot shows the lateral-error trajectories (left) together with the
unit-area histogram of the final-time `e1` distribution (right inset).

### 3. `figs/fig_lyapunov_stability_contours_q2.png`

![q2 Lyapunov stability contours](figs/fig_lyapunov_stability_contours_q2.png)

Lyapunov stability diagnostics on the `S = (e1, 0, 0, 0)` slice at
`Vx = 18 m/s` for the five q2 models with Lyapunov drift-condition offset
`beta = 32`. Columns show the quadratic Lyapunov function
`V = 0.5 ||xi||^2` contours with projected trajectories, the generator `LV`
contours, and the drift-condition `g = LV + alpha V - beta` region (`g <= 0`
feasible region shaded), including the diagnostic annotations for violation
duration, maximum `|e1|`, and return rate. All five q2 models achieve 100%
feasibility on sampled states and simulated trajectories.
