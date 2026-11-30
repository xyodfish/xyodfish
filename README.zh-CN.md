# Yuxia · 机器人运动控制

[English](README.md) · **中文** · [个人作品集](https://xyodfish.github.io/)

我做机器人软件与运动控制。我关心一个具体问题：人的动作到了机器人身上，哪些细节还能保留下来？我的工作从动捕与遥操作输入开始，经过动作重定向、轨迹规划和全身控制，最后把机器人实际走出的动作与输入参考并排回放。

## 给完整动作，让机器人跟上

这两套策略都以 50 Hz 在 MuJoCo 中闭环运行。紫色是输入参考，原色是策略控制的机器人。点封面可以看同一套权重连续展示六种动作。

| **G1 TCN v2.1 · 90k** | **H2 GMT** |
| --- | --- |
| [![舞步、行走转向与站立拉伸](media/g1-gmt.jpg)](https://xyodfish.github.io/media/g1-gmt-showcase.mp4?v=2e6af26ac31a) | [![过肩投掷、倒走与纵跳](media/h2-gmt.jpg)](https://xyodfish.github.io/media/h2-gmt-showcase.mp4) |
| 舞步、行走转向与站立拉伸 | 过肩投掷、倒走与纵跳 |
| [▶ 36 s](https://xyodfish.github.io/media/g1-gmt-showcase.mp4?v=2e6af26ac31a) · [源码](https://github.com/xyodfish/g1-gmt-impl) | [▶ 35 s](https://xyodfish.github.io/media/h2-gmt-showcase.mp4) · [源码](https://github.com/xyodfish/h2-gmt-impl) |

**G1** 用时间卷积编码本体历史，跟随全身参考。90k 策略使用参考关节速度，在五份部署权重中五点跟踪误差最低（11.0 cm）；六段展示选自 20 条固定留出动作。**H2** 用时间卷积读取 10 帧本体历史，结合最远 0.4 秒的未来参考，预测 31 个关节的位置修正。视频使用 276.5k 权重。

## 只给骨盆、双手和双脚，其他关节怎么办？

五个点可以描述手脚要到哪里，却留下了膝盖怎么弯、重心怎么移、何时迈步的问题。我在 H2 上尝试了两种用完整动作教师训练五点策略的方法。

| **H2 AnyBody** | **H2 Metatron** |
| --- | --- |
| [![五点目标下的站立、抬手与迈步](media/anybody.jpg)](https://cdn.jsdelivr.net/gh/xyodfish/h2-anybody@bff2fc37f238/docs/media/h2-anybody-showcase.mp4) | [![9k 五点策略的十段动作](media/metatron.jpg)](https://cdn.jsdelivr.net/gh/xyodfish/h2-metatron@c973b3803d9f/docs/media/h2-metatron-showcase.mp4) |
| 五点目标下的站立、抬手与迈步 | 9k 五点策略的十段动作 |
| [▶ 18 s](https://cdn.jsdelivr.net/gh/xyodfish/h2-anybody@bff2fc37f238/docs/media/h2-anybody-showcase.mp4) · [源码](https://github.com/xyodfish/h2-anybody) | [▶ 40 s](https://cdn.jsdelivr.net/gh/xyodfish/h2-metatron@c973b3803d9f/docs/media/h2-metatron-showcase.mp4) · [源码](https://github.com/xyodfish/h2-metatron) |

**AnyBody** 先蒸馏全身教师，再训练五点学生，最后用可微世界模型学习动作修正。固定起点的 3 秒仿真中，加入修正后，站立饮水的五点平均位置误差从 21.8 cm 降到 7.1 cm，直行仅从 23.8 cm 变为 23.7 cm。

**Metatron** 把五点目标定义在初始骨盆坐标系中，让 SuperMimic 教师在学生走到的状态上提供监督。最终保留了 9k 学生；精选片段能完成多种动作，留出集上的持续直行仍是短板。

## 遥操作、规划与工具

| 项目 | 用途 |
|---|---|
| [PUPPET](https://github.com/xyodfish/PUPPET) | 遥操作运行框架，把输入设备、控制指令、动作重定向与机器人执行端接起来。 |
| [GMR_custom](https://github.com/xyodfish/GMR_custom) | 用 C++ 实时把人体动作映射到人形机器人的骨架。 |
| [PIVOT](https://github.com/xyodfish/PIVOT) | 在 OpenGL / ImGui 中查看逆运动学解、回放轨迹并检查碰撞。 |
| [trajectory_planner_utils](https://github.com/xyodfish/trajectory_planner_utils) | 在 C++17 中生成速度曲线和几何路径，并拼接多段轨迹。 |
| [leap_motion_sync_with_ffh](https://github.com/xyodfish/leap_motion_sync_with_ffh) | 将 Leap Motion 的手指跟踪映射到 FFH 灵巧手，通过 UDP 发送指令。 |
| [teleop_gui](https://github.com/xyodfish/teleop_gui) | 查看遥操作输入、传感器读数和全身控制器状态。 |
| [rerun-robotics-cpp](https://github.com/xyodfish/rerun-robotics-cpp) | 用 Rerun 和 C++ 对照运动轨迹、速度与误差。 |
| [SE3_Interpolation](https://github.com/xyodfish/SE3_Interpolation) | 研究刚体位姿在 SE(3) 上的插值。 |

**常用工具** · C++ · Python · ROS 1/2 · MuJoCo · Pinocchio · TSID · OMPL · ImGui
