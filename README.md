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

<table>
  <tr>
    <th align="center">Hardware Wiring</th>
    <th align="center">Finished Prototype</th>
  </tr>
  <tr>
    <td align="center"><img src="images/Wiring.png" alt="Wiring" width="310"></td>
    <td align="center"><img src="images/Prototype.png" alt="Prototype" width="310"></td>
  </tr>
  <tr>
    <th align="center">Remote Off (Blynk App)</th>
    <th align="center">Remote On (Blynk App)</th>
  </tr>
  <tr>
    <td align="center"><img src="images/Demo_Off.png" alt="Demo Off" width="310"></td>
    <td align="center"><img src="images/Demo_On.png" alt="Demo On" width="310"></td>
  </tr>
  <tr>
    <th align="center">Scheduled On (Blynk Timer)</th>
    <th align="center">Scheduled Off (Blynk Timer)</th>
  </tr>
  <tr>
    <td align="center"><img src="images/Demo_Timer_On.png" alt="Timer On" width="310"></td>
    <td align="center"><img src="images/Demo_Timer_Off.png" alt="Timer Off" width="310"></td>
  </tr>
</table>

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
