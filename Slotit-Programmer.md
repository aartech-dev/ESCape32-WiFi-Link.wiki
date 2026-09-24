# Slot.it Programmer

A single-purpose variant for Slot.it's ESC only: yellow/red-orange theme sampled from the official slot.it logo, a browser-standard system font, a Slot.it-only motor catalog, and no Settings/Music tabs.

Built with `idf.py build -D BRAND=slotit`.

## Connecting

Join the `Slot.it-Programmer` access point and your phone's captive-portal
popup (iOS's Captive Network Assistant, Android's sign-in prompt) opens
automatically. That popup is sandboxed and can't run the full app, so it
shows a minimal landing page instead — tap **Open Configurator** to launch
it in your real browser, where the full app (WebSocket, motor database,
etc.) works normally.

![Slot.it captive-portal landing page](images/slotit-landing.jpg)

## eCom

Same 12 essential parameters as the AART build, but the motor preset dropdown only ever shows Slot.it entries.
The live throttle slider is flanked by a **Stop** button at the zero end and
a **Start** button at the full-throttle end, so both ends of the range are
one tap away. Decreases are ramped down in small steps to limit
regenerative-braking current spikes; increases (Start included) apply
immediately.

![Slot.it eCom tab](images/slotit-ecom.jpg)

## Firmware

Identical OTA update flow to the AART build.

![Slot.it Firmware tab](images/slotit-firmware.jpg)

## Motors

One built-in preset — the **Slot.it 1106**, a 2,000Kv 12-pole motor — tuned from Slot.it's own published test data (`SlotitMotorTestResults.pdf`): `timing=12, freq_min=freq_max=48, duty_spup=duty_rate=20`. Their testing compared timing values of 1, 12, 20, and 31 and found 12 gave the best combination of startup reliability, torque constant, and efficiency.

![Slot.it Motors tab](images/slotit-motors.jpg)

## Wi-Fi

Default SSID is `Slot.it-Programmer` instead of the generic `ESCape32-WiFi-Link`, so it's unambiguous which device you're connecting to.

![Slot.it Wi-Fi tab](images/slotit-wifi.jpg)

## What's not here

The **Settings** (full parameter table) and **Music** (RTTTL editor) tabs are removed entirely for this brand — see the `removeUnbrandedTabs()` function in `main/root.html`.

---
See also: [AART Remora Programmer](AART-Remora-Programmer) · [NSR Programmer](NSR-Programmer) · [Home](Home)
