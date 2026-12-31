# AutoDRRT Drivers (`autodrrt_driver`)

[English](README.md) | [简体中文](README.zh-CN.md)

On-board sensor and hardware-in-the-loop (HIL) drivers for **AutoDRRT 4.0** (NVIDIA Jetson Orin / Thor and x86 Linux platforms).

## Repository Layout

```text
autodrrt_driver/
├── camera/
│   ├── isaac_camera/         # NVIDIA Isaac / GMSL camera driver package
│   └── v4l2_camera/          # Standard V4L2 USB / GMSL camera ROS 2 driver
├── lidar/
│   └── robosense_driver/     # RoboSense LiDAR integration & launch configs
├── radar/
│   └── ARS408_driver/        # Continental ARS408 millimeter-wave radar ROS 2 driver
├── imu/
│   ├── cgi430_driver/        # CHCNAV CGI430 GNSS/IMU driver
│   └── cgi610_driver/        # CHCNAV CGI610 GNSS/IMU driver
├── can/
│   └── aion_interface/       # Vehicle CAN chassis interface (Aion)
├── serial/                   # Serial communication utilities
├── hil/                      # Hardware-in-the-loop launcher scripts & vehicle interface (COLCON_IGNORE)
└── .github/
    └── CODEOWNERS            # * @IEIAuto/maintainers
```

> Note: Horizon J6 board-specific drivers are maintained in [`IEIAuto/autodrrt_j6`](https://github.com/IEIAuto/autodrrt_j6) (`board/01_drivers/`). Upstream `rslidar_msg` / `rslidar_sdk` are managed via `AutoDRRT/repos/third_party.repos`.

## Quick Start

```bash
source /opt/ros/humble/setup.bash
colcon build --base-paths . --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

For HIL testing, see the scripts under `hil/` (`start_can.sh`, `start_gnss.sh`, `start_lidar.sh`, `start_sensor.sh`).

## Maintainer Team

Owned by `@IEIAuto/maintainers` (see [`.github/CODEOWNERS`](.github/CODEOWNERS)). All changes must be submitted via feature branches and Pull Requests.
