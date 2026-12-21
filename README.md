# Energiesystemmodell Lausitz

An interactive, distributed control system for modeling and operating an energy system in the Lausitz region. The system enables real-time control of relays, sensors, motors, and actuators across multiple ESP32 microcontrollers through a Flask-based web interface.

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Features](#features)
- [Hardware Components](#hardware-components)
- [Software Stack](#software-stack)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [API Overview](#api-overview)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Project Overview

The Energiesystemmodell Lausitz is a physical scale model of an energy system designed for educational and demonstration purposes. It simulates multiple energy sources and components — including a coal power plant, gas plant, electrolyzer, wind turbine, and model railway — all of which can be controlled and monitored in real time via a web-based dashboard.

The system consists of:
- **Multiple ESP32 client devices** that directly control relays, read sensors, and drive actuators
- **One ESP32 Host device** that acts as a central wireless gateway, receiving commands from the web server and forwarding them to the appropriate client via ESP-NOW
- **A Flask web server** (running on a Raspberry Pi or laptop) that exposes a REST API and serves the web UI

Users interact with the system through two frontend interfaces:
- A **landing page** with thematic system cards, scenario buttons, and live sensor values
- A **technical dashboard** for direct relay control, RS232 communication, and device diagnostics

---

## System Architecture

```
Browser (landing, dashboard, fluesse, systemsteuerung)
   │ HTTP
Flask server (Raspberry Pi / laptop), app.py + routes/
   │ HTTP over the Host's WiFi AP
ESP Host (access point + ESP-NOW gateway)
   │ ESP-NOW
   ├── ESP1  8 relays, 1x NTC, RS232 (MFC)
   ├── ESP2  4 relays, 1x NTC
   ├── ESP3  5 outputs, 2x NTC, train motor
   ├── ESP4  8 relay channels, 5x 4-20 mA sensors, flow meter input
   └── ESP5  8x WS2812B LED strips
```

### Communication Flow

1. The **Flask server** receives HTTP requests from the browser.
2. It forwards commands to the **ESP Host** via HTTP (the Host runs a WebServer over its WiFi AP).
3. The **ESP Host** relays commands to the appropriate **ESP client** using **ESP-NOW** (a connectionless, peer-to-peer protocol that does not require a full TCP/IP stack).
4. Client ESPs send back **status messages** (heartbeats every 2 seconds + immediate ACKs on relay changes) to the Host via ESP-NOW broadcast.
5. The Host caches device states and serves them to the Flask server on demand.

### Why ESP-NOW?

ESP-NOW allows direct peer-to-peer communication between ESP32 devices without requiring a traditional WiFi connection on the client side. This reduces latency, eliminates the need for TCP/IP stack management on clients, and makes the system more robust against network instability.

---

## Features

- **Real-time relay control** — Toggle individual relays on any client ESP via the web UI
- **Scenario execution** — Execute multi-step action sequences (with delays) defined in `scenarios.json`
- **Sensor monitoring** — Live readings from 4–20 mA current-loop sensors calibrated to bar/cm values
- **Temperature monitoring** — NTC thermistor readings from ESP1, ESP2 and ESP3
- **Flow measurement** — Pulse-counting flow meter input on ESP4 (currently not working, K-factor uncalibrated)
- **Motor PWM control** — Variable-speed and direction control of a DC motor on ESP3
- **Wind control** — Wind output on ESP3; wind turbine LED and motor on ESP4
- **RS232 communication** — Send raw serial commands to an MFC (Mass Flow Controller) via ESP1
- **LED flow visualization** — Physical LED strips on ESP5 dynamically mirror website energy flows
- **ACK-based relay confirmation** — The Host waits up to 1500 ms for a relay state acknowledgment from the client before confirming success
- **Device online/offline tracking** — Automatic offline detection after 10 seconds without heartbeat
- **Four pages** — Landing page, technical dashboard, energy flow view and system control
- **Simulator** — Develop without hardware using a local ESP Host simulator
- **Selective polling** — Frontend only polls devices that have previously been seen online, reducing unnecessary requests

---

## Hardware Components

### ESP32 Devices

| Device   | Role | Outputs | Special Functions |
|----------|------|---------|-------------------|
| ESP Host | Central gateway | — | WiFi AP, HTTP server, ESP-NOW hub |
| ESP1     | Gas plant | 8 relays | NTC, RS232 (MFC) |
| ESP2     | Coal plant | 4 relays | NTC |
| ESP3     | Lake / wind / train | 4 relays + wind output | 2x NTC, train motor (L298N) |
| ESP4     | Electrolyzer | 8 channels | 5x 4–20 mA sensors, flow meter, pump (PWM) |
| ESP5     | LED controller | — | 8x WS2812B strips |

### Relays

- **ESP1:** Ventil-1, Ventil-2, Heizstab, Zünder, Gasventil, Kühler, MFC, Unbelegt
- **ESP2:** Kühler-Kohle, Ventil Turbine, Ventil-Kohle, Heizstab-Kohle
- **ESP3:** Pumpe 1, Pumpe 2, Ventil 1, Ventil 2, Wind (firmware labels the first four "Relais 2–5")
- **ESP4:** Elektrolyseur, Außen, Mitte, Innen (firmware names; the web app calls indices 1–3 Tank füllen, Tank leeren, Durchschalten), Lüfter, Elektrolyseur-Pumpe, Windrad-LED, Windrad-Motor

### Sensors & Actuators

| Component | Device | Pins | Notes |
|-----------|--------|------|-------|
| NTC thermistors | ESP1, ESP2 | GPIO34 | β=3950, R₀=10kΩ, 10kΩ divider |
| NTC thermistors | ESP3 | GPIO34, GPIO35 | Same values |
| 4–20 mA sensors | ESP4 | GPIO36, 39, 34, 35, 32 | 165Ω shunt; 0–2 pressure (bar), 3–4 ultrasonic distance (cm) |
| Flow meter | ESP4 | GPIO17 (interrupt) | FALLING edge; currently not working |
| Electrolyzer pump | ESP4 | ENB=26, IN1=14, IN2=25 | L298N, fixed duty (2.5 V of 12 V), 20 kHz |
| Train motor | ESP3 | ENA=32, IN1=25, IN2=26 | L298N, 1 kHz PWM |
| Wind output | ESP3 | GPIO27 | Digital, active high |
| RS232 / MFC | ESP1 | RX=16, TX=17 | 38400 baud |
| LED strips 0–7 | ESP5 | GPIO23, 22, 21, 19, 18, 5, 4, 16 | WS2812B; strip 6 (coal) currently not working |

---

## Software Stack

### Backend
- **Python 3** with **Flask 3.0**
- **Requests 2.33** for HTTP communication with the ESP Host
- Blueprint-based modular routing (`routes/relays.py`, `routes/scenarios.py`, `routes/leds.py`, `routes/esp3.py`, `routes/debug.py`)

### Frontend
- Vanilla **HTML5 / CSS3 / JavaScript** (no framework dependencies)
- Four pages: `landing.html`, `dashboard.html`, `fluesse.html`, `systemsteuerung.html`
- Polling-based state updates (landing page: every 5 seconds)
- Google Fonts (Inter)

### ESP Firmware
- **Arduino framework** for ESP32 (Arduino IDE / PlatformIO)
- Libraries: `WiFi.h`, `esp_now.h`, `WebServer.h`, `esp_mac.h`, `FastLED` (ESP5)

### Communication Protocols

| Layer              | Protocol       | Used Between                        |
|--------------------|----------------|-------------------------------------|
| Browser → Flask    | HTTP REST      | Browser and Flask server            |
| Flask → ESP Host   | HTTP (port 80) | Flask server and ESP Host WiFi AP   |
| ESP Host → Clients | ESP-NOW        | ESP Host and ESP1–5 (peer-to-peer)  |
| ESP1 ↔ MFC         | RS232 / UART2  | ESP1 and Mass Flow Controller       |

---

## Installation & Setup

### Prerequisites

- Python 3.9+
- Arduino IDE (2.x recommended) or PlatformIO with ESP32 board support
- ESP32 Arduino core 3.x (the sketches use `ledcAttach`) and the FastLED library
- ESP32 boards flashed with the appropriate firmware

### 1. Flash the ESP Firmware

#### Step 1 — Flash client ESPs first

Flash each client ESP (`ESP_1` to `ESP_5`) with its corresponding `.ino` sketch. After flashing, open the Serial Monitor at **115200 baud** and note the MAC address printed on boot:

```
ESP-NOW MAC: AA:BB:CC:DD:EE:FF
```

#### Step 2 — Configure the Host

Open `ESP_Host/ESP_Host.ino` and enter the MAC addresses you recorded:

```cpp
uint8_t MAC_ESP1[6] = {0x84, 0x1F, 0xE8, 0x26, 0x58, 0xD8};
uint8_t MAC_ESP2[6] = {0x20, 0x43, 0xA8, 0x6A, 0xFB, 0xDC};
uint8_t MAC_ESP3[6] = {0x20, 0xE7, 0xC8, 0x6B, 0x4F, 0x18};
uint8_t MAC_ESP4[6] = {0x20, 0x43, 0xA8, 0x6B, 0x04, 0x94};
uint8_t MAC_ESP5[6] = {0x20, 0xE7, 0xC8, 0x6B, 0x5D, 0x28};
```

#### Step 3 — Set the WiFi credentials

Copy `ESP_Host/secrets.h.example` to `ESP_Host/secrets.h` and set `AP_SSID` and `AP_PASSWORD` (at least 8 characters). `secrets.h` is ignored by git. Then flash the Host ESP.

> **Important:** ESP-NOW and the WiFi AP must operate on the same channel (channel 1 by default). All client ESPs must also use channel 1.

### 2. Set Up the Flask Server

#### Connect to the ESP Host's WiFi AP

Connect your Raspberry Pi or laptop to the Host's WiFi network (your `AP_SSID`).

#### Install Python dependencies

```bash
cd programmierung/website
pip install -r requirements.txt
```

#### Configure the host address

`config.py` currently points to the **local simulator**. For real hardware, change it:

```python
HOST = "http://192.168.4.1"      # real ESP Host
# HOST = "http://localhost:8001" # simulator
```

#### Running without hardware

```bash
cd programmierung/simulator
pip install -r requirements.txt
python esp_simulator.py          # http://localhost:8001
```

#### Run the Flask server

```bash
python app.py
```

The server starts on `http://0.0.0.0:8000`. Open a browser and navigate to `http://<raspberry-pi-ip>:8000`.

---

## Usage

### Web Interface

| URL          | Description                                              |
|--------------|----------------------------------------------------------|
| `/`          | Landing page — thematic system cards, scenarios, sensors |
| `/dashboard` | Technical dashboard — direct relay/motor/RS232 control   |
| `/fluesse`   | Energy flow view, mirrored on the LED strips |
| `/systemsteuerung` | System control page |

### Scenario Execution

Scenarios are defined in `scenarios.json` as ordered lists of actions. Available action types:

| Type | Fields | Description |
|------|--------|-------------|
| `relay` | `device` + `idx` (or `name`), `val` | Switch a relay on (1) or off (0) |
| `delay` | `ms` | Wait |
| `train` | `pwm`, `dir` | Set motor speed and direction |
| `wait_sensor` | `sensor_id`, `condition`, `value`, `timeout_ms` | Wait until a sensor meets a condition (sensor IDs in `config.py`) |

Example:

```json
"example": {
  "name": "Example",
  "actions": [
    { "type": "relay", "device": "esp2", "idx": 0, "val": 1 },
    { "type": "delay", "ms": 1500 },
    { "type": "relay", "device": "esp2", "idx": 1, "val": 1 }
  ]
}
```

Relays are addressed by device and zero-based index, in the order listed under [Relays](#relays).

---

## API Overview

All endpoints are served by the Flask server on port 8000.

### Relay Control

| Method | Endpoint         | Body / Params                            | Description                        |
|--------|------------------|------------------------------------------|------------------------------------|
| POST   | `/api/relay/set` | `{ "device": "esp1", "idx": 0, "val": 1 }`| Set a relay on or off              |

### Device State

| Method | Endpoint                     | Description                            |
|--------|------------------------------|----------------------------------------|
| GET    | `/api/device_state/<device>` | Get last known state of `esp1`–`esp4`  |
| GET    | `/api/device_meta/<device>`  | Get relay count and names for a device |

**Example response for `esp4`** (`pressure` holds cm for the ultrasonic sensors):
```json
{
  "code": 200,
  "body": {
    "sensors": [ { "current": 8.45, "pressure": 1.39 } ],
    "relays": [0, 1, 0, 0, 1, 0, 0, 0],
    "flow": 0.0
  },
  "offline": false
}
```

### Scenarios

| Method | Endpoint                  | Body                                        | Description                      |
|--------|---------------------------|---------------------------------------------|----------------------------------|
| GET    | `/api/scenarios`          | —                                           | List all available scenarios     |
| POST   | `/api/scenario/execute`   | `{ "scenario": "kohlekraftwerk_startup" }`  | Execute a scenario by key        |

### ESP3 Controls

| Method | Endpoint              | Body                              | Description              |
|--------|-----------------------|-----------------------------------|--------------------------|
| GET    | `/api/esp3/state`     | —                                 | Get ESP3 state (outputs, motor, temperatures) |
| POST   | `/api/esp3/set_pwm`   | `{ "pwm": 128, "dir": 1 }`        | Set motor speed/direction|

### RS232

| Method | Endpoint      | Body                                   | Description                       |
|--------|---------------|----------------------------------------|-----------------------------------|
| POST   | `/api/rs232`  | `{ "cmd": ":06030101213E80", "timeout": 500 }` | Send raw RS232 command via ESP1 |
| POST   | `/api/leds/sync` | `{ "flows": { "coal": [true], ... } }` | Sync flows with ESP5 strips |
| POST   | `/api/leds/test` | `{ "mode": "green" }` | Hardware test for all LEDs |

### Debug / Status

| Method | Endpoint             | Description                               |
|--------|----------------------|-------------------------------------------|
| GET    | `/api/debug/host`    | Check if the Host ESP is reachable        |
| GET    | `/api/clients`       | Get online/offline status of all clients  |
| GET    | `/api/sensors/meta`  | Get sensor configuration for the frontend |

---

## Project Structure

```
.
├── README.md
├── verkabelung/                  # Wiring diagrams (Fritzing, PDF, PNG)
└── programmierung/
    ├── todo.md
    ├── esp code/
    │   ├── ESP_Host/             # ESP_Host.ino, secrets.h.example
    │   ├── ESP_1/ … ESP_5/       # One sketch per client
    │   └── Drucksensoren/        # Standalone pressure sensor test sketch
    ├── simulator/                # ESP Host simulator and its dashboard
    └── website/
        ├── app.py, config.py, esp_client.py
        ├── scenarios.json, requirements.txt
        ├── routes/               # relays, scenarios, esp3, leds, debug
        ├── static/               # JavaScript and CSS
        └── templates/            # landing, dashboard, fluesse, systemsteuerung
```

---

## Known Limitations

- The flow meter is not working yet and LED strip 6 (coal) is defective.
- Continuous MFC flow readout is still in progress; `wait_sensor` on sensor 113 (MFC) gets no value from the real Host.
- The `wind` scenario action is not supported by the current Host firmware; use a `relay` action instead.

---

## Future Improvements

- [ ] **WebSocket / Server-Sent Events** — Replace HTTP polling with push-based updates for lower latency and reduced server load
- [ ] **Authentication** — Add basic auth or token-based access control to the Flask API
- [ ] **Persistent state storage** — Log relay states and sensor readings to a database (e.g. SQLite or InfluxDB) for historical analysis
- [ ] **Flow meter calibration UI** — Allow the K_FACTOR to be set from the web UI without reflashing firmware
- [ ] **RS232 command library** — Build a structured command library for the MFC instead of raw hex input
- [ ] **Sensor calibration UI** — Allow `i_zero`, `i_full`, and `max_val` to be adjusted at runtime via the dashboard
- [ ] **ESP4 pressure display on landing page** — Wire up the existing sensor cards to show live pressure bar graphs
- [ ] **Scenario editor** — UI for creating and editing scenarios without manually editing `scenarios.json`
- [ ] **Multi-language support** — Currently the UI is in German; adding English would increase accessibility
- [ ] **OTA firmware updates** — Enable over-the-air updates for the ESP devices

---

## License

This project is currently unlicensed. Add a `LICENSE` file to define usage terms.

---

*Energiesystemmodell Lausitz — Interaktive Steuerung für erneuerbare Energiesysteme*