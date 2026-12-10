---
title: "Terrain-Adaptive Active Suspension with Wheel-Bounce Recovery"
order: 2
excerpt: "A 7-DOF full-car active suspension under stochastic ISO 8608 roads with bumps and potholes: an LQR that prioritizes pitch and roll, plus a recovery mode that detects a wheel losing contact, without measuring the road, and blends in a contact-restoring controller.<br/><img src='/images/suspension/full-car-model.png' width='420' alt='Full-car suspension model'>"
collection: portfolio
---

**Research assistant (VIPP), Dept. of ECE, AUB · Supervisor: Dr. Naseem Daher · Report: February 2026; work ongoing**

Problem
======

Off-road and autonomous vehicles meet random, high-energy road disturbances that cause loss of tire contact, sudden load transfer and, in the worst case, rollover. An active suspension can inject force to keep the body level and the tires loaded, but only while each wheel is actually on the ground. **When a wheel bounces, its actuator stops being useful, and the vehicle has fewer working actuators than degrees of freedom to control.**

Approach
======

**Model.** A 7-DOF full-car model (heave, pitch, roll, and four unsprung masses; 14 states) with four force actuators, parameterized for a 1,500 kg vehicle. Actuator limits come from hydraulic physics: maximum supply pressure × piston area gives a realistic bound of roughly 15–30 kN, plus rate limits from valve bandwidth.

![Full-car model](/images/suspension/full-car-model.png){: style="max-width:520px"}

**Road.** Stochastic profiles following ISO 8608 (road PSD generated from shaped white noise), combined with cosine-modeled bumps and potholes. Real terrain is harsher than either alone.

**Baseline controller.** MIMO LQR with weights that prioritize pitch, roll and their rates, evaluated against stability envelopes: load-transfer ratio, pitch/roll limits and the tire friction ellipse.

**Wheel-bounce recovery (hybrid mixing control).**
1. **Estimate the tire normal force without measuring the road**, from the unsprung-mass equation using unsprung acceleration (filtered differentiation), suspension deflection and rate, and the applied actuator force, clipped at zero because a tire can only push.
2. **Blend** the front-left actuator command between the LQR and a recovery law: u = (1 − α)·u_LQR + α·u_rec. The blend factor α rises as the estimated tire force falls between two thresholds (strong contact → near unloading) and follows a first-order filter so switching is smooth.
3. **Recovery law:** damp wheel-hop velocity, prevent suspension over-extension, and damp rebound.

The remaining three actuators keep stabilizing the body while the bouncing corner focuses on regaining contact.

Results
======

![Road input: ISO 8608 PSD with bumps and potholes](/images/suspension/road-psd-bumps.png){: style="width:49%"} ![Pitch and roll under LQR](/images/suspension/pitch-roll-lqr.png){: style="width:49%"}
*Left: stochastic road with bumps and potholes at all four wheels. Right: pitch/roll angles and rates under LQR.*

![Estimated front-left tire force with recovery mode](/images/suspension/fl-tire-force-recovery.png){: style="width:49%"} ![Blend factor alpha over time](/images/suspension/blend-factor.png){: style="width:49%"}
*Left: estimated front-left tire normal force with recovery active, which stays mostly positive (in contact). Right: the blend factor α switching between LQR (0) and recovery (1). Simulation at a constant 80 km/h.*

The recovery architecture relies only on measurable or estimable states, needs no road sensing, and generalizes to all four corners.

Supporting material: research report, February 2026. <!-- Upload to /files/ and link if your supervisor agrees -->

**Ongoing:** a fault-tolerant control architecture for wheel bounce and airborne recovery on uneven, slippery terrain, and deployment of the controller on an embedded ECU over CAN with HIL/SIL testing following ISO 26262 practices.

{: .notice--warning}
**Please confirm:** the "Ongoing" line comes from your CV. Add a result or figure from the fault-tolerant allocator work if it can be shared.

Reflection
======

{: .notice--warning}
**Draft reflection: edit in your own words.**

- **The LQR answers the wrong question when a wheel is in the air.** Linear optimal control assumes every actuator always acts. Seeing the tire force cross zero in simulation turned the problem from tuning weights into detecting a change in the system's structure and responding to it.
- **Estimate what you cannot measure.** Road profile sensors are rarely available, so the design had to work from quantities a real car has. That constraint shaped the whole recovery scheme.
- **Smooth switching matters.** A hard switch between controllers creates its own disturbance; the first-order blend was the difference between a recovery mode and a new source of oscillation.
