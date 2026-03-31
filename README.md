# SAPDRS - Smart Accident Prevention, Detection, and Reporting System


## 📋 Overview

**SAPDRS** is an intelligent IoT-based system designed to enhance vehicular safety through real-time accident detection, prevention, and emergency reporting. The system integrates multiple sensors with cloud connectivity to provide rapid response capabilities during critical driving situations.

### Key Capabilities
- **Real-time Accident Detection** using accelerometer and gyroscope sensors
- **Instant Emergency Alerts** with precise GPS coordinates
- **Environmental Monitoring** including driver condition assessment
- **Automated Notification System** to emergency contacts
- **Live Location Tracking** for emergency response optimization
- **Wireless Updates** via Over-the-Air (OTA) firmware updates

---

## 🎯 Features

### Core Functionality
✅ **Collision Detection** - Advanced MPU6050 accelerometer/gyroscope monitoring
✅ **GPS Tracking** - Real-time location acquisition and transmission
✅ **GSM Communication** - SMS/call alerts to emergency contacts
✅ **Driver Monitoring** - PIR and alcohol sensor integration
✅ **Live Display** - 128x64 OLED interface for real-time system status
✅ **WiFi Connectivity** - Cloud integration and remote management
✅ **OTA Updates** - Secure firmware updates without physical access
✅ **Multi-tasking** - FreeRTOS-based concurrent operations

---

## 🔧 Hardware Components

### Microcontroller
- **ESP32** - Dual-core processor with WiFi/Bluetooth
  - Operating Frequency: 240 MHz
  - RAM: 520 KB SRAM
  - Flash: 4 MB

### Sensors
| Component | Model | Purpose | Interface |
|-----------|-------|---------|-----------|
| Accelerometer/Gyroscope | MPU6050 | Collision detection | I2C |
| GPS Module | Neo-6M/Neo-7M | Location tracking | UART |
| GSM Module | SIM800L/SIM900 | Emergency communication | UART |
| PIR Sensor | (Passive Infrared) | Driver presence detection | Analog/Digital |
| Alcohol Sensor | MQ-3/MQ-9 | Driver condition monitoring | Analog |

### Peripherals
- **OLED Display** - SH1106 128x64, I2C interface
- **Motor Drivers** - L298N for vehicle control systems
- **Power Management** - 12V input with voltage regulation

### Pin Configuration
```
Motor Control
- EN1: GPIO25  | EN2: GPIO2
- IN1: GPIO32  | IN3: GPIO26
- IN2: GPIO33  | IN4: GPIO27

Sensor Inputs
- Analog Input (AL): GPIO34

Communication
- GPS: UART2 (TX: GPIO17, RX: GPIO16) @ 9600 baud
- GSM: UART1 (TX: GPIO10, RX: GPIO9)
- I2C: GPIO21 (SDA), GPIO22 (SCL)
- SPI: GPIO5, GPIO18, GPIO19, GPIO23
```

---

## 💻 Software Requirements

### Development Environment
- **Arduino IDE 2.0+** or **PlatformIO**
- **ESP32 Board Package** v2.0.0 or later
- **Python 3.8+** (for build tools)

### Required Libraries
```
- WiFi.h (Built-in)
- ArduinoOTA.h (OTA Updates)
- U8g2lib.h (OLED Display Control)
- Adafruit_MPU6050.h (Accelerometer/Gyroscope)
- Adafruit_Sensor.h (Sensor Abstraction Layer)
- TinyGPS++.h (GPS Data Parsing)
- HardwareSerial.h (Serial Communication)
- FreeRTOS (Multi-tasking)
- SPI.h & Wire.h (Communication Protocols)
```

### Network Requirements
- **WiFi** - Stable 2.4GHz connection
- **Cellular** - Active SIM card with data/SMS capability
- **GPS** - Clear line-of-sight for satellite acquisition

---

## 🚀 Installation & Setup

### 1. Hardware Assembly
1. Connect ESP32 to MPU6050 via I2C (GPIO21-SDA, GPIO22-SCL)
2. Connect GPS module to UART2 (GPIO16-RX, GPIO17-TX)
3. Connect GSM module to UART1 (GPIO9-RX, GPIO10-TX)
4. Connect OLED display via I2C
5. Connect sensor inputs to designated analog/digital GPIO pins
6. Connect motor drivers to specified GPIO pins
7. Apply 12V power supply

### 2. Software Configuration
```cpp
// File: SAPDRS_Complete_code.ino
// Update WiFi credentials
const char* ssid = "YOUR_SSID";
const char* password = "YOUR_PASSWORD";

// Configure emergency contact numbers
const char* emergencyNumber = "+1-XXX-XXX-XXXX";

// Adjust acceleration thresholds (in m/s²)
const float COLLISION_THRESHOLD = 15.0;
```

### 3. Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/kunaldas-kd/SAPDRS.git
   cd SAPDRS
   ```

2. Open Arduino IDE and install required libraries via Library Manager

3. Select board: **Tools → Board → ESP32 → ESP32 Dev Module**

4. Configure upload settings:
   - Baud Rate: 115200
   - Flash Frequency: 80 MHz
   - Flash Mode: DIO

5. Upload firmware:
   ```
   Click Upload → Code is flashed to ESP32
   ```

---

## 📖 How It Works

### System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        ESP32 Core                       │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐     │
│  │  Sensor    │  │  Processing│  │  Communication │     │
│  │  Collection│  │  & Analysis│  │  & Reporting   │     │
│  └────────────┘  └────────────┘  └────────────────┘     │
└─────────────────────────────────────────────────────────┘
         ↓              ↓                  ↓
    ┌─────────┐   ┌──────────┐     ┌─────────────┐
    │ MPU6050 │   │ Algorithm│     │ WiFi/GSM    │
    │ GPS     │   │ Detection│     │ Cloud/SMS   │
    │ Sensors │   │          │     │ Emergency   │
    └─────────┘   └──────────┘     └─────────────┘
```

