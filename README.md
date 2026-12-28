# Surya Prakash S

**Robotics Software Engineer · AMR Navigation (ROS 2 / Nav2) · Fleet & Plant Integration · Osan, South Korea**

Robotics software engineer with 3+ years of experience, including 2.5+ years in robotics. At **AI Robotics (South Korea)** I build and deliver autonomous mobile robots for factories: our own AMR platform end to end, from ROS 2 navigation to the fleet and plant software around it, commissioned on the customer's factory floor.

- 🎓 M.Tech, Robotics and Automation (Amrita Vishwa Vidyapeetham)
- 🏭 2 industrial automation projects delivered with my team, including the AMR deployment for customer **EcoPlastics**
- 🌏 Open to robotics software, AMR and automation roles in Korea and abroad
- ✉️ [suriyaprakashsp1999@gmail.com](mailto:suriyaprakashsp1999@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/suryaprakash-s-12b61220a)

---

## Current work: AI Robotics (Aug 2025 – present)

**EcoPlastics AMR deployment:** site mapping, sensor calibration, navigation tuning and commissioning of AMRs that move racks at the customer's plant.

- **In-house navigation stack on ROS 2 Humble and Nav2:** SLAM Toolbox mapping, AMCL + EKF localization and Costmap2D; planners (Smac 2D, Hybrid-A\*, State Lattice, NavFn, Theta\*) and controllers (MPPI, Regulated Pure Pursuit, DWB) evaluated and tuned for the site; Behavior Trees and SMACH for task flow and recovery
- **PGV positioning and rack handling:** a downward PGV camera reads floor QR tags for precise positioning, and an upward PGV camera reads the rack tag to identify and align the rack before the robot lifts and places it
- **Four-wheel swerve-drive AMR:** kinematic model, URDF and ros2_control interface that convert each `/cmd_vel` into commands for 4 steering and 4 drive actuators
- **Fleet management:** built multi-robot traffic control and mission dispatch, coordinated through the ACS over MQTT
- **Plant integration:** PLC interfaces, digital I/O and PIO handshakes, plus BMS and charger feedback
- **Backend and operator software:** Node.js API server storing robot data in MySQL, operator GUIs and a desktop application delivered on the customer's laptop
- **Perception:** YOLO object detection with Intel depth cameras; a Follow-Me robot with MediaPipe person tracking and cascaded PID
- **Bring-up and commissioning:** dual SICK 2D LiDARs, IMUs, depth cameras and CAN-bus drives; EtherCAT and CANopen fault diagnosis; rosbag and RViz debugging

## Experience

**Robotics Software Engineer, AMR Development** · AI Robotics, South Korea · Aug 2025 – present<br>
Remote Aug 2025 – Feb 2026, on site in Korea since Mar 2026. Details above.

**Project Associate-II** · Manipal Institute of Technology (MAHE), India · May 2024 – Jun 2025<br>
Embedded rehabilitation device for hand-function assessment with ESP32, IMUs and FSR arrays (patent application filed); stereo cameras, IMU and force sensors integrated with ROS and RViz.

**Project Engineer, 3D Visualizer** · COS Consultancy Services, Madurai, India · Sep 2023 – Apr 2024<br>
3D architectural models, walkthroughs and renderings from 2D drawings.

## Education

**M.Tech, Robotics and Automation** · Amrita Vishwa Vidyapeetham, Amritapuri, Kerala · 2021 – 2023 · First Class
- Thesis: *Kinematic Analysis of Lower Limb Exoskeleton*: Denavit-Hartenberg model, gait simulation in ADAMS View, motion profiles in Python; published as a research paper
- Coursework: Autonomous Robots, Humanoid Robotics, Machine Learning, Artificial Intelligence, Digital Image Processing
- Used ROS 1 throughout the program, including the thesis work

**B.E. (Bachelor of Engineering), Mechatronics Engineering** · Kamaraj College of Engineering and Technology (Anna University), Madurai · 2017 – 2021 · First Class

## Tech stack

![ROS 2](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-navigation-0A66C2)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%2022.04-E95420?logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

- **Robot hardware:** ros2_control, URDF, swerve and differential drive, CAN, CANopen, EtherCAT, Modbus
- **Sensors:** 2D LiDAR, IMU, depth cameras, PGV cameras, GPS, radar
- **Software and tools:** FastAPI, WebSockets, PyQt, Git, Gazebo, Isaac Sim

## Personal ROS practice projects (2025)

- [restaurant_server_robot](https://github.com/suryaprakash-V520S-08IKL/restaurant_server_robot): restaurant service robot in Gazebo with Nav2 multi-waypoint navigation (ROS 2 Humble)
- [butler_robot](https://github.com/suryaprakash-V520S-08IKL/butler_robot): restaurant butler robot with custom messages and table navigation (ROS Noetic)
