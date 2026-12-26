# Hi, I'm Jayanth K C 👋

**Software engineering · Applied AI · Embedded systems**  
B.Tech in Electronics and Communication Engineering, Class of 2027  
JAIN (Deemed-to-be University) · Bengaluru, India

I build Python APIs, machine learning applications and ESP32 monitoring systems. In EcoSort, uncertain predictions go to a person for review. In our animal tracking project, a boundary crossing triggers a local alarm even when the internet is down.

**Open to internships and graduate roles** in software development, testing and embedded systems.

## Interactive projects

| Project | Try it in your browser |
| --- | --- |
| [**EcoSort**](https://github.com/jayanthkc262-byte/ecosort) | [Classify a waste image](https://ecosort-studio.prosperousolm128.chatgpt.site/) · Choose **Continue as guest** to try a sample. |
| [**PrognosAI**](https://github.com/jayanthkc262-byte/prognosai) | [Replay engine sensors](https://prognosai-fleet.openoleander4.chatgpt.site/) · Select an engine and track its estimated remaining life. |
| [**Animal Tracking and Geofencing**](https://github.com/jayanthkc262-byte/animal-tracking) | [Simulate a boundary crossing](https://iot-animal-tracking.mauveminnow256.chatgpt.site/#demo) · Follow the alert and return event. |
| [**Smart City Drainage Monitoring**](https://github.com/jayanthkc262-byte/smart-drainage) | [Explore the DrainWatch map](https://drainwatch-network.flatpike129.chatgpt.site/) · Inspect a simulated blockage and its sensor history. |

### EcoSort

EcoSort classifies six waste materials and flags uncertain predictions for human review. The browser runs inference on the device. The Python edition uses FastAPI and SQLite.

On the same 505 TrashNet test images, the upgraded model classified **460 correctly (91.09%)**, up from 438 (86.73%). This measures material classification. Locating multiple objects in a single photo remains a separate challenge.

[Model and evaluation](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/MODEL.md) · [Test notes](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/QA.md)

### PrognosAI

Our team used NASA C-MAPSS data to estimate how many operating cycles a turbofan engine has left. The dashboard replays **21 sensor channels across 707 simulated engines and 104,897 cycles**. It shows precomputed GRU estimates and runs a separate XGBoost model on uploaded CSV files.

All **22 tests** passed in the local Python edition, covering predictions, API responses, input validation and downloads. [Explore the browser edition](https://github.com/jayanthkc262-byte/prognosai)

### Animal Tracking and Geofencing · Major project

Our ESP32 transmitter checks GPS positions against a circular boundary. A second ESP32 receives alerts over ESP-NOW and sounds a buzzer without an internet connection. The system also supports optional SIM800C SMS alerts.

Our original team tests recorded **over 98% packet delivery** at line-of-sight distances up to **160 m** and a **412 ms** average delay from a simulated crossing to the buzzer. The public demo uses fictional animals. The updated receiver firmware still needs hardware retesting.

[Field firmware](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/firmware) · [Automated tests](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/tests)

### Smart City Drainage Monitoring · April 2026

Our ESP32 prototype measured water flow, clearance above the water, gas sensor response, temperature and humidity. The DrainWatch dashboard uses synthetic readings to simulate **180 sites across Karnataka** and lets visitors investigate blockage alerts.

[Engineering notes](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/TECHNICAL.md) · [Simulation data](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/datasets/README.md)

**Research submission** · *Smart City Drainage Monitoring System with Blockage Detection* was submitted to NCISF 2026.

## Embedded experiments

**[RFID Asset Monitor](https://github.com/jayanthkc262-byte/rfid-asset-monitor)** · An ESP32 reads MFRC522 tags and shows recent scan status and a real-time clock on an OLED. A green LED and buzzer pulse together every 300 ms. [Six host-side C++ assertions](https://github.com/jayanthkc262-byte/rfid-asset-monitor/blob/main/test.cpp) check startup, pulse timing and timeout behaviour. Board tests are pending.

**[BoltGuard AI](https://github.com/jayanthkc262-byte/boltguard)** · Can a change in clamping conditions produce a repeatable sensor signal? An Arduino UNO Q records average FSR402 readings and counts SW-420 vibration transitions in five-second windows. Looseness classification still requires calibration and labelled trials.

## Internships

**AeroSphere Nexus · Centre for Research and Innovation (CRCE)**  
Intern · June–July 2025

I surveyed airline and maintenance teams in India and the Gulf about aircraft inspection needs. I compared cameras, thermal imaging, LiDAR and AI-assisted defect detection for an inspection UAV concept.

**TRINITYM AI Analytics LLP**  
AI Analytics Intern · February–March 2025

I analysed more than 10,000 records in Python and designed prompts for three analytics workflows. I tested how changes in wording affected response quality.

## Technologies and tools

| Area | Tools and techniques |
| --- | --- |
| Software and data | Python, C/C++, JavaScript, SQL, FastAPI, Flask, React, SQLite, MySQL |
| Machine learning | NumPy, MobileNetV2/V3, ONNX Runtime, GRU, XGBoost, model evaluation |
| Embedded systems | ESP32, Arduino UNO Q, ESP-NOW, UART, SPI, I²C, GNSS, GSM, TCP/IP |
| Testing and development | Python unittest, C++ assertions, Postman, GitHub Actions, VS Code, Arduino IDE |

<details>
<summary><strong>Certificates, training and engineering activities</strong></summary>

#### Certificates

- Mastering Microcontroller and Embedded Driver Development — Udemy
- Embedded Systems Certification — Sanfoundry
- Telecom Network Evolution: 2G-to-6G Technologies, Architecture, and Key Concepts — LinkedIn Learning
- Introduction to Network Routing — LinkedIn Learning

#### Technical training

- Software Testing and Automation
- Industry-Driven FPGA Design Flow
- Microcontrollers and Embedded Systems
- Antenna Design and Electromagnetic Simulation
- Cadence Virtuoso and CST Studio Suite

Additional tools and coursework include Streamlit, Verilog HDL, MATLAB, Proteus, Linux, PySpark and cloud fundamentals across AWS, Azure and Google Cloud.

#### Anvesha · Government school project

I helped our team develop an automatic library book-picking machine.

</details>
