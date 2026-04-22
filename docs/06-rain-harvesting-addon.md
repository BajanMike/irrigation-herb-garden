# 06 — Rain Harvesting Add-On (Optional Design Specification)

> **Status:** Design specification only. Not implemented in the primary Virginia build — the garden site is too far from the house to access a roof downspout. Included for community replication.

---

## Overview

The rain harvesting add-on is a **fully passive, gravity-fed** system requiring no electricity. It connects to an existing roof downspout, filters roof runoff, and feeds clean water into the irrigation tank — automatically shutting off when the tank is full.

The core design uses a **first-flush diverter**, which discards the initial (most contaminated) portion of each rain event before routing cleaner subsequent runoff to the tank.

---

## How It Works — Operation Sequence

```
Rain begins
    │
    ▼
Roof runoff enters downspout
    │
    ▼
First-flush standpipe fills (~1 gallon)
← captures most contaminated initial runoff
    │
    ▼
Standpipe full → subsequent cleaner water diverts to filter
    │
    ▼
Inline mesh filter removes debris, twigs, leaves
    │
    ▼
Filtered water flows into irrigation tank via bulkhead inlet
    │
    ▼
Float valve monitors tank level:
  ├── Tank not full → water flows in
  └── Tank full → float valve closes inlet; water bypasses to original downspout path
    │
    ▼
After rain stops:
First-flush standpipe drains slowly via pinhole at base
→ Ready for next rain event
```

---

## Component Specifications

| Component | Description | Est. Cost |
|-----------|-------------|-----------|
| **Corrugated downspout diverter** | Attaches to existing 2"–4" downspout; diverts flow to tank; auto-bypasses when tank is full | $15–30 |
| **First-flush diverter** | Diverts first ~1 gallon of contaminated roof runoff; 3" PVC standpipe; self-draining via pinhole at base | $10–25 |
| **Inline mesh filter / leaf catcher** | 75–100 micron stainless mesh; removes debris before tank inlet; cleanable without tools | $8–20 |
| **Float valve (tank full shutoff)** | Brass float valve closes inlet when tank reaches capacity; routes overflow to original downspout | $8–15 |
| **PVC pipe & fittings** | 3" diameter collection pipe; food-safe sealants; adapters for downspout → filter → tank inlet | $15–30 |
| **TOTAL** | Full first-flush + filter + diverter system | **$56–120** |

---

## First-Flush Diverter — DIY Construction

A first-flush diverter can be built from standard PVC fittings:

**Materials:**
- 3" diameter PVC pipe, ~18" length (standpipe — holds ~1 gallon)
- 3" PVC tee fitting
- 3" PVC cap with 1/8" pinhole drilled at base (slow drain after rain)
- 3" to 2" reducer (to match downspout)
- PVC primer and cement (food-safe formulation)

**Principle:** Water fills the standpipe first. Once full, the ball in the tee floats and blocks the standpipe inlet, diverting remaining cleaner flow to the filter and tank.

---

## Maintenance Schedule

| Task | Frequency |
|------|-----------|
| Clean inline mesh filter | Start of season + mid-season |
| Inspect float valve for dripping | Annually (replace washer if needed) |
| Check first-flush standpipe for debris | Annually |
| Sanitize tank (diluted white vinegar rinse) | Start of season if algae observed |
| Inspect all PVC joints and seals | Start of season |

---

## Siting Considerations

For gardeners who can implement rain harvesting:

- Tank should be within 10–15 ft of a downspout to minimise pipe runs
- A slight downhill grade (1" per 10 ft minimum) from downspout to tank aids gravity flow
- Ensure overflow path from tank is directed away from foundations
- In climates with freezing winters, drain and disconnect the system before first frost — PVC and float valves can crack when frozen

---

## Water Quality Notes

Roof runoff is **not potable** but is generally safe for vegetable and herb garden irrigation when:
- A first-flush diverter is used to discard initial contaminated runoff
- The roof is asphalt shingle, metal, or tile (avoid roofs with lead flashing or treated wood shingles)
- Water is not applied directly to edible leaves — drip irrigation directs water to soil, not foliage

---

## Related Documents

- [04 — System Architecture](04-system-architecture.md) — tank fittings and bulkhead specs
- [07 — Cost Summary](07-cost-summary.md) — rain harvesting add-on cost line
- [Appendix A — Parts List](../appendices/A-parts-list.md) — optional rain harvesting components
