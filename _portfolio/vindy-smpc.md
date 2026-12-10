---
title: "VINDy-C: Uncertainty-Aware Vehicle Models for Stochastic MPC"
order: 1
excerpt: "Learning a *distribution* of interpretable vehicle models from data, so a predictive controller knows how much to trust its own predictions. SINDy-MPC cut RMS lateral tracking error by over 95% against a pure-pursuit baseline; hierarchical VINDy recovered tire-force uncertainty that matches the true Pacejka family.<br/><img src='/images/vindy/front-tire.png' width='480' alt='Learned vs true front tire force uncertainty'>"
collection: portfolio
---

**EECE 798K (Data-Driven Modeling in Science and Engineering), AUB · Spring 2026**<br>
**Team:** Malak Ammar, Amjad Khaddaj · **Supervisor:** Dr. Joseph Bakarji<br>
**Status:** identification and uncertainty propagation complete; closed-loop stochastic MPC in progress as continuing research.

Problem
======

Near the limits of tire–road friction, small errors in a vehicle model become large prediction errors, and a model predictive controller (MPC) acts on those predictions. Physics models need careful calibration and drift with tires, load and road; neural networks fit well but are opaque and expensive inside an optimizer. Sparse identification (SINDy) gives compact, interpretable models, but a single deterministic model says nothing about **how wrong it might be**. We asked whether a probabilistic version (VINDy) could give an MPC a calibrated sense of its own model uncertainty.

Approach
======

1. **Ground truth:** a 3-DOF single-track (bicycle) model with Pacejka "Magic Formula" tires, simulated at 100 Hz on an oval track.
2. **SINDy-C:** a physics-informed library (odd polynomials in slip angle, which match the symmetric shape of the tire curve) identifies the longitudinal, lateral and yaw dynamics.
3. **SINDy-MPC:** the identified model inside a nonlinear MPC (acados, real-time iteration SQP with HPIPM), compared against a pure-pursuit + P baseline.
4. **VINDy-C:** data from **many vehicles at once**, sampling front and rear Pacejka parameters, mass and CG position per trajectory, and learning a *distribution* over the sparse coefficients.
5. **Uncertainty propagation:** sample coefficient vectors, roll each model forward, and compare the predicted spread with the true model's spread. This is the prediction model a scenario-based stochastic MPC needs.

![Data generation at four reference speeds](/images/vindy/data-generation.png)
*Data generation: reference vs actual trajectories at 10–25 m/s.*

Results
======

**Deterministic SINDy (≈ 40,000 samples, 10–25 m/s).** R² ≈ 0.999 on all three channels with 7–8 active terms each.

![SINDy predicted vs true derivatives](/images/vindy/sindy-fit.png)

**SINDy-MPC vs baseline controller (oval track):**

| Reference speed | Controller | RMS lateral error | RMS speed error |
|---|---|---|---|
| 15 m/s | pure pursuit + P | 0.858 | 0.047 |
| 15 m/s | **SINDy-MPC** | **0.034** | 0.054 |
| 20 m/s | pure pursuit + P | 2.323 | 0.080 |
| 20 m/s | **SINDy-MPC** | **0.097** | 0.081 |

Lateral tracking error drops by more than 95% at both speeds, at essentially unchanged speed error.

![Track trajectories: baseline vs SINDy-MPC](/images/vindy/sindy-mpc-track.png)

**Probabilistic VINDy (352,751 training samples across sampled vehicles).**

- *Pooled* model (one coefficient vector for all data): fine for longitudinal dynamics (R² 0.992) but fails for lateral (R² 0.673) and yaw (R² 0.637).
- *Hierarchical* model (one coefficient vector per vehicle realization, all drawn from a learned global distribution): validation R² of **0.99999 / 0.99976 / 0.99934** (longitudinal / lateral / yaw), test R² ≥ 0.998.
- **Physics recovered:** the learned torque coefficient is 0.002194 against the physical 1/(M·R_w) ≈ 0.00218, and the lateral coupling term is −0.997 against the expected −1.
- Reducing the library from 9th- to 5th-order slip terms brought the condition number down to **434** and removed unstable extrapolation.

![Front tire: learned VINDy vs true Pacejka family](/images/vindy/front-tire.png){: style="width:49%"} ![Rear tire: learned VINDy vs true Pacejka family](/images/vindy/rear-tire.png){: style="width:49%"}
*Learned tire-force uncertainty (orange) vs the true sampled Pacejka family (blue). Front: close match over the observed slip range. Rear: accurate in the central region, wider near the boundaries where rear slip was weakly excited (−6.8° to 7.6°).*

**Uncertainty propagation:** 250 sampled models rolled out over 2 s with RK4, sampling all three channels jointly from the same vehicle realization so the combinations stay physical.

![Rollout vx](/images/vindy/rollout-vx.png){: style="width:32.5%"} ![Rollout vy](/images/vindy/rollout-vy.png){: style="width:32.5%"} ![Rollout yaw rate](/images/vindy/rollout-omega.png){: style="width:32.5%"}
*Learned 5–95% band (orange) vs the true uncertain model (blue) and the logged trajectory (black).*

Supporting material: final report and presentation (EECE 798K, May 2026). <!-- Upload the report PDF to /files/ and link it here, e.g. [Report (PDF)](/files/EECE798K_Final_Report.pdf) -->

{: .notice--warning}
**Please confirm:** your split of the work with Malak, and whether you want the report PDF public. The repository link can go here once the code is on GitHub.

Reflection
======

{: .notice--warning}
**Draft reflection: edit in your own words.**

- **The most important result came from a failure.** The pooled model looked fine on longitudinal dynamics and failed on lateral and yaw. The tempting fix was a richer library. The actual problem was the formulation: pooling trajectories from different vehicles mixes between-vehicle variation with noise, so the "uncertainty" it reports is wrong, and an MPC that tightens constraints with it would be wrong too. Switching to a hierarchical, per-trajectory formulation fixed the fit *and* made the uncertainty mean something.
- **Uncertainty is only as good as the excitation.** The rear tire's wide band is not a modeling bug; it is the data telling us rear slip was barely excited. I now design data generation with identifiability in mind (sign-balanced steering, chirps, torque pulses) instead of driving clean laps.
- **Next:** close the loop with scenario-based stochastic MPC and benchmark it against deterministic SINDy-MPC under friction and mass changes. This is the core of my research and graduate-school direction.
