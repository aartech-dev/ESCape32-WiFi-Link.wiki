# ESCape32-WiFi-Link

Web-based wireless programmer for the ESCape32 ESC family, running on an ESP32-S2 Wi-Fi module. Any browser on any device connects without installing an app — no cables, no drivers.

This one source tree builds three branded products, selected at build time via the `BRAND` CMake variable (see [`main/CMakeLists.txt`](https://github.com/aartech-dev/ESCape32-WiFi-Link/blob/master/main/CMakeLists.txt)):

| Brand | Page | Purpose |
|---|---|---|
| **AART** | [AART Remora Programmer](AART-Remora-Programmer) | Full-featured programmer for the Remora™ eCom board — all tabs, all vendors' motors, full parameter table |
| **NSR** | [NSR Programmer](NSR-Programmer) | Single-purpose programmer for NSR's ESC only — NSR-only motor catalog, no Settings/Music tabs |
| **Slot.it** | [Slot.it Programmer](Slotit-Programmer) | Single-purpose programmer for Slot.it's ESC only — Slot.it-only motor catalog, no Settings/Music tabs |

## Getting started

- **Prebuilt binaries**: see the [latest release](https://github.com/aartech-dev/ESCape32-WiFi-Link/releases/latest) — one flashable image per brand
- **Build from source**: see the main [README](https://github.com/aartech-dev/ESCape32-WiFi-Link#readme)
- **Desktop simulation**: `python3 mock_server.py --brand aart`, `--brand nsr`, or `--brand slotit` — no ESP32 required

## Release automation

Pushing a git tag triggers [`.github/workflows/release.yml`](https://github.com/aartech-dev/ESCape32-WiFi-Link/blob/master/.github/workflows/release.yml), which builds all three brands and attaches every binary to a single GitHub Release automatically.
