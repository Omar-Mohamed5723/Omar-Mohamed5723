# Omar Mohamed

**Mechatronics Engineer | Robotics & AI Engineer** · Jeddah, Saudi Arabia
[Portfolio website](https://omar-mohamed5723.github.io/?utm_source=github&utm_campaign=profile)

Mechatronics engineer with an MSc in Robotics and AI from Queensland University of Technology, accredited by the Saudi Council of Engineers. Currently working in industrial R&D, where I led a vision-guided robotic arm system for a new industrial product through its software proof of concept (ROS 2, MoveIt 2, stereo vision; object detection built first with YOLO, then with RF-DETR, which was kept for the final system), and now develop a vision system for a company project.

## Research

**Visual-Tactile Integration for Robotic Imitation Learning** (MSc thesis, QUT Centre for Robotics, supervised by Prof. Niko Suenderhauf)

Extended the Universal Manipulation Interface (UMI) with PapillArray tactile sensors so that manipulation policies can be learned from human demonstrations that include touch as well as vision. Built the ROS 2 synchronization and data pipeline in Python, on top of Contactile's C++ sensor driver, reaching a 12.43 ms mean synchronization error across 24 recorded demonstrations.

## Selected projects

| Project | Description | Result |
|---|---|---|
| [UMI + Tactile Sensing](https://github.com/Omar-Mohamed5723/UMI-with-Tactile-Sensors) | Visual-tactile data collection for robot imitation learning (ROS 2, Python, C++) | 12.43 ms mean sync error, 24 demonstrations |
| [Stereo Visual Odometry](https://github.com/Omar-Mohamed5723/Visual-odometry) | SuperPoint + LightGlue features, stereo triangulation and PnP-RANSAC on KITTI | 1.83% average translational error over 10 sequences (3.15% over all 11, including the highway drive) |
| [RGB-D Grasp Detection](https://github.com/Omar-Mohamed5723/Grasp-Detection) | Mask R-CNN instance segmentation with GG-CNN grasp-pose estimation | 47.44% TPR vs 10.30% baseline |

Other work: multimodal CLIP classifier (91.51% top-1 on UPMC Food-101), behavioural cloning vs DDPG on FetchReach, inverse kinematics for a 6-DOF arm in Robotics Toolbox for Python, and MRAC adaptive visual servoing.

## Technical skills

| Area | Skills |
|---|---|
| Languages | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white) |
| Robotics | ![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white) ![MoveIt 2](https://img.shields.io/badge/MoveIt%202-22314E?style=flat-square&logo=ros&logoColor=white) ![Kinematics & Dynamics](https://img.shields.io/badge/Kinematics%20%26%20Dynamics-24292e?style=flat-square) ![Inverse Kinematics](https://img.shields.io/badge/Inverse%20Kinematics-24292e?style=flat-square) ![Motion Planning](https://img.shields.io/badge/Motion%20Planning-24292e?style=flat-square) |
| Perception & ML | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white) ![RF-DETR](https://img.shields.io/badge/RF--DETR-6706CE?style=flat-square&logo=roboflow&logoColor=white) ![Rotated RTMDet](https://img.shields.io/badge/Rotated%20RTMDet-24292e?style=flat-square) ![MMRotate](https://img.shields.io/badge/MMRotate-24292e?style=flat-square) ![MMDetection](https://img.shields.io/badge/MMDetection-24292e?style=flat-square) ![Mask R-CNN](https://img.shields.io/badge/Mask%20R--CNN-24292e?style=flat-square) ![Object Tracking](https://img.shields.io/badge/Object%20Tracking-24292e?style=flat-square) ![Camera Calibration](https://img.shields.io/badge/Camera%20Calibration-24292e?style=flat-square) ![Visual Odometry](https://img.shields.io/badge/Visual%20Odometry-24292e?style=flat-square) ![Imitation Learning](https://img.shields.io/badge/Imitation%20Learning-24292e?style=flat-square) ![Reinforcement Learning](https://img.shields.io/badge/Reinforcement%20Learning-24292e?style=flat-square) ![CLIP](https://img.shields.io/badge/CLIP-24292e?style=flat-square) ![SimCLR](https://img.shields.io/badge/SimCLR-24292e?style=flat-square) |
| Training & data | ![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white) ![Synthetic Data](https://img.shields.io/badge/Synthetic%20Data-24292e?style=flat-square) ![Transfer Learning](https://img.shields.io/badge/Transfer%20Learning-24292e?style=flat-square) ![Mixed Precision](https://img.shields.io/badge/Mixed%20Precision-24292e?style=flat-square) ![EMA](https://img.shields.io/badge/EMA-24292e?style=flat-square) |
| Edge deployment | ![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA%20Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Intel N100](https://img.shields.io/badge/Intel%20N100-0071C5?style=flat-square&logo=intel&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white) ![On-device Benchmarking](https://img.shields.io/badge/On--device%20Benchmarking-24292e?style=flat-square) |
| Cameras & integration | ![RTSP](https://img.shields.io/badge/RTSP-24292e?style=flat-square) ![PoE](https://img.shields.io/badge/PoE-24292e?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![GPIO](https://img.shields.io/badge/GPIO-24292e?style=flat-square) ![Modbus TCP](https://img.shields.io/badge/Modbus%20TCP-24292e?style=flat-square) ![HTTP](https://img.shields.io/badge/HTTP-24292e?style=flat-square) |
| Control | ![PID](https://img.shields.io/badge/PID-24292e?style=flat-square) ![MPC](https://img.shields.io/badge/MPC-24292e?style=flat-square) ![Adaptive Control (MRAC)](https://img.shields.io/badge/Adaptive%20Control%20%28MRAC%29-24292e?style=flat-square) ![Kalman Filters](https://img.shields.io/badge/Kalman%20Filters-24292e?style=flat-square) |
| Mechatronics | ![SolidWorks](https://img.shields.io/badge/SolidWorks-0055A4?style=flat-square&logo=dassaultsystemes&logoColor=white) ![3D Printing](https://img.shields.io/badge/3D%20Printing-24292e?style=flat-square) ![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white) ![Sensor Integration](https://img.shields.io/badge/Sensor%20Integration-24292e?style=flat-square) ![Haptics](https://img.shields.io/badge/Haptics-24292e?style=flat-square) |
| Tools | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Git LFS](https://img.shields.io/badge/Git%20LFS-F05032?style=flat-square&logo=git&logoColor=white) |

## Education

- **MSc Robotics and AI**, Queensland University of Technology, Brisbane (2024–2026)
- **BEng Electrical–Mechatronics**, Universiti Teknologi Malaysia, Johor Bahru (2018–2023)

## Contact

- LinkedIn: [linkedin.com/in/omar-mohamed-804b48201](https://www.linkedin.com/in/omar-mohamed-804b48201)
- [Portfolio website](https://omar-mohamed5723.github.io/?utm_source=github&utm_campaign=profile)
- Email: omaralbadry7572@gmail.com
