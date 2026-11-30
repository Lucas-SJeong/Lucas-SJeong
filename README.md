<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/profile-hero-dark.svg" width="880" height="156" />
</picture>

<br />

3rd-year Computer Engineering undergraduate at **The University of Hong Kong (HKU)** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—designing neural policies and vision models and deploying them across **embedded Linux (BSP, device drivers) and edge hardware**.

## Projects

#### [rl-dqn-crypto-trading](https://github.com/Lucas-SJeong/rl-dqn-crypto-trading) — *Reinforcement Learning · Deep Q-Network*
Implemented an n-step TD Deep Q-Network (`n = 3`) with a target network, experience replay, inventory-conditioned action masking, and Softmax confidence gating for cryptocurrency asset trading (`LRC/USDT` → `BTC/USDT`), paired with a hyperparameter ablation study across learning rate, replay batch size, ε-decay, and decision threshold.
- **RL Methods:** n-Step TD Q-Learning · Target Network · Experience Replay · Masked ε-Greedy · Softmax Gating
- **Stack:** Python · TensorFlow / Keras · NumPy · Pandas · Scikit-learn · TA-Lib · CCXT

#### [edge-ai-smart-factory](https://github.com/Lucas-SJeong/edge-ai-smart-factory) — *Physical AI & Edge Computer Vision*
End-to-end smart factory vision quality inspection and automated sorting pipeline combining real-time YOLOv8 edge inference with a non-blocking C TCP broker, central FSM safety controller, FastAPI Web SCADA dashboard, and dual MCU actuator/HMI nodes.
- **AI & Stack:** YOLOv8 · OpenCV · Python · C · FastAPI · STM32 HAL · TCP/IP · Bluetooth RFCOMM · SQL
- **Boards:** NVIDIA Jetson Nano · Raspberry Pi 4 · Dual STM32F411RE Nucleo · ESP-01 · HC-06

#### [dl-cnn-lstm-attention-stock](https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock) — *Deep Learning · Time Series*
Real-time NASDAQ Top 10 prediction dashboard powered by a hybrid Conv1D → LSTM → Multi-Head Self-Attention network trained on 60-day rolling windows of 82 technical indicators with live Yahoo Finance streaming.
- **Stack:** Python · TensorFlow / Keras · Conv1D · LSTM · Multi-Head Attention · Scikit-learn · Jupyter Notebook

#### [stm32-smart-parking-system](https://github.com/Lucas-SJeong/stm32-smart-parking-system) — *Embedded Systems & Multi-MCU*
Modular 3-board STM32 parking management system featuring dual-barrier safety interlocks, optimal slot guidance, and an I2S/PWM voice intercom. Implemented HC-SR04 ultrasonic zone sensing and sequential polling to eliminate sensor crosstalk.
- **Boards:** 3× STM32F411RE Nucleo · HC-SR04 · SSD1306 OLED / I2C LCD · INMP441 · SG90 Servo
- **Stack:** C · CMake · STM32 HAL · UART (921.6 kbps) · DMA · I2C · I2S · ADC · PWM

## Study Notes & Practice

- **[study-on-device-ai](https://github.com/Lucas-SJeong/study-on-device-ai)** *(Active)* — Practice code and engineering notes on edge inference optimization, model compression, and on-device deployment · *Jetson Orin Nano, Raspberry Pi 4, Python, C++*
- **[study-ml-dl-notes](https://github.com/Lucas-SJeong/study-ml-dl-notes)** — Chapter-by-chapter study notes and executable notebooks following *Dive into Deep Learning (D2L)* (tensors, preprocessing, linear algebra, calculus, autograd, probability) · *Python, Jupyter Notebook, TensorFlow*
- **[study-leetcode-algorithms](https://github.com/Lucas-SJeong/study-leetcode-algorithms)** — Topic-indexed LeetCode algorithm and data structure solutions covering arrays, trees/BSTs, linked lists, binary search, greedy, dynamic programming, and bit manipulation · *Python, C++*

## Technical Stack

- **AI & Reinforcement Learning:** PyTorch · TensorFlow / Keras · Deep RL (DQN, n-Step TD) · YOLOv8 · OpenCV
- **Languages:** Python · C · C++ *(Intermediate)* · Bash / Shell
- **Hardware & Boards:** NVIDIA Jetson Orin Nano · Raspberry Pi 4 · STM32 Nucleo · ESP32 · Arduino UNO
- **Linux & Systems:** Ubuntu Linux · Linux BSP · Linux Device Drivers · CMake / Make · TCP/IP Sockets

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
