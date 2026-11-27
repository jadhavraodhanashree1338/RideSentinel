# 🚗 RideSentinel

### Intelligent Vehicle Monitoring & Security Platform

**Your Vehicle. Always Under Watch.**

An IoT-powered smart vehicle monitoring platform integrating GPS tracking, battery intelligence, cloud connectivity, geofencing, trip analytics and remote immobilization capabilities.

## 📌 About the Project

**RideSentinel** is a Cloud-Based Smart Vehicle Tracking System developed as a final-year Diploma Computer Engineering capstone project.

The project aims to provide an intelligent vehicle monitoring and security solution by combining embedded systems, GPS technology, cellular communication, battery monitoring, CAN bus communication and cloud-based data visualization.

The platform is designed to help users monitor vehicle location, analyze battery health, visualize trip information, configure geographical boundaries and access vehicle security features through a centralized web dashboard.

## 🎯 Project Objectives

- Develop a real-time GPS-based vehicle tracking system.
- Monitor battery parameters through a Battery Management System (BMS).
- Enable cloud-based vehicle telemetry monitoring.
- Implement geofencing and location-based alerts.
- Provide trip analytics and historical monitoring.
- Develop a secure remote immobilization interface.
- Create a responsive and user-friendly web dashboard.

## ✨ Key Features

| Feature | Description |
|---|---|
| GPS Tracking | Monitor vehicle location and coordinates |
| Battery Monitoring | Track pack voltage and individual cell voltages |
| Battery Intelligence | Monitor SOC, SOH, temperature and power |
| Cloud Connectivity | Transfer telemetry through cellular communication and MQTT |
| Geofencing | Configure geographical boundaries and monitor events |
| Trip Analytics | Visualize distance, speed and trip information |
| Vehicle Security | Provide a controlled remote immobilization interface |
| Web Dashboard | Centralized vehicle monitoring and visualization |

*Feature implementation and hardware verification are ongoing. Only tested functionality will be identified as operational.*

## 🏗️ System Architecture

The proposed system follows this architecture:

**Vehicle Hardware → ESP32 Controller → Cellular Network → MQTT / Blynk Cloud → Secure Backend API → RideSentinel Web Dashboard**

## 🔩 Hardware Components

- ESP32 Microcontroller
- NEO-6M GPS Module
- Cellular Communication Module
- TJA1050 CAN Transceiver
- INA219 Current and Voltage Sensor
- SSD1306 OLED Display
- Battery Monitoring Circuitry
- Supporting electronic components

*Final component specifications are subject to verification against the assembled hardware.*

## 💻 Software & Technologies

**Embedded Systems**
- ESP32
- C/C++ Firmware
- GPS communication
- UART and I2C
- CAN Bus Communication

**Cloud & Communication**
- Blynk Cloud
- MQTT
- Cellular Communication

**Web Application**
- React
- TypeScript
- Tailwind CSS
- Interactive Charts
- Leaflet Maps

**Development Tools**
- Visual Studio Code
- Git and GitHub

## 📊 Battery Monitoring Parameters

The firmware is designed to publish the following telemetry:

| Parameter | Blynk Datastream |
|---|---|
| Battery Pack Voltage | V0 |
| Cell 1 Voltage | V1 |
| Cell 2 Voltage | V2 |
| Cell 3 Voltage | V3 |
| Cell 4 Voltage | V4 |
| Battery Temperature | V5 |
| State of Charge (SOC) | V6 |
| Balancing Voltage | V7 |
| Cellular Signal Strength | V8 |
| State of Health (SOH) | V10 |
| Load Current | V11 |
| Load Power | V12 |
| GPS Latitude | V13 |
| GPS Longitude | V14 |
| Google Maps Location Link | V15 |

**Security Note:** Device authentication credentials, IMEI and SIM identification details are excluded from public documentation.

## 👩‍💻 Project Team

Developed by:

1. **Dhanashree Jadhavrao**
2. **Neha Kale**
3. **Vaishnavi Khedkar**
4. **Purva Ahire**
5. **Karan Parhad**

**Project Guide:** Prof. Ms. Bhalerao N.V.

**Department:** Computer Engineering

**Institute:** JSPM's Bhivrabai Sawant Polytechnic, Wagholi, Pune, Maharashtra, India.

**Academic Year:** 2026–2027

## 🚀 Project Development Status

RideSentinel is currently under development.

The project includes hardware development, embedded firmware, cloud communication and web dashboard development.

The development process focuses on integrating the existing hardware with a secure and interactive web monitoring platform, followed by testing and validation of implemented features.

## 🔮 Future Scope

- Advanced vehicle health analytics.
- Predictive battery maintenance.
- Improved route optimization.
- Mobile application integration.
- Advanced security notifications.
- Historical telemetry analysis.

## 🔐 Security

Credentials, private API keys, Blynk authentication tokens, MQTT passwords and sensitive device identifiers must never be committed to this repository.

Remote immobilization must incorporate appropriate authentication and parked-state safety interlocks before real vehicle operation.

## 📄 License

No open-source license has been assigned yet. All rights are reserved by the project team unless otherwise specified.

---

**RideSentinel – Your Vehicle. Always Under Watch.**
