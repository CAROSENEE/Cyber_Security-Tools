# CyberLab Tool Map

## Source and scope

This map summarizes **CYBER_SECURITY-TOOLS.pdf**, a six-page catalog of 60 technical tools. The catalog groups its entries into three domains with 20 tools each: cybersecurity and cryptography, AI and computer vision, and IoT and smart systems. The descriptions below condense the PDF's stated purpose for each tool; they do not indicate whether a tool is installed or integrated in this project.

## A. Cryptography, Network Security, and Cybersecurity (01-20)

| # | Tool | Category | Purpose in the source |
|---:|---|---|---|
| 01 | Wireshark | Network security | Capture and inspect network packets and protocols in real time. |
| 02 | Nmap | Network security | Discover networks and hosts, scan ports, and audit vulnerabilities. |
| 03 | Metasploit Framework | Penetration testing | Develop, test, and run exploit code against targets. |
| 04 | Burp Suite | Web application security | Scan web applications and intercept HTTP/HTTPS traffic through a proxy. |
| 05 | John the Ripper | Password security | Perform offline password cracking and hash analysis. |
| 06 | Hashcat | Password security | Recover passwords from hashes using GPU acceleration. |
| 07 | Snort | Network security | Detect network intrusions and log packets. |
| 08 | Suricata | Network security | Provide IDS, IPS, and network security monitoring. |
| 09 | OpenSSL | Cryptography | Provide SSL/TLS and cryptographic utilities. |
| 10 | VeraCrypt | Data security | Encrypt disks and volumes to protect stored data. |
| 11 | GnuPG (GPG) | Cryptography | Encrypt and sign email and files using OpenPGP. |
| 12 | Nessus | Vulnerability management | Scan network assets and systems for vulnerabilities. |
| 13 | Aircrack-ng | Wireless security | Audit Wi-Fi networks, retrieve keys, and inject packets. |
| 14 | Autopsy | Digital forensics | Provide a graphical forensic investigation interface for The Sleuth Kit. |
| 15 | Volatility | Digital forensics | Analyze memory dumps for forensics and incident response. |
| 16 | Ghidra | Reverse engineering | Analyze binaries with a software reverse-engineering framework. |
| 17 | IDA Pro | Reverse engineering | Disassemble and decompile software for malware analysis and binary research. |
| 18 | Hydra | Network security | Test online authentication across multiple protocols. |
| 19 | OWASP ZAP | Web security | Scan web applications for security issues. |
| 20 | Splunk | SIEM and incident response | Analyze logs through a security information and event management platform. |

## B. Artificial Intelligence and Computer Vision (21-40)

| # | Tool | Category | Purpose in the source |
|---:|---|---|---|
| 21 | OpenCV | Computer vision | Process images and build real-time computer vision applications. |
| 22 | TensorFlow | Artificial intelligence | Build and train machine learning and deep learning models. |
| 23 | PyTorch | Artificial intelligence | Develop deep learning models, including research work. |
| 24 | MediaPipe | Computer vision | Build cross-platform multimodal machine learning pipelines. |
| 25 | YOLO (You Only Look Once) | Computer vision | Detect objects in images and video in real time. |
| 26 | Roboflow | Computer vision | Create, label, and prepare datasets and train vision models. |
| 27 | Scikit-learn | Machine learning | Apply classical machine learning algorithms and data-mining methods in Python. |
| 28 | Keras | Deep learning | Define neural networks through a high-level API on TensorFlow. |
| 29 | Hugging Face Transformers | AI, NLP, and vision | Use pretrained transformer models for language and vision tasks. |
| 30 | OpenVINO | AI and edge computing | Optimize and deploy AI inference on hardware. |
| 31 | Dlib | Computer vision | Use machine learning algorithms, including face-recognition capabilities. |
| 32 | Detectron2 | Computer vision | Detect objects and segment images. |
| 33 | Albumentations | Computer vision | Augment images for deep learning workflows. |
| 34 | Label Studio | AI data preparation | Label image, text, audio, and video data. |
| 35 | MLflow | MLOps | Track and manage the machine learning lifecycle. |
| 36 | Weights & Biases (W&B) | MLOps | Track, visualize, and optimize machine learning experiments. |
| 37 | DeepFace | Computer vision | Provide facial recognition and facial-attribute analysis. |
| 38 | PaddlePaddle | Deep learning | Run parallel deep learning workloads on an industrial platform. |
| 39 | ONNX (Open Neural Network Exchange) | AI deployment | Represent machine learning models in a format shared across tools. |
| 40 | CUDA Toolkit | AI hardware acceleration | Accelerate parallel computing and AI workloads on NVIDIA GPUs. |

## C. Internet of Things and Smart Systems (41-60)

| # | Tool | Category | Purpose in the source |
|---:|---|---|---|
| 41 | Arduino IDE | Embedded systems | Write and flash code to microcontrollers. |
| 42 | ESP-IDF | Embedded systems | Develop firmware for Espressif chips, including ESP32 and ESP8266. |
| 43 | PlatformIO | Embedded systems | Develop software for embedded and IoT devices. |
| 44 | Home Assistant | IoT automation | Automate smart-home devices with local control and privacy in mind. |
| 45 | Node-RED | IoT middleware | Connect hardware devices and APIs using flow-based programming. |
| 46 | Eclipse Mosquitto | IoT communication | Broker MQTT messages for connected devices. |
| 47 | ThingsBoard | IoT data platform | Manage devices, collect data, and visualize IoT telemetry. |
| 48 | AWS IoT Core | Cloud IoT platform | Connect devices securely with cloud applications. |
| 49 | Azure IoT Hub | Cloud IoT platform | Support managed, two-way messaging between devices and cloud services. |
| 50 | Blynk | IoT prototyping | Build mobile interfaces for controlling hardware. |
| 51 | ChirpStack | IoT networking | Operate LoRaWAN network services for long-range IoT deployments. |
| 52 | Tasmota | Embedded firmware | Replace or extend firmware on ESP8266/ESP32-based smart devices. |
| 53 | ESPHome | Embedded firmware | Configure and control ESP8266/ESP32 boards with YAML. |
| 54 | Wireshark (Zigbee/Z-Wave) | IoT security | Inspect wireless IoT protocol traffic with relevant Wireshark support. |
| 55 | KillerBee | IoT security | Sniff, assess, and test Zigbee wireless networks. |
| 56 | Firmadyne | IoT security | Emulate and analyze Linux-based IoT firmware. |
| 57 | Binwalk | Embedded security | Extract and inspect files embedded in firmware images. |
| 58 | MQTT Explorer | IoT debugging | Inspect MQTT topics through a structured client interface. |
| 59 | openHAB | IoT integration | Connect home automation devices across different protocols. |
| 60 | ThingSpeak | IoT analytics | Aggregate and visualize live IoT data streams. |

## Notes

- The PDF contains 60 numbered entries across the three sections above.
- Wireshark appears twice in the source: #01 for general packet and protocol analysis, and #54 for Zigbee/Z-Wave traffic inspection.
- This map records the PDF's catalog and purpose descriptions; it is not a project implementation inventory.
