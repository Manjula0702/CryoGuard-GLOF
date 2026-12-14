# CryoGuard: Autonomous Edge-AI and LoRa-Based Early Warning System for Glacial Lake Outburst Floods (GLOFs)

## Problem Statement

Glacial Lake Outburst Floods (GLOFs) are sudden floods that occur when water stored in glacial lakes is released due to the failure or overflow of natural barriers such as ice or moraine dams. These events pose serious threats to people, infrastructure, roads and ecosystems in downstream mountainous regions. Many glacial lakes are located in remote and high-altitude areas where continuous monitoring, reliable communication and timely warning systems are difficult to establish. Conventional monitoring methods may not provide continuous real-time observations or sufficiently early warnings. Therefore, an intelligent, low-power and reliable monitoring system is needed to identify abnormal environmental changes and support early risk assessment.

## Description

CryoGuard is an IoT and Edge-AI-based early warning system designed to monitor environmental conditions associated with Glacial Lake Outburst Floods. The proposed system uses an ESP32-based sensor unit to collect water-level, rainfall and temperature readings from a simulated or monitored lake environment. A lightweight Edge-AI model analyses the collected readings to identify unusual patterns and estimate changing risk levels. LoRa communication is used to transmit sensor data and warning messages from the remote monitoring unit to a gateway, reducing dependence on continuous internet connectivity. The system is designed to combine sensor observations with available weather and satellite data to improve risk assessment. A web-based dashboard displays sensor readings, risk status and alerts, while LED indicators and a buzzer provide local warnings. CryoGuard aims to support continuous environmental monitoring and faster awareness of potential GLOF-related hazards.

## Key Features

- **Real-Time Environmental Monitoring:** Collects water-level, rainfall and temperature readings through an ESP32-based sensor unit.
- **Edge-AI-Based Risk Assessment:** Uses lightweight machine learning techniques to analyse sensor readings and identify abnormal environmental patterns.
- **LoRa-Based Communication:** Transmits monitoring data and warning messages over long-range, low-power wireless communication.
- **Dynamic Risk Classification:** Displays configurable LOW, MEDIUM, HIGH and CRITICAL risk categories based on analysed data.
- **Weather and Satellite Data Integration:** Designed to incorporate external environmental observations for improved risk assessment.
- **Early Warning Mechanism:** Uses LED indicators and a buzzer to provide alerts when configured risk conditions are detected.
- **Web-Based Monitoring Dashboard:** Displays sensor readings, risk levels, historical observations and warning information.
- **Remote Monitoring Support:** Connects the sensor node to a gateway for data collection and dashboard updates when network connectivity is available.

## Technologies Used

- **Programming Languages:** Python, C/C++ and JavaScript
- **Microcontroller:** ESP32
- **Machine Learning:** Scikit-learn (Random Forest, Isolation Forest)
- **IoT Communication:** LoRa
- **Frontend:** React.js
- **Backend:** Python, FastAPI
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Chart.js
- **External Data Sources:** Weather APIs and satellite-based environmental datasets

## Tools Used

- Visual Studio Code
- Arduino IDE
- Git and GitHub
- Postman (API testing)
- Figma (UI design)
- Google Colab / Jupyter Notebook (machine learning development)
- Circuit simulation and design tools

## Team Members

| Name | Roll Number | Role |
|---|---|---|
| Manjula K | 7376241CS265 | Team Lead & Backend Development |
| Muthu Bhavani J | 7376241CS285 | Frontend Development |
| Sheik Aslam S M | 7376242IT297 | Database Management & API Integration |
| Navinitha S | 7376252IT257 | UI/UX Design & Documentation |
| Nivasan A | 7376242IT239 | AI/ML Model Development |
| Tharanish Y | 7376252AD360 | Testing, Validation & Integration |

## How to Run

**Project Status:** Under Development

1. Clone the repository:

   ```bash
   git clone https://github.com/Manjula0702/CryoGuard-GLOF.git
   ```

2. Navigate to the project directory:

   ```bash
   cd CryoGuard-GLOF
   ```

3. Installation instructions for the backend, frontend and AI/ML modules will be added as development progresses.

4. ESP32 sensor connections and LoRa communication configuration instructions will be provided along with the hardware implementation.

5. Detailed dependency installation, configuration and execution steps will be updated after the initial development and integration.

**Note:** This project is currently under development. Complete setup instructions and execution commands will be provided as the software and hardware components are implemented.
