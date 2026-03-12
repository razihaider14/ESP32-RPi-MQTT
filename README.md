# ESP32-RPi-MQTT

A complete IoT system where an ESP32 publishes sensor data and receives 
commands over a TLS encrypted MQTT connection to a Raspberry Pi running 
Mosquitto and Node-RED.

## System Overview
```
ESP32  ──TLS MQTT──►  Raspberry Pi (Mosquitto)  ──►  Node-RED Dashboard
  ▲                                                          │
  └──────────────── LED Commands ───────────────────────────┘
```

## Repository Structure
```
ESP32-RPi-MQTT/
├── ESP32/
│   └── ESP32.ino        # ESP32 firmware
└── NodeRed/
    └── flows.json       # Node-RED dashboard flows
```

## Hardware Used
- ESP32
- Raspberry Pi (Mosquitto broker + Node-RED)
- LED + Resistor
- Wires

## ESP32 Libraries
```cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <ArduinoOTA.h>
```

## Features
- **Broker:** Mosquitto on Raspberry Pi
- **Port:** 8883
- **Encryption:** TLS
- **Security:** Username/Password + CA Certificate
- **Retained Messages:** Yes
- **Non-Blocking:** Yes
- **Message Format:** JSON
- **LWT:** Yes
- **Heartbeat:** Every 5 seconds
- **Sensor Publishing:** Every 1 second
- **OTA Updates:** Yes

## MQTT Topics
| Topic | Direction | Purpose |
|---|---|---|
| `home/esp32/cmd` | ESP32 subscribes | Receive LED commands from dashboard |
| `home/esp32/state` | ESP32 publishes | Report LED state |
| `home/esp32/sensor` | ESP32 publishes | Temperature and humidity data |
| `home/esp32/status` | ESP32 publishes | ONLINE/OFFLINE status |
| `home/esp32/heartbeat` | ESP32 publishes | Uptime and WiFi signal strength |

## Node-RED Dashboard
The dashboard runs on the Raspberry Pi and has three sections:

**Controls** — ON/OFF buttons to control the ESP32 LED remotely, with 
a live status indicator showing current LED state.

**Gauges** — Real time temperature (0–50°C) and humidity (0–100%) 
gauges with color zones.

**Charts** — Live scrolling line charts for temperature and humidity 
showing the last 20 seconds of data.

## Setup

### Mosquitto (Raspberry Pi)
- TLS enabled on port 8883
- CA certificate: `rpi_ca.crt`
- Username/password authentication required

### ESP32
Replace before uploading:
```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
const char* mqtt_server = "YOUR_RPI_IP";
```
Also replace `ca_cert` with the CA certificate generated for your 
own Mosquitto broker, and update MQTT credentials in `client.connect()`.

### Node-RED
Import `flows.json` via Node-RED menu → Import. Update the MQTT 
broker node with your Raspberry Pi's IP and TLS certificate path.

## Note
Sensor data in `ESP32.ino` is randomly generated for testing. Replace 
`taskSensor()` with real sensor readings when connecting actual hardware.