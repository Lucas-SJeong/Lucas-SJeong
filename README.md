<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-rl-loop-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-rl-loop-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/hero-rl-loop-dark.svg" width="880" height="196" />
</picture>

<br />

Year 3 Computer Engineering undergraduate at **HKU** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—building world models, RL policies, and vision pipelines, with hands-on experience in **embedded Linux (BSP, device drivers) and edge hardware**.

## Featured Projects

### [Mobi — World Model & RL Embodied Care Robot](https://github.com/Lucas-SJeong/rl-world-model-care-robot)
> <samp>Reinforcement Learning · World Models · Physical AI</samp> &nbsp;·&nbsp; <b>World Model &amp; RL Lead</b>

Emotion-expressive care robot powered by **learned latent dynamics** rather than static scripts—autonomously reasoning over human familiarity, spatial context, VLM semantics, and acoustic hazards.

- **World Model & Policy:** Jointly trained a **STORM** causal transformer world model (32×32 discrete latents, imagination actor-critic, real-time KL surprise) with **TD-MPC2 / Safe-MPPI** continuous control and a **6-DOF expressive motion actor** over a 60D POMDP state and 11D hybrid action space.
- **Safe Sim-to-Real:** Built a deterministic **SafetyShield** (tilt, LiDAR, and servo-limit guards), shared-contract 2D / Gazebo Harmonic environments, static **ONNX / ONNX Runtime** export for STORM, and a ROS 2 Jazzy policy bridge ([rl_training/](https://github.com/Lucas-SJeong/rl-world-model-care-robot/tree/feat/care_rl-world-model/rl_training)).

<sub><b>Stack:</b> PyTorch · STORM · TD-MPC2 · Safe-MPPI · ONNX / ONNX Runtime · ROS 2 Jazzy · Gazebo Harmonic<br /><b>Target Platform:</b> NVIDIA Jetson Orin Nano · TurtleBot3 Waffle Pi · STM32 Nucleo-F411RE · ESP32-S3 · RealSense D435</sub>

<br />

### [n-Step Double Dueling DQN (TDQN) for Algorithmic Trading](https://github.com/Lucas-SJeong/rl-dqn-crypto-trading)
> <samp>Reinforcement Learning · Value-Based RL · Quantitative Finance</samp>

Off-policy **n-step Double Dueling DQN (n = 3)** in PyTorch, extending my [2022 IB Extended Essay](https://github.com/Lucas-SJeong/rl-dqn-crypto-trading/blob/main/Seungheon_Jeong_EE_Final.docx), over 6 Binance pairs (1d / 4h, 2017–2026) and a 16D causal MDP with fee-adjusted raw-price rewards.

- **RL Architecture:** Combines a vectorized multi-asset environment, off-policy n-step experience replay, Polyak target updates, **inventory-masked ε-greedy** exploration, and **masked Softmax confidence gating** over a LayerNorm Dueling Q-network.
- **Empirical Evaluation:** 298-run multi-seed study spanning held-out chronological & cross-asset (BTC/USDT) splits, 4-year walk-forward CV, and multi-seed ablations—benchmarked against Buy & Hold, momentum, and turnover-matched random policies with bootstrap 95% CIs and significance tests.

<sub><b>Stack:</b> Python · PyTorch · NumPy · SciPy · TA-Lib · CCXT · Matplotlib</sub>

<br />

#### Other Projects

- **[edge-ai-smart-factory](https://github.com/Lucas-SJeong/edge-ai-smart-factory)** · Physical AI & Edge CV · <sub>YOLOv8 · C · Jetson Nano · Raspberry Pi 4 · STM32</sub>
- **[dl-cnn-lstm-attention-stock](https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock)** · Deep Learning Time Series · <sub>Conv1D · LSTM · Attention · TensorFlow</sub>
- **[stm32-smart-parking-system](https://github.com/Lucas-SJeong/stm32-smart-parking-system)** · Embedded Multi-MCU · <sub>3× STM32F411RE · C · STM32 HAL · HC-SR04 · UART</sub>
- **[fullstack-onoff-platform](https://github.com/Lucas-SJeong/fullstack-onoff-platform)** · Full-Stack Social & Career App · <sub>React · TypeScript · Node.js · Express · WebSocket · PostgreSQL</sub>

<br />

## Study Notes & Practice

- **[study-deep-rl](https://github.com/Lucas-SJeong/study-deep-rl)** — UC Berkeley CS 285 Deep Reinforcement Learning study notes *(in progress)* · <sub>PyTorch · Python</sub>
- **[study-ml-dl-notes](https://github.com/Lucas-SJeong/study-ml-dl-notes)** — *Dive into Deep Learning (D2L)* chapter notes & notebooks · <sub>Python · Jupyter · TensorFlow</sub>
- **[study-leetcode-algorithms](https://github.com/Lucas-SJeong/study-leetcode-algorithms)** — Topic-indexed LeetCode algorithm & data structure solutions · <sub>Python</sub>

<br />

## Technical Stack

- **Languages:** Python · C · C++ · Bash / Shell
- **ML & Vision Frameworks:** PyTorch · TensorFlow / Keras · ONNX Runtime · Scikit-learn · OpenCV · Ultralytics (YOLOv8)
- **Robotics, Sim & Linux:** ROS 2 Jazzy · Gazebo Harmonic · Gymnasium · Ubuntu · Linux BSP · Device Drivers · CMake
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
