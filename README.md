<p align="center">
  <img src="assets/LOGOWH.png" alt="Maxwell SOS" width="240">
</p>

<h1 align="center">Maxwell SOS</h1>

<p align="center">
  <b>Emergency comms for the mountains.</b><br>
  Solar-powered, long-range LoRa mesh that carries a hiker's distress call
  across cellular-dark terrain — straight to Mountain Rescue.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/hardware-CERN--OHL--S--2.0-blue">
  <img src="https://img.shields.io/badge/status-work_in_progress-orange">
  <img src="https://img.shields.io/badge/RESILIENCE-FIRST-black">
</p>

---

## ⚠️ Safety disclaimer

Maxwell SOS is an **experimental, open-source project**. It is **not** a certified
safety device and does **not** replace a PLB/EPIRB on 406 MHz (COSPAS–SARSAT).
A LoRa mesh does **not** guarantee message delivery — it depends on repeaters being
in range. Never rely on this device as your only means of rescue. You are responsible
for complying with local ISM-band regulations (EU868 / US915 / etc.).

---

## What is Maxwell SOS

![What is Maxwell SOS](assets/OVERVIEW.jpg)

A long-range, low-power radio mesh that carries a hiker's distress call across terrain
with no cellular coverage — delivered directly to a mountain rescue station over LoRa.
**No GSM. No internet.**

### How it works

1. **The hiker presses SOS.** A small wearable sends a low-power radio call for help.
2. **Repeaters relay the signal.** Solar-powered stations on the slopes hop the SOS from peak to peak.
3. **Mountain Rescue receives it.** Delivered straight to the rescue station over LoRa.

**Satellite fallback:** only *one* repeater in the mesh needs a satellite module —
it provides an uplink for the entire network.

---

## Hardware

Core of the beacon / repeater node:

- **Radio + MCU** — RAK3172 (STM32WL): LoRa transceiver with integrated MCU
- **GNSS** — u-blox SAM-M10Q: position fix for the distress call
- **Solar charging** — TI BQ25185: LiFePO4 charge management
- **Power** — TPS631010 buck-boost + LiFePO4 cell
- **Auto-SOS trigger** — motion / inactivity detection via an IMU finite-state machine

Full bill of materials lives in [`hardware/`](hardware/).

---

## Repository structure

```
maxwell-sos/
├── assets/      logo, renders, photos
├── hardware/    KiCad sources, BOM, fabrication outputs
├── docs/        documentation
├── protocol/    mesh protocol specification
└── LICENSE
```

---

## Status

🚧 Active development. Hardware and protocol are still evolving — expect breaking changes.

---

## License

Hardware design files are licensed under **CERN-OHL-S v2** (strongly reciprocal).
See [`LICENSE`](LICENSE).

---

<p align="center"><sub>RESILIENCE FIRST</sub></p>
