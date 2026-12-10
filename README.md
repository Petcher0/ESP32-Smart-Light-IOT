# ESP32 Smart Lightbulb (IoT Prototype)

A Wi-Fi-controlled smart lighting prototype built in **2023** using an **ESP32**, a relay module, a rechargeable 18650 battery, and **Blynk** for mobile remote control and scheduling.

> **Note**: This is an archived 2023 hardware/IoT project built prior to university. Sensitive credentials (`BLYNK_AUTH_TOKEN`, Wi-Fi details) have been removed.

---

## Features
* **Remote On/Off Control**: Toggle the LED panel over Wi-Fi from a mobile app using Blynk Virtual Pin (`V0`).
* **Scheduled Automation**: Supports timed on/off schedules through Blynk automation rules.
* **Portable Power & Manual Override**: Powered by a Lithium 18650 battery with a Micro USB charging board and a physical toggle switch.

---

## Hardware & Wiring
* **Microcontroller**: ESP32 (`ESP32s`)
* **Actuator**: High-level trigger Relay module + LED panel
* **Power & Input**: Lithium 18650 battery, Micro USB charging board, physical switch

**Connections**:
* **Relay Control**: `VCC` -> `3V3`, `GND` -> `GND`, `IN` -> `D23`
* **Relay Load**: LED `+` -> `COM`, Battery `+` -> `NO`
* **Physical Switch**: `D15` <-> `GND`

---

## Prototype & Demo

| Hardware Wiring | Finished Prototype |
| :---: | :---: |
| <img src="images/Wiring.png" alt="Wiring" height="220"> | <img src="images/Prototype.png" alt="Prototype" height="220"> |

| Remote Off (Blynk App) | Remote On (Blynk App) |
| :---: | :---: |
| <img src="images/Demo_Off.png" alt="Demo Off" height="220"> | <img src="images/Demo_On.png" alt="Demo On" height="220"> |

| Scheduled On (Blynk Timer) | Scheduled Off (Blynk Timer) |
| :---: | :---: |
| <img src="images/Demo_Timer_On.png" alt="Timer On" height="220"> | <img src="images/Demo_Timer_Off.png" alt="Timer Off" height="220"> |

---

## Firmware Excerpt (Sanitized Arduino C++)

```cpp
#define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Smart Lightbulb"
#define BLYNK_AUTH_TOKEN    "YOUR_AUTH_TOKEN"

#include <WiFi.h>
#include <WiFiClient.h>
#include <BlynkSimpleEsp32.h>

#define RELAY_PIN 23

char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";

int switchState = 0;

BLYNK_CONNECTED() {
  Blynk.syncVirtual(V0);
}

BLYNK_WRITE(V0) {
  switchState = param.asInt();
  digitalWrite(RELAY_PIN, switchState ? HIGH : LOW);
}

void setup() {
  Serial.begin(115200);
  pinMode(RELAY_PIN, OUTPUT);
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop() {
  Blynk.run();
}
```

---

## Built With
* **Hardware**: ESP32, Relay Module, 18650 Li-ion Battery
* **Software**: Arduino IDE (C++), Blynk IoT, Wokwi (simulation)