### Detection Algorithm
1. **Continuous Sensor Monitoring** - Real-time data acquisition from MPU6050 at 100+ Hz
2. **Acceleration Analysis** - Calculate magnitude of acceleration vectors
3. **Threshold Comparison** - Compare against calibrated collision threshold
4. **Confirmation Logic** - 2-3 consecutive high readings trigger alert
5. **Data Collection** - Capture GPS coordinates and timestamp
6. **Emergency Alert** - Send SMS/notification with location to configured contacts
7. **Cloud Logging** - Historical data storage for analysis

### Operational Flow
```
Startup → Initialize Sensors → Connect WiFi → GPS Lock
                                       ↓
Monitor Acceleration Continuously ← Loop
                  ↓
          Collision Detected?
           ↙              ↘
         No              Yes
          ↓               ↓
      Continue      Get GPS Coordinates
                           ↓
                      Send Emergency Alert
                           ↓
                      Log Data & Notify
```

---

## 📱 Usage Guide

### Basic Operation
1. **Power On** - System initializes and displays logo on OLED
2. **WiFi Connection** - Connects to configured SSID automatically
3. **GPS Acquisition** - Waits for satellite lock (status shown on display)
4. **Active Monitoring** - Continuous acceleration monitoring begins
5. **Alert Trigger** - On collision detection, system activates emergency protocol

### Display Information
- Connection Status (WiFi/GPS)
- Real-time Acceleration Values
- Vehicle Speed (from GPS)
- System Health Indicators
- Alert Status

### OTA Updates
```cpp
// OTA update triggered via Arduino IDE
// Tools → Port → Upload using Programmer
// Network upload is also available via OTA library
```

---

## 📊 Performance Specifications

| Parameter | Value |
|-----------|-------|
| **Collision Detection Latency** | <100ms |
| **GPS Accuracy** | ±2-5 meters |
| **Data Transmission Rate** | 100+ samples/sec |
| **Power Consumption** | 0.5-2A @ 12V |
| **Operating Temperature** | -10°C to +60°C |
| **OLED Refresh Rate** | 10 Hz |

---

## 🔐 Security Considerations

⚠️ **Important Security Notes**
- ✋ Never commit WiFi credentials to public repositories
- ✋ Use environment variables or secure key management
- ✋ Enable HTTPS for cloud communications
- ✋ Implement authentication for emergency contact verification
- ✋ Regularly update firmware for security patches
- ✋ Use firewall rules to restrict GSM module access

---

## 📁 Project Structure

```
SAPDRS/
├── README.md                          # Project documentation
├── SAPDRS_Complete_code/
│   └── SAPDRS_Complete_code.ino       # Main firmware code
├── IMAGES/                            # Hardware setup photographs
│   └── [Hardware assembly images]
└── LICENSE                            # MIT License
```

---

## 🐛 Troubleshooting

### Common Issues

**GPS Not Locking**
- Check GPS antenna connection and positioning
- Verify UART2 connections
- Ensure clear sky visibility
- Restart system

**WiFi Connection Fails**
- Verify SSID and password accuracy
- Check WiFi signal strength
- Review Serial Monitor for error messages
- Reset WiFi credentials

**False Collision Detection**
- Increase COLLISION_THRESHOLD value
- Ensure ESP32 is secure and not vibrating
- Verify sensor calibration
- Review acceleration logs

**GSM Module Not Responding**
- Check UART1 connections
- Verify SIM card activation and balance
- Test with AT commands via Serial Monitor
- Ensure proper power supply

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit changes with clear messages (`git commit -am 'Add feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Submit a Pull Request with detailed description

---

## 📝 License

This project is licensed under the **MIT License** - see the LICENSE file for details.

---

## 👥 Authors & Contributors

- **Kunal Das** - Project Lead & Development
- Contributors welcome - See CONTRIBUTING.md for guidelines

---

## 📞 Support & Contact

For questions, bug reports, or feature requests:
- 📧 Email: [contact@example.com]
- 🐛 GitHub Issues: [Project Issues Page]
- 💬 Discussions: [GitHub Discussions]

---

## 📚 References & Resources

- [ESP32 Official Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/)
- [Arduino Reference](https://www.arduino.cc/reference/en/)
- [MPU6050 Datasheet](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
- [TinyGPS++ Library](https://github.com/mikalhart/TinyGPSPlus)
- [U8g2 Display Driver](https://github.com/olikraus/u8g2)

---

## ⚡ Future Enhancements

- [ ] Machine Learning-based accident detection
- [ ] Mobile app for real-time tracking
- [ ] Cloud dashboard for fleet management
- [ ] Multi-vehicle coordination features
- [ ] Advanced driver behavior analytics
- [ ] Integration with insurance platforms

---

**Last Updated:** March 31, 2026  
**Version:** 1.0.0

---

*This project is dedicated to improving road safety through smart technology and saving lives through faster emergency response.*
