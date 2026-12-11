---
title: "Feedback Linearization of a Three-Phase UPS Inverter"
order: 4
excerpt: "MIMO feedback linearization in the d–q frame to decouple and regulate a three-phase UPS inverter's output voltage, with a pole-placed third-order tracking law, tested in Simulink under linear and nonlinear loads.<br/><img src='/images/ups/fl-block-diagram.png' width='420' alt='Feedback linearization block diagram'>"
collection: portfolio
toc: true
toc_label: "Deep dive"
---

**EECE 669 (Nonlinear Control), AUB · May 2025 · Team:** Malak Ammar, Amjad Khaddaj · **Supervisor:** Dr. Dany Abou Jaoude

Problem
======

Sensitive loads (industrial, medical, data centers) need clean, uninterrupted three-phase voltage. A UPS inverter supplies backup power and must actively reject sags, swells and harmonics. Conventional PI, repetitive and resonant controllers are sensitive to parameters and load current, and need bespoke filter design. In the synchronous d–q frame the LC output filter couples the two axes through ω terms, so this is a multivariable, nonlinear tracking problem.

Model
======

![State-space model of the three-phase UPS inverter](/images/ups/state-space.png){: style="max-width:480px"}

States are the inductor currents and capacitor voltages in the d–q frame, $$x = [i_d,\ i_q,\ v_{cd},\ v_{cq}]^\top$$, with the inverter voltages $$u = [v_d,\ v_q]^\top$$ as inputs and the output voltages $$y = [v_{cd},\ v_{cq}]^\top$$ to regulate. The load enters through its active and reactive power, which makes the capacitor-voltage dynamics nonlinear: $$\dot x = f(x) + G\,u$$.

Feedback linearization
======

Each output has relative degree 2: the input reaches $$v_c$$ only through the inductor current. Differentiating each output twice gives

$$
\ddot y = a(x) + E(x)\,u,
$$

where $$a(x)$$ collects the drift, cross-coupling and load terms and $$E(x)$$ is the decoupling matrix. Wherever E(x) is invertible, the control

$$
u = E(x)^{-1}\big(\nu - a(x)\big)
$$

cancels the nonlinearities and the d–q coupling exactly, leaving two independent double integrators, $$\ddot y_d = \nu_d$$ and $$\ddot y_q = \nu_q$$.

Tracking law and pole placement
======

Each linearized channel gets a PID-type outer loop with integral action, so constant disturbances and model offsets are rejected:

$$
\nu = k_{11}\,(\dot y^{*} - \dot y) + k_{12}\,(y^{*} - y) + k_{13}\!\int (y^{*} - y)\,dt
\quad\Longrightarrow\quad
T_d(s) = \frac{k_{11}s^2 + k_{12}s + k_{13}}{s^3 + k_{11}s^2 + k_{12}s + k_{13}}
$$

With $$k_{11} = 9.1\times10^{3}$$, $$k_{12} = 2.115\times10^{7}$$ and $$k_{13} = 2.025\times10^{9}$$, the characteristic polynomial factors exactly as

$$
s^3 + k_{11}s^2 + k_{12}s + k_{13} = (s + 100)\,(s + 4500)^2,
$$

a critically damped double pole at 4,500 rad/s (≈ 716 Hz) for fast voltage tracking, plus a slow pole at 100 rad/s from the integral action, which removes steady-state error.

![Feedback linearization control structure](/images/ups/fl-block-diagram.png)
*Full control structure: tracking controllers on each axis, the E⁻¹(x) decoupling block, and the inverter with its LC filter in the d–q frame.*

Results
======

![Output voltage, linear load](/images/ups/linear-load.png){: style="width:49%"} ![Output voltage, nonlinear load](/images/ups/nonlinear-load.png){: style="width:49%"}
*Output voltage vs reference in Simulink. Left: linear load, which settles cleanly onto the reference. Right: nonlinear load, which tracks the reference with visible ripple from the load's harmonic currents.*

Takeaways
======

- **Exact cancellation is exact only when the model is.** The nonlinear-load ripple is the price of cancelling dynamics that are only approximately known.
- **Linearize first, then design with linear tools.** After cancellation, pole placement on a simple integrator chain set the whole closed-loop response.
- **Integral action is the safety net** for what the cancellation misses.
