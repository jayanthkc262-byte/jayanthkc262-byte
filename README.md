# Jayanth K C

**Hardware & Software Engineering** · Embedded systems, Python APIs and applied AI  
B.Tech in Electronics and Communication Engineering · JAIN (Deemed-to-be University) · Bengaluru · 2027

I write C++ firmware for ESP32 devices and build Python services that process sensor data and images. I’m looking for internships and graduate roles in **embedded systems, software engineering and test automation**.

[Email me](mailto:jayanthkc262@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jayanth-k--c/) · [Hardware](#embedded-hardware-and-iot) · [Software](#software-engineering-and-applied-ai) · [Internships](#internships)

<table>
<tr>
<td width="55%" align="center"><a href="https://github.com/jayanthkc262-byte/animal-tracking"><img src="https://github.com/jayanthkc262-byte/animal-tracking/blob/main/prototype.webp?raw=true" alt="ESP32 animal tracker prototype with solar panel, battery pack and connected modules" width="100%"></a></td>
<td width="45%" align="center"><a href="https://github.com/jayanthkc262-byte/ecosort"><img src="https://github.com/jayanthkc262-byte/ecosort/blob/main/reports/EcoSort-Studio.jpg?raw=true" alt="EcoSort Studio identifying a plastic bottle in a sample image" width="100%"></a></td>
</tr>
<tr>
<td align="center"><strong>Animal Tracking</strong><br><a href="https://github.com/jayanthkc262-byte/animal-tracking/blob/main/hardware/README.md">Hardware setup</a> · <a href="https://iot-animal-tracking.mauveminnow256.chatgpt.site/#demo">Simulate a crossing</a></td>
<td align="center"><strong>EcoSort</strong><br><a href="https://github.com/jayanthkc262-byte/ecosort/blob/main/app.py">FastAPI code</a> · <a href="https://ecosort-studio.prosperousolm128.chatgpt.site/">Classify a photo</a></td>
</tr>
</table>

## Embedded hardware and IoT

### [Animal Tracking and Geofencing](https://github.com/jayanthkc262-byte/animal-tracking) · Major project

I programmed an ESP32 to check GPS positions against a geofence and send alerts over ESP-NOW. A second board sounds the buzzer without internet access. I also built a Flask and SQLite dashboard to map recorded routes.

Our team measured **over 98% packet delivery** at line-of-sight distances up to **160 m**. The original prototype averaged **412 ms** from a simulated crossing to the buzzer.

[Prototype photo](https://github.com/jayanthkc262-byte/animal-tracking/blob/main/prototype.webp) · [Firmware](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/firmware) · [GPS parser tests](https://github.com/jayanthkc262-byte/animal-tracking/blob/main/test_parser.py)

### [Smart City Drainage Monitoring](https://github.com/jayanthkc262-byte/smart-drainage)

I wrote ESP32 code to flag abnormal water levels and flow, display readings on an LCD and send alerts over Wi-Fi. Our prototype also monitored gas sensor response, temperature and humidity. The DrainWatch map uses synthetic data for **180 simulated sites** across Karnataka.

[Sensor wiring](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/hardware/README.md) · [ESP32 firmware](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/hardware/DrainNode/DrainNode.ino) · [Explore the simulation](https://drainwatch-network.flatpike129.chatgpt.site/)

### Bench experiments

- [**BoltGuard AI**](https://github.com/jayanthkc262-byte/boltguard) · An Arduino UNO Q samples an FSR402 and counts SW-420 vibration transitions in [five-second windows](https://github.com/jayanthkc262-byte/boltguard/blob/main/BoltGuard_Calibration.ino). Classifying bolt looseness still requires labelled trials.
- [**RFID Asset Monitor**](https://github.com/jayanthkc262-byte/rfid-asset-monitor) · An ESP32 reads MFRC522 tags and displays scan status and clock time on an OLED. [Six C++ assertions](https://github.com/jayanthkc262-byte/rfid-asset-monitor/blob/main/test.cpp) check startup, indicator timing and timeout behaviour. Board tests are pending.

## Software engineering and applied AI

### [EcoSort](https://github.com/jayanthkc262-byte/ecosort) · Computer vision

I connected a React upload form to a FastAPI endpoint and tested the confidence threshold that sends uncertain predictions for human review. The upgraded six-class model correctly classified **460 of 505 TrashNet test images (91.09%)**. The public demo runs inference in the browser.

[Try a sample as a guest](https://ecosort-studio.prosperousolm128.chatgpt.site/) · [Model evaluation](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/MODEL.md) · [Test notes](https://github.com/jayanthkc262-byte/ecosort/blob/main/guide/QA.md)

### [PrognosAI](https://github.com/jayanthkc262-byte/prognosai) · Predictive maintenance

I worked with a teammate to scale NASA C-MAPSS sensor data and train a GRU to estimate remaining engine life. The dashboard replays **21 sensor channels** across **707 simulated turbofans**. A separate XGBoost model scores CSV uploads in the browser.

[Replay engine telemetry](https://prognosai-fleet.openoleander4.chatgpt.site/) · [Threshold and CSV tests](https://github.com/jayanthkc262-byte/prognosai/blob/main/test.cjs)

<details>
<summary><strong>Validation, limitations and research</strong></summary>

- **Animal Tracking** · The [parser tests](https://github.com/jayanthkc262-byte/animal-tracking/blob/main/test_parser.py) cover invalid data, missing GPS fixes, boundary status and battery readings. The public simulation uses fictional animals. The updated receiver requires hardware retesting. [Test suite](https://github.com/jayanthkc262-byte/animal-tracking/tree/main/tests)
- **Smart City Drainage Monitoring** · We submitted *Smart City Drainage Monitoring System with Blockage Detection* to NCISF 2026. [Engineering notes](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/TECHNICAL.md) · [Simulation data](https://github.com/jayanthkc262-byte/smart-drainage/blob/main/datasets/README.md)
- **EcoSort** · The earlier model classified 438 of the same 505 images correctly (86.73%). The benchmark measures material classification. Detecting multiple objects in a scene is evaluated separately.
- **PrognosAI** · The replay covers 104,897 operating cycles. All 22 tests passed in the local Python edition, including predictions, API responses, input validation and downloads.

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
