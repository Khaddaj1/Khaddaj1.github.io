---
permalink: /
title: "Robotics, control and data-driven modeling"
author_profile: true
redirect_from:
  - /about/
  - /about.html
feature_row:
  - image_path: teasers/fyp.jpg
    alt: "RViz view of the quadruped navigating in the building-model frame"
    title: "Quadruped inspection robot (FYP)"
    excerpt: "Inspection pipeline for a Unitree Go2 with a camera arm: LIO-BIM localization and Nav2 driven by the building model. A memory of site objects cut distance walked by **67 %** and replans from **5.3 to 0**."
    url: "/fyp/"
    btn_label: "Project"
    btn_class: "btn--primary"
  - image_path: teasers/vindy.jpg
    alt: "Learned vs true tire-force uncertainty"
    title: "VINDy-C: uncertainty-aware vehicle models for MPC"
    excerpt: "SINDy-MPC cut RMS lateral tracking error by **> 95 %** vs pure pursuit. Hierarchical variational identification: validation **R² > 0.999** on all channels, with calibrated tire-force uncertainty for stochastic MPC."
    url: "/portfolio/vindy-smpc/"
    btn_label: "Deep dive"
    btn_class: "btn--primary"
  - image_path: teasers/suspension.jpg
    alt: "Estimated tire normal force with recovery mode"
    title: "Active suspension with wheel-bounce recovery"
    excerpt: "7-DOF full-car MIMO LQR under ISO 8608 roads, plus a road-sensor-free tire-force estimator that blends in a contact-recovery law when a wheel unloads."
    url: "/portfolio/active-suspension/"
    btn_label: "Deep dive"
    btn_class: "btn--primary"
---

Final-year Electrical and Computer Engineering student at the American University of Beirut (expected May 2027), double track in **Control & Robotics** and **Artificial Intelligence**, working on research projects in the ECE department since January 2024. I build models of physical systems, design controllers and estimators against them, and make sure they still work when the model is wrong.

[Download CV (PDF)](/files/Amjad_Khaddaj_CV.pdf){: .btn .btn--primary} [All projects](/portfolio/){: .btn .btn--inverse}

Selected work
======

{% include feature_row %}

What I bring
======

| Area | Tools and methods |
|---|---|
| Control | MPC (acados, CasADi), LQR/LQG, feedback linearization, fault-tolerant control and allocation |
| Robotics | ROS 2, Nav2, SLAM (LIO-BIM), Unitree Go1/Go2, Dobot cobot programming |
| Estimation & identification | EKF, UKF, particle filters, sensor fusion; SINDy / VINDy sparse and variational identification |
| Simulation | NVIDIA Isaac Sim, Gazebo, Project Chrono, MATLAB/Simulink, Unity |
| Software & embedded | Python, C++, C, PyTorch, Linux; CAN, I2C, HIL/SIL |

How my work connects
======

My projects look different on the surface: an RF front end, a UPS inverter, a car suspension, a learned vehicle model, a walking robot. Underneath, they follow the same two steps: **build a model of the system, then optimize a design or a decision against it.** In RF design that meant optimizing microstrip geometry in ADS against S-parameter specifications. In control it means LQR, model predictive control and constrained allocation. In data-driven modeling it means fitting the model itself by optimization (sparse regression, variational inference). The question that decides whether any of it survives contact with reality: **how good is the model, and what happens when it is wrong?**

What I am looking for
======

**Robotics, mechatronics and automation engineering roles** where control meets real hardware: integrating and tuning robot software stacks (ROS 2, navigation, manipulation), designing controllers and estimators that hold up when the model is imperfect, and taking them from simulation to deployment.

Contact: [Amjad1kh.ak@gmail.com](mailto:Amjad1kh.ak@gmail.com) · [LinkedIn](https://www.linkedin.com/in/amjad-khaddaj) · [GitHub](https://github.com/Khaddaj1)
