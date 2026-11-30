<div align="center">
  <img src="./assets/header.svg" alt="Lucas Jeong — Computer Engineering @ HKU" width="100%" />
</div>

<br />

## About Me

Hi, I'm **Lucas Jeong**, a 3rd-year **Computer Engineering** undergraduate at **The University of Hong Kong (HKU)** *(currently on leave of absence)*.

I focus on the intersection of **deep learning**, **embedded hardware**, and **Linux systems** — building end-to-end systems where AI models perceive, decide, and act reliably on real-world edge hardware.

- **Education:** BEng in Computer Engineering, **The University of Hong Kong (HKU)** *(Year 3, on leave of absence)*
- **Core Interests:** `Physical AI` · `On-Device AI` · `Reinforcement Learning` · `Robotics`
- **Systems Background:** Hands-on experience with **Linux BSP**, **Linux device drivers**, Ubuntu Linux, and shell-based workflows
- **Current Focus:** Optimizing neural networks for resource-constrained edge platforms (**Jetson Orin Nano**, **Raspberry Pi 4**, **STM32**, **ESP32**) and exploring embodied intelligence

---

## Technical Stack

<table>
  <tr>
    <td width="24%"><b>Languages</b><br /><sub>Intermediate Proficiency</sub></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
      <img src="https://img.shields.io/badge/C-0F172A?style=flat-square&logo=c&logoColor=A8B9CC" alt="C" />
      <img src="https://img.shields.io/badge/C++-0F172A?style=flat-square&logo=cplusplus&logoColor=00599C" alt="C++" />
      <img src="https://img.shields.io/badge/Bash%20%2F%20Shell-0F172A?style=flat-square&logo=gnubash&logoColor=4EAA25" alt="Bash / Shell" />
    </td>
  </tr>
  <tr>
    <td><b>AI &amp; Computer Vision</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-0F172A?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
      <img src="https://img.shields.io/badge/TensorFlow-0F172A?style=flat-square&logo=tensorflow&logoColor=FF6F00" alt="TensorFlow" />
      <img src="https://img.shields.io/badge/Keras-0F172A?style=flat-square&logo=keras&logoColor=D00000" alt="Keras" />
      <img src="https://img.shields.io/badge/YOLOv8-0F172A?style=flat-square&logo=yolo&logoColor=00FFFF" alt="YOLOv8" />
      <img src="https://img.shields.io/badge/OpenCV-0F172A?style=flat-square&logo=opencv&logoColor=5C3EE8" alt="OpenCV" />
      <img src="https://img.shields.io/badge/Reinforcement%20Learning-0F172A?style=flat-square&logoColor=38BDF8" alt="Reinforcement Learning" />
    </td>
  </tr>
  <tr>
    <td><b>Hardware &amp; Edge Boards</b></td>
    <td>
      <img src="https://img.shields.io/badge/Jetson%20Orin%20Nano-0F172A?style=flat-square&logo=nvidia&logoColor=76B900" alt="Jetson Orin Nano" />
      <img src="https://img.shields.io/badge/Raspberry%20Pi%204-0F172A?style=flat-square&logo=raspberrypi&logoColor=A22846" alt="Raspberry Pi 4" />
      <img src="https://img.shields.io/badge/STM32%20Nucleo-0F172A?style=flat-square&logo=stmicroelectronics&logoColor=03234B" alt="STM32 Nucleo" />
      <img src="https://img.shields.io/badge/ESP32-0F172A?style=flat-square&logo=espressif&logoColor=E7352C" alt="ESP32" />
      <img src="https://img.shields.io/badge/Arduino%20UNO-0F172A?style=flat-square&logo=arduino&logoColor=00878F" alt="Arduino UNO" />
    </td>
  </tr>
  <tr>
    <td><b>Linux &amp; Embedded Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ubuntu%20Linux-0F172A?style=flat-square&logo=ubuntu&logoColor=E95420" alt="Ubuntu Linux" />
      <img src="https://img.shields.io/badge/Linux%20BSP-0F172A?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux BSP" />
      <img src="https://img.shields.io/badge/Linux%20Device%20Drivers-0F172A?style=flat-square&logo=linux&logoColor=38BDF8" alt="Linux Device Drivers" />
      <img src="https://img.shields.io/badge/CMake%20%2F%20Make-0F172A?style=flat-square&logo=cmake&logoColor=064F8C" alt="CMake / Make" />
      <img src="https://img.shields.io/badge/Git-0F172A?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
    </td>
  </tr>
</table>

---

## Engineering Projects

> Repositories are organized by engineering domain and follow a unified `kebab-case` naming convention (`<domain>-<project-name>`).

### 1. Edge AI, Robotics & Embedded Systems

#### [`edge-ai-smart-factory`](https://github.com/Lucas-SJeong/edge-ai-smart-factory) — Smart Factory AI Vision Inspection & Automated Sorting System
An end-to-end industrial IoT & Edge AI sorting system combining real-time computer vision, heterogeneous MCU/SBC nodes, a non-blocking C TCP message broker, a central Finite State Machine (FSM) with safety interlocks, and a live Web SCADA dashboard.

- **Boards & Hardware:** `NVIDIA Jetson Nano` · `Raspberry Pi 4` · `Dual STM32F411RE Nucleo` · `ESP-01 (Wi-Fi)` · `HC-06 (Bluetooth)` · `SG90 Servo` · `16x2 I2C CLCD`
- **Languages:** `C` · `Python` · `ARM Assembly` · `SQL`
- **Tech & Protocols:** `YOLOv8` · `OpenCV` · `FastAPI` · `STM32 HAL` · `TCP/IP select() Broker` · `Bluetooth RFCOMM` · `TIM4 PWM` · `SQLite / MariaDB`

