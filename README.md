# ❤️ Real-time Health Monitor

Heart rate and SpO2 monitoring
using ESP32, MAX30102 sensor
and 2.8" TFT display!

## 🛠️ Components
- ESP32 Dev Board
- MAX30102 Pulse Oximeter
- 2.8" ILI9341 TFT Display
- Jumper wires

## ⚡ Circuit Connections
| Component    | Pin | ESP32  |
|-------------|-----|--------|
| MAX30102 SDA| SDA | GPIO32 |
| MAX30102 SCL| SCL | GPIO33 |
| TFT CS      | CS  | GPIO15 |
| TFT DC      | DC  | GPIO2  |

## 🔧 Features
- Real-time BPM monitoring
- SpO2 blood oxygen tracking
- Color coded health status
- BPM history graph
- Animated heartbeat ❤️
- Finger detection alert
- Health warnings

## 🎨 Color Coding
- BPM 60-100 → Green (Normal)
- BPM < 60   → Blue (Low)
- BPM > 100  → Red (High)
- SpO2 > 95% → Green (Normal)
- SpO2 < 90% → Red (Critical)

## 📱 Libraries Used
- Adafruit ILI9341
- Adafruit GFX
- SparkFun MAX3010x
