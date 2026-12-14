---
permalink: /fyp/
title: "Quadruped Mobile Manipulator for Enhanced Visual Inspection in Construction Sites"
author_profile: true
toc: true
toc_label: "On this page"
---

**Final Year Project** · MECH 501/502, Dept. of Mechanical Engineering, AUB · Sept 2026 – May 2027<br>
**Team:** Houssam Assaad, Farid Bolbol, Mohamed Mahdi Tarhini (Mechanical Eng.) and Amjad Khaddaj (Electrical & Computer Eng.)<br>
**Advisor:** Dr. Hussein Hussein<br>
**Status:** fall semester complete (Fall Final Report, 13 Dec 2026); build, integration and testing in spring 2027.

**Fall results (simulation, Go2 in Gazebo):** robot pose within **1–3 mm** of ground truth while standing · memory of site objects cut the distance walked by **67 %** and replans from **5.3 to 0** · build-ready camera arm at **2.38 kg** and **≈ USD 238**, against 6 kg and USD 1,500 limits.
{: .notice--primary}

![Design E camera arm on the Unitree Go2](/images/fyp/arm-on-go2.jpg){: .align-right style="width:300px"}

The problem
======

Quadruped robots can now walk a construction site and inspect it against the building information model (BIM). But their camera is fixed to the body, about 0.40 m off the floor, so elements above the robot, behind obstacles, in recesses or at unusual heights cannot be seen from any safe body pose. Published systems also forget temporary site objects (barriers, stockpiles, fences) within seconds of losing sight of them, so every mission rediscovers the same blockages late.

Our approach is to **move the camera, not the robot**: a lightweight, removable camera arm on a Unitree Go2, coordinated with an inspection pipeline that localizes the robot in the BIM, navigates to each target, photographs it and links the result to the right BIM element.

Objectives
======

| Objective | Target |
|---|---|
| Camera reach | ≥ 0.5 m beyond the body camera in at least one direction |
| Added mass and mounting | ≤ 6 kg; removable without modifying the robot |
| Inspection coverage | ≥ 80 % coverage, or ≥ 30 percentage points over the body camera, in 3 scenarios |
| Safety | ≥ 50 mm clearance, stability check before every pose, ≥ 20 Hz control, emergency stop |
| Localization in the BIM frame | ≤ 15 cm RMSE |
| Mission execution | ≥ 90 % of targets reached and imaged |
| Temporary objects | remembered across missions; removed as soon as they are seen absent |
| VLM inspection and BIM link | structured observation per image, linked to the correct BIM element |
| Budget | ≤ USD 1,500 of new parts |

My specialty and role
======

The team split into two parallel streams that meet at a shared map and viewpoint interface:

- **Camera arm** (Farid Bolbol, Mohamed Mahdi Tarhini): mechanism design, CAD, dynamics and sourcing.
- **Inspection pipeline** (Houssam Assaad and **me**): everything that lets the robot know where it is in the building, get to a target, and record what it sees against the BIM.

As the team's only electrical and computer engineer, my contribution is on the robotics software side: **state estimation and localization, ROS 2 integration, navigation, and the VLM inspection step**. That draws directly on my estimation background (EKF/UKF, sensor fusion), EECE 698 Autonomous Mobile Robotics, and my research on models that are known to be imperfect.

Progress to date
======

