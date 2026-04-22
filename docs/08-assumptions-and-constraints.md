# 08 — Design Assumptions & Documented Constraints

---

## Confirmed Assumptions

| # | Assumption | Implication |
|---|------------|-------------|
| 1 | Tank is lower than the pots | Pump required — no gravity feed at this site |
| 2 | System is fixed for the growing season | Can be moved between seasons with minor disassembly |
| 3 | No mains power available at garden site | Fully solar/battery powered |
| 4 | Builder has basic 12V DC wiring skills | Wire stripping, connectors, multimeter, soldering |
| 5 | Home Assistant is already installed and running | ESP32/ESPHome integrates via local network |
| 6 | Wi-Fi signal reaches the garden location | Required for ESP32; verify before build |
| 7 | All plants are edible herbs | No chemical algaecides; food-safe materials only throughout |
| 8 | Rain harvesting not implemented at this site | Site is too far from house downspouts |
| 9 | All components sourced new | No existing irrigation parts to work around |
| 10 | Growing season: April–October in Virginia | System operational ~7 months/year |

---

## Known Constraints

| Constraint | Detail | Mitigation |
|------------|--------|-----------|
| **Partial shade (4 peak sun hrs)** | Limits solar harvest compared to full-sun sites | Upgrade panel to 20W; MPPT controller |
| **Virginia summer heat + humidity** | Can degrade unprotected electronics | IP-rated weatherproof enclosure required |
| **ESP32 ADC limitations** | Only 1–2 reliable ADC channels for analog sensors | CD74HC4067 16-channel multiplexer for 6 sensors |
| **Wi-Fi range** | Signal may not reach garden site reliably | Outdoor Wi-Fi extender; or switch to Zigbee protocol |
| **Tank lower than pots** | Pump required; adds complexity and power draw | Low-power 12V submersible; intermittent duty cycle |
| **No roof downspout access** | Rain harvesting not feasible at this location | Document as optional add-on for community use |

---

## Open Items — To Be Resolved During Build

| Item | Action Required | Phase |
|------|----------------|-------|
| Wi-Fi signal strength at site | Test with phone/laptop before wiring | Pre-build |
| Optimal drip emitter flow rate per pot | Observe soil drainage rate; adjust during first 2 weeks | Phase 5 |
| Best watering time window | Early AM recommended (lower evaporation); confirm with plant response | Phase 5 |
| Pump runtime calibration | Test actual flow rate at operating head; calculate duration for target volume | Phase 3–4 |
| Soil moisture sensor calibration values | Dry and wet readings per sensor; configure in ESPHome YAML | Phase 4 |
| HA automation thresholds | Moisture % skip threshold; rain probability % skip threshold | Phase 4–5 |
| UV-C unit decision | Evaluate algae risk at end of first month; add if needed | Month 1 |

---

## Adaptable Parameters for Other Builders

These are the key variables to change when replicating this design for a different context:

| Variable | This Build | Adjust For Your Build |
|----------|-----------|----------------------|
| Tank size | 50 gallons | Scale to number of pots and climate |
| Solar panel | 10W (partial shade) | 5W (full shade), 20–30W (full sun) |
| Battery capacity | 12Ah | Scale with panel size and pump runtime |
| Number of pots | 6 | Adjust manifold port count and sensor count |
| Emitter flow rate | 0.15–0.5 GPH | Match to plant species and climate |
| Watering schedule | 7:00 AM daily | Adjust to local conditions |
| Moisture skip threshold | 60% | Adjust for plant type (succulents: 40%, tomatoes: 70%) |
| Rain skip threshold | 40% probability | Adjust conservatively in arid climates |

---

## Related Documents

- [02 — Site & Environment](02-site-and-environment.md) — site-specific constraints
- [04 — System Architecture](04-system-architecture.md) — component design decisions
- [05 — Automation](05-automation-home-assistant.md) — Wi-Fi and ADC constraints
- [09 — Build Plan](09-build-plan.md) — where open items are resolved
