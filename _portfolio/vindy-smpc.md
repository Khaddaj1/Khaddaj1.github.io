---
title: "VINDy-C: Uncertainty-Aware Vehicle Models for Stochastic MPC"
order: 1
excerpt: "Learning a *distribution* of interpretable vehicle models from data, so a predictive controller knows how much to trust its own predictions. SINDy-MPC cut RMS lateral tracking error by over 95% against a pure-pursuit baseline; hierarchical VINDy recovered tire-force uncertainty that matches the true Pacejka family.<br/><img src='/images/vindy/front-tire.png' width='480' alt='Learned vs true front tire force uncertainty'>"
collection: portfolio
toc: true
toc_label: "Deep dive"
---

**EECE 798K (Data-Driven Modeling in Science and Engineering), AUB · Spring 2026**<br>
**Team:** Malak Ammar, Amjad Khaddaj · **Supervisor:** Dr. Joseph Bakarji<br>
**Status:** identification and uncertainty propagation complete; closed-loop stochastic MPC in progress as continuing research.

**Results at a glance:** SINDy-MPC cut RMS lateral tracking error by **> 95 %** against pure pursuit · hierarchical VINDy reached validation **R² > 0.999** on all three channels where a pooled model fell to **0.64** · learned coefficients match the physics (torque term **0.002194** vs **0.00218**) · learned tire-force uncertainty matches the true Pacejka family.
{: .notice--primary}

Problem
======

Near the limits of tire–road friction, small errors in a vehicle model become large prediction errors, and a model predictive controller (MPC) acts on those predictions. Physics models need careful calibration and drift with tires, load and road; neural networks fit well but are opaque and expensive inside an optimizer. Sparse identification (SINDy) gives compact, interpretable models, but a single deterministic model says nothing about **how wrong it might be**. The goal: a probabilistic sparse model (VINDy) that gives an MPC a calibrated sense of its own model uncertainty, and a stochastic MPC that uses it.

Pipeline: **simulate** a 3-DOF vehicle with Pacejka tires → **identify** sparse dynamics (SINDy) → **control** with SINDy-MPC → **identify a distribution** of models across vehicles (VINDy) → **propagate** that uncertainty → **stochastic MPC**.

Vehicle model
======

Ground truth is a 3-DOF single-track (bicycle) model with states $$x = [v_x,\ v_y,\ \omega]^\top$$, inputs $$u = [\delta,\ T_r]^\top$$ (steering, rear-wheel torque) and slip angles $$\alpha_f, \alpha_r$$ computed from the state:

$$
\begin{aligned}
\dot v_x &= \omega v_y + \frac{T_r}{M R_w} - \frac{F_f(\alpha_f)\sin\delta}{M} - \frac{F_{res}}{M} \\
\dot v_y &= -\omega v_x + \frac{F_r(\alpha_r) + F_f(\alpha_f)\cos\delta}{M} \\
\dot\omega &= \frac{l_f F_f(\alpha_f)\cos\delta - l_r F_r(\alpha_r)}{J_z}
\end{aligned}
$$

with Pacejka lateral tire forces $$F(\alpha) = D\sin\!\big(C\arctan(B\alpha - E(B\alpha - \arctan B\alpha))\big)$$ (M = 1412 kg, J_z = 1536.7 kg·m², simulated at 100 Hz).

Physics-informed sparse library
======

The Pacejka curve is odd and saturating, so it is approximated by odd polynomials in slip angle, $$G(\alpha) = c_1\alpha + c_3\alpha^3 + c_5\alpha^5$$. Each channel gets only the terms its physics allows, which keeps the model interpretable and stops the regression from using non-physical compensation terms:

$$
\begin{aligned}
\dot v_x &= \xi_1\,\omega v_y + \xi_2\,T_r + G_f(\alpha_f)\sin\delta \\
\dot v_y &= \xi_3\,\omega v_x + G_f(\alpha_f)\cos\delta + G_r(\alpha_r) \\
\dot\omega &= G'_f(\alpha_f)\cos\delta + G'_r(\alpha_r)
\end{aligned}
$$

The first library went up to 9th-order slip terms. The 7th- and 9th-order columns were strongly collinear and extrapolated badly near the slip limits; cutting to 5th order brought the library condition number down to **κ(Θ) = 434**.

SINDy-MPC
======

**Identification.** Sequentially thresholded least squares on ≈ 40,000 samples (10–25 m/s, multiple laps) gives R² ≈ 0.999 on all three channels with 7–8 active terms each.

![SINDy predicted vs true derivatives](/images/vindy/sindy-fit.png)

