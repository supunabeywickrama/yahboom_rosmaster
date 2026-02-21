# Yahboom ROSMASTER X3 URDF (ROS 2 Jazzy)

![OS](https://img.shields.io/ubuntu/v/ubuntu-wallpapers/noble)
![ROS_2](https://img.shields.io/ros/v/jazzy/rclcpp)


This project builds a **URDF/Xacro robot model** for the **Yahboom ROSMASTER X3 (mecanum wheel mobile robot)** and visualizes it in **RViz** using the `urdf_tutorial` display launch file. :contentReference[oaicite:0]{index=0}

## What you get

- A ROS 2 **description package** (`yahboom_rosmaster_description`) containing:
  - `meshes/` for 3D visuals
  - `urdf/` split into `mech/`, `sensors/`, `control/`, and `robots/` (top-level xacro)
- A **metapackage** (`yahboom_rosmaster`) that depends on the description package (handy for installing a family of related packages). :contentReference[oaicite:1]{index=1}

---

## Prerequisites

- Ubuntu + **ROS 2 Jazzy** installed
- A ROS 2 workspace (example: `~/ros2_ws`)
- Packages/tools used for visualization:
  - `xacro`
  - `urdf_tutorial`
  - `rviz2`

The workflow in this repository follows the tutorial steps for creating the package, adding meshes, creating URDF/Xacro files, building, and visualizing in RViz. :contentReference[oaicite:2]{index=2}

---

## Repository layout

```text
ros2_ws/src/yahboom_rosmaster/
├── yahboom_rosmaster/                     # metapackage
└── yahboom_rosmaster_description/         # robot model package
    ├── meshes/
    │   └── rosmaster_x3/visual/           # mesh visuals
    └── urdf/
        ├── control/
        ├── mech/
        ├── sensors/
        └── robots/
            └── rosmaster_x3.urdf.xacro    # main robot xacro