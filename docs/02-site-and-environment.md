# 02 — Site Description & Environmental Assumptions

---

## Location

- **Region:** Midlothian, Virginia (Richmond Suburbs) — USDA Hardiness Zone 7b
- **Setting:** Private residential backyard, east-facing low retaining wall adjacent to driveway
- **Pot placement:** On top of the retaining wall (~1 ft elevation above lawn)
- **Tank placement:** On lawn behind wall — hidden from driveway view, accessible for maintenance and hose refill
- **Elevation relationship:** Tank is **lower** than the pots → pump required (no gravity-feed option at this site)

---

## Sun Exposure

| Time of Day | Condition |
|-------------|-----------|
| Before ~10:00 AM | Shaded by adjacent woods |
| 10:00 AM – 3:00 PM | **Full direct sun** (~4–5 hour peak window) |
| After ~3:00 PM | Shaded by house and trees |

**Solar classification:** Partial Sun (4–6 hours direct light daily)

> **Note:** Solar panel sizing accounts for partial shade with approximately 4 effective peak sun hours per day. A 10W panel is the baseline recommendation. Upgrading to 20W is advised if budget allows, for better performance on overcast days.

---

## Climate Summary — Richmond, Virginia

| Factor | Detail |
|--------|--------|
| **Summer highs** | Average July high ~90°F (32°C); frequent heat index events |
| **Annual rainfall** | ~44 inches; summer features periodic afternoon thunderstorms |
| **Drought risk** | July–September can see 2–4 week dry spells — irrigation is critical for container plants |
| **Last frost** | ~April 1 |
| **First frost** | ~November 1 |
| **Growing season** | ~7 months (April–October) |

---

## Power Infrastructure

- No outdoor AC power available at or near the installation site
- System is **fully off-grid:** solar panel → charge controller → 12V LiFePO4 battery → pump + automation
- Power consumers:
  - 12V DC pump (intermittent — minutes per day)
  - ESP32 microcontroller (continuous low-draw, ~0.3–0.5W)
  - Optional UV-C sterilizer (30 min/day recirculation cycle)

> **Note:** An all-weather enclosure is essential for the battery, charge controller, and ESP32. Virginia summers bring high humidity, afternoon thunderstorms, and heat that can degrade unprotected electronics quickly.

---

## Wi-Fi Considerations

- ESP32 requires Wi-Fi connectivity for Home Assistant integration
- Confirm signal strength at the tank/pot location before finalising wiring
- If signal is weak: consider a **TP-Link outdoor Wi-Fi extender** (~$25–40) or a **powerline + outdoor AP** solution
- Zigbee is an alternative wireless protocol that requires less power and has better range in some environments — see [05 — Automation](05-automation-home-assistant.md)

---

## Related Documents

- [01 — Project Overview](01-project-overview.md)
- [04 — System Architecture](04-system-architecture.md) — solar panel sizing detail
- [05 — Automation & Home Assistant](05-automation-home-assistant.md) — wireless protocol options
