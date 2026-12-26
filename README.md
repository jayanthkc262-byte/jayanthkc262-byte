# Jayanth K C

**Software engineering · Applied AI · Embedded systems**  
B.Tech in Electronics and Communication Engineering · JAIN (Deemed-to-be University) · Bengaluru · 2027

I build and test Python APIs with FastAPI and Flask, and write C++ for the ESP32. My projects range from computer vision for waste sorting to a geofence alarm that works offline.

**Open to internships and graduate roles** in software development, testing and embedded systems.

## Selected projects

| Project & source code | What to try |
| --- | --- |
| [**EcoSort**](https://github.com/jayanthkc262-byte/ecosort) | [Classify a photo](https://ecosort-studio.prosperousolm128.chatgpt.site/) as a guest. The six-class model correctly classified **460 of 505** TrashNet test images (**91.09%**). |
| [**PrognosAI**](https://github.com/jayanthkc262-byte/prognosai) | [Replay engine telemetry](https://prognosai-fleet.openoleander4.chatgpt.site/) and watch the remaining life estimate change. Our team used **21 sensor channels** from **707 simulated turbofans**. |
| [**Animal Tracking and Geofencing**](https://github.com/jayanthkc262-byte/animal-tracking) | [Open Demo forest](https://iot-animal-tracking.mauveminnow256.chatgpt.site/#demo) and select **Cross fence**. Our original ESP32 prototype averaged **412 ms** from a simulated crossing to the buzzer. |
| [**Smart City Drainage Monitoring**](https://github.com/jayanthkc262-byte/smart-drainage) | [Open DrainWatch](https://drainwatch-network.flatpike129.chatgpt.site/) and choose **Map** to investigate blockage alerts across **180 simulated sites** in Karnataka. |

<details>
<summary><strong>Benchmarks, tests and hardware details</strong></summary>

- **EcoSort** improved from 438 to 460 correct classifications on the same 505 images. The score measures material classification. Finding multiple objects in a scene is a separate task. [Model evaluation](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/MODEL.md) · [Test notes](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/QA.md)
- **PrognosAI** replays GRU predictions across 104,897 NASA C-MAPSS operating cycles. A separate XGBoost model scores CSV uploads in the browser. All 22 tests passed in the local Python edition.
- **Animal Tracking** was our major project. Our team recorded over 98% packet delivery in line-of-sight tests at distances up to 160 m. The public demo uses fictional animals. The updated ESP-NOW receiver still needs hardware retesting. [Firmware](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/firmware) · [Tests](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/tests)
- **Smart City Drainage Monitoring** began as an ESP32 prototype measuring flow, clearance, gas sensor response, temperature and humidity. We submitted *Smart City Drainage Monitoring System with Blockage Detection* to NCISF 2026. [Engineering notes](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/TECHNICAL.md) · [Simulation data](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/datasets/README.md)

</details>

## Embedded experiments

- [**BoltGuard AI**](https://github.com/jayanthkc262-byte/boltguard) · An Arduino UNO Q compares relative force readings and vibration counts in five-second windows. Classifying bolt looseness still requires labelled trials.
- [**RFID Asset Monitor**](https://github.com/jayanthkc262-byte/rfid-asset-monitor) · An ESP32 shows recent scans and clock time on an OLED. [Six C++ assertions](https://github.com/jayanthkc262-byte/rfid-asset-monitor/blob/main/test.cpp) check LED and buzzer timing, startup and timeout behaviour. Board tests are pending.

## Internships

**AeroSphere Nexus · Centre for Research and Innovation (CRCE)** · Jun–Jul 2025  
I surveyed aircraft maintenance and airline teams in India and the Gulf and compared camera, thermal imaging, LiDAR and AI-assisted inspection options for a UAV concept.

**TRINITYM AI Analytics LLP · AI Analytics Intern** · Feb–Mar 2025  
I analysed more than **10,000 records** in Python and tested how prompt wording affected response quality across three analytics workflows.

<details>
<summary><strong>Technologies and tools</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Software and data | Python, C/C++, JavaScript, SQL, FastAPI, Flask, React, SQLite, MySQL |
| Machine learning | NumPy, MobileNetV2/V3, ONNX Runtime, GRU, XGBoost, model evaluation |
| Embedded systems | ESP32, Arduino UNO Q, ESP-NOW, UART, SPI, I²C, GNSS, GSM, TCP/IP |
| Testing and development | Python unittest, C++ assertions, Postman, GitHub Actions, VS Code, Arduino IDE |

</details>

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
