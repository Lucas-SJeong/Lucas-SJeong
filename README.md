<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-rl-loop-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-rl-loop-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/hero-rl-loop-dark.svg" width="880" height="196" />
</picture>

<br />

Year 3 Computer Engineering undergraduate at **HKU** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—building **world models, RL policies, and vision pipelines** and deploying them across **embedded Linux (BSP, device drivers) and edge hardware**.

## Featured Projects

### [Mobi — World Model & RL Embodied Care Robot](https://github.com/Lucas-SJeong/rl-world-model-care-robot)
> <samp>Reinforcement Learning · World Models · Physical AI</samp> &nbsp;·&nbsp; <b>World Model &amp; RL Lead</b>

Emotion-expressive care robot powered by **learned latent dynamics** rather than static scripts—autonomously reasoning over human familiarity, spatial context, and acoustic hazards.

- **World Model & Policy:** Implemented a **STORM** causal transformer world model (32×32 discrete latents, H = 15 latent imagination actor-critic, real-time KL surprise) paired with **TD-MPC2 + Safe-MPPI** continuous control over a **52D POMDP state** and **11D hybrid action space**.
- **Safe Sim-to-Real:** Built a deterministic **5-tier SafetyShield**, shared-contract 2D and **Gazebo Harmonic** environments, and static **ONNX / TensorRT** deployment bridged to **ROS 2 Jazzy** ([rl_training/](https://github.com/Lucas-SJeong/rl-world-model-care-robot/tree/feat/care_rl-world-model/rl_training)).

<sub><b>Stack:</b> PyTorch · STORM · TD-MPC2 · Safe-MPPI · ONNX / TensorRT · ROS 2 Jazzy · Gazebo Harmonic<br /><b>Hardware:</b> NVIDIA Jetson Orin Nano · TurtleBot3 Waffle Pi · STM32 Nucleo-F411RE · ESP32-S3 · RealSense D435</sub>

<br />

### [n-Step Deep Q-Network (TDQN) for Algorithmic Trading](https://github.com/Lucas-SJeong/rl-dqn-crypto-trading)
> <samp>Reinforcement Learning · Value-Based RL · Quantitative Finance</samp>

Modular **n-step Temporal-Difference DQN (n = 3)** trained on historical LRC/USDT bars and evaluated out-of-sample on BTC/USDT over a **12D market-and-inventory MDP** with sparse realized log-return rewards.

- **RL Architecture:** Combines episodic **target network sync**, uniform **experience replay**, **inventory-masked ε-greedy** exploration, and **Softmax confidence gating** at execution to filter noisy trading signals.
- **Empirical Ablation Study:** Systematic 4-axis hyperparameter sensitivity sweeps across **learning rate (α)**, **replay batch size**, **Softmax confidence threshold**, and **epsilon decay** with isolated checkpoints and ablation plots.

<sub><b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · TA-Lib · CCXT · Matplotlib</sub>

<br />

### [Edge AI Smart Factory Vision & Multi-MCU Control](https://github.com/Lucas-SJeong/edge-ai-smart-factory)
> <samp>Physical AI · Edge Computer Vision · Embedded Control</samp>

End-to-end automated vision inspection and sorting pipeline uniting real-time **YOLOv8 edge inference**, a multi-threaded **C TCP broker**, **FSM safety control**, and a **FastAPI SCADA** dashboard across heterogeneous edge and MCU nodes.

<sub><b>Stack:</b> YOLOv8 · OpenCV · Python · C · FastAPI · STM32 HAL · TCP/IP<br /><b>Hardware:</b> Jetson Nano · Raspberry Pi 4 · Dual STM32F411RE · ESP-01 · HC-06</sub>

<br />

### [Hybrid Conv1D–LSTM–Attention Market Forecaster](https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock)
> <samp>Deep Learning · Sequence Modeling · Time Series</samp>

Real-time NASDAQ Top-10 forecasting dashboard powered by a hybrid **Conv1D → LSTM → Multi-Head Self-Attention** architecture with LayerNorm, trained on **82 engineered technical indicators**.

<sub><b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · Jupyter Notebook</sub>

<br />

### [Multi-STM32 Real-Time Smart Parking System](https://github.com/Lucas-SJeong/stm32-smart-parking-system)
> <samp>Embedded Systems · Bare-Metal Firmware · Multi-MCU</samp>

Distributed **3-board STM32F411RE** firmware implementing dual-barrier safety interlocks, optimal slot guidance, **I2S/PWM voice intercom**, and crosstalk-free **HC-SR04** ultrasonic zone sensing over **921.6 kbps UART + DMA**.

<sub><b>Stack:</b> C · CMake · STM32 HAL · UART · DMA · I2C · I2S · PWM<br /><b>Hardware:</b> 3× STM32F411RE · HC-SR04 · SSD1306 / LCD · INMP441 · SG90</sub>

## Study Notes & Practice

- **[study-deep-rl](https://github.com/Lucas-SJeong/study-deep-rl)** — UC Berkeley CS 285 Deep Reinforcement Learning notes & practice · <sub>PyTorch · Python · Gymnasium</sub>
- **[study-ml-dl-notes](https://github.com/Lucas-SJeong/study-ml-dl-notes)** — *Dive into Deep Learning (D2L)* chapter notes & notebooks · <sub>Python · Jupyter · TensorFlow</sub>
- **[study-leetcode-algorithms](https://github.com/Lucas-SJeong/study-leetcode-algorithms)** — Topic-indexed LeetCode algorithm & data structure solutions · <sub>Python · C++</sub>

## Technical Stack

- **Languages:** Python · C · C++ *(Intermediate)* · Bash / Shell
- **RL & AI Methods:** World Models (STORM, TD-MPC2) · Deep RL (PPO, DQN, n-Step TD) · Imitation Learning
- **ML Frameworks & Inference:** PyTorch · TensorFlow / Keras · ONNX / TensorRT · Gymnasium · OpenCV · YOLO
- **Robotics & Linux:** ROS 2 Jazzy · Gazebo Harmonic · Ubuntu Linux · Linux BSP · Device Drivers · CMake / Make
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