**Controller.** The identified model is the prediction model of a nonlinear MPC in curvilinear (track) coordinates:

$$
\min_{u_{0:N-1}} \sum_{k=0}^{N-1} \|x_k - x_k^{ref}\|_Q^2 + \|u_k\|_R^2 + \|x_N - x_N^{ref}\|_{Q_N}^2
\quad \text{s.t.}\quad x_{k+1} = f_{\text{SINDy}}(x_k, u_k),\ \ \lvert y_k \rvert \le y_{\max},\ \ \lvert \dot\delta \rvert \le \dot\delta_{\max},\ \ \lvert \dot T_r \rvert \le \dot T_{\max}
$$

solved with **acados** using a real-time-iteration SQP scheme (one SQP step per sample) and the HPIPM QP solver.

| Reference speed | Controller | RMS lateral error | RMS speed error |
|---|---|---|---|
| 15 m/s | pure pursuit + P | 0.858 | 0.047 |
| 15 m/s | **SINDy-MPC** | **0.034** | 0.054 |
| 20 m/s | pure pursuit + P | 2.323 | 0.080 |
| 20 m/s | **SINDy-MPC** | **0.097** | 0.081 |

Lateral tracking error drops by more than 95 % at both speeds, at essentially unchanged speed error.

![Track trajectories: baseline vs SINDy-MPC](/images/vindy/sindy-mpc-track.png)

Data for many vehicles at once
======

To learn *uncertainty*, the data must contain it. Each trajectory is simulated with its own vehicle, sampling front and rear tires independently:

| Parameter | Nominal | Sampled as |
|---|---|---|
| Tire stiffness B (front, rear) | 0.0885 deg⁻¹ | N(B, (5 % B)²) |
| Tire shape C | 1.4 | N(C, (3 % C)²) |
| Tire peak D | 8311 N | N(D, (10 % D)²) |
| Tire curvature E | −2 | N(E, (5 % \|E\|)²) |
| Mass M | 1412 kg | N(M, (8 % M)²), with J_z scaled by M |
| CG position l_f | 1.015 m | N(l_f, (4 % l_f)²), with l_r = L_wb − l_f |

Clean laps barely excite the nonlinear tire region, so a path-following controller is overlaid with **sinusoidal, chirp, pulse and sign-balanced steering and torque excitation**. Windows are then scored by excitation quality and only informative segments are kept: **352,751 training and 12,816 validation samples**, covering v_x 8.9–31.4 m/s, α_f −12° to 20° and α_r −6.8° to 7.6°.

![Data generation at four reference speeds](/images/vindy/data-generation.png)
*Reference vs actual trajectories during data generation.*

Why pooling fails
======

The obvious approach fits one coefficient vector to all the data, $$\dot X = \Theta(X,U)\,\xi + \epsilon$$. That assumes every sample comes from the same vehicle, which the data-generation process explicitly violates.

| Pooled model (validation) | R² |
|---|---|
| Longitudinal $$\dot v_x$$ | 0.992 |
| Lateral $$\dot v_y$$ | **0.673** |
| Yaw $$\dot\omega$$ | **0.637** |

The lateral and yaw channels depend directly on the tire curves, mass, inertia and CG, all of which vary between vehicles. Pooling folds that between-vehicle variation into "noise", so the fit fails *and* the uncertainty it implies is wrong. An MPC that tightened its constraints with that uncertainty would be wrong too.

Hierarchical variational identification (VINDy)
======

Each vehicle realization r gets its own coefficient vector, and all of them are drawn from a learned population distribution:

$$
\dot X^{(r)} = \Theta^{(r)}\xi^{(r)} + \epsilon^{(r)},\qquad
\epsilon^{(r)} \sim \mathcal N(0, \sigma_\epsilon^2 I),\qquad
\xi^{(r)} \sim \mathcal N(\mu_\xi, \Sigma_\xi)
$$

with a diagonal Gaussian variational posterior $$q_r(\xi^{(r)}) = \mathcal N(m_r, S_r)$$ per group. The parameters $$\{m_r, S_r, \mu_\xi, \Sigma_\xi\}$$ maximize the evidence lower bound

$$
\mathcal L = \sum_{r} \Big( \mathbb E_{q_r}\big[\log p(\dot X^{(r)} \mid \Theta^{(r)}, \xi^{(r)})\big] - \mathrm{KL}\big(q_r(\xi^{(r)})\,\|\,\mathcal N(\mu_\xi, \Sigma_\xi)\big) \Big)
$$

