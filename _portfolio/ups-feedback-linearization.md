---
title: "Feedback Linearization of a Three-Phase UPS Inverter"
order: 4
excerpt: "MIMO feedback linearization in the d–q frame to decouple and regulate a three-phase UPS inverter's output voltage, tested in Simulink under linear and nonlinear loads.<br/><img src='/images/ups/fl-block-diagram.png' width='420' alt='Feedback linearization block diagram'>"
collection: portfolio
---

**EECE 669 (Nonlinear Control), AUB · May 2025 · Team:** Malak Ammar, Amjad Khaddaj · **Supervisor:** Dr. Dany Abou Jaoude

Problem
======

Sensitive loads (industrial, medical, data centers) need clean, uninterrupted three-phase voltage. A UPS inverter supplies backup power and must actively reject sags, swells and harmonics. Conventional PI, repetitive and resonant controllers are sensitive to parameters and load current, and need bespoke filter design. The coupling between the d and q axes makes the problem multivariable.

Approach
======

![State-space model of the three-phase UPS inverter](/images/ups/state-space.png){: style="max-width:460px"}

- Modeled the inverter with its LC filter in the synchronous d–q frame: four states (i_d, i_q, v_cd, v_cq) and two inputs.
- Applied **MIMO feedback linearization**: algebraically cancel the nonlinear and cross-coupling terms so each axis becomes an independent chain of integrators, then design a tracking controller for each.
- Tuned the resulting third-order closed-loop characteristic, T_d(s) = (k₁₁s² + k₁₂s + k₁₃) / (s³ + k₁₁s² + k₁₂s + k₁₃), for fast, well-damped voltage regulation.
- Implemented and tested in Simulink against linear and nonlinear loads.

![Feedback linearization control structure](/images/ups/fl-block-diagram.png)

Results
======

![Output voltage, linear load](/images/ups/linear-load.png){: style="width:49%"} ![Output voltage, nonlinear load](/images/ups/nonlinear-load.png){: style="width:49%"}
*Output voltage vs reference. Left: linear load, which settles cleanly onto the reference. Right: nonlinear load, which tracks the reference with visible ripple from the load's harmonic currents.*

{: .notice--warning}
**Please add:** the THD numbers if you computed them, and your part of the work vs Malak's.

Reflection
======

{: .notice--warning}
**Draft reflection: edit in your own words.**

Feedback linearization is exact only when the model is. The linear-load result looks ideal; the nonlinear load shows the price of cancelling dynamics you only approximately know. This was my first concrete encounter with the question that now drives my research: what happens to a model-based controller when the model is wrong, and how should the controller know?
