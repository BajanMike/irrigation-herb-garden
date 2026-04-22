# 10 — Community Sharing & Replication Guide

This design is intended to be **freely forked, adapted, and shared**. This document provides guidance for builders in different climates, garden scales, and skill levels.

---

## If You Build This — Share Your Work

If you adapt this design, consider contributing back:

- **Open an Issue** in this repo with your build notes, substitutions, or results
- **Submit a Pull Request** with climate adaptations or alternative parts that worked for you
- **Share photos** — a picture of a completed build is worth more than any spec doc
- **Note your climate and plant types** so others can calibrate from your experience

---

## Key Adaptation Variables

These are the parameters to reconsider for your specific situation:

| Variable | This Build | Change For... |
|----------|-----------|---------------|
| **Tank size** | 50 gallons | Scale to pot count and local rainfall |
| **Solar panel** | 10W (partial shade) | 5W (heavy shade), 20–30W (full sun) |
| **Battery** | 12Ah LiFePO4 | Scale proportionally with panel and pump |
| **Pot count** | 6 | Adjust manifold port count and sensor count |
| **Emitter flow rate** | 0.15–0.5 GPH | Match to plant species and climate |
| **Moisture skip threshold** | 60% | Lower for succulents; higher for tomatoes/basil |
| **Rain skip threshold** | 40% forecast probability | Higher in arid climates; lower in wet climates |
| **Watering time** | 7:00 AM | Adjust to local conditions |

---

## Climate Adaptations

### 🌵 Arid / Hot Climates (Arizona, Nevada, Southern California)

- **Tank:** Increase to 100+ gallons — evaporation and plant demand both increase significantly
- **Tank insulation:** Consider insulating the tank exterior (foam board wrap) to reduce heat-driven evaporation
- **Emitters:** Increase to 0.5–1.0 GPH across all pots; water twice daily during peak summer heat
- **Solar:** 20–30W panel; full-sun locations generate more, but panels also run hotter — consider ventilated mounting
- **Moisture sensors:** Critical in this climate; watering skip thresholds need careful tuning
- **Shade cloth:** Consider 30% shade cloth over pots during peak summer

### 🌧 Humid / Mild Climates (Pacific Northwest, UK, Northern Europe)

- **Rain harvesting:** A first-flush diverter is a high-value addition here — see [06 — Rain Harvesting](06-rain-harvesting-addon.md)
- **Emitter rates:** Reduce to 0.1–0.25 GPH; overwatering is a bigger risk than underwatering
- **Algae:** Higher humidity increases algae risk in the tank — UV-C unit more warranted here
- **Solar:** More cloud cover means a 20W panel is strongly recommended; MPPT controller essential

### ❄️ Cold Climates (Northern US, Canada, Scandinavia)

- **Seasonal shutdown:** Drain, flush, and store all components before first frost — see Phase 5 shutdown checklist
- **Tubing:** Use LDPE tubing (flexible at low temperatures) rather than rigid PVC which cracks when frozen
- **Battery:** LiFePO4 batteries lose capacity in cold — store indoors during winter
- **Growing season:** System may only run 4–5 months; tank can be smaller

### 🏙 Urban / Balcony Builds

- **Tank:** 15–20 gallon food-grade barrel or large ceramic crock (balcony weight limits apply)
- **Scale:** 2–4 pots maximum; single 4-port manifold
- **Solar:** 5W micro-panel may be sufficient for 2-pot, timer-only system (no ESP32)
- **Aesthetics:** Decorative tank matters more here — see [03 — Plant Inventory](03-plant-inventory.md) for decorative tank alternatives
- **Weight:** A full 20-gallon tank weighs ~170 lbs — confirm balcony load rating

---

## Skill Level Variants

### 🟢 Beginner — Timer-Only Build

Skip the ESP32 and sensors. Use a simple **battery-powered garden timer** (24-hour dial type) to control the pump relay. No Wi-Fi, no HA, no code.

- Remove: ESP32, relay module, multiplexer, soil moisture sensors
- Add: 24-hour mechanical or digital garden timer (~$10–20) in-line with pump power
- Trade-off: No skip logic, no remote monitoring, no history — but it works reliably and is very simple

### 🟡 Intermediate — ESP32 + Timer (No Sensors)

Use ESPHome with a simple timed schedule and manual override switch, but skip the soil moisture sensors and multiplexer initially. Add sensors in a future season.

- Remove: 6× capacitive sensors, CD74HC4067 multiplexer
- Keep: ESP32, ESPHome, relay module, Home Assistant integration
- Build complexity: Low. Just one GPIO controlling one relay via a scheduled automation.

### 🔴 Advanced — Full Build with Sensors + Weather

The full build as documented. Adds soil moisture skip logic, weather integration, tank level monitoring, and a HA dashboard. Most rewarding but most setup time.

---

## Frequently Asked Questions

**Can I run this without Home Assistant?**
Yes. ESPHome can run standalone schedules without HA. However you lose remote monitoring, history graphs, and the weather skip integration. A basic timer (see Beginner variant above) is the simplest approach.

**Can I power this from a regular power outlet instead of solar?**
Yes. Replace the solar + battery with a 12V DC power adapter (~$10–15). Everything else remains the same. Useful for covered patios or garages with outlet access.

**What if I want more than 6 pots?**
Use a larger manifold (8 or 10-port). Add more soil moisture sensors (the CD74HC4067 MUX supports up to 16 channels). The ESP32 has enough GPIO for this. Increase tank size proportionally.

**Is the water safe for edible herbs?**
Yes — drip irrigation delivers water directly to soil, not to leaves. Use food-safe materials (food-grade bulkhead fittings, poly or brass fittings, no PVC cement on water contact surfaces). Avoid chemical algaecides.

**How accurate are the soil moisture sensors?**
Capacitive sensors are consistent (not affected by salts in soil) but need per-sensor calibration. They're best used as **relative indicators** ("this pot is drier than yesterday") rather than absolute measurements. Calibrate each one individually.

---

## Related Documents

- [01 — Project Overview](01-project-overview.md) — project goals and philosophy
- [07 — Cost Summary](07-cost-summary.md) — budget for different build tiers
- [08 — Assumptions & Constraints](08-assumptions-and-constraints.md) — adaptable parameters table
- [09 — Build Plan](09-build-plan.md) — step-by-step assembly
