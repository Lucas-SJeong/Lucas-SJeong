<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-final-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-final-light.svg" />
  <img alt="Lucas Jeong — Reinforcement Learning, Physical AI, On-Device AI, Robotics" src="./assets/hero-final-dark.svg" width="880" height="180" />
</picture>

<br />

3rd-year Computer Engineering undergraduate at **The University of Hong Kong (HKU)** *(on leave of absence)*. I focus on **Reinforcement Learning, Physical AI, and On-Device AI**—designing neural policies and vision models and deploying them across **embedded Linux (BSP, device drivers) and edge hardware**.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/rl-dqn-crypto-trading">rl-dqn-crypto-trading</a></b><br />
      <sub><i>Reinforcement Learning · Deep Q-Network</i></sub><br /><br />
      n-step TD Deep Q-Network (n = 3) with target network sync, experience replay, inventory-masked ε-greedy exploration, and Softmax confidence gating (LRC/USDT → BTC/USDT), plus a 4-axis hyperparameter ablation study.<br /><br />
      <b>RL Methods:</b> n-Step TD · Target Network · Replay Buffer · Softmax Gating<br />
      <b>Stack:</b> Python · TensorFlow / Keras · Scikit-learn · TA-Lib · CCXT
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/edge-ai-smart-factory">edge-ai-smart-factory</a></b><br />
      <sub><i>Physical AI &amp; Edge Computer Vision</i></sub><br /><br />
      End-to-end smart factory vision inspection and automated sorting pipeline combining real-time YOLOv8 edge inference with a non-blocking C TCP broker, central FSM safety controller, FastAPI SCADA, and dual MCU nodes.<br /><br />
      <b>AI &amp; Stack:</b> YOLOv8 · OpenCV · Python · C · FastAPI · STM32 HAL · TCP/IP<br />
      <b>Boards:</b> Jetson Nano · Raspberry Pi 4 · Dual STM32F411RE · ESP-01 · HC-06
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock">dl-cnn-lstm-attention-stock</a></b><br />
      <sub><i>Deep Learning · Time Series</i></sub><br /><br />
      Real-time NASDAQ Top 10 prediction dashboard powered by a hybrid Conv1D → LSTM → Multi-Head Self-Attention network trained on 60-day rolling windows of 82 technical indicators with live Yahoo Finance streaming.<br /><br />
      <b>Stack:</b> Python · TensorFlow / Keras · Conv1D · LSTM · Multi-Head Attention · Scikit-learn · Jupyter
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Lucas-SJeong/stm32-smart-parking-system">stm32-smart-parking-system</a></b><br />
      <sub><i>Embedded Systems &amp; Multi-MCU</i></sub><br /><br />
      Modular 3-board STM32 parking management system with dual-barrier safety interlocks, optimal slot guidance, and I2S/PWM voice intercom; implemented HC-SR04 ultrasonic zone sensing with crosstalk-free sequential polling.<br /><br />
      <b>Boards:</b> 3× STM32F411RE Nucleo · HC-SR04 · SSD1306 / I2C LCD · INMP441 · SG90<br />
      <b>Stack:</b> C · CMake · STM32 HAL · UART (921.6 kbps) · DMA · I2C · I2S · ADC · PWM
    </td>
  </tr>
</table>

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
