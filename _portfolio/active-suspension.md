---
title: "Terrain-Adaptive Active Suspension with Wheel-Bounce Recovery"
order: 2
excerpt: "A 7-DOF full-car active suspension under stochastic ISO 8608 roads with bumps and potholes: an LQR that prioritizes pitch and roll, plus a recovery mode that detects a wheel losing contact, without measuring the road, and blends in a contact-restoring controller.<br/><img src='/images/suspension/full-car-model.png' width='420' alt='Full-car suspension model'>"
collection: portfolio
toc: true
toc_label: "Deep dive"
---

**Research assistant (VIPP), Dept. of ECE, AUB · Supervisor: Dr. Naseem Daher · Report: February 2026; work ongoing**

**In short:** a 14-state MIMO LQR stabilizes heave, pitch and roll on stochastic rough roads; when a wheel unloads, a road-sensor-free tire-force estimate triggers a smoothly blended recovery law on that corner while the other three actuators keep the body stable. The tire force stays mostly positive (in contact) through harsh bumps and potholes at 80 km/h.
{: .notice--primary}

Problem
======

Off-road and autonomous vehicles meet random, high-energy road disturbances that cause loss of tire contact, sudden load transfer and, in the worst case, rollover. An active suspension can inject force to keep the body level and the tires loaded, but only while each wheel is actually on the ground. **When a wheel bounces, its actuator stops being useful, and the vehicle has fewer working actuators than degrees of freedom to control.** The controller has to notice and change strategy.

Full-car model
======

![Full-car model](/images/suspension/full-car-model.png){: style="max-width:560px"}

Seven degrees of freedom: heave $$Z_s$$, pitch $$\theta$$, roll $$\phi$$ of the sprung mass, and the four unsprung masses $$Z_{u,1..4}$$. With $$q \in \mathbb R^7$$ and state $$x = [q^\top,\ \dot q^\top]^\top \in \mathbb R^{14}$$:

$$
\dot x =
\begin{bmatrix} 0_{7\times7} & I_7 \\ -M^{-1}K & -M^{-1}C \end{bmatrix} x
+ \begin{bmatrix} 0_{7\times4} \\ M^{-1}B_u \end{bmatrix} u
+ \begin{bmatrix} 0_{7\times4} \\ M^{-1}B_r \end{bmatrix} z_r,
\qquad M = \mathrm{diag}(m_s, I_p, I_\phi, m_{uf}, m_{uf}, m_{ur}, m_{ur})
$$

where $$u \in \mathbb R^4$$ are the actuator forces and $$z_r \in \mathbb R^4$$ the road displacement at each wheel (1,500 kg sprung mass, 59 kg per corner, 35/38 kN/m suspension and 190 kN/m tire stiffness).

**Actuator limits from physics.** A hydraulic actuator's force is bounded by supply pressure times piston area, $$u_{\max} \approx A_p P_{\max}$$. With $$P_{\max} \in [15, 25]$$ MPa and $$A_p \in [8\times10^{-4}, 1.5\times10^{-3}]$$ m², that gives a realistic 15–30 kN, plus a rate limit $$\lvert\dot u\rvert \le \dot u_{\max}$$ from valve bandwidth.

**Stability envelopes.** Roll is monitored through the load-transfer ratio $$\mathrm{LTR} = \frac{F_{z,L} - F_{z,R}}{F_{z,L} + F_{z,R}}$$, with $$\lvert\mathrm{LTR}\rvert \le \mathrm{LTR}_{\max} < 1$$; pitch through front/rear normal loads staying positive; and traction through each tire's friction ellipse, $$\big(\tfrac{F_{x,i}}{\mu_x F_{z,i}}\big)^2 + \big(\tfrac{F_{y,i}}{\mu_y F_{z,i}}\big)^2 \le 1$$. This is what links suspension control to handling: pitch and roll change $$F_{z,i}$$, and $$F_{z,i}$$ sets how much grip each tire has.

Road model
======

Roads follow **ISO 8608**: the road-elevation PSD is $$G_q(n) = G_q(n_0)\,(n/n_0)^{-w}$$ with $$w \approx 2$$, where the roughness class (A, smooth highway, to H, extremely rough) sets $$G_q(n_0)$$. Time-domain profiles come from white noise through a shaping filter, $$\dot z_r = -a z_r + b\,w(t)$$, and at a given speed the spatial PSD maps to a temporal one. Real terrain is harsher than either alone, so the stochastic profile is combined with cosine-modeled bumps and potholes.