where the KL term between Gaussians is available in closed form. **Σ_ξ captures between-vehicle variation; S_r captures what remains uncertain about one vehicle.** Implementation: Adam (learning rate 3×10⁻², 2000 epochs, gradient clipping at 10), standard KL weight 1, σ_ε initialized from group-wise least-squares residuals and held fixed, and small floors on every standard deviation to prevent collapse.

| Hierarchical model | $$\dot v_x$$ R² | $$\dot v_y$$ R² | $$\dot\omega$$ R² |
|---|---|---|---|
| Training | 0.999963 | 0.999442 | 0.998386 |
| Validation | **0.999999** | **0.999759** | **0.999339** |
| Test | 0.999994 | 0.999422 | 0.998014 |

Same library, same data: the failure of the pooled model was the formulation, not the features.

**Physics recovered.** The torque coefficient is learned as $$\xi_{T_r} \sim \mathcal N(0.002194,\ 0.000191^2)$$ against the physical $$1/(M R_w) = 1/(1412 \times 0.325) \approx 0.00218$$, and the lateral coupling term as $$\xi_{\omega v_x} \sim \mathcal N(-0.9969,\ 0.0015^2)$$ against the expected −1.

![Front tire: learned VINDy vs true Pacejka family](/images/vindy/front-tire.png){: style="width:49%"} ![Rear tire: learned VINDy vs true Pacejka family](/images/vindy/rear-tire.png){: style="width:49%"}
*Learned tire-force uncertainty (orange) vs the true sampled Pacejka family (blue). Front: close match across the observed slip range. Rear: accurate in the central region, wider near the boundaries, exactly where rear slip was weakly excited. The model reports low confidence where the data gave it little support.*

Uncertainty propagation
======

For prediction, coefficient vectors are sampled and each defines one plausible vehicle. **Sampling is joint across channels**: the longitudinal, lateral and yaw coefficients of one sample all come from the same vehicle realization, so physically inconsistent combinations never appear:

$$
\xi^{(s)} = \big[\xi^{(g)}_{v_x},\ \xi^{(g)}_{v_y},\ \xi^{(g)}_{\omega}\big],\qquad
x^{(s)}_{k+1} = x^{(s)}_k + \Delta t\,\Theta\big(x^{(s)}_k, u_k, \alpha^{(s)}_k\big)\,\xi^{(s)}
$$

with slip angles recomputed at every step, so uncertainty propagates through the nonlinear dynamics rather than being evaluated only one step ahead. Validation: 250 sampled models rolled out over 2 s (RK4) under the same inputs as the true uncertain model.

![Rollout vx](/images/vindy/rollout-vx.png){: style="width:32.5%"} ![Rollout vy](/images/vindy/rollout-vy.png){: style="width:32.5%"} ![Rollout yaw rate](/images/vindy/rollout-omega.png){: style="width:32.5%"}
*Learned 5–95 % band (orange) vs the true uncertain model's band (blue) and the logged trajectory (black).*

Toward stochastic MPC (in progress)
======

The learned distribution plugs directly into a scenario-based stochastic MPC: optimize one input sequence against S sampled models,

$$
J = \frac{1}{S}\sum_{s=1}^{S}\Big[\sum_{k=0}^{N-1}\ell\big(x^{(s)}_k, u_k\big) + \ell_N\big(x^{(s)}_N\big)\Big],
\qquad x^{(s)}_{k+1} = f_{\text{VINDy}}\big(x^{(s)}_k, u_k;\ \xi^{(s)}\big),
$$

with track and actuator constraints imposed on every scenario. The number of scenarios follows from the Campi–Garatti bound $$S \ge \frac{2}{\varepsilon}\big(\ln\frac{1}{\beta} + d\big)$$: with a horizon of N = 20 and two inputs (d = 40 decision variables), a violation probability ε = 0.05 at confidence 1 − β = 0.99 needs about **1,800 scenarios**. The deterministic SINDy-MPC above provides the baseline; the next benchmark compares the stochastic MPC against a constraint-aware reinforcement-learning controller under randomized mass, tire friction and disturbances in Project Chrono.

Takeaways
======

- **How you pool data decides what your uncertainty means.** The hierarchical formulation fixed both the fit and the meaning of the uncertainty.
- **Uncertainty is only as good as the excitation.** Data generation is designed for identifiability, not clean laps.
- **Interpretability is a safety feature.** Checking learned coefficients against known physics caught problems that R² alone would hide.

*References: Brunton, Proctor & Kutz, PNAS 2016 (SINDy) · Conti et al., "VENI, VINDy, VICI", Neural Networks 2026 · Paparazzo et al., Electronics 2025 (SINDy-based learning MPC for vehicle dynamics) · Campi & Garatti (scenario approach).*
