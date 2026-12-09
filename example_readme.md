<h1 align="center">example_rover</h1>

<!-- Example README: every section and element allowed by readme-format.md, filled in for a fictional
     ROS 2 hardware project. Delete what does not apply when copying it. -->

<p align="center"><img src="docs/assets/logo.png" width="400" alt="example_rover logo: a four-wheeled rover outline" /></p>

<p align="center">
  <a href="https://docs.ros.org/en/jazzy/"><img src="https://img.shields.io/badge/ROS%202-Jazzy-22314E" alt="ROS 2 Jazzy" /></a>
  <a href="https://releases.ubuntu.com/24.04/"><img src="https://img.shields.io/badge/Ubuntu-24.04-E95420" alt="Ubuntu 24.04" /></a>
  <a href="https://en.cppreference.com/w/cpp/17"><img src="https://img.shields.io/badge/C%2B%2B-17-00599C" alt="C++17" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.12-3776AB" alt="Python 3.12" /></a>
  <a href="https://github.com/OWNER/example_rover/actions/workflows/build.yml"><img src="https://github.com/OWNER/example_rover/actions/workflows/build.yml/badge.svg?branch=main" alt="Build status" /></a>
  <a href="docs/"><img src="https://img.shields.io/badge/docs-view-brightgreen" alt="Documentation" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" /></a>
  <a href="https://github.com/OWNER/example_rover/releases"><img src="https://img.shields.io/badge/release-v1.2.0-informational" alt="Release v1.2.0" /></a>
</p>

Four-wheel skid-steer rover that drives a waypoint mission on a Raspberry Pi 5, fusing wheel odometry and an IMU and avoiding obstacles with two ultrasonic sensors.

