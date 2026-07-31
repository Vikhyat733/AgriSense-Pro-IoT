# 🌱 AgriSense Pro

## IoT-Based Smart Agriculture Monitoring and Automated Irrigation System Using ESP32

AgriSense Pro is an IoT-based smart agriculture project designed to automate irrigation and monitor environmental conditions in real time. The system utilizes an ESP32 microcontroller with multiple sensors to measure temperature, humidity, soil moisture, and light intensity. Based on the soil moisture level, the system automatically controls irrigation using a relay module.

This project was developed as the **Major Project** for the **Internet of Things (IoT) Internship** conducted by **TechNGlobal Private Limited**.

---

# 📖 Project Overview

Agriculture is one of the most important sectors where efficient water management plays a vital role. Traditional irrigation methods often result in excessive water consumption due to manual operation.

AgriSense Pro addresses this challenge by continuously monitoring environmental conditions and automatically controlling irrigation whenever the soil becomes dry. The project demonstrates how IoT and embedded systems can improve agricultural productivity while conserving water resources.

---

# 🚀 Features

- 🌡️ Temperature Monitoring using DHT22
- 💧 Humidity Monitoring
- 🌱 Soil Moisture Monitoring
- ☀️ Light Intensity Detection
- 🚰 Automatic Irrigation Control
- 💡 LED Status Indicators
- ⚡ Relay-Based Pump Control
- 📊 Real-Time Serial Dashboard
- ☁️ Cloud Integration Ready (ThingSpeak)
- 🖥️ ESP32-Based Embedded System
- 🔬 Fully Simulated using Wokwi

---

# 🛠 Hardware Components

- ESP32 DevKit
- DHT22 Temperature & Humidity Sensor
- Soil Moisture Sensor (Simulated using Potentiometer)
- Photoresistor (LDR)
- Relay Module
- Green LED
- Red LED
- 220Ω Resistors
- Jumper Wires

---

# 💻 Software Used

- Arduino IDE
- Wokwi Simulator
- GitHub
- ThingSpeak
- Microsoft Word
- Microsoft PowerPoint

---

# ⚙️ Working Principle

1. ESP32 continuously reads sensor values.
2. Temperature and humidity are measured using the DHT22 sensor.
3. Soil moisture is monitored using a simulated moisture sensor.
4. Light intensity is measured using the LDR sensor.
5. The ESP32 compares the soil moisture value with a predefined threshold.
6. If the soil is dry:
   - Relay turns ON
   - Water pump starts
   - Green LED turns ON
7. If the soil is sufficiently wet:
   - Relay turns OFF
   - Water pump stops
   - Red LED turns ON
8. Sensor readings are displayed on the Serial Monitor.

---

# 📂 Project Structure

```
AgriSense-Pro
│
├── Arduino_Code
│   └── AgriSensePro.ino
│
├── Circuit_Diagram
│
├── Documentation
│
├── Images
│
├── Report
│
├── README.md
│
└── LICENSE
```

---

# 📷 Project Screenshots

### Wokwi Circuit
(Add Circuit Screenshot Here)

### Serial Monitor Dashboard
(Add Dashboard Screenshot Here)

### Pump ON State
(Add Screenshot Here)

### Pump OFF State
(Add Screenshot Here)

### ThingSpeak Dashboard
(Add Screenshot Here)

---

# 📊 Simulation Results

The project was successfully tested in the Wokwi simulation environment.

The simulation verified:

- Accurate temperature measurement
- Humidity monitoring
- Soil moisture detection
- Light intensity monitoring
- Automatic irrigation
- Relay control
- LED status indication
- Stable continuous operation

---

# ☁️ Future Scope

- ThingSpeak Cloud Integration
- Mobile Application
- AI-Based Irrigation Prediction
- Solar Powered Smart Farming
- Weather API Integration
- Multiple Sensor Nodes
- GSM Alerts
- Remote Monitoring Dashboard

---

# 🎯 Applications

- Smart Agriculture
- Greenhouse Automation
- Precision Farming
- Research Laboratories
- Educational IoT Projects
- Water Resource Management

---

# ✅ Advantages

- Automatic Irrigation
- Water Conservation
- Low Power Consumption
- Low-Cost Design
- Modular Architecture
- Easy to Expand
- Real-Time Monitoring
- Simulation Ready

---

# ⚠️ Limitations

- Developed and tested in a simulation environment.
- Cloud integration is prepared but not demonstrated in Wokwi due to simulator networking limitations.
- Physical deployment requires real ESP32 hardware.

---

# 📚 References

1. ESP32 Documentation
2. Arduino Documentation
3. Wokwi Documentation
4. ThingSpeak Documentation
5. DHT22 Sensor Datasheet

---

# 👨‍💻 Author

**Vikhyat Mishra**

**B.Tech Computer Science Engineering (IoT & Blockchain)**

Babu Banarasi Das University, Lucknow

---

# 📜 License

This project is intended for educational and academic purposes as part of the IoT Internship conducted by TechNGlobal Private Limited.

---

⭐ If you found this project useful, consider giving this repository a **Star**.