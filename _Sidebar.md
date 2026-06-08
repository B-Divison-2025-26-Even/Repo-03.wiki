# 4.1 Establishing Functions – Gesture Control Car

| Team | Functions from User Perspective | Functions from Designer Perspective |
|------|--------------------------------|-------------------------------------|
| 1    | Control the car using hand gestures | Capture hand gesture input using camera module (ESP32-CAM) |
| 2    | Move the car in required directions (forward, backward, left, right, rotate) | Process gesture data using ESP32 microcontroller |
| 3    | Smooth and real-time response to commands | Convert processed signals into motor control signals |
| 4    | Wireless operation without physical contact | Send control signals via Wi-Fi communication |
| 5    | Portable and easy-to-use system | Power management using power bank and voltage regulation |# 4.3 Morphological Chart – Gesture Control Car

| Serial No. | Sub Functions              | Means 1                          | Means 2                          | Means 3                          | Means 4 |
|------------|---------------------------|----------------------------------|----------------------------------|----------------------------------|----------|
| 1          | Gesture Detection        | Accelerometer                   | Flex Sensor                     | Camera (ESP32-CAM)              | IMU Sensor |
| 2          | Processing Unit          | Arduino Uno                    | ESP32                           | Raspberry Pi                    | PIC Microcontroller |
| 3          | Wireless Communication   | Bluetooth (HC-05)             | Wi-Fi (ESP8266)                 | Wi-Fi (ESP32)                  | RF Module (NRF24L01) |
| 4          | Motor Control Interface  | L298N Motor Driver            | L293D Motor Driver             | Relay Module                   | MOSFET Driver |
| 5          | Power Supply             | Li-ion Battery               | Li-Po Battery                  | Power Bank                    | DC Adapter |
| 6          | User Feedback / Signal   | LED Indicator                | Buzzer                        | Display (LCD/OLED)            | Vibration Motor |

---

# 4.4 Generated Concepts

| Sub Functions            | Concept 1                         | Concept 2                         | Concept 3                      | Concept 4                      |
|--------------------------|----------------------------------|----------------------------------|--------------------------------|--------------------------------|
| Gesture Detection        | Accelerometer                   | Camera (ESP32-CAM)              | Flex Sensor                   | IMU Sensor                    |
| Processing Unit          | Arduino Uno                    | ESP32                           | Raspberry Pi                 | ESP32                         |
| Wireless Communication   | Bluetooth (HC-05)             | Wi-Fi (ESP8266)                | Wi-Fi (ESP32)               | RF Module (NRF24L01)         |
| Motor Control Interface  | L298N Motor Driver            | L293D Motor Driver             | L298N Motor Driver          | MOSFET Driver                |
| Power Supply             | Li-ion Battery               | Power Bank                    | Li-Po Battery               | Li-ion Battery               |
| User Feedback / Signal   | LED Indicator                | Buzzer                        | LED Indicator               | LCD Display                 |

---

## Selected Final Concept (Recommended)
- Gesture Detection: ESP32-CAM (Camera-based detection)
- Processing Unit: ESP32
- Communication: Wi-Fi (ESP32)
- Motor Driver: L298N Motor Driver
- Power Supply: Power Bank / Li-ion Battery
- Feedback System: LED Indicator

---

## Conclusion
The final selected concept for the Gesture Control Car uses ESP32-CAM for gesture detection, ESP32 for processing, Wi-Fi communication for wireless control, and L298N motor driver for controlling DC motors. The system is powered using a portable power source and provides real-time response with LED indication for operation status.