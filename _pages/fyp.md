---
permalink: /fyp/
title: "Quadruped Mobile Manipulator for Construction Inspection"
author_profile: true
toc: true
toc_label: "On this page"
---

![Camera arm mounted on the Unitree Go2](/images/fyp/arm-on-go2.png){: .align-right style="width:260px"}

**Final Year Project** · MECH 501, Dept. of Mechanical Engineering, AUB · Sept 2026 – May 2027<br>
**Team:** Farid Bolbol, Houssam Assaad, Mohamed Mahdi Tarhini (Mechanical Eng.), Amjad Khaddaj (Electrical & Computer Eng.)<br>
**Advisor:** Dr. Hussein Hussein<br>
**Status:** first semester complete (proposal presented 2 December 2026); build, integration and testing in spring 2027.

**Key results so far (simulation):** pose error **≤ 3 mm** standing · obstacle memory cut distance walked by **67 %** and replans from **5.3 to 0** · camera arm at **2.38 kg** and **≈ $250** against a 6 kg / $1,500 budget.
{: .notice--primary}

Overview
======

Construction inspection is still largely manual and repetitive. Quadruped robots can now walk a site on their own, and a building information model (BIM) together with a vision-language model (VLM) can log what a camera sees against what *should* be there. The limitation we start from is physical: the Unitree Go2's camera is fixed to its body about **0.40 m off the floor**, so it cannot see ceilings, recesses, corners or occluded elements.

Our answer is to **move the camera, not the robot**: a light, removable 3-DOF camera arm on the Go2, plus an inspection pipeline that reads targets from the BIM, navigates to them, photographs them and checks them.

![Body camera vs arm-mounted camera](/images/fyp/problem.png){: style="max-width:420px"}
*The problem: the body camera's view is blocked; an arm-mounted camera reaches over the obstruction.*

Requirements we committed to:

| Requirement | Target | Current design |
|---|---|---|
| Added mass | ≤ 6 kg | 2.38 kg, own battery |
| Reach | ≥ 0.5 m past the body camera | 0.53 m (0.22 + 0.31 m) |
| Mounting | removable, no chassis change | 4 dock-rail screws |
| Cost | ≤ $1,500 | ≈ $250 |
| Safety | E-stop, limits, ≥ 20 Hz | main switch, joint limits |
| Coverage | ≥ 80 % or +30 pp vs body camera | to be tested (spring) |

Non-technical constraints: one academic year; no faces sent to the VLM; lab tests before any site visit; parts sourced in Lebanon. Relevant standards: ISO 12100, ISO 10218-1/-2, ISO 16739 (IFC), ISO 19650 (BIM).

My role
======

The three mechanical engineers own the arm: mechanism design, dynamics and servo sizing, analysis and testing, with a teammate co-owning localization and robot software. **My part is the inspection pipeline's robotics software: localization, ROS 2 integration and navigation, and the VLM verification step.** Concretely, in the first semester I:

- compared localization options and adapted the selected one (LIO-BIM) to the Go2's LiDAR and IMU;
- set up Nav2 to plan on a map generated from the BIM, with live LiDAR handling everything the BIM does not contain;
- built and evaluated a **memory layer for temporary obstacles** across missions (below);
- implemented the target loop: read a target from the IFC file, choose a viewpoint, navigate, capture, and log the result to the element's GlobalId.


System and approach
======

One IFC file drives the whole pipeline. It generates the Gazebo world, the prior map for SLAM, the navigation map and the list of inspection targets. Everything below runs in simulation on the Go2 (ROS 2 Jazzy, Gazebo Harmonic).

| Step | What happens | Status (Dec 2026) |
|---|---|---|
| 1. BIM model | IFC geometry and target list | in simulation |
| 2. Localize | LIO-BIM: LiDAR-inertial SLAM in the BIM frame | in simulation |
| 3. Navigate | Nav2 on the BIM map plus live LiDAR | in simulation |
| 4. Viewpoint | fixed 1.6 m stand-off, free and in line of sight | interim (next-best-view + arm in spring) |
| 5. Capture | photo logged to the element's GlobalId | in simulation |
| 6. Verify | VLM checks the element against its BIM properties | spring |

