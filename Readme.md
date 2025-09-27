# Bathroom PIR Motion Sensor (ESPHome + ESP8266)

This project is a DIY smart **PIR motion sensor** using an **ESP8266 (ESP-01/NodeMCU)** and **ESPHome**, fully integrated with **Home Assistant**.  
It works like a TP-Link Tapo T100 but is 100% customizable and open-source.

---

## ✨ Features
- Detects motion using a standard PIR module.  
- Reports status (`Detected` / `Clear`) to Home Assistant.  
- Triggers lights, fans, or other automations in HA.  
- Easy OTA updates via ESPHome.  
- Fallback hotspot if WiFi is unavailable.  

---

## 🛠️ Hardware Required
- ESP8266 board (ESP-01, ESP-01M, NodeMCU, or similar).  
- PIR motion sensor module (HC-SR501, HC-SR505, AM312, etc.).  
- USB cable + 5V power source.  

---

## 🔌 Wiring
| PIR Pin | Connect to ESP8266 |
|---------|--------------------|
| VCC     | 5V (Vin)           |
| GND     | GND                |
| OUT     | GPIO04 (D2 on NodeMCU) |

⚠️ Make sure PIR and ESP share a common **GND**.  
⚠️ Most PIR modules output **3.3V logic**, safe for ESP8266. If yours outputs 5V, use a voltage divider.

---

## 📜 ESPHome YAML

```yaml
esphome:
  name: bathroom-pir
  friendly_name: Bathroom_PIR

esp8266:
  board: esp01_1m

logger:

api:
  encryption:
    key: "YOUR-API-KEY-HERE"

ota:
  - platform: esphome
    password: "YOUR-OTA-PASSWORD-HERE"

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

  ap:
    ssid: "Bathroom-Pir Fallback Hotspot"
    password: "your-fallback-password"

captive_portal:

binary_sensor:
  - platform: gpio
    id: bathroom_pir
    name: "Bathroom PIR"
    device_class: motion
    pin:
      number: GPIO04        # D2 on NodeMCU
      mode: INPUT
    filters:
      - delayed_on: 50ms    # ignore tiny spikes
      - delayed_off: 1s     # short off, Home Assistant handles final timeout
    on_press:
      - logger.log: "Bathroom PIR: motion detected"
    on_release:
      - logger.log: "Bathroom PIR: motion cleared"
