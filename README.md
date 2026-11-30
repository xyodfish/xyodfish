# Yuxia · Robot motion control

**English** · [中文](README.zh-CN.md) · [Portfolio](https://xyodfish.github.io/en/)

I build robotics software for teleoperation and whole-body control. One question runs through my work: when a human motion is mapped onto a robot, which parts of the motion survive? I work from input devices and retargeting through trajectory planning and control, then replay the robot alongside its reference to see where they diverge.

## Following a full-body reference

Both policies run at 50 Hz in closed-loop MuJoCo simulation. Purple shows the reference, and the solid robot shows the controller in action. Select a preview to watch six motions from one checkpoint.

| **G1 TCN v2.1 · 90k** | **H2 GMT** |
| --- | --- |
| [![Dance footwork, a walking turn and a standing stretch](media/g1-gmt.jpg)](https://xyodfish.github.io/media/g1-gmt-showcase.mp4?v=2e6af26ac31a) | [![Overhand throwing, backward walking and jumping](media/h2-gmt.jpg)](https://xyodfish.github.io/media/h2-gmt-showcase.mp4) |
| Dance footwork, a walking turn and a standing stretch | Overhand throwing, backward walking and jumping |
| [▶ 36 s](https://xyodfish.github.io/media/g1-gmt-showcase.mp4?v=2e6af26ac31a) · [Code](https://github.com/xyodfish/g1-gmt-impl) | [▶ 35 s](https://xyodfish.github.io/media/h2-gmt-showcase.mp4) · [Code](https://github.com/xyodfish/h2-gmt-impl) |

**G1** uses temporal convolutions over proprioceptive history to track a full-body reference. Checkpoint 90k follows reference joint velocities and had the lowest mean five-point tracking error (11.0 cm) among five deployed policies. Six clips were selected from 20 held-out motions. **H2** uses temporal convolutions over ten frames of robot state and references up to 0.4 seconds ahead to predict 31 joint position corrections. The replay uses the 276.5k checkpoint.

## What if the operator specifies only five points?

Targets for the pelvis, hands and feet leave the robot to choose how to bend its knees, shift its weight and take a step. I tried two ways of teaching an H2 policy those choices using teachers that could see the full motion.

| **H2 AnyBody** | **H2 Metatron** |
| --- | --- |
| [![Standing, reaching and stepping with five targets](media/anybody.jpg)](https://cdn.jsdelivr.net/gh/xyodfish/h2-anybody@bff2fc37f238/docs/media/h2-anybody-showcase.mp4) | [![Ten motions from the 9k five-point policy](media/metatron.jpg)](https://cdn.jsdelivr.net/gh/xyodfish/h2-metatron@c973b3803d9f/docs/media/h2-metatron-showcase.mp4) |
| Standing, reaching and stepping with five targets | Ten motions from the 9k five-point policy |
| [▶ 18 s](https://cdn.jsdelivr.net/gh/xyodfish/h2-anybody@bff2fc37f238/docs/media/h2-anybody-showcase.mp4) · [Code](https://github.com/xyodfish/h2-anybody) | [▶ 40 s](https://cdn.jsdelivr.net/gh/xyodfish/h2-metatron@c973b3803d9f/docs/media/h2-metatron-showcase.mp4) · [Code](https://github.com/xyodfish/h2-metatron) |

**AnyBody** distills full-body teachers, trains a five-point student, then learns action corrections in a differentiable world model. In fixed-start three-second rollouts, the correction reduced mean five-point error from 21.8 to 7.1 cm for a standing drinking gesture. Straight walking changed only from 23.8 to 23.7 cm.

**Metatron** expresses targets relative to the initial pelvis and uses a SuperMimic teacher to supervise the states the student actually visits. I kept the 9k student for replay. It follows several motions in the showcase, while sustained straight walking on held-out clips remains a weakness.

## Teleoperation, planning and tools

| Project | What I use it for |
|---|---|
| [PUPPET](https://github.com/xyodfish/PUPPET) | Pluggable teleoperation runtime connecting control primitives, motion retargeting and robot backends. |
| [GMR_custom](https://github.com/xyodfish/GMR_custom) | Real-time human-to-humanoid motion retargeting in C++. |
| [PIVOT](https://github.com/xyodfish/PIVOT) | Inspect IK solutions, trajectories and collisions in an OpenGL / ImGui robot viewer. |
| [trajectory_planner_utils](https://github.com/xyodfish/trajectory_planner_utils) | C++17 velocity profiles, geometric paths and multi-segment trajectory composition. |
| [leap_motion_sync_with_ffh](https://github.com/xyodfish/leap_motion_sync_with_ffh) | Drive an FFH dexterous hand from Leap Motion finger tracking over UDP. |
| [teleop_gui](https://github.com/xyodfish/teleop_gui) | Inspect operator inputs, sensor readings and whole-body controller status. |
| [rerun-robotics-cpp](https://github.com/xyodfish/rerun-robotics-cpp) | Inspect motion traces, velocities and errors with Rerun and C++. |
| [SE3_Interpolation](https://github.com/xyodfish/SE3_Interpolation) | Experiments in rigid-body pose interpolation. |

**Toolbox** · C++ · Python · ROS 1/2 · MuJoCo · Pinocchio · TSID · OMPL · ImGui