**Pipeline, built and tested in simulation** (ROS 2 Jazzy, Gazebo Harmonic, using the lab's Go2 model and gait controller):

![IFC model and the Gazebo world generated from it](/images/fyp/ifc-gazebo.jpg)
*One IFC file generates everything: (a) the BIM sample house with an added fire-extinguisher target; (b) the Gazebo world built from the same file.*

1. **BIM processing.** Our conversion scripts turn one IFC file into the Gazebo world, the BIM feature clouds for localization (2,507 edge and 29,400 planar points), a 0.05 m navigation map, and the target list (GlobalId, class, pose, properties). Because everything comes from the same file, the simulated site, localization prior and map always agree.
2. **Localization in the BIM frame with LIO-BIM**, LiDAR-inertial SLAM with BIM factors. We chose it over AMCL on a 2D BIM map and over BIM-initialized SLAM because it is 3D, open source, tested on a quadruped, and *rejects* BIM matches that do not fit the site.
3. **Navigation with Nav2** in the BIM frame. The global costmap has four layers (BIM map, memory, live LiDAR, inflation), and velocity commands go to the Go2's own gait controller.
4. **Memory layer for temporary objects.** This was added after our advisor asked how the robot should handle objects that are not in the BIM.
5. **BIM link.** Each capture is logged with the target's GlobalId, class, location and viewpoint.

![LIO-BIM running on the simulated Go2](/images/fyp/liobim.jpg){: style="width:49%"} ![Nav2 navigating to the target](/images/fyp/nav2.jpg){: style="width:49%"}
*Left: LIO-BIM matching BIM features against the live scan, with the estimated path (green). Right: Nav2 with the local costmap from live LiDAR and the planned path.*

**Memory experiment.** A barrier that is not in the BIM blocks the shortest route to the target. Without memory, the robot finds it only on arrival and replans repeatedly. With memory from a previous mission, it takes the open route from the start:

![Test world and the memory recorded in a previous mission](/images/fyp/memory-world.png)

![Distance walked with and without memory](/images/fyp/memory-results.png)

| Case | Distance walked | Replans |
|---|---|---|
| Barrier present, BIM only (3 runs) | 28.7 ± 3.2 m | 5.3 |
| Barrier present, with memory | **9.4 m (−67 %)** | **0** |
| Barrier removed, outdated memory | 9.4 m (vs 7.5 m) | 0 |
| Barrier removed, next mission (memory updated) | 7.5 m | 0 |

Once the robot saw that the barrier was gone, it was removed from memory in **about 2 s**. Because memory is a *soft* cost, an outdated memory costs a 25 % detour, never a blocked route. The target was reached in 8 of 9 logged runs (the ninth was stopped before arrival).

![RViz without and with memory](/images/fyp/memory-rviz.jpg)
*(a) Without memory, the robot finds the barrier only at the opening. (b) Next mission with updated memory: remembered site objects (red) are avoided and the removed barrier is forgotten.*

**Camera arm (teammates' stream), build-ready.** After six design iterations, Design E is a 3-DOF yaw–pitch–pitch arm with all servos at the base. It weighs **2.38 kg** with its own battery, reaches **0.51 m** from the shoulder and up to **0.65 m** above the mount, and is priced at **≈ USD 238**. Dynamics analysis shows a 26 s inspection cycle uses only 19 % of the shoulder servo's limit. Walking analysis showed the arm must be stowed, with servos off, while the robot walks.

Challenges and setbacks this semester
======

**1. Localization drifted while walking.** Standing still, the pose was within 1–3 mm of ground truth. On the first untuned walking run, though, the error grew to **0.36 m RMSE** (1.09 m maximum, 3.7° heading). It happened between two long, parallel, featureless walls, a known degenerate case for LiDAR SLAM, and the BIM cannot help there because it contains the same walls. *How we are handling it:* we reported it as not yet meeting the 15 cm requirement rather than quoting only the standing number. The spring plan adds structure and AprilTags to the test area, filters leg points more strictly, tunes the parameters, and measures RMSE with and without BIM factors (test T13).

**2. LIO-BIM did not run on our stack.** It would not build on ROS 2 Jazzy (GTSAM version conflicts, plus a transform published without a parent frame), and it expected a different sensor format. *How we overcame it:* we fixed the build, moved IFC and AprilTag processing out of it, wrote an adapter that converts the Go2's LiDAR and IMU data and removes returns from the robot's own legs, and lowered the BIM-overlap threshold from 0.65 to 0.5 because the simulated ground plane is not in the BIM.

**3. The robot saw walls that did not exist.** As the Go2 pitches while walking, floor returns rose above the obstacle-height threshold and appeared as obstacles. *How we overcame it:* we raised the minimum obstacle height to 0.30 m in the global costmap and the memory layer, which removed the false obstacles.

**4. Drift corrupted the memory.** Once, localization drift made the memory delete a real object, which was only re-learned on a later mission. *Lesson:* memory is only as good as localization. The spring rule will require an area to be seen empty from several poses before an object is forgotten.

**5. No model of our own building, and a change of plan.** No AUB IFC model was available, so the fall work used the buildingSMART IFC4 sample house; in spring we model the real test area. Our first localization plan was to run RTAB-Map SLAM and compare its map to the BIM. Comparing approaches led us to LIO-BIM, which uses the BIM inside the estimator instead of after it.

What I learned
======

- **The model is never the site.** In my research the "model" is an identified vehicle; here it is the BIM. In both cases the useful design treats the model as information to verify, not truth: LIO-BIM rejects BIM matches that don't fit, and the memory layer adds what the BIM doesn't know.
- **Report the failure case, not only the best number.** 1–3 mm standing and 0.36 m walking are both true. Only the second tells the team what to work on next.
- **Measure against a baseline.** The memory layer counts as an improvement because it was compared with a no-memory run on distance walked and replans.
- **Interfaces decide integration.** With two streams and four people, the shared map, the viewpoint requests and the arm's joint limits had to be agreed early. For example, the servos' 74 W stall power exceeds the Go2 dock's 36 W, so the arm carries its own battery.

Spring plan (my stream)
======

| Step | Work | Test |
|---|---|---|
| Test area | IFC model of the real test area; surveyed AprilTags | – |
| Localization on the Go2 | Run and tune LIO-BIM on the robot; measure with and without BIM factors | T13: ≤ 15 cm RMSE |
| BIM-aware map | 3D map separating confirmed structure, missing BIM elements and temporary objects; Hybrid-A* planner | T14: ≥ 90 % of targets |
| Memory | Drift-tolerant clearing rule; compare memory variants over 5 runs each | T16 |
| VLM and BIM link | Three-stage prompting, labeled image set, cloud vs local model; camera pose and VLM answer in each record | T15 |
| Integration (whole team) | Joint robot-and-arm viewpoint planning with 50 mm clearance and stability checks; coverage in 3 scenarios | T11, T12 |

*AI use, as declared in our Fall Final Report: the inspection-pipeline code (IFC conversion scripts, LiDAR adapter, LIO-BIM build fixes, mission node, memory layer) was written with Claude from the team's design decisions, and Claude helped with the arm's simulation scripts, plots and diagrams. Design decisions, experiments and every reported number are the team's own.*
