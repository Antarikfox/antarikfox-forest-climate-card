![FOREST CLIMATE in a simulated Home Assistant dashboard](preview.webp)

# 🌿 FOREST CLIMATE

**A living, forest-inspired climate instrument for Home Assistant · by Antarikfox**

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://github.com/hacs/default/pull/15118) · [![Latest release](https://img.shields.io/github/v/release/Antarikfox/antarikfox-forest-climate-card)](https://github.com/Antarikfox/antarikfox-forest-climate-card/releases/latest)

[Русская документация](README.ru.md) · Dashboard card

FOREST CLIMATE turns real room temperature and humidity readings into a mechanical, forest-themed instrument. A transparent background lets the card blend into your dashboard. The entire card, including the WebP artwork, is bundled in one JavaScript file: no separate images, fonts, CDN or build step required.

The preview above shows simulated sensor values. In Home Assistant, the card reads the configured entities.

## Features

- Live temperature (°C), relative humidity (%) and optional CO₂ (ppm).
- Animated temperature and humidity rings, trend arrows and a six-segment comfort indicator.
- Floating pollen, a humidity-triggered condensation effect and status lighting.
- Custom comfort thresholds, size, glow and animation settings.
- Searchable entity selectors in the visual editor.
- Seven interface languages: English, Russian, German, French, Spanish, Japanese and Simplified Chinese. `auto` follows Home Assistant's language; unsupported languages fall back to English.
- Optional history for 6, 12, 24 or 48 hours, using Home Assistant's recorded data.
- By default, only the instrument is displayed. No extra control panel or graph is shown.
- Embedded WebP artwork and transparent drop textures; vector gauges and CSS animations remain dynamic.

Condensation is a decorative humidity warning, not a measurement of actual condensation. The comfort indicator uses configurable thresholds, not a clinical air-quality assessment.

## Installation with HACS

1. Open **HACS** in Home Assistant and search for **FOREST CLIMATE**.
2. Select the card and click **Download**. Refresh the dashboard when prompted.
3. Edit your dashboard, add **FOREST CLIMATE · by Antarikfox**, and select your temperature and humidity entities in the visual editor.

The card has been accepted into the HACS default catalog. No custom repository is needed. If it is not yet visible, allow HACS to refresh its catalog.

If the resource is not registered automatically, add `/hacsfiles/antarikfox-forest-climate-card/antarikfox-forest-climate-card.js` as a JavaScript module (assuming the repository is named `antarikfox-forest-climate-card`).


## Manual installation

1. Download `antarikfox-forest-climate-card.js` from the repository or the release assets.
2. Copy it to `/config/www/forest-climate/antarikfox-forest-climate-card.js`.
3. In **Settings → Dashboards → Resources** (the menu may require Advanced Mode), add the following resource as **JavaScript module**:

   ```yaml
   url: /local/forest-climate/antarikfox-forest-climate-card.js?v=280
   type: module
   ```

4. Refresh the browser and add a manual card using the example below.

No external PNG or WebP files need to be copied. Do not register both a manual and a HACS copy of the module at the same time.

## Minimal configuration

```yaml
type: custom:antarikfox-forest-climate-card
name: Living room
temperature_entity: sensor.living_room_temperature
humidity_entity: sensor.living_room_humidity
language: auto
```

Replace the example entity IDs with your own sensors. A CO₂ sensor is optional. The visual editor can select entities without manually entering their IDs.

## Extended configuration

```yaml
type: custom:antarikfox-forest-climate-card
name: Living room
language: en
temperature_entity: sensor.living_room_temperature
humidity_entity: sensor.living_room_humidity
co2_entity: sensor.living_room_co2
temperature_min: 0
temperature_max: 40
temperature_low: 18
temperature_high: 27
humidity_low: 35
humidity_high: 65
co2_high: 1200
scale: 100
glow: 100
reading_shift_x: 0
effects: true
outer_rings: true
condensation: true
pollen: true
pollen_count: 20
show_trends: true
inline_details: false
show_graph: false
history_hours: 24
```

Omit `co2_entity` if you do not have one. Enable `inline_details` to allow the in-card history and information panel. History depends on the Home Assistant Recorder/History integration. `show_graph` only opens the graph initially when `inline_details` is enabled. The `image` setting can optionally point to compatible custom artwork; leave it unset to use the embedded graphic. User-defined room names and entity names are not translated.

## Languages

| Language | YAML value |
| --- | --- |
| Home Assistant language | `auto` |
| English | `en` |
| Русский | `ru` |
| Deutsch | `de` |
| Français | `fr` |
| Español | `es` |
| 日本語 | `ja` |
| 简体中文 | `zh` |

## Upgrade from 2.7

Replace the JavaScript file and refresh the resource URL/cache. The former default `/local/forest-climate/forest-climate-art.png` path (including cache-busting suffixes) is migrated automatically. Remove other obsolete image overrides if you want to use the bundled artwork. Old separate asset files are no longer required. The card type and sensor configuration remain unchanged.

## Troubleshooting

- **Custom element doesn't exist:** verify the resource URL, `.js` extension and resource type `module`; reload the dashboard. Avoid registering multiple versions of the same card.
- **No readings:** verify the selected entity IDs and sensor availability. The card expects humidity in percent; Fahrenheit temperature readings are converted to Celsius.
- **No history:** enable inline details and check that Recorder stores the selected sensors.

## Validation

The 2.8.0 bundle was syntax-checked and exercised in Chromium with simulated Home Assistant data, including all seven languages, high humidity, unavailable sensors, the visual editor, standalone asset loading and legacy artwork migration. Live Home Assistant and HACS installation have not yet been independently verified for this release.

**FOREST CLIMATE · by Antarikfox**