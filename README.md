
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
 
---

## Projects

### [Closed-Loop DC Motor Controller](https://github.com/aidenzhangg/pico-motor-pid)
`C` · `Raspberry Pi Pico 2` · `Pico SDK` · `PWM` · `Python` · `CMake`

Bare-metal C firmware that measures a motor's speed 1,000 times a second and adjusts its power to hold the speed you ask for. Load testing is in progress.

- Built a 1 kHz PI speed controller with encoder interrupts and a 20 kHz PWM output
- Tuned gains over 19 hardware runs, cutting settling time at 120 RPM from **0.85 s to 0.31 s** with no load
- Measured the loop with a logic analyzer: **1.65 µs** execution time and about **0.1 µs** jitter with the motor idle
- More pictures and test results on [my website](https://aidenzhang.vercel.app/#projects/closed-loop-dc-motor-controller)

### [Recall — AI Study Assistant](https://github.com/aidenzhangg/recall) 
`React` · `TypeScript` · `Java` · `Spring Boot` · `Supabase` 

An AI-powered Chrome extension that helps students learn through personalized practice and focus monitoring.

- Built a full-stack Chrome extension turning notes/PDFs into 4 question types; 96 tests (60 Node, 36 JUnit), used by 7 users
- Orchestrated text and vision LLMs with note retrieval, 3-level hints, answer-leak checks, and a 200-request daily user cap
- Estimated study focus by classifying 4 attention states from 478 MediaPipe landmarks with head pose and blink patterns



### [Food Recognition & Nutritional Analysis](https://github.com/aidenzhangg/computer-vision-food-health-checker)
`Python` · `PyTorch` · `YOLO11` · `OpenCV`

Built a real-time computer vision system that detects food items and provides nutritional information.

- Achieved **98% mAP50** on 245 labeled images at approximately **27.5 FPS**.
- Integrated multi-object detection and text-to-speech accessibility features.

### [IMU Exercise Band](https://github.com/aidenzhangg/IMU-Exercise-Strap)
`C++` · `Arduino Uno R4` · `I2C` · `React` · `TypeScript` · `Web Serial API`

A wearable band and web app that coach a full exercise session, built by a team of four for the University of Waterloo's CCCARE exercise program.

- Streams joint angle and heart rate to the browser at **20 Hz** from an accelerometer and a MAX30102 pulse sensor
- Counts a rep at 85% of a calibrated range and flags the short ones
- Compares heart rate with a target zone to coach warm-up and cardio

---