**Key Dependencies:** [rclcpp](https://github.com/ros2/rclcpp), [robot_localization](https://github.com/cra-ros-pkg/robot_localization), [gpiozero](https://gpiozero.readthedocs.io/), [OpenCV](https://opencv.org/)

**Documentation:** [docs/](docs/) · [project page](https://example.com/example-rover)

## Table of Contents

- [Project Overview](#project-overview)
- [Hardware Architecture](#hardware-architecture)
- [Software Architecture](#software-architecture)
- [Control Loop](#control-loop)
- [Nodes](#nodes)
- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Demonstration Videos](#demonstration-videos)
- [Configuration](#configuration)
- [Launch Files](#launch-files)
- [Dependencies](#dependencies)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [References](#references)
- [Authors and Contributors](#authors-and-contributors)
- [License](#license)
- [Notes](#notes)

## Project Overview

The **example_rover** was built for a fictional university robotics competition in which teams navigate a field of cones and stop at marked targets. This repository contains the drive firmware bridge, sensor drivers, localization, mission logic and test scripts used on the competition rover. For media and results, see the [project page](https://example.com/example-rover).

## Hardware Architecture

| Subsystem | Description | Interface/Notes |
|---|---|---|
| **Compute** | Raspberry Pi 5 running Ubuntu 24.04 and ROS 2 Jazzy | GPIO, I²C, CSI |
| **Drive** | Four DC gear motors on two dual H-bridge drivers | PWM / GPIO |
| **IMU** | BNO055 9-DOF orientation sensor | I²C |
| **Ultrasonic sensors** | Two HC-SR04 sensors, left and right | GPIO (Trig/Echo) |
| **Camera** | Pi Camera Module 3 for target detection | CSI |
| **Power** | 3S LiPo with 5 V buck regulator; common ground | Power distribution |

### Pinout Summary

| Device/Signal | Pin(s) (BCM) | Notes |
|---|---|---|
| **Left motors** | IN1 → 14 · IN2 → 15 · PWM → 18 | `left_motor_pins` |
| **Right motors** | IN1 → 8 · IN2 → 7 · PWM → 12 | `right_motor_pins` |
| **Left HC-SR04** | Trig → 23 · Echo → 24 | `sonar_left_pins` |
| **Right HC-SR04** | Trig → 5 · Echo → 6 | `sonar_right_pins` |
| **BNO055 IMU** | SDA → 2 · SCL → 3 | I²C bus 1, address `0x28` |
| **Status LED** | 25 | `status_led_pin` |
| **Camera** | CSI connector | Pi camera interface |

Pins can be remapped in [`config/hardware.yaml`](config/hardware.yaml) without changing code.

## Software Architecture

- **Operating System:** Ubuntu 24.04 (arm64)
- **Languages:** C++17 (drive and localization nodes), Python 3.12 (mission and vision nodes)
- **Key Libraries:** `rclcpp`, `rclpy`, `robot_localization`, `gpiozero`, `opencv-python`
- **Runtime Orchestration:** [`launch/rover.launch.py`](launch/rover.launch.py) starts the drive, sensor, localization and mission nodes.
- **Subsystem Modules:**
  - [`src/drive_node.cpp`](src/drive_node.cpp): converts velocity commands to wheel PWM.
  - [`src/sonar_node.cpp`](src/sonar_node.cpp): publishes left and right ranges.
  - [`example_rover/mission_node.py`](example_rover/mission_node.py): runs the waypoint state machine.
  - [`example_rover/target_detector.py`](example_rover/target_detector.py): detects target markers in camera frames.

## Control Loop

```text
initialize nodes and wait for localization
while mission_active:
    read pose, ranges and detections
    if obstacle_within(stop_distance):
        stop and replan around obstacle
    else:
        steer toward current waypoint
    if target_detected and at_waypoint:
        stop, signal, advance to next waypoint
    publish /cmd_vel and log telemetry
stop motors safely
```

## Nodes

### `drive_node`

Converts velocity commands into PWM for the left and right motor pairs.

**Executable:** `drive_node`

**Publishers:**

- `/wheel/odometry` (`nav_msgs/msg/Odometry`): Wheel odometry from encoder ticks.

**Subscribers:**

- `/cmd_vel` (`geometry_msgs/msg/Twist`): Target linear and angular velocity.

**Service Servers:**

- `/drive/enable` (`std_srvs/srv/SetBool`): Enables or disables the motor outputs.

**TF:**

- Published: `odom` → `base_link`: Wheel odometry transform (disabled when `robot_localization` publishes it).

### `mission_node`

Runs the waypoint mission and stops at detected targets.

**Executable:** `mission_node`

**Publishers:**

- `/cmd_vel` (`geometry_msgs/msg/Twist`): Velocity commands toward the current waypoint.

**Subscribers:**

- `/odometry/filtered` (`nav_msgs/msg/Odometry`): Fused pose from `robot_localization`.
- `/sonar/left` (`sensor_msgs/msg/Range`): Left obstacle range.
- `/sonar/right` (`sensor_msgs/msg/Range`): Right obstacle range.
- `/targets` (`vision_msgs/msg/Detection2DArray`): Target detections.

**Service Clients:**

- `/drive/enable` (`std_srvs/srv/SetBool`): Disables the motors at mission end.

**Action Servers:**

- `/run_mission` (`example_rover_interfaces/action/RunMission`): Runs a mission file and reports progress.

**TF:**

- Required: `map` → `base_link`: Current rover pose.

## Installation

### Requirements

- Ubuntu 24.04 on a Raspberry Pi 5
- [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/)
- [colcon](https://colcon.readthedocs.io/)
- [rosdep](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html) (initialized before use)

### Prepare the Board

```bash
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_camera 0
sudo usermod -aG gpio,i2c "$USER"
```

### Clone Repository

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/OWNER/example_rover.git
```

### Install Dependencies

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y
pip3 install gpiozero opencv-python
```

### Wire and Calibrate

1. Wire the hardware according to the [Pinout Summary](#pinout-summary); keep all grounds common.
2. Calibrate the IMU: `ros2 run example_rover calibrate_imu` and save the offsets to `config/hardware.yaml`.
3. Check both ultrasonic sensors read correctly: `ros2 topic echo /sonar/left`.

## Build

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
colcon build --packages-up-to example_rover
source install/setup.bash
```

## Usage

```bash
ros2 launch example_rover rover.launch.py mission:=config/missions/field_a.yaml
```

Or run a single node:

```bash
ros2 run example_rover drive_node
```

- `mission`: path to the mission file (default `config/missions/default.yaml`).
- `use_camera`: `true` or `false`; disables target detection for bench tests.

## Demonstration Videos

Each thumbnail links to the video:

| Run | Embedded Video | Summary |
|---|---|---|
| **Field A, run 1** | [![Run 1](https://img.youtube.com/vi/VIDEO_ID_1/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_1) | First full waypoint mission |
| **Field A, run 2** | [![Run 2](https://img.youtube.com/vi/VIDEO_ID_2/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_2) | Obstacle replanning around a cone |
| **Failure case** | [![Fail](https://img.youtube.com/vi/VIDEO_ID_3/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_3) | IMU drift before recalibration |

## Configuration

- [`config/hardware.yaml`](config/hardware.yaml): Pin assignments, IMU offsets and wheel geometry.
- [`config/ekf.yaml`](config/ekf.yaml): `robot_localization` filter settings.
- [`config/missions/default.yaml`](config/missions/default.yaml): Default waypoint list.

| Parameter | Default | Description |
|---|---|---|
| `stop_distance` | `0.30` | Obstacle range (m) that triggers a stop |
| `max_speed` | `0.5` | Maximum linear speed (m/s) |
| `waypoint_tolerance` | `0.15` | Distance (m) at which a waypoint counts as reached |

## Launch Files

- [`launch/rover.launch.py`](launch/rover.launch.py): Starts the full rover stack.
- [`launch/bench.launch.py`](launch/bench.launch.py): Starts drive and sensors only, with motors disabled.

## Dependencies

- [rclcpp](https://github.com/ros2/rclcpp) / [rclpy](https://github.com/ros2/rclpy): ROS 2 client libraries.
- [robot_localization](https://github.com/cra-ros-pkg/robot_localization): EKF fusing odometry and IMU.
- [vision_msgs](https://github.com/ros-perception/vision_msgs): Detection message types.
- [gpiozero](https://gpiozero.readthedocs.io/): GPIO motor and sensor access.
- [OpenCV](https://opencv.org/): Target detection.

## File Structure

```text
example_rover/
├── config/
│   ├── missions/
│   ├── ekf.yaml
│   └── hardware.yaml
├── docs/
│   └── assets/
├── example_rover/
│   ├── mission_node.py
│   └── target_detector.py
├── launch/
│   ├── bench.launch.py
│   └── rover.launch.py
├── src/
│   ├── drive_node.cpp
│   └── sonar_node.cpp
├── test/
├── CMakeLists.txt
├── package.xml
├── README.md
└── LICENSE
```

## Key Files

- [`src/drive_node.cpp`](src/drive_node.cpp): Velocity-to-PWM drive bridge.
- [`example_rover/mission_node.py`](example_rover/mission_node.py): Waypoint mission state machine.
- [`CMakeLists.txt`](CMakeLists.txt): Build configuration.
- [`package.xml`](package.xml): Package manifest and dependencies.

## References

- [Probabilistic Robotics — Thrun, Burgard and Fox (2005)](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/)
- [robot_localization documentation](https://docs.ros.org/en/jazzy/p/robot_localization/)
- [Team upstream repository](https://github.com/TEAM/example_rover): forked from here.

## Authors and Contributors

- [Author Name](https://github.com/AUTHOR): Author.
- [Contributor Name](https://github.com/CONTRIBUTOR): Vision pipeline.
- [Maintainer Name](https://github.com/MAINTAINER): Maintainer.

**Acknowledgements:** thanks to the competition organizers and our faculty advisor.

## License

This package is licensed under the [MIT License](LICENSE).

## Notes

- [Known issue #12](https://github.com/OWNER/example_rover/issues/12): IMU drifts after about 10 minutes; recalibrate between runs.
- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
