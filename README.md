# Maxwell SOS

**Long-range, low-power radio mesh that carries a hiker's distress call across cellular-dark terrain — straight to Mountain Rescue.**

Maxwell SOS is an open emergency-communications infrastructure for mountainous and remote areas with no cellular or internet coverage. A tourist carries a small wearable beacon; a single button press transmits an SOS together with GPS coordinates over LoRa. Solar-powered relay nodes mounted on slopes hop the message peak to peak until it reaches a rescue station — or, where needed, a single satellite-equipped gateway node uplinks for the whole mesh.

**No GSM. No internet. No user technical knowledge required.**

---

## How it works

1. **The hiker presses SOS** — a small wearable sends a low-power radio call for help.
2. **Repeaters relay the signal** — solar stations on the slopes flood the SOS from node to node.
3. **Mountain Rescue receives it** — delivered directly to the rescue station over LoRa.

A **fallback path** is built in: only *one* repeater needs a satellite module, and it covers the entire mesh. If no LoRa path to the rescue station exists, the SOS is routed to the satellite gateway instead.

![Maxwell SOS overview](docs/What_is_Maxwell_SOS.pdf)

---

## Design philosophy

This project deliberately **does not** use Meshtastic. For a life-safety beacon that must be operated by a non-technical person under stress, complexity is a liability. The design goals are:

- **Minimal protocol.** As few packet types and options as possible — ideally one. No channels, no settings, no menus.
- **Simple relaying.** A lightweight flood-style scheme so any node that hears an SOS passes it on, without routing tables to configure. (Exact mechanism TBD — see Protocol.)
- **Single-button operation** on the tourist device. No pairing, no configuration, no display to read.

The aim is firmware that stays auditable, with few failure modes, and a device usable by anyone.

---

## System architecture

```
[ Tourist beacon ] --LoRa--> [ Relay ] --LoRa--> [ Relay ] --LoRa--> [ Rescue station ]
                                                      |
                                                      +--LoRa--> [ Sat-gateway relay ] --Satellite--> [ Rescue ]
```

| Element | Role | Power |
|---|---|---|
| **Tourist beacon** | Carried by the hiker. Sends SOS + GPS on button press. | LiFePO4 cell (BQ25185 charger) |
| **Relay node** | Fixed, mounted on trees / rock faces. Re-broadcasts SOS packets. | Solar + battery |
| **Gateway node** | One relay with a satellite module for out-of-mesh uplink. | Solar + battery |
| **Rescue station** | Final destination. Receives SOS over LoRa. | Mains / station power |

---

## Repository layout

```
.
├── README.md
├── LICENSE                     # CERN-OHL-S v2 (hardware)
├── hardware/
│   ├── beacon_schematic.pdf    # Tourist beacon — current schematic
│   └── README.md               # BOM, design notes, power budget
├── protocol/
│   └── packet-format.md        # SOS protocol — work in progress (TBD)
└── docs/
    └── What_is_Maxwell_SOS.pdf # System overview infographic
```

---

## Tourist beacon — hardware summary

The beacon schematic (`hardware/beacon_schematic.pdf`) is built around:

- **U1 — RAK3172** (STM32WL-based) — MCU + LoRa transceiver in one module. SWD programming header (J2), SOS button (SW1A) on `PA11/SDA`, status LEDs (`LED_SOS` red/yellow, `LED_ST` green/blue).
- **U2 — u-blox SAM-M10Q-00B** — four-constellation GNSS with jamming/spoofing detection. UART to the RAK3172, backup supply on `V_BCKP` with backup cell BT1.
- **U3 — TI BQ25185DLHR** — single-cell solar/USB charger. `Ichg = 300 / R8(600 Ω) ≈ 0.5 A`, `Kiset = 300 AΩ`. Input on +5V, output +BATT.
- **U4 — TI TPS631010YBGR** — buck-boost to 3.3 V rail (`L_PEAK ≈ 0.724 A` @ V_IN 2.5 V, V_OUT 3.3 V, I_OUT 400 mA, L = 1 µH).
- **Battery voltage sense** — R11/R12 divider into `BAT_M` (2.6 V → 1.3 V, 3.6 V → 1.8 V).
- Connectors: J1 charger input, J3 battery, J2 SWD program header.

See `hardware/README.md` for the full notes and BOM skeleton.

> **Note on chemistry:** the tourist beacon uses a **LiFePO4** cell charged via the BQ25185. The battery chemistry for the **relay/gateway nodes is not yet decided** — candidates being considered for cold-weather operation include an LTO-based pack (2S LTO + BQ24650 MPPT, charging down to −30 °C) and a Li-SOCl₂ primary reserve (via LTC4412 OR-ing).

---

## Protocol

The radio protocol is **not yet finalized** — the firmware is still in development. The intended approach is a lightweight flood-based scheme suited to a single-button SOS device, but the packet format and relay logic are still being worked out. See `protocol/packet-format.md` for the current (placeholder) status.

---

## Status

This is an active, open development project. Current open items:

- [ ] Relay node power-chain schematic (solar + battery)
- [ ] LoRa protocol definition and RAK3172 firmware
- [ ] Final SOS destination decision (GSM gateway vs. satellite vs. base station)
- [ ] Relay/gateway node battery chemistry — not yet decided (candidates: LTO for cold-weather, Li-SOCl₂ reserve)

Contributions, reviews, and field reports are welcome. Please open an issue before large changes.

---

## License

The hardware designs in this repository (schematics, layouts, BOMs, mechanical files) are licensed under the **CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S v2)**. See [`LICENSE`](LICENSE).

In short: you are free to use, study, modify, manufacture, and distribute this hardware, **provided that** you pass on the same freedoms — any modified or derived hardware you make available must also be released under CERN-OHL-S v2, with complete source (design files) and any required notices.

When firmware/software is added later, it will be released under a separate software licence (e.g. **GPL-3.0** or **MIT**), since CERN-OHL-S applies to hardware and is not the right tool for source code.

---

## Disclaimer

Maxwell SOS is experimental safety infrastructure. It has **not** been certified for life-safety use. Radio operation must comply with local LoRa / ISM band regulations (frequency, duty cycle, EIRP) in your jurisdiction. Do not rely on it as a sole means of emergency communication. Use at your own risk.
