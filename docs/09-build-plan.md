# 09 — Phased Build Plan

Each phase is independently testable before moving to the next. Do not skip ahead — wiring mistakes discovered early are much easier to fix.

---

## Phase Overview

| Phase | Name | Est. Time | Prerequisite |
|-------|------|-----------|-------------|
| 0 | Procurement & Prep | 1–2 weeks (delivery) | Parts list finalised |
| 1 | Site Preparation | 1–2 hours | Parts received |
| 2 | Power System | 2–3 hours | Site prep complete |
| 3 | Water System | 3–4 hours | Power system tested |
| 4 | Automation | 3–5 hours | Water system tested |
| 5 | Integration Testing & Tuning | 1 week ongoing | All systems installed |

---

## Phase 0 — Procurement & Preparation

- [ ] Finalise parts list from [Appendix A](../appendices/A-parts-list.md)
- [ ] Order all online components (Amazon, AliExpress, etc.) — allow 1–2 weeks
- [ ] Purchase in-store items (tank, fittings, wire) at Tractor Supply / Home Depot
- [ ] Gather tools:
  - Drill with step bits and hole saw (for bulkhead fittings)
  - Wire stripper and crimper
  - Soldering iron + solder + heat shrink tubing
  - Digital multimeter
  - Zip ties, silicone sealant, pipe thread tape
  - Permanent marker (for labelling manifold ports)
- [ ] Test Wi-Fi signal strength at the garden site with a phone or laptop
  - If signal is weak: order outdoor Wi-Fi extender before Phase 4

---

## Phase 1 — Site Preparation

- [ ] Choose final tank location (level ground, behind wall, accessible for hose refill)
- [ ] Level the ground under tank location if needed
- [ ] Confirm distance from tank to furthest pot — measure tubing runs
- [ ] Identify manifold mounting point (stake or bracket near pump outlet)
- [ ] Plan weatherproof enclosure location (shade preferred; accessible for ESP32 USB)
- [ ] Verify hose reach to tank fill port

---

## Phase 2 — Power System

> **Safety:** Always connect solar panel to charge controller *before* connecting battery.

- [ ] Mount solar panel on south-facing bracket at ~35° tilt
- [ ] Run MC4 cable from panel to charge controller (inside weatherproof enclosure)
- [ ] Connect battery to charge controller (observe polarity carefully)
- [ ] **Verify:** Charge controller LEDs indicate charging state correctly
- [ ] **Measure:** Battery voltage with multimeter (should read 12.6–13.2V when charged)
- [ ] Test 5V USB output from charge controller — power ESP32 temporarily to confirm
- [ ] Coil and secure all cables; label positive and negative leads

**✓ Phase 2 pass criteria:** Panel charges battery; multimeter reads correct voltage; USB powers ESP32.

---

## Phase 3 — Water System

- [ ] Drill bulkhead hole in tank base using hole saw (match bulkhead fitting size)
- [ ] Install bulkhead fitting; apply food-safe silicone sealant; allow to cure 24 hours
- [ ] Install hose bib fitting on top of tank (fill port); seal with thread tape
- [ ] Submerge pump in tank; connect pump outlet to manifold inlet via 1/2" hose
- [ ] Mount manifold on stake near pump; label each port (Pot A through Pot F)
- [ ] Run 1/4" drip tubing from each manifold port to each pot
- [ ] Install adjustable drip emitter at each pot; stake 2–3 inches from plant stem
- [ ] Fill tank with garden hose
- [ ] **Test:** Temporarily connect pump directly to battery — verify flow through all 6 emitters
- [ ] Adjust emitter flow rates per plant (see [03 — Plant Inventory](03-plant-inventory.md))
- [ ] Check all fittings for leaks; tighten or re-seal as needed

**✓ Phase 3 pass criteria:** All 6 emitters flow; no leaks at bulkhead or fittings; emitters adjusted per plant type.

---

## Phase 4 — Automation

- [ ] Flash ESP32 with ESPHome using laptop (USB connection)
  - Configure Wi-Fi credentials
  - Configure Home Assistant API key
  - Define pump switch entity (GPIO → relay)
  - Define 6 moisture sensor entities (via MUX)
  - Define float switch sensor entity (tank level)
- [ ] Wire relay module between ESP32 GPIO and 12V pump circuit
  - Inline fuse (2A) on positive lead
  - Heat-shrink all connections
- [ ] Install soil moisture sensors — one per pot
  - Wire to CD74HC4067 MUX module
  - MUX wired to ESP32 (4 select pins + 1 ADC pin)
- [ ] Install float switch in tank; wire to ESP32 GPIO input
- [ ] **Verify:** All ESP32 entities appear in Home Assistant
- [ ] **Calibrate:** Each soil moisture sensor (dry reading + wet reading in ESPHome config)
- [ ] Build Lovelace dashboard (see [05 — Automation](05-automation-home-assistant.md))
- [ ] Create watering automation in HA (timed trigger + moisture skip + weather skip)
- [ ] **Test:** Trigger automation manually → confirm pump runs → confirm emitters flow → confirm HA logs event

**✓ Phase 4 pass criteria:** HA dashboard shows live sensor readings; manual automation trigger runs pump successfully; watering event logged in HA history.

---

## Phase 5 — Integration Testing & Tuning

Run the system for **one full week** before leaving it unattended. During this period:

- [ ] Observe soil moisture sensor readings vs. visual soil dryness — adjust calibration if needed
- [ ] Observe emitter flow — check for clogs; replace any blocked emitters
- [ ] Confirm skip logic triggers correctly on a rainy day
- [ ] Confirm HA mobile notification fires when tank is low (if float switch installed)
- [ ] Review watering history graph in HA — does runtime match expected volume?
- [ ] Document actual pump runtime per pot needed to achieve target moisture level
- [ ] Photo-document the completed build (add to [`assets/`](../assets/))

**✓ Phase 5 pass criteria:** System runs unattended for 7 days; plants are healthy; all HA automations fire correctly; no leaks or wiring failures.

---

## Post-Season Shutdown (October)

- [ ] Disable automation in HA
- [ ] Drain tank via bulkhead drain fitting
- [ ] Disconnect and store pump (prevents freeze damage)
- [ ] Disconnect battery from charge controller for winter storage
- [ ] Flush drip tubing with clean water; store coiled indoors
- [ ] Document season notes in [Appendix C — Season Summary](../appendices/C-season-summary.md)

---

## Related Documents

- [Appendix A — Parts List](../appendices/A-parts-list.md)
- [04 — System Architecture](04-system-architecture.md)
- [05 — Automation](05-automation-home-assistant.md)
- [08 — Assumptions & Constraints](08-assumptions-and-constraints.md)