![IFC model with the inspection target](/images/fyp/ifc-model.jpg){: style="width:49%"} ![Gazebo world generated from the same IFC](/images/fyp/gazebo-world.jpg){: style="width:49%"}
*Left: BIM (IFC) model with an inspection target. Right: the Gazebo world generated from the same file.*

**Why LIO-BIM.** I compared three localization approaches:

| Option | 3D | Uses BIM | Open code | Robust when site ≠ BIM |
|---|---|---|---|---|
| 2D AMCL on a BIM floor plan | ✗ | ✓ | ✓ | ✗ |
| LiDAR SLAM seeded with the BIM (Tuomisto et al.) | ✓ | ✓ | ✗ | ✓ |
| **LIO-BIM: SLAM with BIM factors (Stührenberg et al.)** | ✓ | ✓ | ✓ | ✓ |

LIO-BIM is open source, runs on ROS 2, has been tested on a quadruped, and drops BIM matches that do not fit the site, which matters on a construction site where the building is, by definition, not finished.

Evidence
======

![LiDAR scan aligned with the BIM point cloud](/images/fyp/lidar-on-bim.jpg){: style="width:49%"} ![RViz in the BIM frame with planned path and costmaps](/images/fyp/rviz-nav.jpg){: style="width:49%"}
*Left: Go2 LiDAR landing on the BIM point cloud. Right: RViz in the BIM frame: LiDAR on BIM walls, planned path (yellow), costmaps.*

- **Localization:** pose error **≤ 3 mm while standing**, against Gazebo ground truth. Open issue: drift along long, bare walls (a known weak case for LiDAR SLAM), to be tuned in spring.
- **Temporary obstacles:** materials and barriers are not in the BIM, so a robot planning on the BIM discovers them late and detours. Following Dr. Hussein's suggestion, we added a **memory of past missions** between the BIM and the live LiDAR, as a three-layer global map:
  1. live LiDAR (always wins; new obstacles are hard constraints);
  2. memory of past missions (only objects *not* in the BIM; confidence fades; removed once seen empty);
  3. BIM (permanent structure).

  | Metric (barrier still present) | No memory | With memory |
  |---|---|---|
  | Distance walked | baseline | **−67 %** |
  | Replans on the way | 5.3 | **0** |
  | Time to forget a removed barrier once seen | n/a | **2 s** (saved for the next mission) |

  *Simulation, one building. No-memory baseline averaged over 3 runs; other cases are single runs, so these numbers are preliminary.*
- **Target logging:** each target is read from the IFC with its class, GlobalId and properties, and the captured photo is logged back to that GlobalId.

![IFC properties of an inspection target](/images/fyp/ifc-target.png){: style="max-width:260px"}
*Target properties read from the IFC (class, GlobalId, mounting height, etc.).*


Engineering takeaways
======

- **Design for the model being wrong.** A construction site differs from its BIM by definition, so the localizer must reject BIM matches that don't fit, and the map must remember obstacles the BIM doesn't know about.
- **Measure against a baseline.** The obstacle-memory layer is judged by distance walked and replans against a no-memory run, not by "it works".
- **Agree on interfaces early.** With three mechanical engineers on the arm, camera pose, mounting and power were fixed up front. The servos' 74 W stall power exceeds the Go2 port's 36 W (12 V, 3 A), so the arm carries its own 3S LiPo.

Next steps (spring 2027)
======

| Test | Metric | Target |
|---|---|---|
| Localization | error vs ground truth | ≤ 15 cm |
| Mission | targets reached | ≥ 90 % |
| Temporary objects | distance, replans | better than no-memory |
| VLM check | accuracy, recall | reported |
| Coverage (with arm) | views vs body camera | benchmarks above |

Schedule: buy and print parts, assemble and bench-test the arm, ROS 2 control of the arm, VLM + BIM module, then benchmarks, final report and demo (Jan–May 2027). Budget ≈ $250 against a $1,500 limit.

*AI use: as declared in our presentation, the team used Claude and ChatGPT for brainstorming, formatting reports and presentations, and debugging code.*
