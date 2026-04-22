# Appendix B — ESPHome & Home Assistant Configuration

> **Status:** Placeholder — to be populated during Phase 4 of the build.

This appendix will include the complete configuration files for the automation system. The actual YAML files live in [`config/`](../config/) and are referenced here with explanatory notes.

---

## What Will Be Here

### ESPHome Configuration

Full YAML for [`config/esphome/irrigation.yaml`](../config/esphome/irrigation.yaml), covering:

- Wi-Fi credentials (template — do not commit real credentials)
- Home Assistant API integration
- OTA update configuration
- Pump relay switch entity (GPIO → relay module)
- 6× soil moisture sensor entities via CD74HC4067 multiplexer
  - Calibrated dry/wet values per sensor
  - Percentage output mapped to HA sensor
- Float switch sensor entity (tank level: full / low)
- Optional: UV-C relay entity (if installed)

### Home Assistant Automations

Full YAML for [`config/home-assistant/automations.yaml`](../config/home-assistant/automations.yaml), covering:

- **Morning watering automation** (time trigger + multi-condition skip logic)
  - Soil moisture skip condition
  - Weather/rain forecast skip condition (OpenWeatherMap integration)
  - Pump run duration calculation
  - Post-action logging
- **Low tank alert automation** (float switch trigger → mobile notification)
- **Manual override confirmation** (optional safety check before extended manual pump run)

### Lovelace Dashboard

Full YAML for [`config/home-assistant/dashboard.yaml`](../config/home-assistant/dashboard.yaml), covering:

- Soil moisture gauge grid (6 pots)
- Pump manual switch card
- Tank level indicator card
- 7-day watering history graph
- Weather forecast card
- Total water delivered statistic card

---

## Security Note

**Never commit Wi-Fi passwords, API keys, or Home Assistant tokens to a public repository.**

Use ESPHome's `secrets.yaml` pattern:

```yaml
# In esphome/secrets.yaml (add this file to .gitignore)
wifi_ssid: "YourNetworkName"
wifi_password: "YourPassword"
ha_api_key: "your_api_encryption_key"

# In irrigation.yaml, reference like this:
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

Add `config/esphome/secrets.yaml` to your `.gitignore` file.

---

*This appendix will be updated once hardware is assembled and configurations are tested in Phase 4.*
