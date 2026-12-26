# Jayanth K C

**Hardware & Software Engineering** · Embedded systems, Python APIs and applied AI  
B.Tech in Electronics and Communication Engineering · JAIN (Deemed-to-be University) · Bengaluru · Class of 2027

I connect sensors to microcontrollers, write C++ firmware and build Python APIs that turn readings into alerts. My software projects use computer vision to sort waste and sensor data to estimate engine life.

[Embedded hardware & IoT](#embedded-hardware-and-iot) · [Software engineering & applied AI](#software-engineering-and-applied-ai) · [Internships](#internships)

**Open to internships and graduate roles in embedded systems and software engineering.**

## Embedded hardware and IoT

### [Animal Tracking and Geofencing](https://github.com/jayanthkc262-byte/animal-tracking) · Major project

Our team built a two-board ESP32 system. The transmitter checks GPS coordinates against a geofence and sends an ESP-NOW packet to a receiver with an LCD and buzzer. The alarm works offline. The original prototype averaged **412 ms** from a simulated boundary crossing to the buzzer.

[Hardware setup](https://github.com/jayanthkc262-byte/animal-tracking/blob/main/hardware/README.md) · [Firmware](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/firmware) · [Simulate a crossing](https://iot-animal-tracking.mauveminnow256.chatgpt.site/#demo)

### [Smart City Drainage Monitoring](https://github.com/jayanthkc262-byte/smart-drainage)

Our ESP32 prototype measured water flow and the distance from an ultrasonic sensor to the water surface. It also tracked gas sensor readings, temperature and humidity. An LCD displayed the readings locally and Wi-Fi carried alerts to the app. The DrainWatch demo uses **180 simulated sites** across Karnataka.

[Sensor wiring](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/hardware/README.md) · [ESP32 firmware](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/hardware/DrainNode/DrainNode.ino) · [Explore the drainage simulation](https://drainwatch-network.flatpike129.chatgpt.site/)

- [**BoltGuard AI**](https://github.com/jayanthkc262-byte/boltguard) · An Arduino UNO Q samples an FSR402 force sensor and counts SW-420 vibration transitions over five-second windows. Bolt loosening classification still requires labelled trials.
- [**RFID Asset Monitor**](https://github.com/jayanthkc262-byte/rfid-asset-monitor) · An ESP32 reads MFRC522 tags and displays scan status and clock time on an OLED. [Six C++ assertions](https://github.com/jayanthkc262-byte/rfid-asset-monitor/blob/main/test.cpp) check startup, LED and buzzer timing, and timeout behaviour. Board tests are pending.

## Software engineering and applied AI

| Project & source code | Engineering work | Demo |
| --- | --- | --- |
| [**EcoSort**](https://github.com/jayanthkc262-byte/ecosort) | A six-class waste classifier flags uncertain predictions for review. It correctly classified **460 of 505** TrashNet test images (**91.09%**). The Python edition uses FastAPI and SQLite. | [Classify a photo](https://ecosort-studio.prosperousolm128.chatgpt.site/) |
| [**PrognosAI**](https://github.com/jayanthkc262-byte/prognosai) | Our team used **21 sensor channels** from **707 simulated turbofans** to estimate remaining useful life. The dashboard replays GRU predictions and runs XGBoost on uploaded CSV files. | [Replay engine telemetry](https://prognosai-fleet.openoleander4.chatgpt.site/) |

<details>
<summary><strong>Test results, benchmarks and research</strong></summary>

- **Animal Tracking** · Our original team tests recorded over 98% packet delivery at line-of-sight distances up to 160 m. The updated receiver needs hardware retesting. The simulation uses fictional animals. [Automated tests](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/tests)
- **Smart City Drainage Monitoring** · We submitted *Smart City Drainage Monitoring System with Blockage Detection* to NCISF 2026. [Engineering notes](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/TECHNICAL.md) · [Simulation data](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/datasets/README.md)
- **EcoSort** · Accuracy rose from 86.73% to 91.09% on the same 505 test images. The benchmark measures material classification. Locating multiple objects in a photo is evaluated separately. [Model evaluation](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/MODEL.md) · [Test notes](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/QA.md)
- **PrognosAI** · The NASA C-MAPSS replay covers 104,897 operating cycles. All 22 tests passed in the local Python edition, covering predictions, API responses, input validation and downloads.

</details>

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
