# Foxtech Robot Quick Navigation
[GitHub Organization](https://github.com/foxtech-robotics)

![Foxtech Robot Cover](./img/logo.png)

With profound understanding of the perception‑decision‑execution embodied closed‑loop, FOXTECH has built a complete product matrix covering embodied‑intelligence complete‑machine systems, mobile chassis (wheeled / tracked), compound robotic‑arm teaching and operation platforms, as well as multi‑modal multi‑sensor fusion payloads.

Aiming at real‑world deployment pain‑points of embodied intelligence, including complicated cross‑component joint debugging, weak environmental generalization capability and poor hardware reliability, we provide full‑process hardware‑software integrated delivery solutions, from low‑level drivers (ROS / ROS2), environment simulation and high‑precision motion control to secondary‑development SDKs.
Our products are deeply applied in embodied‑intelligence algorithm validation, cutting‑edge scientific research and teaching, industrial precision inspection, special unmanned operations, and intelligent tasks in complex scenarios.
This page summarizes key information of the platform’s core software packages, helping developers quickly locate required modules.

---

## Package Index
| Package Name | Brief Description |
|------|------|
| [Agility-Robotic-Arm](#1-Agility-Robotic-Arm) | Details on Agility series robots |
| [OpenFleX](#2-OpenFleX) | This page summarizes key information about the platform's core software packages to help developers quickly find the modules they need. |
| [openarmx_description](#3-openarmx_description) | Robot URDF/Xacro description and 3D models |
| [openarmx_ros2](#4-openarmx_ros2) | ROS 2 core libraries and launch configurations (meta‑package) |
| [openarmx_motor_manager](#5-openarmx_motor_manager) | Graphical motor management and CAN interface utilities |
| [openarmx_teleop_bimanual](#6-openarmx_teleop_bimanual) | Homogeneous master‑slave teleoperation package |
| [openarmx_teleop_exo](#7-openarmx_teleop_exo) | Exoskeleton‑device teleoperation package |
| [openarmx_teleop_vr](#8-openarmx_teleop_vr) | VR‑controller teleoperation pipeline |
| [openarmx_teleop_vr_apk](#9-openarmx_teleop_vr_apk) | Bridge APK installer for VR end‑devices |
| [openarmx_tools](#10-openarmx_tools) | Debugging, teaching and parameter‑tuning toolset |
| [openarmx_vla](#11-openarmx_vla) | VLA data collection, model training and online inference |
| [openclaw_skill_openarmx_motion_player](#12-openclaw_skill_openarmx_motion_player) | OpenClaw natural‑language motion‑playback skill |

---

## 1. Agility-Robotic-Arm

**Overview**
Agility-Robotic-Arm is the navigation page for the Agility series robotic arms. It explains how to obtain the hardware, lists the minimum software dependencies, and describes the frameworks used.

**Contents**
- Series overview
- Product list
- Minimum dependencies
- How to obtain the hardware

**Repository Link**
https://github.com/foxtech-robotics/Agility-Robotic-Arm

---

## 2. OpenFleX

**Overview**
This page summarizes key information about the platform's core software packages to help developers quickly find the modules they need.

**Contents**
- Platform feature demonstrations
- Application scenarios
- Package index
- Product specifications
- Quick start

**Repository Link**
https://github.com/foxtech-robotics/OpenFleX

---

## 3. openarmx_description
**Overview**

A complete URDF description package for the OpenArmX robot platform. It delivers accurate kinematic, dynamic and visualization models, serving as the fundamental dependency for all simulation and control functions within the ROS 2 ecosystem.

**Contents**
- URDF/Xacro files: component descriptions and full assembly files for the robotic arm (v10, 7‑DOF), robot main body, and end‑effector (OpenArmX Hand)
- 3D meshes (STL/DAE): visualization meshes and simplified collision geometries
- YAML configurations: kinematic (DH) parameters, joint limits, link inertias, zero‑point offsets
- ros2_control configurations: pre‑configured hardware interfaces for single‑arm and dual‑arm setups (supports switching between simulation and real hardware)
- RViz configuration and visualization launch files

**Application Scenarios**
- URDF dependency for all other packages (MoveIt planning, hardware drivers, teleoperation modules)
- Independent visualization of robot models in RViz for kinematic‑parameter validation
- Extension for new robot variants or custom end‑effectors

**Repository Link**
https://github.com/foxtech-robotics/openarmx_description

---

## 4. openarmx_ros2
**Overview**

The core ROS 2 meta‑package for OpenArmX. It aggregates low‑level hardware drivers, launch configurations and MoveIt planning setups, acting as the primary entry point for controlling physical robotic arms or launching simulation environments.

**Contents**
- `openarmx`: meta‑package aggregating core components
- `openarmx_hardware`: ros2_control hardware plugin that drives robotic arms and grippers over the CAN bus
- `openarmx_bringup`: dual‑arm / single‑arm launch files, RViz configurations, gripper operation interfaces
- `openarmx_bimanual_moveit_config`: MoveIt 2 planning configuration for dual‑arm setups
- `openarmx_preview_bringup`: joint‑motion preview‑control package for the robot
- `openarmx‑can_*.deb`: supporting Debian packages for motor CAN drivers

**Application Scenarios**
- Power‑on bring‑up of physical OpenArmX dual‑arm robots (CAN mode)
- Launch simulation mode (`use_fake_hardware:=true`) for software development and testing
- Underlying control service for upper‑level modules such as teleoperation and toolkits

**Repository Link**
https://github.com/foxtech-robotics/openarmx_ros2

---

## 5. openarmx_motor_manager
**Overview**

A PySide6‑based graphical desktop utility for managing CAN interfaces and motor status of OpenArmX dual‑arm robots. Multiple robot units can be managed simultaneously.

**Contents**
- Main GUI program (`GUI_MultiRobot.py`): multi‑robot tab‑based management interface
- CAN‑interface management: one‑click enable / disable, automatic hardware‑interface detection
- Motor controls: batch enable / stop, homing, zero‑point calibration, single‑motor / full‑motor test (MIT / CSP mode)
- Real‑time status monitoring: position, velocity, torque, temperature and fault states
- Command‑line scripts: standalone Python utilities under the `scripts/` folder for individual operations
- Multi‑language support: Chinese, English, Japanese, Russian

**Application Scenarios**
- Motor initialization and zero‑point calibration upon the robot’s first power‑on
- Quick motor‑status inspection and fault diagnosis during routine maintenance
- Stand‑alone motor debugging and testing without relying on ROS 2

**Repository Link**
https://github.com/foxtech-robotics/openarmx_motor_manager

---

## 6. openarmx_teleop_bimanual
**Overview**

A ROS 2 teleoperation package. One OpenArmX arm acts as the master device and drives a second slave arm in real‑time. Two modes are available: gravity‑free free‑dragging and gravity‑compensated zero‑gravity manipulation.

**Contents**
- `teleop_bimanual.launch.py`: dual‑arm teleoperation without gravity compensation, running at 200 Hz control frequency with 8‑DOF (7 joints plus gripper)
- `teleop_bimanual_with_gravitycomp.launch.py`: gravity‑compensated teleoperation that computes gravitational torques on‑the‑fly from URDF data
- Tunable gravity‑compensation parameters: compensation scale factor, damping coefficient, position‑hold stiffness, etc.
- Runtime mode switching: `bimanual`, `left_only`, `right_only`

**Application Scenarios**
- Master‑slave teleoperation data collection for dual‑robot systems (works with openarmx_vla)
- Natural manual drag‑and‑teach for demonstration and teaching workflows
- Validation of slave‑side controller performance and motion‑tracking accuracy

**Repository Link**
https://github.com/foxtech-robotics/openarmx_teleop_bimanual

---

## 7. openarmx_teleop_exo
**Overview**

Connects exoskeleton hardware into ROS 2 via WebSocket. It performs data parsing, joint‑retargeting mapping and safety bridging, then outputs dual‑arm joint commands to drive the OpenArmX robot.

**Contents**
- `websocket_teleoperator`: listens on WebSocket port 19091 by default, publishes 16‑dimensional exoskeleton joint commands and controller states with built‑in hardware safety gating (~100 Hz)
- `exo_retargeting_node`: applies index mapping, scaling factors, offset angles and joint‑limit enforcement according to YAML configuration
- `exoskeleton_bridge_node`: performs initial joint‑delta safety checks and smooth interpolation transition (default: 3 s / 50 Hz); real‑time forwarding starts only after safety validation passes
- `exoskeleton_display.launch.py`: RViz visualization for the exoskeleton model
- Robot‑type selection: `OpenArm`, `OpenArmX` (switched via YAML configuration)

**Application Scenarios**
- Human‑robot collaborative teleoperation with exoskeleton hardware such as Qnbot
- Dual‑arm motion‑data collection guided by exoskeleton hardware for model training
- Calibration and debugging of joint‑mapping relationships between exoskeleton and robot

**Repository Link**
https://github.com/foxtech-robotics/openarmx_teleop_exo

---

## 8. openarmx_teleop_vr
**Overview**

End‑to‑end VR teleoperation pipeline including a C++ UDP bridge package and a Python IK teleoperation package. It converts pose data from VR / OpenXR controllers into dual‑arm joint control commands.

**Contents**
- `openarmx_teleop_bridge_vr` (C++): listens on UDP port 5100, publishes ROS 2 topics for controller pose, trigger and grip states; optional TF broadcasting
- `openarmx_teleop_vr` (Python): subscribes to bridge topics, executes inverse‑kinematics computation and constraint handling, outputs commands to the dual‑arm `forward_position_controller`
- Compatible with mainstream VR hardware including Pico and Meta Quest (requires openarmx_teleop_vr_apk)

**Application Scenarios**
- Immersive teleoperation of the OpenArmX dual‑arm robot using VR headsets
- High‑quality demonstration‑data collection via VR teleoperation (paired with openarmx_vla)
- Validation of IK algorithms and end‑effector pose‑tracking precision

**Repository Link**
https://github.com/foxtech-robotics/openarmx_teleop_vr

---

## 9. openarmx_teleop_vr_apk
**Overview**

Repository distributing APK installers for the VR‑side bridge application. These client apps forward VR‑controller data toward `openarmx_teleop_bridge_vr`.

**Contents**
- `openarmx‑vr‑pico.apk`: bridge APK for Pico‑series hardware
- Meta‑Quest compatible APK
- ADB installation instructions: enabling developer mode, USB debugging and `adb install` workflow

**Application Scenarios**
- Install end‑device bridge software during initial VR‑teleoperation environment setup
- Version upgrades for bridge applications on Pico or Meta Quest hardware

**Repository Link**
https://github.com/foxtech-robotics/openarmx_teleop_vr_apk

---

## 10. openarmx_tools
**Overview**

A tool suite for engineering debugging and robot teaching. Sub‑packages can be compiled independently. It covers joint control, gripper debugging, parameter tuning and trajectory recording‑and‑playback workflows.

**Contents**
- `openarmx_joint_slider_panel`: RViz2 dual‑arm joint‑slider panel, supports segmented step‑by‑step execution
- `openarmx_gripper_panel`: RViz2 gripper‑control panel, supports synchronized single‑gripper / dual‑gripper control via the GripperCommand action interface
- `openarmx_kp_kd_panel`: RViz2 real‑time KP/KD adjustment panel for stiffness‑and‑damping tuning on physical robots
- `openarmx_teach`: trajectory‑teaching utility; records joint trajectories from `/joint_states` into YAML files and supports playback, with joint filtering and playback‑rate scaling

**Application Scenarios**
- Rapid verification of joint and gripper motions during real‑hardware debugging
- KP/KD controller‑parameter tuning before deploying controllers on physical robots
- No‑code recording and repeated playback of taught trajectories for validation

**Repository Link**
https://github.com/foxtech-robotics/openarmx_tools

---

## 11. openarmx_vla
**Overview**

End‑to‑end embodied‑intelligence (VLA) workflow built upon the LeRobot framework. It covers multi‑camera teleoperation data collection, ACT‑model training and online inference.

**Contents**
- Data‑collection pipeline (`lerobot‑record`): supports synchronous recording from three RealSense cameras (D405 / D435) together with VR teleoperation streams
- GUI one‑shot startup script (`scripts/vla_collect_gui.sh`): automatically sequentially brings‑up robot low‑level drivers, camera publishers and data‑collection terminals
- Centralized configuration file (`config/vla_collect.env`): unified management for camera parameters, dataset naming, resolution and frame‑rate settings
- ACT training commands: supports single‑GPU and multi‑GPU training via torchrun
- Inference workflow: dual‑machine collaboration between industrial controller and inference server; guidance for synchronized `ROS_DOMAIN_ID` configuration

**Application Scenarios**
- Dataset collection for dual‑arm manipulation demonstrations using VR teleoperation
- Training imitation‑learning policy models such as ACT on standalone GPU servers
- Online autonomous‑inference validation by deploying trained models onto the robot

**Repository Link**
https://github.com/foxtech-robotics/openarmx_vla

---

## 12. openclaw_skill_openarmx_motion_player
**Overview**

An OpenClaw‑platform skill for OpenArmX motion playback. Users specify motion names in natural‑language; the skill matches corresponding trajectory files, manages bring‑up procedures and triggers robot trajectory playback.

**Contents**
- Natural‑language motion‑name matching logic: scans YAML trajectory files stored under `openarmx_teach/motions`
- Bring‑up reuse and sanity‑check logic: avoids duplicated bring‑up instances; default KP/KD values are applied only for new bring‑up sessions under real‑hardware mode
- Encapsulated `play_joint_trajectory` calls: interfaces with `left/right_joint_trajectory_controller` and gripper action interfaces
- Sample trajectories under `motions/` and one‑click demo‑motion installation script (`scripts/install_demo_motions.sh`)
- Two deployment paths: manual installation or automated deployment managed by OpenClaw following `DEPLOY_WITH_OPENCLAW.md`

**Application Scenarios**
- Trigger pre‑recorded robotic‑arm motions via natural‑language input inside the OpenClaw dialogue interface
- Quick validation of trajectories recorded with `openarmx_teach`
- Low‑threshold voice‑or‑text‑triggered motion interfaces for demonstrations or production‑line deployments

**Repository Link**
https://github.com/foxtech-robotics/openclaw_skill_openarmx_motion_player

---

## Acknowledgements
This package is part of the OpenArmX robot‑platform ecosystem, developed for research and industrial applications within collaborative‑robotics domains.

---

## 📞 Contact Us
### FOXTECH
| Contact | Information |
|---------|------|
| 📧 Email | support1@foxtechrobot.com |
| 📱 Phone / WhatsApp | +86 186 9812 6104 |
| 📍 Address | No.1 Plant, HIGHLAND Industrial Park, No.35 Cai Zhi Road, Xuefu Industrial Zone, Xiqing District, Tianjin,China. |
| 👤 Contact Person | Anni Zhang |
| 🛒 Get it | [Buy Now](https://store.foxtech.com/search.php?category=&search_query=openarm&section=product&utm_source=github&utm_medium=foxtech-robotics&utm_campaign=badge) ・ [Learn More](https://www.foxtechrobotics.com/search.html?keyword=A2&utm_source=github&utm_medium=foxtech-robotics&utm_campaign=foxtech-robotics) |
