# Omar Mohamed

**Mechatronics Engineer | Robotics & AI Engineer** · Jeddah, Saudi Arabia

Mechatronics engineer with an MSc in Robotics and AI from Queensland University of Technology, accredited by the Saudi Council of Engineers. Currently working in industrial R&D, where I led a vision-guided robotic arm system for a new industrial product through its software proof of concept (ROS 2, MoveIt 2, stereo vision; object detection built first with YOLO, then with RF-DETR, which was kept for the final system), and now develop a vision system for a company project.

## Research

**Visual-Tactile Integration for Robotic Imitation Learning** (MSc thesis, QUT Centre for Robotics, supervised by Prof. Niko Suenderhauf)

Extended the Universal Manipulation Interface (UMI) with PapillArray tactile sensors so that manipulation policies can be learned from human demonstrations that include touch as well as vision. Built the ROS 2 data-acquisition nodes in Python and C++ and the synchronization architecture between the tactile and visual streams, reaching a 12.43 ms mean synchronization error across 24 recorded demonstrations.

## Selected projects

| Project | Description | Result |
|---|---|---|
| [UMI + Tactile Sensing](https://github.com/Omar-Mohamed5723/UMI-with-Tactile-Sensors) | Visual-tactile data collection for robot imitation learning (ROS 2, Python, C++) | 12.43 ms mean sync error, 24 demonstrations |
| [Stereo Visual Odometry](https://github.com/Omar-Mohamed5723/Visual-odometry) | SuperPoint + LightGlue features, stereo triangulation and PnP-RANSAC on KITTI | 0.75% RTE, 27.68 m ATE (sequence 00) |
| [RGB-D Grasp Detection](https://github.com/Omar-Mohamed5723/Grasp-Detection) | Mask R-CNN instance segmentation with GG-CNN grasp-pose estimation | 47.44% TPR vs 10.30% baseline |

Other work: multimodal CLIP classifier (91.51% top-1 on UPMC Food-101), behavioural cloning vs DDPG on FetchReach, Levenberg–Marquardt IK solver for a 6-DOF arm, and MRAC adaptive visual servoing.

## Technical skills

| Area | Skills |
|---|---|
| Languages | Python, C++, MATLAB |
| Robotics | ROS 2, MoveIt 2, kinematics and dynamics, inverse kinematics, motion planning |
| Perception & ML | PyTorch, OpenCV, YOLO, RF-DETR, oriented object detection (Rotated RTMDet, MMRotate, MMDetection), Mask R-CNN, object tracking, camera calibration and perspective transforms, visual odometry, imitation learning, reinforcement learning, CLIP, SimCLR |
| Training & data | Synthetic data generation with Blender Python scripting, transfer learning, mixed-precision training, EMA, dataset curation and leak-free splits |
| Edge deployment | NVIDIA Jetson Orin Nano, Intel N100 with hardware video decoding, ONNX, CUDA, on-device benchmarking |
| Cameras & integration | IP cameras over RTSP and PoE, ffmpeg, GPIO, Modbus TCP, HTTP |
| Control | PID, MPC, adaptive control (MRAC), Kalman filters |
| Mechatronics | SolidWorks (CSWA), 3D printing, Arduino, sensor integration, haptics |
| Tools | Linux, Git, Git LFS |

## Education

- **MSc Robotics and AI**, Queensland University of Technology, Brisbane (2024–2026)
- **BEng Electrical–Mechatronics**, Universiti Teknologi Malaysia, Johor Bahru (2018–2023)

## Contact

- LinkedIn: [linkedin.com/in/omar-mohamed-804b48201](https://www.linkedin.com/in/omar-mohamed-804b48201)
- Portfolio: [omar-mohamed5723.github.io](https://Omar-Mohamed5723.github.io/)
- Email: omaralbadry7572@gmail.com
