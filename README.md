<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Lucas Jeong — Computer Engineering @ HKU" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br />

I'm **Lucas Jeong**, a 3rd-year **Computer Engineering** undergraduate at **The University of Hong Kong (HKU)** *(currently on leave of absence)*. I work at the intersection of **Physical AI**, **On-Device AI**, **Reinforcement Learning**, and **Robotics** — combining deep learning models with **embedded Linux (BSP, device drivers, Ubuntu/Shell)** and edge hardware.

### Technical Stack

<table>
  <thead>
    <tr>
      <th align="left" width="260">Layer</th>
      <th align="left" width="640">Technologies &amp; Hardware</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Languages</b></td>
      <td><code>Python</code> · <code>C</code> · <code>C++</code> <sub>(Intermediate)</sub> · <code>Bash / Shell</code></td>
    </tr>
    <tr>
      <td><b>AI &amp; Vision</b></td>
      <td><code>PyTorch</code> · <code>TensorFlow</code> · <code>Keras</code> · <code>YOLOv8</code> · <code>OpenCV</code></td>
    </tr>
    <tr>
      <td><b>Boards &amp; Edge Silicon</b></td>
      <td><code>Jetson Orin Nano</code> · <code>Raspberry Pi 4</code> · <code>STM32 Nucleo</code> · <code>ESP32</code> · <code>Arduino UNO</code></td>
    </tr>
    <tr>
      <td><b>Linux &amp; Systems</b></td>
      <td><code>Ubuntu Linux</code> · <code>Linux BSP</code> · <code>Linux Device Drivers</code> · <code>CMake / Make</code> · <code>TCP/IP Sockets</code></td>
    </tr>
  </tbody>
</table>

### Selected Projects

<table>
  <thead>
    <tr>
      <th align="left" width="260">Repository</th>
      <th align="left" width="640">Overview, Boards &amp; Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/edge-ai-smart-factory"><b><code>edge-ai-smart-factory</code></b></a><br />
        <sub>Edge AI · Embedded IoT</sub>
      </td>
      <td valign="top">
        End-to-end smart factory vision quality inspection and automated sorting pipeline connecting distributed MCU/SBC nodes via a non-blocking C TCP broker, central FSM safety controller, and FastAPI Web SCADA dashboard.<br /><br />
        <b>Boards:</b> <code>Jetson Nano</code> · <code>Raspberry Pi 4</code> · <code>Dual STM32F411RE</code> · <code>ESP-01</code> · <code>HC-06</code><br />
        <b>Stack:</b> <code>C</code> · <code>Python</code> · <code>YOLOv8</code> · <code>OpenCV</code> · <code>FastAPI</code> · <code>STM32 HAL</code> · <code>TCP/IP</code> · <code>Bluetooth RFCOMM</code> · <code>SQL</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/stm32-smart-parking-system"><b><code>stm32-smart-parking-system</code></b></a><br />
        <sub>Embedded Systems · Multi-MCU</sub>
      </td>
      <td valign="top">
        Modular 3-board STM32 smart parking system with dual-barrier safety interlocks, optimal slot guidance, and I2S/PWM emergency intercom. Implemented HC-SR04 ultrasonic zone sensing and sequential polling logic to eliminate sensor crosstalk.<br /><br />
        <b>Boards:</b> <code>3× STM32F411RE Nucleo</code> · <code>HC-SR04</code> · <code>SSD1306 OLED / I2C LCD</code> · <code>INMP441</code> · <code>SG90 Servo</code><br />
        <b>Stack:</b> <code>C</code> · <code>CMake</code> · <code>STM32 HAL</code> · <code>UART (921.6 kbps)</code> · <code>DMA</code> · <code>I2C</code> · <code>I2S</code> · <code>ADC</code> · <code>PWM</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/dl-cnn-lstm-attention-stock"><b><code>dl-cnn-lstm-attention-stock</code></b></a><br />
        <sub>Deep Learning · Time Series</sub>
      </td>
      <td valign="top">
        Real-time NASDAQ Top 10 prediction dashboard powered by a hybrid <b>Conv1D → LSTM → Multi-Head Self-Attention</b> architecture trained on 60-day rolling windows of 82 technical indicators with live Yahoo Finance streaming.<br /><br />
        <b>Stack:</b> <code>Python</code> · <code>Jupyter</code> · <code>TensorFlow / Keras</code> · <code>Conv1D</code> · <code>LSTM</code> · <code>Multi-Head Attention</code> · <code>Scikit-learn</code>
      </td>
    </tr>
  </tbody>
</table>

### Study Notes &amp; Practice

<table>
  <thead>
    <tr>
      <th align="left" width="260">Repository</th>
      <th align="left" width="640">Focus &amp; Tools</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/study-on-device-ai"><b><code>study-on-device-ai</code></b></a><br />
        <sub>On-Device AI · Active</sub>
      </td>
      <td valign="top">
        Hands-on experiments and engineering notes on edge inference optimization, model compression, and deploying neural networks onto resource-constrained devices.<br /><br />
        <b>Target:</b> <code>Jetson Orin Nano</code> · <code>Raspberry Pi 4</code> · <code>Python</code> · <code>C++</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/study-ml-dl-notes"><b><code>study-ml-dl-notes</code></b></a><br />
        <sub>ML / DL Fundamentals</sub>
      </td>
      <td valign="top">
        Chapter-by-chapter study notes and executable notebooks following <i>Dive into Deep Learning (D2L)</i> — covering tensor manipulation, preprocessing, linear algebra, calculus, autograd, and probability.<br /><br />
        <b>Stack:</b> <code>Python</code> · <code>Jupyter Notebook</code> · <code>TensorFlow</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <a href="https://github.com/Lucas-SJeong/study-leetcode-algorithms"><b><code>study-leetcode-algorithms</code></b></a><br />
        <sub>Algorithms &amp; Data Structures</sub>
      </td>
      <td valign="top">
        Topic-indexed LeetCode problem-solving archive spanning arrays, binary trees/BSTs, linked lists, binary search, two pointers, greedy algorithms, dynamic programming, and bit manipulation.<br /><br />
        <b>Languages:</b> <code>Python</code> · <code>C++</code>
      </td>
    </tr>
  </tbody>
</table>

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
