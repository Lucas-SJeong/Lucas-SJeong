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

- **Hierarchical World Model & RL:** Built a jointly co-trained **STORM v2 × TD-MPC2** stack (`HybridStormTDMPC2`) over a **60D POMDP** state (52D core + 8D Gemma VLM v2 semantic/outfit channels, lossless `52D → 60D` checkpoint upgrade) and 11D hybrid action space—combining a DreamerV3-stabilized causal transformer (32×32 discrete latents, FP32 two-hot `symlog` heads, left-aligned zero-padding mask, full-context parallel imagination with EMA 5–95% return scaling, V-trace off-policy replay grounding, and real-time KL surprise) with intent-conditioned **TD-MPC2 / Safe-MPPI** (SimNorm dynamics, causal next-state `s_{t+1}` safety cost head, EMA Q-scale, multi-window updates) and a **DIAYN-regularized 6-DOF expressive motion actor** (9 continuous organic emotions, `K = 4` styles).
- **Safe Sim-to-Real & Edge Bridge:** Built a deterministic **SafetyShield** (pure-RL default enforcing hard physical limits: tilt `>= 21°`, LiDAR `< 0.38 m`, STS3215 CAD clamps), shared-contract 2D / Gazebo Harmonic environments, `uint8` depth replay buffer, composite 8-persona evaluation, decoder-free static **ONNX Runtime** export for STORM, and a ROS 2 Jazzy policy bridge with Shadow Mode and RLPD logging ([rl_training/](https://github.com/Lucas-SJeong/rl-world-model-care-robot/tree/feat/care_rl-world-model/rl_training)).

<sub><b>Stack:</b> PyTorch · STORM v2 · TD-MPC2 · Safe-MPPI · ONNX / ONNX Runtime · ROS 2 Jazzy · Gazebo Harmonic<br /><b>Target Platform:</b> NVIDIA Jetson Orin Nano · TurtleBot3 Waffle Pi · STM32 Nucleo-F411RE · ESP32-S3 · RealSense D435</sub>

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