---

#### [`stm32-smart-parking-system`](https://github.com/Lucas-SJeong/stm32-smart-parking-system) — Multi-MCU Smart Parking Management & Interlock System
A modular 3-board STM32 smart parking system featuring real-time occupancy detection, dual-barrier mutual safety interlocks, optimal parking slot recommendation, and an emergency I2S/PWM voice intercom. Contributed the **HC-SR04 ultrasonic zone-detection logic and sequential polling algorithm to eliminate inter-sensor crosstalk**.

- **Boards & Hardware:** `3× STM32F411RE Nucleo` · `HC-SR04 Ultrasonic Sensors` · `SSD1306 OLED & I2C 1602 LCD` · `INMP441 I2S Mic` · `LM386 Audio Amp` · `SG90 Servo`
- **Languages:** `C` · `CMake` · `ARM Assembly`
- **Tech & Protocols:** `STM32 HAL` · `High-Speed UART (921.6 kbps)` · `DMA` · `I2C` · `I2S` · `ADC` · `PWM`

---

### 2. Deep Learning & Applied AI

#### [`dl-cnn-lstm-attention-stock`](https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock) — NASDAQ Top 10 Attention-CNN-LSTM Prediction Dashboard
A real-time financial time-series prediction dashboard powered by a hybrid deep neural network (**Conv1D → LSTM → Multi-Head Self-Attention** with residual skip connections and layer normalization) trained on 60-day rolling windows of 82 technical indicators, paired with live 1-minute Yahoo Finance streaming.

- **Languages:** `Python` · `Jupyter Notebook` · `Shell`
- **Tech & Frameworks:** `TensorFlow / Keras` · `Conv1D` · `LSTM` · `Multi-Head Self-Attention` · `Scikit-learn` · `Yahoo Finance API`

---

### 3. Systems & Software Foundations

#### [`cpp-haunted-memories-tui`](https://github.com/Lucas-SJeong/cpp-haunted-memories-tui) — Haunted Memories: Terminal Horror Escape Game *(HKU ENGG1340)*
A multi-file C++ terminal escape game featuring procedural room/item spawning, a decaying flashlight field-of-view engine, interactive map & inventory windows, dynamic memory management, and persistent record saving via file I/O.

- **Languages:** `C++` · `C` · `Makefile` · `CMake`
- **Tech & Libraries:** `ncurses TUI` · `STL Containers` · `Dynamic Memory Management` · `File I/O`

---

## Study Notes, Practice & Algorithms

> Dedicated repositories for structured learning notes, hands-on edge AI experiments, and algorithmic problem solving (`study-<topic>`).

| Repository | Category | Languages / Target Stack | Description |
| :--- | :--- | :--- | :--- |
| [**`study-on-device-ai`**](https://github.com/Lucas-SJeong/study-on-device-ai) | On-Device AI *(Active)* | `Jetson Orin Nano` · `Raspberry Pi 4` · `Python` · `C++` | Practice code and engineering notes on edge AI deployment, inference optimization, and running models efficiently on resource-constrained devices. |
| [**`study-ml-dl-notes`**](https://github.com/Lucas-SJeong/study-ml-dl-notes) | ML / DL Theory | `Python` · `Jupyter Notebook` · `TensorFlow` | Chapter-by-chapter study notes and executable notebooks following *Dive into Deep Learning (D2L)* — covering tensors, preprocessing, linear algebra, calculus, autograd, and probability. |
| [**`study-leetcode-algorithms`**](https://github.com/Lucas-SJeong/study-leetcode-algorithms) | Algorithms & DS | `Python` · `C++` | Topic-indexed LeetCode problem-solving archive covering Arrays, Trees & BSTs, Linked Lists, Binary Search, Two Pointers, Greedy, Dynamic Programming, and Bit Manipulation. |

---

## GitHub Activity

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=Lucas-SJeong&show_icons=true&theme=tokyonight&bg_color=0B1120&border_color=334155&title_color=38BDF8&icon_color=2DD4BF&text_color=CBD5E1&border_radius=10" alt="Lucas Jeong's GitHub Stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Lucas-SJeong&layout=compact&theme=tokyonight&bg_color=0B1120&border_color=334155&title_color=38BDF8&text_color=CBD5E1&border_radius=10&langs_count=6" alt="Top Languages" />
</div>

<!-- Optional: Uncomment after enabling the "Generate Contribution Snake" workflow in GitHub Actions
<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Lucas-SJeong/Lucas-SJeong/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Lucas-SJeong/Lucas-SJeong/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/Lucas-SJeong/Lucas-SJeong/output/github-contribution-grid-snake.svg" />
  </picture>
</div>
-->

---

## Connect

<div align="center">
  <a href="https://github.com/Lucas-SJeong">
    <img src="https://img.shields.io/badge/GitHub-Lucas--SJeong-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8" alt="GitHub" />
  </a>
  <!-- Uncomment and replace with your actual links when ready:
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0F172A?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn" />
  </a>
  <a href="mailto:YOUR-EMAIL@example.com">
    <img src="https://img.shields.io/badge/Email-Contact-0F172A?style=for-the-badge&logo=gmail&logoColor=2DD4BF" alt="Email" />
  </a>
  -->
</div>

<br />

<div align="center">
  <img src="./assets/footer.svg" alt="From Embedded Silicon to Embodied Intelligence — Lucas-SJeong" width="100%" />
</div>
