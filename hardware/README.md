# Tourist Beacon — Hardware

Schematic: [`Schematic-maxwell.pdf`](Schematic-maxwell.pdf)

The tourist beacon is the device a hiker carries. One button (`SW1A`) sends an SOS
with GPS coordinates over LoRa. No configuration, no display, no pairing.

> Part of the **Maxwell SOS** project. This document covers the **wearable beacon** only.
> The relay/gateway node is a separate device — see [`../relay-node/`](../relay-node/) (in design).

## Functional blocks

| Ref | Part | Function |
|---|---|---|
| **U1** | RAK3172 (STM32WL) | MCU + LoRa transceiver. Runs the SOS firmware and the radio. |
| **U2** | u-blox SAM-M10Q-00B | GNSS receiver (four constellations, anti-jamming / anti-spoofing). |
| **U3** | TI BQ25185 | Single-cell battery charger (solar / USB input). |
| **U4** | TI TPS631010YBGR | Buck-boost regulator → 3.3 V system rail. |
| **BT1** | Backup cell | GNSS backup supply (`V_BCKP`) for fast re-fix. |
| **SW1A** | Button | SOS trigger (on `PA11/SDA`). |
| **D2 / D3** | LEDs | `LED_SOS` (red/yellow) and `LED_ST` (green/blue) status. |
| **J1 / J2 / J3** | Connectors | Charger in / SWD program header / battery. |

## Key design values

**Charger (U3 — BQ25185)**
- Charge current set by R8: `Ichg = 300 / R8 = 300 / 600 Ω ≈ 0.5 A`
- `Kiset = 300 AΩ`
- Input: +5 V → Output: +BATT

**Regulator (U4 — TPS631010)**
- `L_PEAK ≈ 0.724 A` at V_IN = 2.6 V, V_OUT = 3.3 V, I_OUT = 400 mA, L = 1 µH, η ≈ 0.9

**Battery voltage sense**
- R11 / R12 divider into `BAT_M`
- 2.6 V → 1.3 V, 3.6 V → 1.8 V (scales into the ADC range)

## MCU pin map (RAK3172 / U1)

| Pin | Net | Use |
|---|---|---|
| PA11/SDA | SOS_BUT | SOS button input |
| PB6/UART1_TX, PB7/UART1_RX | TX / RX | UART to GNSS (U2) |
| LED_ST, LED_SOS | LEDs | Status indicators |
| SWDIO / SWCLK (J2) | STM32_PROG | Programming / debug |
| RST, BOOT0 | RST / BOOT | Reset and boot select |

## BOM (skeleton — fill in package / MPN / qty)

| Ref | Value / Part | Package | Notes |
|---|---|---|---|
| U1 | RAK3172 | module | STM32WL + LoRa |
| U2 | SAM-M10Q-00B | LGA | u-blox GNSS |
| U3 | BQ25185 | — | charger |
| U4 | TPS631010YBGR | — | buck-boost |
| L1 | 1 µH | — | regulator inductor |
| R8 | 600 Ω | — | sets charge current |
| R10, R13 | 220 Ω | — | LED current limit |
| R11, R12 | 100 kΩ | — | battery sense divider |
| C2 | 47 µF | — | regulator output |
| C6 | 47 µF | — | MCU bulk |
| C7 | 1 µF | — | MCU decoupling |
| BT1 | backup cell | — | GNSS V_BCKP |
| SW1A | button | — | SOS |
| D2, D3 | LED | — | status |

## Battery

The tourist beacon uses a single **LiFePO4** cell, charged through the BQ25185 (U3).
LiFePO4 is chosen for its safety, flat discharge curve, and cold-weather tolerance —
fitting for a device carried in the mountains.

## Open items

- [ ] Fix `BAT_M` net mismatch (divider midpoint is labelled `BAT_N`) — ADC sense is not connected.
- [ ] Add `BOOT0` pulldown (10 kΩ to GND) — boot level currently undefined.
- [ ] Add filter cap (~100 nF) at the R11/R12 divider node for stable ADC sampling.
- [ ] Confirm RAK3172 antenna: `RF` pin is `No-Connect` — verify the module variant carries an onboard antenna/u.FL.
- [ ] Final SOS destination: GSM gateway vs. satellite vs. base station.

## License

Hardware in this directory is licensed under **CERN-OHL-S v2**.
See the top-level [`LICENSE`](../LICENSE).