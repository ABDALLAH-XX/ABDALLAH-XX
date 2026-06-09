# Hi there, I'm Abdallah Hafidhou! 👋

I am a **Software & Perception Engineer** specializing in **2D/3D Perception Systems** (LiDAR, Cameras), **Edge AI Optimization**, and **Distributed Robotic Architectures (ROS2)**. 

With a strong foundation in Signal & Image Processing joined with hands-on experience in industrial test environments, I bridge the gap between heavy Deep Learning models and efficient, real-time CPU/Edge hardware deployment.

---

## 🚀 Featured Projects

### 🛠️ [Edge Vision Pipeline](https://github.com/ABDALLAH-XX/Edge_Vision_Pipeline)
**Multi-container, real-time AI inference pipeline optimized for resource-constrained architectures.**
* **What it does:** Captures live webcam feeds, runs highly optimized object detection on CPU, and streams real-time data to a dynamic web dashboard.
* **The Optimization:** Quantized a YOLOv8 architecture to **INT8 precision using OpenVINO**, fine-tuned CPU thread locks, and downsampled input resolution.
* **The Result:** Boosted frame rates from **4 FPS to 17+ FPS** (a **+270% performance gain**) on standard CPU, decoupling backend processing from client-side UI rendering.
* **Stack:** `FastAPI`, `Python`, `OpenVINO`, `YOLOv8`, `OpenCV`, `React`, `Vite`, `Docker Compose`

### 🚊 [Rail LiDAR Segmentation](https://github.com/ABDALLAH-XX/Rail_Lidar_Segmentation)
**Automated catenary infrastructure extraction from massive point cloud data (`.laz`).**
* **What it does:** Processes real-world spatial data from SNCF (French National Railways) and MÁV (Hungarian State Railways) to isolate thin poles and A-frame structures.
* **The Math:** Developed specialized 3D geometric filters focusing on spatial density, strict verticality, and linearity profiles using Point Cloud Library.
* **The Result:** Achieved a **100% recall rate** across 54 critical target poles scattered across 16 highly fragmented urban point clouds.
* **Stack:** `C++ (Modern)`, `PCL (Point Cloud Library)`, `3D Geometry`

### 🚗 [Perception KITTI - Multimodal 3D Reconstruction](https://github.com/ABDALLAH-XX/3D_Reconstruction)
**Quantitative comparative study of three distinct spatial mapping approaches on the KITTI Dataset.**
* **What it does:** Evaluated and benchmarked LiDAR-Camera hardware fusion, traditional Stereo block-matching (SGBM), and Monocular Depth Estimation.
* **The Engineering:** Implemented isotropic normalization, computed median-ratio scaling alignments to recover metric depth from deep models, and performed rigorous RMSE analysis.
* **Stack:** `Python`, `Open3D`, `PyTorch (Depth Anything V2)`, `OpenCV`, `NumPy`

### 🤖 [Autonomous Line Follower - PID & Sensor Fusion](https://github.com/ABDALLAH-XX/Line_Follower)
**An OOP C++ autonomous robot architecture using a finely-tuned PID controller and sensor fusion.**
* **What it does:** Controls a differential-drive robot to track a high-speed trajectory in the Webots simulator, using a camera and telemetry sensors.
* **The Control Loop:** Implemented a custom **PID Controller** from scratch featuring a *Zero-Crossing Integral Reset* to eliminate windup and overshoot during sharp turns.
* **The Math:** Integrated a **Complementary Filter** to fuse noisy visual centroid data (from OpenCV) with raw odometry and gyroscopic telemetry, ensuring a smooth and resilient state estimation.
* **The Result:** Achieved a **99.94% reliability rate** at high tracking speeds, quantified through continuous tracking error analysis (IAE/ISE metrics).
* **Stack:** `C++ (Modern)`, `OpenCV`, `Webots Simulator`, `PID Control`, `Signal Filtering`

---

## 🛠️ Technical Toolbox

### 💻 Languages & Core Dev
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

### 🧠 Computer Vision & Robotics
![ROS2](https://img.shields.io/badge/ros2-%230A0A0A.svg?style=for-the-badge&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=tensorflow&logoColor=white)

### 🌐 Infrastructure & Fullstack
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)

---

## 📊 My GitHub Insights

<p align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api?username=ABDALLAH-XX&show_icons=true&theme=calm&include_all_commits=true" alt="Abdallah's GitHub Stats" width="48%" />
  <img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=ABDALLAH-XX&layout=compact&theme=calm" alt="Top Languages" width="48%" />
</p>

---

## 📬 Connect With Me

* 💼 **LinkedIn:** [linkedin.com/in/abdallah-hafidhou](https://linkedin.com/in/abdallah-hafidhou)
* 📧 **Email:** [abdallahhafidhou@hotmail.com](mailto:abdallahhafidhou@hotmail.com)
* 📍 **Location:** Marseille, France (Open to relocation / Remote)
