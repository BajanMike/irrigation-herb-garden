# 05 — Automation & Home Assistant Integration

---

## 5.1 Microcontroller Platform

### Primary Recommendation: ESP32 + ESPHome

| Attribute | Detail |
|-----------|--------|
| Board | ESP32-WROOM-32 development board |
| Firmware | [ESPHome](https://esphome.io) |
| Integration | Native Home Assistant auto-discovery |
| Configuration | YAML-based — no custom code required for most features |
| Cost | ~$5–12 for the ESP32 board |
| Community | Very active; extensive examples for irrigation systems |

**Why ESPHome over Tasmota or custom Arduino?**
ESPHome generates a native HA component from a YAML config file. Sensors, switches, and automations defined in YAML appear automatically in Home Assistant as proper entities. This makes the dashboard and automation setup significantly faster.

### Alternative: Zigbee (No Wi-Fi Required)

If Wi-Fi signal at the garden site is weak or unreliable, a **Zigbee-based** approach is an alternative:

| Component | Product | Cost |
|-----------|---------|------|
| Relay (pump switch) | Sonoff ZBMINIL2 (Zigbee relay) | ~$10–15 |
| Zigbee coordinator | Sonoff Zigbee Bridge Pro or SONOFF Zigbee USB dongle | ~$15–25 |
| HA integration | ZHA or Zigbee2MQTT | Free |

> Zigbee is lower power, has better RF range through walls than Wi-Fi, and doesn't add to Wi-Fi network congestion. The tradeoff is less flexibility — sensor integration requires additional Zigbee-compatible modules.

---

## 5.2 Wiring Overview

```
                    ┌─────────────────────────────────┐
                    │          ESP32 Board             │
                    │                                  │
  Soil Sensors ──►  │  GPIO (ADC via MUX)              │
  Float Switch ──►  │  GPIO input                      │
                    │                                  │
                    │  GPIO output ──► Relay Module ──►─┐
                    │                                  │ │
                    └──────────────────────────────────┘ │
                                                         │ (switches 12V to pump)
  12V Battery ──────────────────────────────────────────►─┤
                                                         │
                                                    [12V DC Pump]
```

### Relay Module Wiring (12V Pump Circuit)

```
Battery (+12V) ──► [2A Fuse] ──► Relay COM terminal
Relay NO terminal ──► Pump (+) wire
Pump (-) wire ──► Battery (GND)
ESP32 GPIO pin ──► Relay IN pin
ESP32 GND ──► Relay GND
5V (from charge controller USB) ──► ESP32 VIN
```

> Heat-shrink all connections exposed to outdoor humidity. Use waterproof wire connectors (Wago or similar) inside the weatherproof enclosure.

---

## 5.3 Soil Moisture Sensors

### Sensor Type: Capacitive (Preferred)

| Feature | Capacitive | Resistive |
|---------|-----------|-----------|
| Corrosion | No corrosion | Corrodes within months |
| Stability | Stable long-term readings | Drifts over time |
| Cost | ~$2–3 each | ~$1–2 each |
| Recommendation | **✓ Use this** | Avoid |

### Multiplexer Requirement

The ESP32 has only 1–2 reliable ADC channels for external use. With 6 sensors, a **16-channel analog multiplexer** (CD74HC4067) is required.

```
ESP32 GPIO (4 select pins) ──► CD74HC4067 MUX
                                    ├── Channel 0 → Sensor: Thai Chili pot
                                    ├── Channel 1 → Sensor: Habanero #1
                                    ├── Channel 2 → Sensor: Habanero #2
                                    ├── Channel 3 → Sensor: Dill + Basil
                                    ├── Channel 4 → Sensor: Rosemary
                                    └── Channel 5 → Sensor: German Thyme
MUX output (SIG) ──► ESP32 single ADC pin
```

Cost of CD74HC4067 MUX module: ~$1–3

### Sensor Calibration

Each sensor must be calibrated before use:

1. Read the sensor value in **dry air** → this is your `dry_value` (typically 3.3V / ~4095 raw)
2. Submerge sensor in water → this is your `wet_value` (typically ~1.5–1.8V)
3. Map range in ESPHome config using `calibrate_linear` or manual percentage formula

---

## 5.4 Home Assistant Features

| Feature | Technology | HA Integration | Complexity |
|---------|-----------|----------------|------------|
| Timed watering schedule | ESP32 + ESPHome relay | HA automation trigger | Low |
| Soil moisture-based skip | Capacitive sensor per pot → ESP32 ADC | HA sensor entity + condition | Medium |
| Weather-based rain skip | OpenWeatherMap API | HA automation condition | Low–Medium |
| Watering history graph | HA history / ApexCharts card | Lovelace dashboard | Low |
| Manual pump override | HA dashboard switch entity | ESPHome switch | Low |
| Low tank alert | Float switch → ESP32 GPIO | HA mobile notification | Low–Medium |
| Zigbee alternative | Sonoff ZBMINIL2 + Zigbee Bridge | ZHA or Zigbee2MQTT | Medium |

---

## 5.5 Watering Automation Logic

The recommended automation follows this decision sequence each morning:

```
07:00 AM Trigger
       │
       ▼
Is any soil moisture sensor > 60%?
       │
    YES → Skip watering (log reason)
       │
       NO
       ▼
Is rain probability > 40% in next 12 hours? (OpenWeatherMap)
       │
    YES → Skip watering (log reason)
       │
       NO
       ▼
Run pump for calculated duration
       │
       ├── Duration = Target volume ÷ emitter flow rate
       │   Example: 0.5 GPH emitter × 10 min = ~0.083 gal per pot
       │
       ▼
Log watering event to HA history
Update "last watered" timestamp sensor
```

> **Draft automation YAML** will be added to [`config/home-assistant/automations.yaml`](../config/home-assistant/automations.yaml) once hardware is assembled and tested in Phase 4.

---

## 5.6 Home Assistant Dashboard Design

Recommended Lovelace card layout:

```
┌─────────────────────────────────────────────────┐
│  🌿 Herb Garden Irrigation                       │
│─────────────────────────────────────────────────│
│  SOIL MOISTURE                                   │
│  [Thai Chili] [Hab #1] [Hab #2] [Dill] [Rose] [Thyme] │
│     62%         45%      47%     71%    38%    35%     │
│                                                  │
│─────────────────────────────────────────────────│
│  PUMP                  TANK LEVEL               │
│  [  Manual ON/OFF  ]   [■■■■■□□ OK]             │
│                                                  │
│─────────────────────────────────────────────────│
│  WATERING HISTORY (7-day)                        │
│  [▁▁▃▃▁▃▃] (bar chart — pump runtime per day)   │
│                                                  │
│─────────────────────────────────────────────────│
│  WEATHER                     LAST WATERED        │
│  🌤 72°F | Rain: 15%         Today, 7:02 AM      │
└─────────────────────────────────────────────────┘
```

### Card Types (Lovelace)

| Card | Purpose |
|------|---------|
| `gauge` | Soil moisture % per pot (6 cards in a grid) |
| `history-graph` | Daily pump runtime over 7-day rolling window |
| `sensor` | Tank level (Full / OK / Low) |
| `button` / `switch` | Manual pump override |
| `weather-forecast` | Local forecast + rain probability |
| `statistic` | Total water delivered (gal/week estimated from runtime × flow rate) |

> **Draft dashboard YAML** will be added to [`config/home-assistant/dashboard.yaml`](../config/home-assistant/dashboard.yaml) in Phase 4.

---

## Related Documents

- [04 — System Architecture](04-system-architecture.md) — pump and power wiring
- [08 — Assumptions & Constraints](08-assumptions-and-constraints.md) — Wi-Fi and ADC constraints
- [09 — Build Plan](09-build-plan.md) — Phase 4 automation assembly steps
- [`config/esphome/irrigation.yaml`](../config/esphome/irrigation.yaml) — ESPHome config (TBD)
- [`config/home-assistant/automations.yaml`](../config/home-assistant/automations.yaml) — HA automations (TBD)
