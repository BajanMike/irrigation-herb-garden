# 🌿 Irrigation Home Project Beta — Virginia Off Grid Herb Garden

> **A DIY solar-powered smart drip irrigation system for a 6-pot herb garden, integrated with Home Assistant.**
> Designed, built, and documented in Midlothian, Virginia — Spring/Summer 2026.

---

## What Is This?

This repo documents a complete, replicable off-grid irrigation system built from affordable, widely available components. It is a **trial build** intended to be shared openly with the DIY gardening and Home Assistant community.

The system automates watering for a 6-pot herb garden in a partial-shade backyard setting using:
- A **50-gallon stock tank** as the water reservoir
- A **12V DC solar/battery power system**
- A **drip manifold** delivering precise water per pot
- **Capacitive soil moisture sensors** per pot
- An **ESP32 running ESPHome**, fully integrated with **Home Assistant**

This may also be documented as a **YouTube series** — covering planning, ordering, assembly, season monitoring, and end-of-season review.

---

## 📁 Repository Structure

```
irrigation-herb-garden/
│
├── README.md                          ← You are here
├── CHANGELOG.md                       ← Version history and updates
│
├── docs/                              ← Full design documentation
│   ├── 01-project-overview.md
│   ├── 02-site-and-environment.md
│   ├── 03-plant-inventory.md
│   ├── 04-system-architecture.md
│   ├── 05-automation-home-assistant.md
│   ├── 06-rain-harvesting-addon.md
│   ├── 07-cost-summary.md
│   ├── 08-assumptions-and-constraints.md
│   ├── 09-build-plan.md
│   └── 10-community-and-replication.md
│
├── config/                            ← Code & configuration files
│   ├── esphome/
│   │   └── irrigation.yaml           ← ESP32 ESPHome config (TBD - Phase 4)
│   └── home-assistant/
│       ├── automations.yaml          ← HA watering automations (TBD - Phase 4)
│       └── dashboard.yaml            ← Lovelace dashboard YAML (TBD - Phase 4)
│
├── appendices/
│   ├── A-parts-list.md               ← Consolidated shopping list
│   ├── B-esphome-ha-config.md        ← Config notes & snippets (TBD)
│   └── C-season-summary.md           ← End-of-season results (TBD - Fall 2026)
│
└── assets/                            ← Photos, diagrams, wiring schematics
    └── (photos and diagrams added during build)
```

---

## 🚀 Quick Start — Read the Docs in Order

| # | Document | Description |
|---|----------|-------------|
| 1 | [Project Overview](docs/01-project-overview.md) | Goals, design philosophy, versioning |
| 2 | [Site & Environment](docs/02-site-and-environment.md) | Location, climate, sun, power |
| 3 | [Plant Inventory](docs/03-plant-inventory.md) | Herbs, pot sizes, water requirements |
| 4 | [System Architecture](docs/04-system-architecture.md) | Tank, pump, solar, manifold, algae prevention |
| 5 | [Automation & Home Assistant](docs/05-automation-home-assistant.md) | ESP32, ESPHome, HA dashboard |
| 6 | [Rain Harvesting Add-On](docs/06-rain-harvesting-addon.md) | Optional passive rainwater collection |
| 7 | [Cost Summary](docs/07-cost-summary.md) | Tiered budget estimates, Spring/Summer 2026 |
| 8 | [Assumptions & Constraints](docs/08-assumptions-and-constraints.md) | Documented decisions and open items |
| 9 | [Build Plan](docs/09-build-plan.md) | Phased assembly sequence |
| 10 | [Community & Replication](docs/10-community-and-replication.md) | Adapting this design for your garden |

---

## 💰 Cost at a Glance

| Build Tier | Estimated Total |
|------------|----------------|
| Budget | $145 – $220 |
| Mid-Range *(recommended)* | $235 – $380 |
| Premium | $570 – $770 |

> Prices reflect US retail, Spring/Summer 2026. See [Cost Summary](docs/07-cost-summary.md) for full breakdown.

---

## 🔌 Tech Stack

| Layer | Technology |
|-------|-----------|
| Microcontroller | ESP32-WROOM-32 |
| Firmware | ESPHome |
| Home Automation | Home Assistant |
| Power | 12V LiFePO4 + 10W Solar + MPPT Charge Controller |
| Sensing | Capacitive Soil Moisture × 6, Float Switch |
| Distribution | 6-port barbed manifold + 1/4" drip tubing |

---

## 📸 Build Progress

*Photos and wiring diagrams will be added to [`/assets`](assets/) as the build progresses.*

---

## 🤝 Contributing & Adapting

This project is designed to be **forked and adapted**. If you build your own version:
- Open an [Issue](../../issues) to share your build notes
- Submit a PR with climate adaptations or alternative part suggestions
- See [Community & Replication](docs/10-community-and-replication.md) for adaptation guidance

---

## 📄 License

This project is shared under the [MIT License](LICENSE) — free to use, adapt, and share with attribution.

---

*Rev 1.0 — Spring 2026 | Location: Midlothian, Virginia (Richmond Suburbs)*
