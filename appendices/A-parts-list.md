# Appendix A — Consolidated Parts List

> Mid-range build recommendation. See [07 — Cost Summary](../docs/07-cost-summary.md) for budget and premium alternatives.
> Specific product links and order confirmations to be added during Phase 0 procurement.

---

## Core System — Mid-Range Build

### Water Storage

| Item | Qty | Spec | Est. Cost | Source |
|------|-----|------|-----------|--------|
| Rubbermaid 50-gal Stock Tank | 1 | Black or dark green; agricultural grade | $55–75 | Tractor Supply / Amazon |
| 3/4" Bulkhead Fitting (food-safe) | 1 | For pump inlet port at tank base | $8–12 | Amazon / Home Depot |
| 3/4" Hose Bib Fitting | 1 | Threaded fill port at tank top | $5–8 | Home Depot |
| Food-safe silicone sealant | 1 tube | For bulkhead installation | $6–10 | Home Depot |
| Tank cover / lid | 1 | UV-resistant; sized for 50-gal tank | $0–15 | Often included with tank |

### Power System

| Item | Qty | Spec | Est. Cost | Source |
|------|-----|------|-----------|--------|
| Monocrystalline Solar Panel | 1 | 20W, 12V; MC4 connectors | $35–55 | Amazon / Renogy |
| MPPT Solar Charge Controller | 1 | 10A; 12V; USB 5V output; LVD protection | $18–28 | Amazon / Renogy |
| LiFePO4 Battery | 1 | 12V 12Ah; with BMS protection | $45–65 | Amazon |
| Weatherproof ABS Enclosure | 1 | IP65+; large enough for battery + controller + ESP32 | $15–25 | Amazon |
| MC4 Solar Cable Extension | 1 pair | 10–15 ft; connects panel to enclosure | $8–12 | Amazon |
| 12V Automotive Blade Fuse Holder + 2A Fuse | 2 | Inline; one for pump, one for ESP32 supply | $4–6 | Amazon / AutoZone |
| Panel mounting bracket / stake | 1 | Adjustable tilt; ground stake style | $10–18 | Amazon |

### Pump & Distribution

| Item | Qty | Spec | Est. Cost | Source |
|------|-----|------|-----------|--------|
| 12V DC Submersible Pump | 1 | 240 L/hr; brushless preferred | $15–25 | Amazon |
| 6-Port Barbed Manifold | 1 | 1/2" inlet; 1/4" barbed outlets | $18–28 | Amazon / DripWorks |
| 1/4" Polyethylene Drip Tubing | 30–50 ft | Flexible; UV resistant | $8–15 | Amazon / Home Depot |
| Adjustable Drip Emitters | 8 | 0–2 GPH; barbed 1/4" inlet (2 spares) | $8–15 | Amazon |
| Emitter Pot Stakes | 8 | Hold emitter at soil level | $3–6 | Amazon (usually bundled) |
| 1/2" barbed fittings + clamps | 4 | Connect pump to manifold | $5–10 | Amazon / Home Depot |

### Automation & Sensing

| Item | Qty | Spec | Est. Cost | Source |
|------|-----|------|-----------|--------|
| ESP32-WROOM-32 Dev Board | 1 | 38-pin; USB-C or Micro-USB | $8–12 | Amazon / AliExpress |
| Single-channel 5V Relay Module | 1 | Opto-isolated; 10A contacts | $3–6 | Amazon |
| Capacitive Soil Moisture Sensor | 6 | 3.3V compatible; corrosion-resistant | $2–4 each ($12–24) | Amazon |
| CD74HC4067 16-ch Analog MUX | 1 | Breakout board preferred | $2–5 | Amazon / AliExpress |
| Float Switch (tank level) | 1 | Vertical mount; NC at low level | $5–8 | Amazon |
| Dupont jumper wires (M-F, F-F) | 1 pack | 20cm; for sensor connections | $4–7 | Amazon |
| 22 AWG stranded wire, outdoor rated | 10 ft | For moisture sensor runs to ESP32 | $5–10 | Home Depot |
| 18 AWG stranded wire | 5 ft | For 12V pump circuit | $3–6 | Home Depot |
| Heat shrink tubing assortment | 1 pack | Multiple sizes | $4–7 | Amazon |

### Misc / Installation

| Item | Qty | Spec | Est. Cost | Source |
|------|-----|------|-----------|--------|
| Zip ties (UV-resistant) | 1 pack | Outdoor rated; black | $4–6 | Home Depot |
| Waterproof wire connectors (Wago 221) | 1 pack | For inside enclosure | $8–12 | Amazon / Home Depot |
| Garden staples (for tubing) | 1 pack | Hold drip tubing along ground | $4–6 | Amazon |
| Permanent marker | 1 | For labelling manifold ports | $1–2 | Anywhere |
| Teflon / PTFE thread tape | 1 roll | For threaded fittings | $2–4 | Home Depot |

---

## Optional Add-Ons

| Item | Qty | Est. Cost | Notes |
|------|-----|-----------|-------|
| UV-C Inline Sterilizer, 3–5W | 1 | $15–22 | For algae prevention; run 30 min/day |
| Outdoor Wi-Fi Extender | 1 | $25–40 | If Wi-Fi signal at site is weak |
| Rain harvesting components | — | $56–120 | See [Appendix A Rain Harvesting](#rain-harvesting-optional) below |

---

## Rain Harvesting — Optional Components

| Item | Qty | Est. Cost | Source |
|------|-----|-----------|--------|
| Corrugated downspout diverter | 1 | $15–30 | Amazon / Home Depot |
| First-flush diverter kit | 1 | $10–25 | Amazon (or DIY from 3" PVC) |
| 3" inline mesh filter / leaf catcher | 1 | $8–20 | Amazon |
| Brass float valve | 1 | $8–15 | Amazon / Home Depot |
| 3" PVC pipe (2 ft) + tee + reducer | 1 set | $8–15 | Home Depot |
| **Rain Harvesting Total** | | **$49–105** | |

---

## Total Mid-Range Estimate

| Category | Est. Subtotal |
|----------|--------------|
| Water Storage | $74–120 |
| Power System | $135–209 |
| Pump & Distribution | $57–99 |
| Automation & Sensing | $46–79 |
| Misc / Installation | $23–38 |
| **Core System Total** | **~$335–545** |
| Rain Harvesting Add-On (optional) | +$49–105 |

---

*Product links and confirmed order numbers will be added here during Phase 0 procurement.*
