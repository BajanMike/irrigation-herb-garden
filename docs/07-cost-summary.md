# 07 — Component Cost Summary

> Prices reflect typical US retail costs, Spring/Summer 2026. Prices are approximate and vary by supplier, region, and availability. All prices in USD.

---

## Core System — Tiered Estimates

| Component | Budget | Mid-Range *(recommended)* | Premium | Notes |
|-----------|--------|--------------------------|---------|-------|
| 50-gal Stock Tank | $39–49 *(Tractor Supply)* | $55–75 *(Rubbermaid)* | $200+ *(decorative planter tank)* | Rubbermaid 50-gal stock tank is the baseline |
| 12V DC Submersible Pump | $8–15 | $20–35 | $40–60 *(variable flow)* | 6–12V; 240–600 L/hr flow range |
| Solar Panel | $15–25 *(5–10W)* | $30–50 *(20W)* | $60–90 *(30W foldable)* | 10W minimum; 20W recommended for partial shade |
| LiFePO4 Battery | $25–35 *(6Ah)* | $45–65 *(12Ah)* | $80–120 *(20Ah)* | 12Ah recommended; LiFePO4 strongly preferred |
| Solar Charge Controller | $8–12 *(PWM 5A)* | $15–25 *(MPPT 10A)* | $30–50 *(MPPT 20A)* | MPPT recommended for partial shade conditions |
| Manifold + Fittings | $10–18 *(PVC barbed)* | $20–35 *(poly manifold)* | $40–60 *(brass)* | 6-outlet barbed manifold preferred |
| Drip Emitters + Tubing | $15–25 *(basic kit)* | $30–50 *(adjustable kit)* | $60–90 *(pressure-regulated)* | 1/4" tubing + adjustable 0–2 GPH emitters |
| Automation (ESP32 + relay) | $8–15 | $20–35 | $40–60 *(off-shelf controller)* | ESP32 + ESPHome is most flexible option |
| Soil Moisture Sensors ×6 | $12–18 *(capacitive set)* | $25–35 | $60+ *(wireless sensors)* | Capacitive only; one per pot |
| ADC Multiplexer (CD74HC4067) | $1–3 | $3–5 | — | Required for 6 sensors on ESP32 |
| UV-C Algae Prevention | — *(optional)* | $15–22 *(inline UV-C)* | $30–50 | 3–5W inline unit; 30-min daily recirculation |
| Weatherproof Enclosure | $5–10 | $12–20 | $25–40 *(sealed IP67 box)* | For battery, controller, and ESP32 |
| Misc (wire, fuse, zip ties, silicone) | $5–10 | $10–20 | $20–30 | Connectors, heat shrink, hose clamps |
| **TOTAL — Core System** | **$151–235** | **$270–417** | **$625–900** | Excludes rain harvesting add-on |

---

## Optional Add-Ons

| Add-On | Cost Range | Notes |
|--------|-----------|-------|
| Rain Harvesting System | $56–120 | See [06 — Rain Harvesting](06-rain-harvesting-addon.md) for full spec |
| Wi-Fi Range Extender (outdoor) | $25–40 | If Wi-Fi signal is weak at garden site |
| 20W Solar Upgrade (from 10W) | +$15–25 | Strongly recommended for partial shade sites |
| Zigbee Bridge (if using Zigbee) | $15–25 | Replaces ESP32 approach for wireless |

---

## Where to Source Components

| Component Category | Recommended Suppliers |
|-------------------|-----------------------|
| Tank | Tractor Supply, Rural King, Amazon |
| Pump, solar panel, battery | Amazon, eBay, AliExpress *(allow 2–4 weeks for AliExpress)* |
| Charge controller | Renogy.com, Amazon |
| ESP32, relay, sensors, MUX | Amazon, AliExpress, Adafruit, SparkFun |
| Drip emitters, tubing, manifold | Amazon, DripWorks.com, Home Depot irrigation aisle |
| PVC fittings, wire, enclosure | Home Depot, Lowe's |
| Bulkhead fittings, silicone sealant | Home Depot, Amazon |

---

## Cost Comparison by Tier

```
Budget      ████████████░░░░░░░░░░░░░░░░░░  $151–235
Mid-Range   █████████████████████░░░░░░░░░  $270–417  ← Recommended
Premium     ████████████████████████████░░  $625–900
```

> The **mid-range build** is the recommended starting point. It uses quality components that will survive multiple seasons without compromising the project with failures that a budget build might encounter. The budget tier is viable but expect shorter component life, particularly for the battery and pump.

---

## Related Documents

- [04 — System Architecture](04-system-architecture.md) — component specifications
- [Appendix A — Parts List](../appendices/A-parts-list.md) — consolidated shopping list with specific product suggestions
