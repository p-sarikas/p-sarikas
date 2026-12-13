# Hi, I'm Panagiotis 👋

Robotics Engineer with 3+ years of experience across robotics, AI and mechanical design.
MSc Robotics student at TU Delft.

I work on drones, mobile manipulators and rovers, from mechanical design to AI software.
Recently I built a live multi-drone perception system with onboard AI. Now I work on
long-horizon planning with latent world models for aerial manipulation.

---

## 🔗 Links
- 🌐 Portfolio: https://psarikas.vercel.app
- 💼 LinkedIn: https://www.linkedin.com/in/p-sarikas/
- 💻 GitHub:   https://github.com/p-sarikas
- 🔗 Linktree: https://linktr.ee/p.sarikas
- 📍 Location: Netherlands

---

## 🛠️ Tech Stack

### Programming
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-FF8000?logo=mathworks&logoColor=white)

### Simulation & Tools
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FCA121?logo=gitlab&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-4A9EFF)
![Rerun](https://img.shields.io/badge/Rerun-111111)

### Robotics & Control
![ROS2](https://img.shields.io/badge/ROS2-22314E?logo=ros&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-22314E?logo=ros&logoColor=white)
![MoveIt](https://img.shields.io/badge/MoveIt-FF6B35?logo=ros&logoColor=white)
![RViz](https://img.shields.io/badge/RViz-22314E?logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-6C757D?logo=gazebo&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white)
![MPC](https://img.shields.io/badge/MPC-Model%20Predictive%20Control-darkgreen)
![MPPI](https://img.shields.io/badge/MPPI-Path%20Integral%20Control-purple)

### Symbolic AI & Semantic Reasoning
![PDDL](https://img.shields.io/badge/PDDL-Planning%20Domain%20Definition%20Language-blue)
![PlanSys2](https://img.shields.io/badge/PlanSys2-ROS2%20Planning%20System-orange)
![SQL](https://img.shields.io/badge/SQL-003B57?logo=postgresql&logoColor=white)
![OWL](https://img.shields.io/badge/OWL-Web%20Ontology%20Language-6A5ACD)
![SPARQL](https://img.shields.io/badge/SPARQL-Semantic%20Query%20Language-1E90FF)
![Ontologies](https://img.shields.io/badge/Ontologies-Knowledge%20Representation-8A2BE2)
![TypeDB](https://img.shields.io/badge/TypeDB-Knowledge%20Graph-4B0082)

### Engineering
![SolidWorks](https://img.shields.io/badge/SolidWorks-E60012)
![ANSYS](https://img.shields.io/badge/ANSYS-FFB71B?logo=ansys&logoColor=black)
![Simulink](https://img.shields.io/badge/Simulink-00599C?logo=mathworks&logoColor=white)

### Libraries
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![PyBullet](https://img.shields.io/badge/PyBullet-000000?logo=python&logoColor=white)
![K3D](https://img.shields.io/badge/K3D-4B8BBE?logo=python&logoColor=white)
![IPython](https://img.shields.io/badge/IPython-3670A0?logo=python&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?logo=yolo&logoColor=black)
![JAX](https://img.shields.io/badge/JAX-A78BFA)

---

## 🚀 Projects
- **[Hierarchical Quadrotor Planning and Decision-Making](https://github.com/p-sarikas/quadrotor-planning-and-decision-making)**

  A quadrotor that flies through indoor spaces and dodges obstacles it didn't know about. Roadmaps (PRM or grid) with A*/Dijkstra find the path and an MPPI controller follows it, in 2D and 3D simulation.

- **[Imitation Learning for Vision-Based Robot Control](https://github.com/p-sarikas/imitation-learning-robot-control)**

  A mobile robot that learns to drive from human demonstrations, using only camera images. Tested on saved data and live in the simulator.

- **[ROS2 Autonomous Mobile Robot Navigation](https://github.com/p-sarikas/ros2-autonomous-driving-mirte)**

  A simulated robot that drives around a cone track on its own, avoids the cones and stops for people. It uses a depth camera (PCL) and an RGB camera (OpenCV).

- **Multi-Drone Perception**

  Live-tested system that detects, tracks and classifies aerial targets from a fleet of camera drones. Runs in real time on onboard hardware and is validated on field data.

- **[NurseArm: Robot Arm for Medication Handover](https://github.com/p-sarikas/nursearm)**

  A robot arm that sorts pills and hands them to a patient, built in one weekend at the EuroTech x HKTE Hackathon in Munich. I calibrated the arm, set up the cameras and fine-tuned a vision-language-action model (SmolVLA) on human demonstrations.

- **[Autonomous Robot Planning with Symbolic AI & Semantic Reasoning](https://github.com/p-sarikas/krr_agent)**

  A household robot that tidies rooms, follows house rules and finds a requested book. It combines a planner (PDDL, PlanSys2) with a knowledge base (TypeDB) in ROS2 and Gazebo.

- **Autonomous Greenhouse Robot**

  A mobile manipulator that maps a greenhouse, drives around on its own and inspects plants. I worked on SLAM and navigation (Nav2, MPPI) on the real robot, including avoiding moving obstacles.

- **Model Predictive Control for Vehicle Lane-Keeping**

  A controller that keeps a car in its lane while respecting steering limits and lane boundaries. A second version also rejects road curvature and sensor noise, and both are compared with LQR.

- **Multi-Sensor 3D Pedestrian Detection**

  Finds pedestrians in 3D at 5–40 m. YOLO finds them in the camera image, then LiDAR, radar and the ground plane give their 3D position.

- **[Simulation of an Electronic Differential for Electric Vehicles](https://github.com/p-sarikas/electronic-differential-ev-simulation)**

  A light electric car with one motor for each rear wheel, where the software sets the speed of each wheel in a turn. Compares DC and PMSM motors in MATLAB/Simulink.
