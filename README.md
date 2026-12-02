# Awesome Robotics Software and Tools

A curated guide to open-source robotics software: middleware, control, planning, estimation, perception, visualization, recording and robot learning.

**29 curated projects and resources.** Last source review: **2 December 2026**.

Use this directory to choose components for a robotics stack. Simulators are indexed in RoboSim, particular policies and checkpoints in RoboModels, and operator interfaces in RoboTeleop. A library’s role is stated so an optimizer, a visualizer and a complete robot framework are not presented as interchangeable.

Projects are included across open-source license families. Follow the upstream guide and choose a compatible release/ROS distribution rather than combining arbitrary latest versions.

## Contents

- [Robot middleware control and navigation](#robot-middleware-control-and-navigation)
- [Kinematics dynamics planning and optimization](#kinematics-dynamics-planning-and-optimization)
- [Perception mapping and state estimation](#perception-mapping-and-state-estimation)
- [Visualization and debugging](#visualization-and-debugging)
- [Recording formats and data transport](#recording-formats-and-data-transport)
- [Robot learning and experiment libraries](#robot-learning-and-experiment-libraries)

## Robot middleware control and navigation

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [ROS 2](https://github.com/ros2/ros2) · [guide](https://github.com/ros2/ros2/blob/master/README.md) | Robot middleware ecosystem, source manifests and links to supported distributions. | Start from a named ROS distribution. The metarepository assembles separately licensed packages; inspect package-level licenses and compatibility. |
| [ros2_control](https://github.com/ros-controls/ros2_control) · [guide](https://github.com/ros-controls/ros2_control/blob/master/README.md) | Hardware interfaces, controller lifecycle and real-time control framework for ROS 2. | Requires a robot hardware plugin and controller configuration. [Apache-2.0 code](https://github.com/ros-controls/ros2_control/blob/master/LICENSE). |
| [MoveIt 2](https://github.com/moveit/moveit2) · [guide](https://github.com/moveit/moveit2/blob/main/README.md) | Manipulation planning, kinematics, collision checking and execution integrations. | Robot models, planning groups and execution controllers require configuration. [BSD-3-Clause code](https://github.com/moveit/moveit2/blob/main/LICENSE.txt). |
| [Nav2](https://github.com/ros-navigation/navigation2) · [guide](https://github.com/ros-navigation/navigation2/blob/main/README.md) | ROS 2 navigation, planning, control and behavior-tree integration. | Requires compatible localization, maps/sensors and a mobile-base interface. [Package-specific Apache-2.0 / BSD-3-Clause / LGPL terms](https://github.com/ros-navigation/navigation2/blob/main/LICENSE). |

## Kinematics dynamics planning and optimization

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [Pinocchio](https://github.com/stack-of-tasks/pinocchio) · [guide](https://github.com/stack-of-tasks/pinocchio/blob/master/README.md) | Rigid-body kinematics, dynamics and derivatives for articulated robots. | Computation library; provide a robot model and integrate a controller. [BSD-2-Clause code](https://github.com/stack-of-tasks/pinocchio/blob/master/LICENSE). |
| [OMPL](https://github.com/ompl/ompl) · [guide](https://github.com/ompl/ompl/blob/main/README.md) | Sampling-based motion-planning algorithms. | Define state spaces, validity/collision checks and constraints. [BSD-3-Clause code](https://github.com/ompl/ompl/blob/main/LICENSE). |
| [Klampt](https://github.com/krishauser/Klampt) · [guide](https://github.com/krishauser/Klampt/blob/master/README.md) | Robot modeling, planning, simulation and visualization toolkit. | Useful for prototyping complete robot workflows; optional dependencies have separate notices. [BSD-3-Clause code](https://github.com/krishauser/Klampt/blob/master/LICENSE). |
| [CasADi](https://github.com/casadi/casadi) · [guide](https://github.com/casadi/casadi/blob/main/README.md) | Symbolic differentiation and numerical optimization for control problems. | Build the model, cost and constraints; solver plugins can add terms. [LGPL-3.0 license](https://github.com/casadi/casadi/blob/main/LICENSE.txt). |
| [Crocoddyl](https://github.com/loco-3d/crocoddyl) · [guide](https://github.com/loco-3d/crocoddyl/blob/master/README.md) | Optimal control for robot dynamics and contact-rich motion. | Requires robot-specific dynamics, costs and contact definitions. [BSD-3-Clause code](https://github.com/loco-3d/crocoddyl/blob/master/LICENSE). |
| [Ruckig](https://github.com/pantor/ruckig) · [guide](https://github.com/pantor/ruckig/blob/main/README.md) | Online trajectory generation with velocity, acceleration and jerk limits. | Community source and separately offered professional features have different availability. [MIT community code](https://github.com/pantor/ruckig/blob/main/LICENSE). |
| [Drake](https://github.com/RobotLocomotion/drake) · [guide](https://github.com/RobotLocomotion/drake/blob/master/README.md) | Multibody modeling, optimization and control tools. | Provides modeling/solver components, not a ready policy for every robot. [BSD-3-Clause code](https://github.com/RobotLocomotion/drake/blob/master/LICENSE.TXT); solver/dependency notices apply. |
| [Flexible Collision Library](https://github.com/flexible-collision-library/fcl) · [guide](https://github.com/flexible-collision-library/fcl/blob/master/README.md) | Collision, distance and proximity queries for geometric models. | Integrate with robot geometry and a planner/controller. [BSD-3-Clause code](https://github.com/flexible-collision-library/fcl/blob/master/LICENSE). |

## Perception mapping and state estimation

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [Open3D](https://github.com/isl-org/Open3D) · [guide](https://github.com/isl-org/Open3D/blob/main/README.md) | Point-cloud, mesh, reconstruction and 3D processing tools. | General geometry infrastructure; robot frames and sensor calibration remain application responsibilities. [MIT code](https://github.com/isl-org/Open3D/blob/main/LICENSE). |
| [Point Cloud Library](https://github.com/PointCloudLibrary/pcl) · [guide](https://github.com/PointCloudLibrary/pcl/blob/master/README.md) | Point-cloud filtering, features, registration and segmentation. | Library components for 3D perception pipelines. [BSD-3-Clause code](https://github.com/PointCloudLibrary/pcl/blob/master/LICENSE.txt); dependencies have their own terms. |
| [RTAB-Map](https://github.com/introlab/rtabmap) · [guide](https://github.com/introlab/rtabmap/blob/master/README.md) | RGB-D, stereo and lidar SLAM with mapping and localization tools. | Match sensor inputs and ROS integrations to the release. [BSD-3-Clause code](https://github.com/introlab/rtabmap/blob/master/LICENSE). |
| [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) · [guide](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/README.md) | Visual, visual-inertial and multi-map SLAM. | Camera models, calibration and sensor timing affect results. [GPL-3.0 source](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/master/LICENSE); check dependencies and alternative licensing offers separately. |
| [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) · [guide](https://github.com/SteveMacenski/slam_toolbox/blob/master/README.md) | ROS-oriented 2D mapping, localization and serialized pose-graph workflows. | Primarily a laser-based mobile-robot SLAM stack. [LGPL-2.1 license](https://github.com/SteveMacenski/slam_toolbox/blob/master/LICENSE); inspect package/dependency notices. |
| [GTSAM](https://github.com/borglab/gtsam) · [guide](https://github.com/borglab/gtsam/blob/master/README.md) | Factor-graph optimization for estimation, localization and mapping. | Requires an application-specific factor graph and sensor models. [BSD-3-Clause core](https://github.com/borglab/gtsam/blob/master/LICENSE.BSD); third-party notices are listed upstream. |

## Visualization and debugging

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [RViz 2](https://github.com/ros2/rviz) · [guide](https://github.com/ros2/rviz/blob/rolling/README.md) | ROS visualization of robot models, sensors, transforms and markers. | Visualization component, not a physics simulator. [Clear BSD root license](https://github.com/ros2/rviz/blob/rolling/LICENSE); inspect individual packages and dependencies. |
| [PlotJuggler](https://github.com/facontidavide/PlotJuggler) · [guide](https://github.com/facontidavide/PlotJuggler/blob/main/README.md) | Time-series inspection, streaming and plotting for robot signals. | Useful for telemetry and controller diagnosis. [MPL-2.0 code](https://github.com/facontidavide/PlotJuggler/blob/main/LICENSE); plugins may have separate notices. |
| [Meshcat](https://github.com/meshcat-dev/meshcat) · [guide](https://github.com/meshcat-dev/meshcat/blob/master/Readme.md) | Browser-based 3D visualization with remote scene updates. | A visualizer for application-generated geometry, not a robot dynamics engine. [MIT code](https://github.com/meshcat-dev/meshcat/blob/master/LICENSE). |
| [Rerun](https://github.com/rerun-io/rerun) · [guide](https://github.com/rerun-io/rerun/blob/main/README.md) | Multimodal data logging, visualization and recording/query tools. | Open-source SDK/viewer; inspect separately offered services and features. [MIT](https://github.com/rerun-io/rerun/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/rerun-io/rerun/blob/main/LICENSE-APACHE). |

## Recording formats and data transport

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [MCAP](https://github.com/foxglove/mcap) · [guide](https://github.com/foxglove/mcap/blob/main/README.md) | Timestamped message-log format and reader/writer libraries. | Storage/serialization layer; application schemas define what the messages mean. [MIT code](https://github.com/foxglove/mcap/blob/main/LICENSE). |
| [rosbag2](https://github.com/ros2/rosbag2) · [guide](https://github.com/ros2/rosbag2/blob/rolling/README.md) | Recording and playback of ROS 2 messages with storage plugins. | Select a storage backend and compatible message types/QoS. [Apache-2.0 code](https://github.com/ros2/rosbag2/blob/rolling/LICENSE); recording messages does not by itself create a policy-training dataset. |
| [Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh) · [guide](https://github.com/eclipse-zenoh/zenoh/blob/main/README.md) | Distributed data transport with pub/sub, queries and storage integrations. | Middleware component; configure networking, schemas and application behavior. [Apache-2.0 / EPL-2.0 licensing](https://github.com/eclipse-zenoh/zenoh/blob/main/LICENSE); inspect the applicable option and component notices. |

## Robot learning and experiment libraries

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [LeRobot](https://github.com/huggingface/lerobot) · [guide](https://github.com/huggingface/lerobot/blob/main/README.md) | Robot interfaces, teleoperation, dataset tooling and policy training/inference. | Supported robots and policies have distinct dependencies and configuration. [Apache-2.0 source with additional notices](https://github.com/huggingface/lerobot/blob/main/LICENSE); model and dataset terms remain separate. |
| [robomimic](https://github.com/ARISE-Initiative/robomimic) · [guide](https://github.com/ARISE-Initiative/robomimic/blob/master/README.md) | Imitation/offline-learning algorithms, dataset utilities and evaluation tooling. | Use the documented dataset and observation/action configuration. [MIT code](https://github.com/ARISE-Initiative/robomimic/blob/master/LICENSE). |
| [RSL-RL](https://github.com/leggedrobotics/rsl_rl) · [guide](https://github.com/leggedrobotics/rsl_rl/blob/main/README.md) | GPU-oriented reinforcement-learning library used in robot-control workflows. | Pair with an environment and its observation/action interface; this library is not itself a robot simulator. [BSD-3-Clause code](https://github.com/leggedrobotics/rsl_rl/blob/main/LICENSE). |
| [Stable-Baselines3](https://github.com/DLR-RM/stable-baselines3) · [guide](https://github.com/DLR-RM/stable-baselines3/blob/master/README.md) | Reinforcement-learning implementations and experiment utilities. | General learning library; robotics requires a compatible environment and task-specific setup. [MIT code](https://github.com/DLR-RM/stable-baselines3/blob/master/LICENSE). |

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

Suggest an entry or correction through an issue or pull request. Include an official project or repository, a concrete description of the available artifacts, and the upstream license or access conditions. Keep entries in this root README and place them in the most specific section. Useful projects under any open-source license family are welcome; identify restrictions on separate weights, designs, data, assets or dependencies.

This is a curated discovery directory, not a ranking or a claim that every project has been installed or reproduced. Review dates describe source inspection, not runtime testing. Links and release conditions can change; use the upstream release and its notices for your actual setup.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
