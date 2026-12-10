---
permalink: /internship/
title: "Internship: Simulation Engineer Intern, inmind.ai"
author_profile: true
---

**inmind.ai, Beirut · July – August 2025**

What I worked on
======

- Built a **warehouse digital twin in NVIDIA Isaac Sim** with physics simulation, including a robot asset modeled from its joints and sensors (revolute joints, differential drive, onboard sensors).
- Generated **randomized synthetic data** with Isaac Sim's Synthetic Data Generation (SDG) tools, for training perception models without hand-labeling.
- Built a **randomized-terrain maze generator in Unity 6** for testing navigation in varied environments.

{: .notice--info}
**Evidence to add:** screenshots of the warehouse twin and the robot asset, a sample of the generated synthetic data (images with labels), and a short clip of the Unity maze generator, if inmind.ai allows sharing them. Put images in `images/internship/` and reference them here.

What it taught me
======

{: .notice--warning}
**Draft reflection: rewrite in your own words.** I don't have your account of the internship yet; the points below are prompts, not facts.

- **Simulation is an engineering product.** A digital twin is only useful if its physics, sensor models and randomization are close enough to reality for the purpose it serves. *What did you have to get right, such as joint limits, friction, sensor noise or lighting, for the data or tests to be useful?*
- **Randomization is a design choice.** Domain randomization only helps if you randomize what actually varies in the real deployment. *How did you decide the ranges?*
- **Professional workflow.** *What was different from coursework: reviews, deadlines, reusable assets, documentation, working with a team?*

How it connects
======

{: .notice--warning}
**Draft: edit.**

The internship sits between my research and my FYP. In my vehicle-dynamics research, every learned model comes from simulated data, so the quality of that simulator bounds the quality of the model. In the FYP, the entire inspection pipeline is first validated in a Gazebo world generated from a building model. Both depend on the same lesson: know what your simulator does and does not represent before you trust results from it.
