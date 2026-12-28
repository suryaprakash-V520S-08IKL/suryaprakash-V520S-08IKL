# Surya Prakash S

### Robotics Software Engineer · Autonomous Mobile Robots (AMR) · ROS 2 · Fleet & Plant Integration

I build and deliver autonomous mobile robots for factories. At **AI Robotics (South Korea)** I work on our own AMR platform end to end: navigation on ROS 2, the fleet and plant software around it, and on-site commissioning on a running production line.

- 📍 Osan, South Korea · open to robotics software, AMR and automation roles in Korea and abroad
- 🏭 2 industrial automation projects delivered with my team, including the **EcoPlastics** AMR deployment
<!-- - 🌐 Portfolio: add the link here once the portfolio site is live -->

---

## What I'm building now (AI Robotics, Aug 2025 – present)

**AMR deployment at EcoPlastics**: site mapping, sensor calibration, navigation tuning and commissioning of AMRs that move racks on a live production floor.

- **Own navigation stack:** built on ROS 2 Humble and Nav2 with SLAM Toolbox, AMCL, EKF fusion and Costmap2D; tuned Smac, Hybrid-A* and Lattice planners with MPPI, Regulated Pure Pursuit and DWB controllers; Behavior Trees and SMACH for task flow and recovery
- **PGV tag navigation and rack handling:** a downward PGV camera reads floor QR tags for precise positioning, and an upward PGV camera reads the rack tag to identify and align the rack before the robot lifts and places it
- **Quad-wheel swerve-drive AMR:** kinematic model, URDF and ros2_control interfaces that map one `/cmd_vel` to 8 steering and drive actuators
- **Fleet management:** multi-robot traffic control and mission dispatch coordinated through the plant ACS over MQTT
- **Plant integration:** PLC interfaces, digital I/O and PIO handshakes with conveyors and machines, plus BMS and charger feedback
- **Backend and operator software:** Node.js API server storing robot data in MySQL, a web GUI, a PyQt operator GUI and a desktop application delivered on the site laptop
- **Hardware bring-up and commissioning:** dual SICK 2D LiDARs, IMUs, Intel depth cameras and CAN-bus drives; EtherCAT and CANopen fault diagnosis; rosbag and RViz root-cause analysis on site

## Tech stack

![ROS 2](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-navigation-0A66C2)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%2022.04-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

- **Navigation:** ROS 2, Nav2, SLAM Toolbox, AMCL, EKF, Costmap2D, Behavior Trees, SMACH
- **Robot hardware:** ros2_control, URDF, swerve and differential drive, CAN, CANopen, EtherCAT, Modbus
- **Sensors:** 2D LiDAR, IMU, depth cameras, PGV cameras, GPS, radar
- **Software:** Node.js, MySQL, FastAPI, WebSockets, PyQt, Git, Gazebo, Isaac Sim

## Earlier work

M.Tech in Robotics and Automation (exoskeleton kinematics, ROS 1) · embedded rehabilitation device at Manipal Institute of Technology (patent application filed) · ROS practice projects: [restaurant_server_robot](https://github.com/suryaprakash-V520S-08IKL/restaurant_server_robot), [butler_robot](https://github.com/suryaprakash-V520S-08IKL/butler_robot)

## Contact

- 💼 [LinkedIn](https://www.linkedin.com/in/suryaprakash-s-12b61220a)
- ✉️ suriyaprakashsp1999@gmail.com
