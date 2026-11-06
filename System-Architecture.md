# System Architecture

## Overview

ARM Robotics follows a modular, distributed ROS 2 package architecture. Each subsystem is maintained in an independent repository, with clearly defined responsibilities and communication interfaces.

The system is designed to separate perception, decision-making, motion planning, control, and hardware execution while allowing these components to operate together as a unified robotic manipulation platform.

## Subsystems

### 1. Robot Description & Kinematics

**Repositories:** `arm_description`, `arm_ik`

Responsible for defining the robot's physical and kinematic model and providing inverse kinematics functionality.

- Robot geometry and link definitions using URDF/Xacro.
- Joint configuration and kinematic relationships.
- Cartesian-to-joint-space transformations.

### 2. Motion Planning

**Repository:** `arm_moveit_config`

Provides the MoveIt 2 configuration required for robot motion planning.

- Planning groups and end-effector configuration.
- Robot state and joint-limit configuration.
- Motion planning and execution interfaces.

### 3. Motion Execution & Teleoperation

**Repositories:** `arm_trajectory_executor`, `arm_teleop`

Responsible for generating and executing robot motion commands.

- Joint-space and Cartesian trajectory execution.
- Manual and interactive robot control.
- Interfaces between high-level commands and motion controllers.

### 4. Perception

**Repository:** `arm_camera`

Provides the visual input and basic perception capabilities required by the robotic system.

- Camera image acquisition and publishing.
- Camera calibration and camera information.
- ArUco marker detection.
- Detection output and visualization.

### 5. Hardware Interface

**Repository:** `arm_hardware`

Responsible for communication with the physical robot and its actuators.

- Low-level actuator communication.
- Hardware-specific control interfaces.
- Integration with ROS 2 control and other relevant components.

### 6. Safety

**Repository:** `arm_safety`

Provides safety-related functionality across the robotic system.

- Joint and workspace limits.
- Emergency-stop mechanisms.
- Motion and command validation.

### 7. Vision-Language-Action

**Repository:** `arm_vla`

Provides the high-level intelligence layer for language-conditioned robotic manipulation.

- Visual observation processing.
- Language-conditioned action generation.
- Integration with vision-language-action models such as SmolVLA.
- Communication with the motion execution pipeline.

## System Data Flow

The intended high-level manipulation pipeline is:

1. **Observation:** The camera captures the robot's environment.
2. **Perception:** Visual information and detected markers provide environmental context.
3. **Decision-making:** The VLA model interprets observations and user instructions to generate actions.
4. **Motion planning:** Generated motion targets are processed through the robot's kinematic model and motion planning stack.
5. **Execution:** Trajectories are passed to the execution and hardware interface layers.
6. **Safety:** Commands are subject to applicable safety constraints and validation.
7. **Feedback:** Robot state and subsequent observations provide feedback for continued operation.

## Design Principles

- **Modularity:** Each subsystem has a clearly defined responsibility.
- **Separation of concerns:** Perception, planning, control, and hardware interfaces are developed independently.
- **Interoperability:** ROS 2 interfaces enable communication between packages.
- **Scalability:** New sensors, actuators, algorithms, and control strategies can be integrated without redesigning the entire system.
- **Hardware abstraction:** High-level functionality should remain as independent as practical from hardware-specific implementations.

---

*This document describes the intended system architecture. Individual interfaces and data flows will be updated as implementation and integration progress.*