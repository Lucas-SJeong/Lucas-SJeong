<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-rl-loop-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-rl-loop-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/hero-rl-loop-dark.svg" width="880" height="196" />
</picture>

<br />

Year 3 Computer Engineering undergraduate at **HKU** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—building world models, RL policies, and vision pipelines deployed across **embedded Linux (BSP, drivers) and edge hardware**.

## Featured Projects

### [Mobi — World Model & RL Embodied Care Robot](https://github.com/Lucas-SJeong/rl-world-model-care-robot)
> <samp>Reinforcement Learning · World Models · Physical AI</samp> &nbsp;·&nbsp; <b>World Model &amp; RL Lead</b>

Emotion-expressive care robot powered by **learned latent dynamics** rather than static scripts—autonomously reasoning over human familiarity, spatial context, and acoustic hazards.

- **World Model & Policy:** Implemented a **STORM** causal transformer world model (32×32 discrete latents, H = 15 imagination actor-critic, real-time KL surprise) paired with **TD-MPC2 + Safe-MPPI** continuous control over a 52D POMDP state and 11D hybrid action space.
- **Safe Sim-to-Real:** Built a deterministic **5-tier SafetyShield**, shared-contract 2D / Gazebo Harmonic environments, and static **ONNX / TensorRT** deployment bridged to ROS 2 Jazzy ([rl_training/](https://github.com/Lucas-SJeong/rl-world-model-care-robot/tree/feat/care_rl-world-model/rl_training)).

<sub><b>Stack:</b> PyTorch · STORM · TD-MPC2 · Safe-MPPI · ONNX / TensorRT · ROS 2 Jazzy · Gazebo Harmonic<br /><b>Hardware:</b> NVIDIA Jetson Orin Nano · TurtleBot3 Waffle Pi · STM32 Nucleo-F411RE · ESP32-S3 · RealSense D435</sub>

<br />

### [n-Step Deep Q-Network (TDQN) for Algorithmic Trading](https://github.com/Lucas-SJeong/rl-dqn-crypto-trading)
> <samp>Reinforcement Learning · Value-Based RL · Quantitative Finance</samp>

Modular **n-step Temporal-Difference DQN (n = 3)** trained on historical LRC/USDT bars and evaluated out-of-sample on BTC/USDT over a 12D market-and-inventory MDP with sparse realized log-return rewards.

- **RL Architecture:** Combines episodic target network sync, uniform experience replay, **inventory-masked ε-greedy** exploration, and **Softmax confidence gating** at execution to filter noisy trading signals.
- **Empirical Ablation Study:** Systematic 4-axis sensitivity sweeps across **learning rate (α), replay batch size, Softmax threshold, and epsilon decay** with isolated checkpoints and ablation plots.

<sub><b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · TA-Lib · CCXT · Matplotlib</sub>

<br />

#### Other Projects

- **[edge-ai-smart-factory](https://github.com/Lucas-SJeong/edge-ai-smart-factory)** · Physical AI & Edge CV · <sub>YOLOv8 · C · Jetson Nano · Raspberry Pi 4 · STM32</sub>
- **[dl-cnn-lstm-attention-stock](https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock)** · Deep Learning Time Series · <sub>Conv1D · LSTM · Attention · TensorFlow</sub>
- **[stm32-smart-parking-system](https://github.com/Lucas-SJeong/stm32-smart-parking-system)** · Embedded Multi-MCU · <sub>3× STM32F411RE · C · STM32 HAL · UART · DMA</sub>
- **[fullstack-onoff-platform](https://github.com/Lucas-SJeong/fullstack-onoff-platform)** · Full-Stack Social & Career App · <sub>React · TypeScript · Node.js · WebSocket · PostgreSQL · Capacitor</sub>

<br />

## Study Notes & Practice

- **[study-deep-rl](https://github.com/Lucas-SJeong/study-deep-rl)** — UC Berkeley CS 285 Deep Reinforcement Learning notes & practice · <sub>PyTorch · Python · Gymnasium</sub>
- **[study-ml-dl-notes](https://github.com/Lucas-SJeong/study-ml-dl-notes)** — *Dive into Deep Learning (D2L)* chapter notes & notebooks · <sub>Python · Jupyter · TensorFlow</sub>
- **[study-leetcode-algorithms](https://github.com/Lucas-SJeong/study-leetcode-algorithms)** — Topic-indexed LeetCode algorithm & data structure solutions · <sub>Python · C++</sub>

<br />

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
