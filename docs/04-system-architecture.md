# 04 — System Architecture & Components

The system is organized into five functional subsystems. Each is independently serviceable and testable.

```
[RAIN / HOSE FILL]
        │
        ▼
  ┌─────────────┐     ┌──────────────────────┐
  │  50-gal     │     │  Solar Panel (10–20W) │
  │  Stock Tank │     │         │             │
  └──────┬──────┘     │  Charge Controller    │
         │            │         │             │
    [12V DC Pump]     │   LiFePO4 Battery     │
         │            │         │             │
         ▼            └─────────┼─────────────┘
  ┌─────────────┐               │ 12V DC Power
  │  6-Port     │◄──────────────┘
  │  Manifold   │
  └──┬──┬──┬───┘
     │  │  │  (×6 lines)
     ▼  ▼  ▼
  [Adjustable Drip Emitters — one per pot]
     │  │  │
  [Soil Moisture Sensors — one per pot]
     │  │  │
     └──┴──┴──► [ESP32 + ESPHome] ──Wi-Fi──► [Home Assistant]
```

---

## 4.1 Water Storage — Tank

- **Primary selection:** Rubbermaid 50-gallon agricultural stock tank (~$45–55)
  - Available at Tractor Supply, Rural King, or Amazon
- **Colour:** Black or dark green — **opaque is essential** to inhibit algae growth
- **Fittings required:**
  - 3/4" bulkhead fitting at base (for pump inlet or gravity drain)
  - 1" top fill port with threaded hose bib cap (for garden hose filling)
- **Fill method:** Standard garden hose via top-fill port
- **Tank cover:** Loose-fitting lid or UV-resistant cover — prevents debris and reduces evaporation
- **Placement:** Level ground behind retaining wall; hidden from driveway; accessible for refill and maintenance

> **Capacity check:** At 1.8 gal/day average delivery, a 50-gal tank lasts ~27 days without any refill or rainfall. With weather-based skip logic, this extends significantly.

---

## 4.2 Pump

| Spec | Value |
|------|-------|
| Type | 12V DC submersible or inline pump |
| Flow requirement | 100–300 L/hr (pots need very low flow) |
| Recommended | VIVOSUN or generic brushless 12V submersible, 240 L/hr |
| Cost | $10–20 |
| Duty cycle | Intermittent — minutes per day only |
| Control | Relay module switched by ESP32 GPIO pin |
| Protection | Inline 2A automotive fuse on positive lead; heat-shrink all connections |

> **Sizing note:** The pump only needs to overcome ~2–3 ft of head to reach the pots. Do not over-spec — a smaller pump runs quieter, draws less battery current, and extends battery life significantly.

---

## 4.3 Solar Power System

### Solar Panel

| Spec | Baseline | Recommended Upgrade |
|------|----------|---------------------|
| Wattage | 10W | 20W |
| Type | Monocrystalline | Monocrystalline |
| Cost | $20–35 | $35–55 |
| Mounting | South-facing stake or fence bracket, ~35° tilt | Same |
| Connector | MC4 standard | MC4 standard |

> Virginia latitude is ~37°N. A panel tilt of 35–40° facing due south maximises annual yield. For a summer-only system, a flatter angle (20–25°) can be slightly better for the June–September peak.

### Charge Controller

| Spec | Detail |
|------|--------|
| Type | MPPT preferred over PWM for partial-shade performance |
| Rating | 10A (sufficient for 10–20W panel + 12Ah battery) |
| Recommended | Renogy Wanderer 10A or equivalent MPPT unit |
| Cost | $18–30 |
| Key features | Low-voltage disconnect (LVD); USB 5V output for ESP32 power; charging LEDs |

### Battery

| Spec | Detail |
|------|--------|
| Chemistry | **LiFePO4 strongly preferred** over lead-acid |
| Capacity | 12Ah 12V (144Wh usable) |
| Cost | $45–65 |
| Why LiFePO4 | 2000+ cycle life; no off-gassing; performs well in heat; lighter weight |
| Alternative | 7Ah SLA (sealed lead-acid) — cheaper but shorter life, worse in summer heat |

#### Power Budget Estimate

| Consumer | Draw | Daily Runtime | Daily Energy |
|----------|------|---------------|-------------|
| ESP32 + relay (idle) | ~0.5W | 24 hrs | ~12 Wh |
| 12V DC pump | ~15W | ~5 min | ~1.25 Wh |
| UV-C unit (optional) | ~3W | 30 min | ~1.5 Wh |
| **Total** | | | **~15 Wh/day** |

A 12Ah (144Wh) battery provides ~9 days of reserve with **zero solar input** — comfortable for a string of overcast days. A 10W panel in 4 peak sun hours generates ~40Wh/day, far exceeding the 15Wh daily need.

---

## 4.4 Water Distribution — Manifold & Drip System

### Design Principle: Parallel Manifold (Not Series)

Running hoses **in series** (daisy-chain) creates unequal pressure at each pot — plants at the end of the chain receive less water. A **centralised manifold** delivers equal pressure to all pots regardless of hose length.

```
Pump Output
    │
    ▼
[6-Port Manifold]
  ├── Port 1 → Pot A (Thai Chili + Basil)
  ├── Port 2 → Pot B (Habanero #1)
  ├── Port 3 → Pot C (Habanero #2)
  ├── Port 4 → Pot D (Dill + Basil)
  ├── Port 5 → Pot E (Rosemary)
  └── Port 6 → Pot F (German Thyme)
```

### Components

| Component | Spec | Cost |
|-----------|------|------|
| Manifold | 6-outlet poly or brass barbed, 1/2" inlet × 1/4" outlets | $12–25 |
| Distribution tubing | 1/4" polyethylene drip tubing | ~$0.10/ft |
| Drip emitters | Adjustable 0–2 GPH per pot (or 0.5 GPH pressure-compensating) | $1–3 each |
| Emitter stakes | Barbed stakes to hold emitter at root zone | Included in most kits |
| Manifold mount | Zip-tied to stake or bracket near pump; label each port | — |

### Installation Notes

- Route 1/4" tubing from each manifold port to the respective pot
- Insert adjustable emitter at pot end; stake 2–3 inches from plant stem, directed at root zone
- Label manifold ports with pot ID (e.g., masking tape + permanent marker) for easy maintenance
- Secure tubing runs with garden staples or zip ties to prevent tripping hazards

---

## 4.5 Algae Prevention

| Method | Priority | Cost | Notes |
|--------|----------|------|-------|
| **Opaque tank (black/dark green)** | **Primary — always do this** | $0 (built-in) | Eliminates light needed for algae; the single most effective measure |
| UV-C inline sterilizer | Optional secondary | $15–22 | 3–5W unit on 30-min daily recirculation loop; very effective |
| Food-safe hydrogen peroxide | Optional tertiary | ~$2/season | 1 tsp 3% H2O2 per 10 gallons, monthly; safe for edible herbs |
| **Avoid:** chemical algaecides | — | — | Not safe for edible herb irrigation systems |

> For most deployments, an opaque tank alone will be sufficient. Add the UV-C unit if the tank receives any direct sunlight or if algae is observed during the first season.

---

## Related Documents

- [03 — Plant Inventory](03-plant-inventory.md) — emitter flow rate targets per plant
- [05 — Automation](05-automation-home-assistant.md) — pump control wiring
- [07 — Cost Summary](07-cost-summary.md) — full component pricing
- [Appendix A — Parts List](../appendices/A-parts-list.md) — consolidated shopping list
