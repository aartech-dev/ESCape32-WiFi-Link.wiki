# AART Remora™ Programmer

The full-featured build: dark theme, purple accent, all six tabs, and a built-in motor catalog covering EMAX, Parma, Do-Slot, AMAX, and AART.

Built with the default brand (`BRAND=aart`, or simply omit `-D BRAND=...`).

## Connecting

Join the `ESCape32-WiFi-Link` access point and your phone's captive-portal
popup (iOS's Captive Network Assistant, Android's sign-in prompt) opens
automatically. That popup is sandboxed and can't run the full app, so it
shows a minimal landing page instead — tap **Open Configurator** to launch
it in your real browser, where the full app (WebSocket, motor database,
etc.) works normally.

![AART captive-portal landing page](images/aart-landing.jpg)

## eCom

Quick-select motor presets and the 12 essential parameters for slot car tuning.
The live throttle slider (also on the Settings tab) is flanked by a **Stop**
button at the zero end and a **Start** button at the full-throttle end, so
both ends of the range are one tap away. Decreases — from Stop or from
dragging the slider down — are ramped down in small steps to limit
regenerative-braking current spikes; increases (Start included) apply
immediately.

![AART eCom tab](images/aart-ecom.jpg)

## Firmware

OTA firmware/bootloader update, write-protection control, and revision info.

![AART Firmware tab](images/aart-firmware.jpg)

## Motors

The full built-in + user-editable motor database.

![AART Motors tab](images/aart-motors.jpg)

## Wi-Fi

Access point SSID/password configuration. Default SSID: `ESCape32-WiFi-Link`.

![AART Wi-Fi tab](images/aart-wifi.jpg)

## Settings

The complete ESCape32 parameter table — every field the firmware exposes.

![AART Settings tab](images/aart-settings.jpg)

## Music

RTTTL startup-melody editor with volume control.

![AART Music tab](images/aart-music.jpg)

---
See also: [NSR Programmer](NSR-Programmer) · [Slot.it Programmer](Slotit-Programmer) · [Home](Home)