![Road input: ISO 8608 PSD with bumps and potholes](/images/suspension/road-psd-bumps.png)
*Stochastic road with bumps and potholes at all four wheels.*

Baseline: MIMO LQR
======

The LQR minimizes $$J = \int_0^\infty \big(x^\top Q x + u^\top R u\big)\,dt$$, giving $$u = -Kx$$ with $$K = R^{-1}B^\top P$$ from the algebraic Riccati equation $$A^\top P + PA - PBR^{-1}B^\top P + Q = 0$$. Q weights pitch, roll and their rates most heavily (up to 5×10⁶), and $$R = 10^{-3} I_4$$. The road enters only through $$B_r z_r$$: it shapes the closed-loop response $$\dot x = (A - BK)x + B_r z_r$$ but not the gain itself.

![Pitch and roll under LQR](/images/suspension/pitch-roll-lqr.png)
*Pitch/roll angles and rates under LQR on the stochastic road with events.*

Wheel-bounce recovery
======

**1. Estimate the tire normal force without measuring the road.** From the front-left unsprung-mass equation,

$$
\hat F_{t,FL} = m_{uf}\,\hat{\ddot z}_{u1} - \big(k_f\,\delta_{FL} + b_f\,\dot\delta_{FL}\big) + u_{FL},
\qquad \delta_{FL} = z_{s1} - z_{u1},\quad z_{s1} = Z_s + a\,\theta + T_f\,\phi
$$

with $$\hat{\ddot z}_{u1}$$ from filtered differentiation of the unsprung velocity and $$\hat F_{t,FL} \leftarrow \max(0, \hat F_{t,FL})$$, because a tire can only push. Everything on the right-hand side is measurable or estimable on a real car.

**2. Blend smoothly between LQR and recovery.**

$$
u_{FL} = (1-\alpha)\,u_{LQR,FL} + \alpha\,u_{rec},\qquad
\alpha_{target} = \mathrm{clip}_{[0,1]}\!\left(\frac{F_{on} - \hat F_{t,FL}}{F_{on} - F_{off}}\right),\qquad
\dot\alpha = \frac{\alpha_{target} - \alpha}{\tau_\alpha}
$$

$$F_{on}$$ marks firm contact and $$F_{off}$$ near-unloading; the first-order filter on α stops the switch itself from becoming a disturbance.

**3. Recovery law:** $$u_{rec} = -C_w\,\dot z_{u1} - K_\delta\,\delta_{FL} - C_\delta\,\dot\delta_{FL}$$: damp wheel hop, prevent over-extension, damp rebound. The other three actuators keep stabilizing the body.

![Estimated front-left tire force with recovery mode](/images/suspension/fl-tire-force-recovery.png){: style="width:49%"} ![Blend factor alpha over time](/images/suspension/blend-factor.png){: style="width:49%"}
*Left: estimated front-left tire force with recovery active, which stays mostly positive (in contact). Right: the blend factor α moving between LQR (0) and recovery (1). Constant 80 km/h.*

Ongoing: fault-tolerant control allocation
======

The recovery mode handles one corner. The general version separates **what the body needs** from **which actuators can provide it**: a high-level controller computes desired heave force and pitch/roll moments $$v$$, and a constrained QP distributes them over the actuators that are currently effective,

$$
\min_{u}\ \big\Vert W_v\,(G u - v)\big\Vert_2^2 + \Vert u\Vert_{R}^2
\quad \text{s.t.}\quad u_{\min} \le u \le u_{\max}
$$

where the effectiveness matrix G maps actuator forces to body forces and moments. An unloaded or faulty corner is handled by shrinking its bounds or effectiveness rather than redesigning the controller. Next: deployment on an embedded ECU over CAN with HIL/SIL testing following ISO 26262 practices.

Takeaways
======

- **Linear optimal control assumes every actuator always acts.** Detecting when that stops being true matters as much as tuning Q and R.
- **Design from what a real car can measure.** No road sensor, so the tire force is estimated from suspension states and the commanded force.
- **Smooth switching.** A hard switch between controllers is a disturbance of its own.
