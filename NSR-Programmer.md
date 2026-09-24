# NSR Programmer

A single-purpose variant for NSR's ESC only: white/red/black theme, a browser-standard system font, an NSR-only motor catalog, and no Settings/Music tabs.

Built with `idf.py build -D BRAND=nsr`.

## Connecting

Join the `NSR-Programmer` access point and your phone's captive-portal
popup (iOS's Captive Network Assistant, Android's sign-in prompt) opens
automatically. That popup is sandboxed and can't run the full app, so it
shows a minimal landing page instead — tap **Open Configurator** to launch
it in your real browser, where the full app (WebSocket, motor database,
etc.) works normally.

![NSR captive-portal landing page](images/nsr-landing.jpg)

## eCom

Same 12 essential parameters as the AART build, but the motor preset dropdown only ever shows NSR entries.
The live throttle slider is flanked by a **Stop** button at the zero end and
a **Start** button at the full-throttle end, so both ends of the range are
one tap away. Decreases are ramped down in small steps to limit
regenerative-braking current spikes; increases (Start included) apply
immediately.

![NSR eCom tab](images/nsr-ecom.jpg)

## Firmware

Identical OTA update flow to the AART build.

![NSR Firmware tab](images/nsr-firmware.jpg)

## Motors

Two built-in presets — **High Performance** and **Softer Acceleration** — each covering both the 2,000Kv and 6,000Kv 12-pole motors. The two profiles differ only in `duty_rate` (20 vs. 5), trading peak current and acceleration roughly 2:1 (measured: ~28A/47,620rpm@100ms vs. ~12A/20,000rpm@100ms).

![NSR Motors tab](images/nsr-motors.jpg)

## Wi-Fi

Default SSID is `NSR-Programmer` instead of the generic `ESCape32-WiFi-Link`, so it's unambiguous which device you're connecting to.

![NSR Wi-Fi tab](images/nsr-wifi.jpg)

## What's not here

The **Settings** (full parameter table) and **Music** (RTTTL editor) tabs are removed entirely for this brand — see the `removeUnbrandedTabs()` function in `main/root.html`.

---
See also: [AART Remora Programmer](AART-Remora-Programmer) · [Slot.it Programmer](Slotit-Programmer) · [Home](Home)
