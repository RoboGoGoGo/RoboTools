# Awesome Robotics Software and Tools

A curated guide to open-source robotics software: middleware, control, planning, estimation, perception, visualization, recording and robot learning.

**29 curated projects and resources.** Last source review: **2 December 2026**.

Choose components by their role in the robotics stack. RoboSim indexes simulators, RoboModels indexes policies/checkpoints, and RoboTeleop indexes operator interfaces and collection systems. Entries span open-source license families.

**Availability:** **Source** means upstream code is public. Optional professional features, hosted services, plugins and dependencies may have separate terms. Choose a compatible release or ROS distribution across the stack.

## Contents

- [Robot middleware, control and navigation](#robot-middleware-control-and-navigation)
- [Kinematics, dynamics, planning and optimization](#kinematics-dynamics-planning-and-optimization)
- [Perception, mapping and state estimation](#perception-mapping-and-state-estimation)
- [Visualization and debugging](#visualization-and-debugging)
- [Recording formats and data transport](#recording-formats-and-data-transport)
- [Robot learning and experiment libraries](#robot-learning-and-experiment-libraries)
- [Choosing components](#choosing-components)
- [Related directories](#related-directories)
- [Contributing and review](#contributing-and-review)
- [License](#license)

## Robot middleware, control and navigation

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [ROS 2](https://github.com/ros2/ros2) | Robot middleware ecosystem, source manifests and links to supported distributions. | **Source** · Distribution manifests; licenses and compatibility are package-specific. |
| [ros2_control](https://github.com/ros-controls/ros2_control) | Hardware interfaces, controller lifecycle and real-time control framework for ROS 2. | **Source** · [Apache-2.0 code](https://github.com/ros-controls/ros2_control/blob/master/LICENSE); requires a robot hardware plugin. |
| [MoveIt 2](https://github.com/moveit/moveit2) | Manipulation planning, kinematics, collision checking and execution integrations. | **Source** · [BSD-3-Clause code](https://github.com/moveit/moveit2/blob/main/LICENSE.txt); configure robot models, planning groups and controllers. |
| [Nav2](https://github.com/ros-navigation/navigation2) | ROS 2 navigation, planning, control and behavior-tree integration. | **Source** · [Package-specific Apache-2.0 / BSD-3-Clause / LGPL terms](https://github.com/ros-navigation/navigation2/blob/main/LICENSE); navigation stack with package-specific terms. |

## Kinematics, dynamics, planning and optimization

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [Pinocchio](https://github.com/stack-of-tasks/pinocchio) | Rigid-body kinematics, dynamics and derivatives for articulated robots. | **Source** · [BSD-2-Clause code](https://github.com/stack-of-tasks/pinocchio/blob/master/LICENSE); requires an articulated robot model. |
| [OMPL](https://github.com/ompl/ompl) | Sampling-based motion-planning algorithms. | **Source** · [BSD-3-Clause code](https://github.com/ompl/ompl/blob/main/LICENSE); supply validity checks and state-space definitions. |
| [Klampt](https://github.com/krishauser/Klampt) | Robot modeling, planning, simulation and visualization toolkit. | **Source** · [BSD-3-Clause code](https://github.com/krishauser/Klampt/blob/master/LICENSE); optional dependencies carry separate notices. |
| [CasADi](https://github.com/casadi/casadi) | Symbolic differentiation and numerical optimization for control problems. | **Source** · [LGPL-3.0 license](https://github.com/casadi/casadi/blob/main/LICENSE.txt); solver plugins may add terms. |
| [Crocoddyl](https://github.com/loco-3d/crocoddyl) | Optimal control for robot dynamics and contact-rich motion. | **Source** · [BSD-3-Clause code](https://github.com/loco-3d/crocoddyl/blob/master/LICENSE); provide dynamics, costs and contact definitions. |
| [Ruckig](https://github.com/pantor/ruckig) | Online trajectory generation with velocity, acceleration and jerk limits. | **Source** · [MIT community code](https://github.com/pantor/ruckig/blob/main/LICENSE); professional features are separately offered. |
| [Drake](https://github.com/RobotLocomotion/drake) | Multibody modeling, optimization and control tools. | **Source** · [BSD-3-Clause code](https://github.com/RobotLocomotion/drake/blob/master/LICENSE.TXT); solver/dependency notices apply. |
| [Flexible Collision Library](https://github.com/flexible-collision-library/fcl) | Collision, distance and proximity queries for geometric models. | **Source** · [BSD-3-Clause code](https://github.com/flexible-collision-library/fcl/blob/master/LICENSE); integrate robot geometry with a planner/controller. |

## Perception, mapping and state estimation

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [Open3D](https://github.com/isl-org/Open3D) | Point-cloud, mesh, reconstruction and 3D processing tools. | **Source** · [MIT code](https://github.com/isl-org/Open3D/blob/main/LICENSE); general 3D geometry processing. |
| [Point Cloud Library](https://github.com/PointCloudLibrary/pcl) | Point-cloud filtering, features, registration and segmentation. | **Source** · [BSD-3-Clause code](https://github.com/PointCloudLibrary/pcl/blob/master/LICENSE.txt); dependency notices apply. |
| [RTAB-Map](https://github.com/introlab/rtabmap) | RGB-D, stereo and lidar SLAM with mapping and localization tools. | **Source** · [BSD-3-Clause code](https://github.com/introlab/rtabmap/blob/master/LICENSE); sensor and ROS integrations are release-specific. |
| [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Visual, visual-inertial and multi-map SLAM. | **Source** · [GPL-3.0 source](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/LICENSE); inspect dependency and alternative-license terms. |
| [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) | ROS-oriented 2D mapping, localization and serialized pose-graph workflows. | **Source** · [LGPL-2.1 license](https://github.com/SteveMacenski/slam_toolbox/blob/master/LICENSE); 2D laser-based mapping/localization. |
| [GTSAM](https://github.com/borglab/gtsam) | Factor-graph optimization for estimation, localization and mapping. | **Source** · [BSD-3-Clause core](https://github.com/borglab/gtsam/blob/master/LICENSE.BSD); bundled third-party notices apply. |

## Visualization and debugging

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [RViz 2](https://github.com/ros2/rviz) | ROS visualization of robot models, sensors, transforms and markers. | **Source** · [Clear BSD root license](https://github.com/ros2/rviz/blob/rolling/LICENSE); inspect individual packages/dependencies. |
| [PlotJuggler](https://github.com/facontidavide/PlotJuggler) | Time-series inspection, streaming and plotting for robot signals. | **Source** · [MPL-2.0 code](https://github.com/facontidavide/PlotJuggler/blob/main/LICENSE); plugin terms may differ. |
| [Meshcat](https://github.com/meshcat-dev/meshcat) | Browser-based 3D visualization with remote scene updates. | **Source** · [MIT code](https://github.com/meshcat-dev/meshcat/blob/master/LICENSE); browser visualizer, without robot dynamics. |
| [Rerun](https://github.com/rerun-io/rerun) | Multimodal data logging, visualization and recording/query tools. | **Source** · [MIT](https://github.com/rerun-io/rerun/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/rerun-io/rerun/blob/main/LICENSE-APACHE); hosted services/features are separate. |

## Recording formats and data transport

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [MCAP](https://github.com/foxglove/mcap) | Timestamped message-log format and reader/writer libraries. | **Source** · [MIT code](https://github.com/foxglove/mcap/blob/main/LICENSE); application schemas define message meaning. |
| [rosbag2](https://github.com/ros2/rosbag2) | Recording and playback of ROS 2 messages with storage plugins. | **Source** · [Apache-2.0 code](https://github.com/ros2/rosbag2/blob/rolling/LICENSE); backend, message types and QoS must be compatible. |
| [Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh) | Distributed data transport with pub/sub, queries and storage integrations. | **Source** · [Apache-2.0 / EPL-2.0 licensing](https://github.com/eclipse-zenoh/zenoh/blob/main/LICENSE); inspect component notices. |

## Robot learning and experiment libraries

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [LeRobot](https://github.com/huggingface/lerobot) | Robot interfaces, teleoperation, dataset tooling and policy training/inference. | **Source** · [Apache-2.0 source with additional notices](https://github.com/huggingface/lerobot/blob/main/LICENSE); robot/policy dependencies and data/weight terms are separate. |
| [robomimic](https://github.com/ARISE-Initiative/robomimic) | Imitation/offline-learning algorithms, dataset utilities and evaluation tooling. | **Source** · [MIT code](https://github.com/ARISE-Initiative/robomimic/blob/master/LICENSE); use the matching observation/action and dataset configuration. |
| [RSL-RL](https://github.com/leggedrobotics/rsl_rl) | GPU-oriented reinforcement-learning library used in robot-control workflows. | **Source** · [BSD-3-Clause code](https://github.com/leggedrobotics/rsl_rl/blob/main/LICENSE); pair with a compatible robot environment. |
| [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) | Reinforcement-learning implementations and experiment utilities. | **Source** · [MIT code](https://github.com/DLR-RM/stable-baselines3/blob/master/LICENSE); requires a compatible environment. |

## Choosing components

| Need | Starting points |
|---|---|
| Connect robot hardware and controllers | ROS 2, ros2_control |
| Manipulation or mobile navigation | MoveIt 2, OMPL, Nav2 |
| Dynamics and optimal control | Pinocchio, Drake, Crocoddyl, CasADi, Ruckig |
| Mapping and localization | RTAB-Map, ORB-SLAM3, SLAM Toolbox, GTSAM |
| Geometry and point clouds | Open3D, PCL, FCL |
| Inspect robot state and failures | RViz 2, PlotJuggler, Meshcat, Rerun |
| Record and transport observations | rosbag2, MCAP, Zenoh |
| Train from demonstrations or interaction | LeRobot, robomimic, RSL-RL, Stable-Baselines3 |

Record software revisions, robot descriptions, calibration and message/data schemas with an experiment. A successful installation alone does not establish that two components agree on units, frames, joint order or timing.

## Related directories

[RoboLabs](https://github.com/RoboGoGoGo/RoboLabs) (research labs and startups) · [RoboData](https://github.com/RoboGoGoGo/RoboData) (datasets and formats) · [RoboSim](https://github.com/RoboGoGoGo/RoboSim) (simulation environments) · [RoboBench](https://github.com/RoboGoGoGo/RoboBench) (benchmarks and tasks) · [RoboModels](https://github.com/RoboGoGoGo/RoboModels) (models and policies) · [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) (hardware designs) · [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) (teleoperation and collection)

## Contributing and review

Suggest additions or corrections through an issue or pull request. Include the official source, available artifacts, upstream license/access conditions and the most specific category. Keep entries in this root README; projects across open-source license families are welcome. Label restrictions on separate weights, designs, data, assets or dependencies.

The review date records source inspection. Entries are discovery resources, not rankings or reproduced results. Check the selected upstream release and its notices before use.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
