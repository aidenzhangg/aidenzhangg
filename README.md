
<p align="center">
  <img src="header.svg" alt="Aiden Zhang | Computer Engineering at the University of Waterloo" width="100%" />
</p>

<h3>Hi I'm Aiden</h3>

<p>I'm a first year Computer Engineering student at the University of Waterloo. I'm interested in building software, firmware, and hardware, from full-stack applications and AI/ML to computer vision, robotics, and embedded systems. </p>

<p>
  <a href="mailto:a522zhan@uwaterloo.ca">a522zhan@uwaterloo.ca</a>
  &nbsp;·&nbsp;
  <a href="https://aidenzhang.vercel.app">aidenzhang.vercel.app</a>
  &nbsp;·&nbsp;
  Seeking Summer 2027 co-op opportunities
</p>

---
## Engineering Design Teams

### Waterloo Aerial Robotics Group (WARG)
**Autonomy Subteam** · `Python` · `ROS 2` · `MAVROS` · `py_trees`

Developing autonomous drone software focused on flight safety, telemetry, and multi-drone coordination.

- **[Multi-Drone Deconfliction · PR #251](https://github.com/UWARG/autonomy-monorepo/pull/251)**  
  Detects when planned drone routes come within a minimum separation, using sweep-and-prune and exact segment-distance geometry.

- **[Behaviour Tree Telemetry · PR #180](https://github.com/UWARG/autonomy-monorepo/pull/180)**  
  Developed MAVLink STATUSTEXT reporting, reducing 29 behaviour-tree messages to one compact status update.

- **[Emergency ABORT System · PR #218](https://github.com/UWARG/autonomy-monorepo/pull/218)**  
  Implemented safety-prioritized mission interruption and emergency landing through MAVROS.

### University of Waterloo Formula Electric
**Firmware Subteam** · `C` · `C++` · `CAN` · `LIN`

- Designing BMU overheat protection for charging in C: 45°C cutoff, CAN watchdog, recovery for 3 fault conditions
- Writing C++ firmware and hardware test plans for the race car's BMU LIN interface and VCU analog sensor inputs
 
---

## Projects

### [Closed-Loop DC Motor Controller](https://github.com/aidenzhangg/pico-motor-pid)
`C` · `Raspberry Pi Pico 2` · `Pico SDK` · `PWM` · `GPIO Interrupts` · `PID Control` · `Logic Analyzer` · `Python` · `CMake` · `CI/CD`

Bare-metal C firmware that measures a motor's speed 1,000 times a second and adjusts its power to hold the speed you ask for. Load testing is in progress.

- Built bare-metal C firmware that holds a DC motor at a set speed with a 1 kHz PI loop, encoder interrupts and 20 kHz PWM
- Cut settling time at 120 RPM by **64%** (0.85 s to 0.31 s, no load) by tuning PI gains over 19 hardware runs
- Measured 1 kHz loop timing with a logic analyzer: **0.1 µs** jitter and **1.65 µs** execution time with the motor idle
- More pictures and test results on [my website](https://aidenzhang.vercel.app/#projects/closed-loop-dc-motor-controller)

### [Recall — AI Study Assistant](https://github.com/aidenzhangg/recall)
`Java` · `Spring Boot` · `React` · `TypeScript` · `PostgreSQL` · `pgvector` · `RAG` · `SQL` · `Supabase` · `MediaPipe`

An AI-powered Chrome extension that helps students learn through personalized practice and focus monitoring.

- Built a full-stack Chrome extension turning notes/PDFs into 4 question types; **128 tests** (92 Node, 36 JUnit)
- Developed hybrid RAG search with pgvector and cited sources, raising top-3 hits from **6 to 22 of 22** test questions
- Designed 3-level LLM hints with answer-leak checks and MediaPipe webcam tracking that detects 4 attention states

### [Food Recognition & Nutritional Analysis](https://github.com/aidenzhangg/computer-vision-food-health-checker)
`Python` · `PyTorch` · `YOLO11` · `OpenCV` · `NumPy` · `pandas` · `TensorFlow`

A real-time computer vision system that detects food items and provides nutritional information.

- Fine-tuned a YOLO11 model on 245 labelled images to detect 5 food types in live webcam video at **~27.5 FPS** over 900 processed frames with **98% mAP50**, replacing a TensorFlow CNN classifier with multi-item detection
- Ran a 5-month pilot with 6 users, including a visually impaired user who used text-to-speech to hear nutrition feedback

### [IMU Exercise Band](https://github.com/aidenzhangg/IMU-Exercise-Strap)
`C++` · `Arduino` · `I2C` · `ADC` · `UART` · `TypeScript` · `React` · `Web Serial`

A wearable band and web app that coach a full exercise session, built by a team of four for the University of Waterloo's CCCARE exercise program.

- Co-built a wearable rep tracker, making the React app that counts reps from data our Arduino firmware streams at **20 Hz**

---
