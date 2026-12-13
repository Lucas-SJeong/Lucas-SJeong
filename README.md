<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-mbrl-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-mbrl-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/hero-mbrl-dark.svg" width="880" height="192" />
</picture>

<br />

Year 3 Computer Engineering undergraduate at **HKU** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—designing neural policies and vision models and deploying them across **embedded Linux (BSP, device drivers) and edge hardware**.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/rl-dqn-crypto-trading">rl-dqn-crypto-trading</a></b><br />
      <sub><i>Reinforcement Learning · Deep Q-Network</i></sub><br /><br />
      n-step TD Deep Q-Network (n = 3) with target network sync, experience replay, and Softmax confidence gating for crypto trading, plus a 4-axis hyperparameter ablation study.<br /><br />
      <sub><b>RL:</b> n-Step TD · Target Network · Replay Buffer · Softmax Gating</sub><br />
      <sub><b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · TA-Lib · CCXT</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/edge-ai-smart-factory">edge-ai-smart-factory</a></b><br />
      <sub><i>Physical AI &amp; Edge Computer Vision</i></sub><br /><br />
      End-to-end smart factory vision inspection and automated sorting pipeline combining real-time YOLOv8 inference, a C TCP broker, FSM safety control, and FastAPI SCADA.<br /><br />
      <sub><b>Boards:</b> Jetson Nano · Raspberry Pi 4 · Dual STM32F411RE · ESP-01 · HC-06</sub><br />
      <sub><b>Stack:</b> YOLOv8 · OpenCV · Python · C · FastAPI · STM32 HAL · TCP/IP</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock">dl-cnn-lstm-attention-stock</a></b><br />
      <sub><i>Deep Learning · Time Series</i></sub><br /><br />
      Real-time NASDAQ Top 10 prediction dashboard powered by a hybrid Conv1D → LSTM → Multi-Head Self-Attention network trained on 82 technical indicators.<br /><br />
      <sub><b>Models:</b> Conv1D · LSTM · Multi-Head Self-Attention · LayerNorm</sub><br />
      <sub><b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · Jupyter Notebook</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/stm32-smart-parking-system">stm32-smart-parking-system</a></b><br />
      <sub><i>Embedded Systems &amp; Multi-MCU</i></sub><br /><br />
      3-board STM32 smart parking system with dual-barrier safety interlocks, optimal slot guidance, and I2S/PWM voice intercom; built crosstalk-free HC-SR04 zone sensing.<br /><br />
      <sub><b>Boards:</b> 3× STM32F411RE · HC-SR04 · SSD1306 / LCD · INMP441 · SG90</sub><br />
      <sub><b>Stack:</b> C · CMake · STM32 HAL · UART (921.6 kbps) · DMA · I2C · I2S · PWM</sub>
    </td>
  </tr>
</table>

## Study Notes & Practice

- **[study-deep-rl](https://github.com/Lucas-SJeong/study-deep-rl)** — UC Berkeley CS 285 Deep Reinforcement Learning notes & practice · <sub>PyTorch · Python · Gymnasium</sub>
- **[study-ml-dl-notes](https://github.com/Lucas-SJeong/study-ml-dl-notes)** — *Dive into Deep Learning (D2L)* chapter notes & notebooks · <sub>Python · Jupyter · TensorFlow</sub>
- **[study-leetcode-algorithms](https://github.com/Lucas-SJeong/study-leetcode-algorithms)** — Topic-indexed LeetCode algorithm & data structure solutions · <sub>Python · C++</sub>

## Technical Stack

- **Languages:** Python · C · C++ *(Intermediate)* · Bash / Shell
- **RL & AI Methods:** World Models (STORM, TD-MPC2) · Model-Free RL (DQN, n-Step TD, PPO) · Imitation Learning · Computer Vision
- **ML Frameworks & Inference:** PyTorch · TensorFlow / Keras · ONNX / TensorRT · Gymnasium · OpenCV · YOLO
- **Robotics & Embedded Linux:** ROS 2 Jazzy · Gazebo Harmonic · Ubuntu Linux · Linux BSP · Linux Device Drivers · CMake / Make
- **Hardware Platforms:** NVIDIA Jetson Orin Nano · Raspberry Pi 4 · STM32 Nucleo · ESP32 · Arduino UNO

<br />

<p align="center">
  <samp>
    <a href="https://github.com/Lucas-SJeong">github</a> ·
    <a href="https://github.com/Lucas-SJeong?tab=repositories">repositories</a>
    <!-- Uncomment when ready:
    · <a href="https://www.linkedin.com/in/YOUR-LINKEDIN">linkedin</a>
    · <a href="mailto:YOUR-EMAIL@example.com">email</a>
    -->
  </samp>
</p>
