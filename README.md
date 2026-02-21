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
<img width="1916" height="1047" alt="Screenshot from 2026-02-21 17-49-42" src="https://github.com/user-attachments/assets/c16cc32e-b484-4adf-a01c-bfdaa877f8ab" />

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

```

<img width="1431" height="847" alt="Screenshot from 2026-02-21 17-50-19" src="https://github.com/user-attachments/assets/69e1f958-d47f-40e0-8446-0f62c8ee3df0" />

<img width="1431" height="847" alt="Screenshot from 2026-02-21 17-50-31" src="https://github.com/user-attachments/assets/fdc9950a-951d-47c4-a320-b6a3a0cedae2" />

<img width="1431" height="847" alt="Screenshot from 2026-02-21 17-50-52" src="https://github.com/user-attachments/assets/95b3a75d-9fb5-4309-b70f-5a8b7e90bf06" />

<img width="1431" height="847" alt="Screenshot from 2026-02-21 17-51-33" src="https://github.com/user-attachments/assets/632b234d-8f8e-4631-9448-d670241fe7d4" />

<img width="1522" height="542" alt="Screenshot from 2026-02-21 17-57-22" src="https://github.com/user-attachments/assets/335f951c-ecc1-4995-aee7-9bbef73c3700" />
