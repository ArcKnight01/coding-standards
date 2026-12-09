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

**Key Dependencies:** [rclcpp](https://github.com/ros2/rclcpp), [robot_localization](https://github.com/cra-ros-pkg/robot_localization), [gpiozero](https://gpiozero.readthedocs.io/), [OpenCV](https://opencv.org/)

**Documentation:** [docs/](docs/) · [project page](https://example.com/example-rover)

Four-wheel skid-steer rover that drives a waypoint mission on a Raspberry Pi 5, fusing wheel odometry and an IMU and avoiding obstacles with two ultrasonic sensors.

## Table of Contents

- [Description](#description)
- [Hardware Architecture](#hardware-architecture)
- [Wiring](#wiring)
- [Hardware Setup](#hardware-setup)
- [Software Architecture](#software-architecture)
- [Dependencies](#dependencies)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Configuration and Launch Files](#configuration-and-launch-files)
- [Tests](#tests)
- [Demonstration Videos](#demonstration-videos)
- [Implementation Status](#implementation-status)
- [Authors and Contributors](#authors-and-contributors)
- [References](#references)
- [License](#license)
- [Related Repositories](#related-repositories)

## Description

The **example_rover** was built for a fictional university robotics competition in which teams navigate a field of cones and stop at marked targets. This repository contains the drive firmware bridge, sensor drivers, localization, mission logic and test scripts used on the competition rover. The launch file [`launch/rover.launch.py`](launch/rover.launch.py) orchestrates the system. Localization uses [robot_localization](https://github.com/cra-ros-pkg/robot_localization) unchanged. For media and results, see the [project page](https://example.com/example-rover).

## Hardware Architecture

| Subsystem | Description | Interface |
|---|---|---|
| **Compute** | Raspberry Pi 5 running Ubuntu 24.04 and ROS 2 Jazzy | GPIO, I²C, CSI |
| **Drive** | Four DC gear motors on two dual H-bridge drivers | PWM / GPIO |
| **IMU** | BNO055 9-DOF orientation sensor | I²C |
| **Ultrasonic sensors** | Two HC-SR04 sensors, left and right | GPIO (Trig/Echo) |
| **Camera** | Pi Camera Module 3 for target detection | CSI |
| **Power** | 3S LiPo with 5 V buck regulator; common ground | Power distribution |

## Wiring

### Circuit Diagram

<p align="center"><img src="docs/assets/circuit_diagram.png" width="700" alt="Circuit diagram: Raspberry Pi 5 connected to two H-bridges, a BNO055 over I2C and two HC-SR04 sensors" /></p>

The diagram omits the camera ribbon cable (CSI connector).

### Pinout Summary

| Device/Signal | Pin(s) (BCM) | Notes |
|---|---|---|
| **Left motors** | IN1 → 14 · IN2 → 15 · PWM → 18 | `left_motor_pins` |
| **Right motors** | IN1 → 8 · IN2 → 7 · PWM → 12 | `right_motor_pins` |
| **Left HC-SR04** | Trig → 23 · Echo → 24 | `sonar_left_pins` |
| **Right HC-SR04** | Trig → 5 · Echo → 6 | `sonar_right_pins` |
| **BNO055 IMU** | SDA → 2 · SCL → 3 | I²C bus 1, address `0x28` |
| **Status LED** | 25 | `status_led_pin` (optional, disabled by default) |
| **Camera** | CSI connector | Pi camera interface |

Pins can be remapped in [`config/hardware.yaml`](config/hardware.yaml) without changing code. The default runtime uses GPIO, I²C and CSI; the UART header is unused.

## Hardware Setup

### 1. Prepare the Board

*Follows the [Raspberry Pi getting-started guide](https://www.raspberrypi.com/documentation/computers/getting-started.html).*

Flash Ubuntu 24.04 (arm64), enable I²C and the camera, and connect over SSH:

```bash
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_camera 0
sudo usermod -aG gpio,i2c "$USER"
ssh rover@example-rover.local
```

Check: `i2cdetect -y 1` lists address `28`.

### 2. Wire the Hardware

Wire according to [Wiring](#wiring). Power the motor drivers from the LiPo and the Pi from the 5 V regulator, and keep all grounds common.

### 3. Calibrate Sensors

Run `ros2 run example_rover calibrate_imu`, save the offsets to `config/hardware.yaml`, and check both ultrasonic sensors with `ros2 topic echo /sonar/left` before each run.

## Software Architecture

- **Operating System:** Ubuntu 24.04 (arm64)
- **Languages:** C++17 (drive and sensor nodes), Python 3.12 (mission and vision nodes)
- **Key Libraries:** `rclcpp`, `rclpy`, `robot_localization`, `gpiozero`, `opencv-python`
- **Runtime Orchestration:** [`launch/rover.launch.py`](launch/rover.launch.py) starts the drive, sensor, localization and mission nodes.

### Key Modules

- [`src/drive_node.cpp`](src/drive_node.cpp): converts velocity commands to wheel PWM.
- [`src/sonar_node.cpp`](src/sonar_node.cpp): publishes left and right ranges.
- [`example_rover/mission_node.py`](example_rover/mission_node.py): runs the waypoint state machine.
- [`example_rover/target_detector.py`](example_rover/target_detector.py): detects target markers in camera frames.

### Packages and Nodes

#### [`example_rover`](example_rover/README.md)

Drive, sensor, mission and vision nodes.

##### `drive_node`

Converts velocity commands into PWM for the left and right motor pairs.

**Publishers:**

- `/wheel/odometry` (`nav_msgs/msg/Odometry`): Wheel odometry from encoder ticks.

**Subscribers:**

- `/cmd_vel` (`geometry_msgs/msg/Twist`): Target linear and angular velocity.

**Service Servers:**

- `/drive/enable` (`std_srvs/srv/SetBool`): Enables or disables the motor outputs.

**TF:**

- Published: `odom` → `base_link`: Wheel odometry transform (disabled when `robot_localization` publishes it).

##### `mission_node`

Runs the waypoint mission and stops at detected targets.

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

#### [`example_rover_interfaces`](example_rover_interfaces/README.md)

`RunMission` action definition. No nodes.

### Data Flow

```mermaid
%%{init: {'flowchart': {'curve': 'step'}}}%%
flowchart LR
    IMU["BNO055 IMU"] -->|I2C| EKF["robot_localization"]
    DRIVE["drive_node"] -->|"/wheel/odometry"| EKF
    SONAR["sonar_node"] -->|"/sonar/left, /sonar/right"| MISSION["mission_node"]
    CAM["Pi Camera"] -->|CSI| DET["target_detector"]
    DET -->|"/targets"| MISSION
    EKF -->|"/odometry/filtered"| MISSION
    MISSION -->|"/cmd_vel"| DRIVE
```

### Control Loop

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

This repository implements obstacle stops but not path replanning; see [Implementation Status](#implementation-status).

### File Structure

<details>
<summary>Show file structure</summary>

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

</details>

## Dependencies

- [rclcpp](https://github.com/ros2/rclcpp) / [rclpy](https://github.com/ros2/rclpy): ROS 2 client libraries.
- [robot_localization](https://github.com/cra-ros-pkg/robot_localization): EKF fusing odometry and IMU.
- [vision_msgs](https://github.com/ros-perception/vision_msgs): Detection message types.
- [gpiozero](https://gpiozero.readthedocs.io/): GPIO motor and sensor access.
- [OpenCV](https://opencv.org/): Target detection.

## Quick Start

### Laptop (bench test, motors disabled)

1. `source ~/ros2_ws/install/setup.bash`
2. `ros2 launch example_rover bench.launch.py`
3. `rviz2 -d config/rover.rviz` to view ranges and odometry.

### Rover

1. `ssh rover@example-rover.local`
2. `ros2 launch example_rover rover.launch.py mission:=config/missions/field_a.yaml`

## Installation

Tested on a Raspberry Pi 5 (8 GB) with Ubuntu 24.04 and ROS 2 Jazzy.

### 1. Install ROS 2

*Follows the [ROS 2 Jazzy installation guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).*

Install `ros-jazzy-ros-base`, [colcon](https://colcon.readthedocs.io/) and [rosdep](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html). Check: `ros2 --help` runs.

### 2. Clone Repository

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/OWNER/example_rover.git
```

### 3. Install Dependencies

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y
pip3 install gpiozero opencv-python
```

## Build

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
colcon build --packages-up-to example_rover
source install/setup.bash
```

## Usage

### `rover.launch.py` — full rover stack

Run on the rover after [Hardware Setup](#hardware-setup).

```bash
ros2 launch example_rover rover.launch.py [mission:=FILE] [use_camera:=BOOL] [mode:=MODE]
```

| Argument | Default | Description |
|---|---|---|
| `mission` | `config/missions/default.yaml` | Waypoint mission file |
| `use_camera` | `true` | Enables target detection; `false` for bench tests |
| `mode` | `mission` | Behaviour; see the modes table |

| Mode | Description |
|---|---|
| `mission` | Drives the waypoint list and stops at targets |
| `teleop` | Drives from `/cmd_vel` published by a joystick |

**Examples:**

```bash
# Run field A with the camera
ros2 launch example_rover rover.launch.py mission:=config/missions/field_a.yaml

# Drive by joystick, no camera
ros2 launch example_rover rover.launch.py mode:=teleop use_camera:=false
```

The rover stops at the last waypoint; press `Ctrl+C` to stop it early.

### `calibrate_imu` — IMU calibration

```bash
ros2 run example_rover calibrate_imu [--samples N]
```

| Argument | Default | Description |
|---|---|---|
| `--samples N` | `500` | Readings averaged per axis |

## Configuration and Launch Files

- [`config/hardware.yaml`](config/hardware.yaml): Pin assignments, IMU offsets and wheel geometry.
- [`config/ekf.yaml`](config/ekf.yaml): `robot_localization` filter settings.
- [`config/missions/default.yaml`](config/missions/default.yaml): Default waypoint list.
- [`launch/rover.launch.py`](launch/rover.launch.py): Starts the full rover stack.
- [`launch/bench.launch.py`](launch/bench.launch.py): Starts drive and sensors only, with motors disabled.

| Argument | Default | Description |
|---|---|---|
| `stop_distance` | `0.30` | Obstacle range (m) that triggers a stop |
| `max_speed` | `0.5` | Maximum linear speed (m/s) |
| `waypoint_tolerance` | `0.15` | Distance (m) at which a waypoint counts as reached |

## Tests

`test/test_sonar.py` checks both range readings against a target at 0.5 m:

```bash
colcon test --packages-select example_rover && colcon test-result --verbose
```

Status (2026-12-01): passing.

| Result | Meaning |
|---|---|
| `PASS` | Both ranges within ±2 cm |
| `FAIL` | A sensor is miswired or out of range |

## Demonstration Videos

| Run | Embedded Video | Summary |
|---|---|---|
| **Field A, run 1** | [![Run 1](https://img.youtube.com/vi/VIDEO_ID_1/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_1) | First full waypoint mission |
| **Field A, run 2** | [![Run 2](https://img.youtube.com/vi/VIDEO_ID_2/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_2) | Obstacle stop near a cone |
| **Failure case** | [![Fail](https://img.youtube.com/vi/VIDEO_ID_3/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID_3) | IMU drift before recalibration |

## Implementation Status

Checked against the code on 2026-12-01.

- **Replanning:** the rover stops at obstacles but does not replan a path around them.
- **Status LED:** wired but not driven by any node.

## Authors and Contributors

- [Author Name](https://github.com/AUTHOR): Author.
- [Contributor Name](https://github.com/CONTRIBUTOR): Vision pipeline.
- [Maintainer Name](https://github.com/MAINTAINER): Maintainer.

**Acknowledgements:** thanks to the competition organizers and our faculty advisor.

## References

- [Probabilistic Robotics — Thrun, Burgard and Fox (2005)](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/)
- [robot_localization documentation](https://docs.ros.org/en/jazzy/p/robot_localization/)
- [Team upstream repository](https://github.com/TEAM/example_rover): forked from here.

## License

This package is licensed under the [MIT License](LICENSE).

## Related Repositories

- [example_rover_sim](https://github.com/OWNER/example_rover_sim): Gazebo simulation of the rover; `docs/diagrams/` is maintained there.
