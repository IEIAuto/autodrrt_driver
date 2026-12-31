# AutoDRRT 数据驱动层（`autodrrt_driver`）

[English](README.md) | [简体中文](README.zh-CN.md)

面向 **AutoDRRT 4.0** 的板端传感器与在环测试（HIL）驱动仓库，适用于 NVIDIA Jetson Orin / Thor 与 x86 Linux 平台。

## 目录结构

```text
autodrrt_driver/
├── camera/
│   ├── isaac_camera/         # NVIDIA Isaac / GMSL 相机驱动包
│   └── v4l2_camera/          # 标准 V4L2 相机 ROS 2 驱动
├── lidar/
│   └── robosense_driver/     # 速腾激光雷达驱动集成与启动配置
├── radar/
│   └── ARS408_driver/        # 大陆 ARS408 毫米波雷达 ROS 2 驱动
├── imu/
│   ├── cgi430_driver/        # 华测 CGI430 组合惯导驱动
│   └── cgi610_driver/        # 华测 CGI610 组合惯导驱动
├── can/
│   └── aion_interface/       # 车辆 CAN 底盘线控接口（Aion）
├── serial/                   # 串口通信基础库与驱动
├── hil/                      # HIL 硬件在环启动脚本与车辆接口（已加 COLCON_IGNORE）
└── .github/
    └── CODEOWNERS            # * @IEIAuto/maintainers
```

> 说明：地平线 J6 专属板端驱动位于 [`IEIAuto/autodrrt_j6`](https://github.com/IEIAuto/autodrrt_j6)（`board/01_drivers/`）。上游 `rslidar_msg` / `rslidar_sdk` 由主仓 `AutoDRRT/repos/third_party.repos` 统一管理。

## 快速开始

```bash
source /opt/ros/humble/setup.bash
colcon build --base-paths . --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

HIL 硬件在环启动脚本参见 `hil/` 目录（`start_can.sh`、`start_gnss.sh`、`start_lidar.sh`、`start_sensor.sh`）。

## 维护团队

由 `@IEIAuto/maintainers` 维护（见 [`.github/CODEOWNERS`](.github/CODEOWNERS)）。所有变更请通过功能分支与 Pull Request 提交。
