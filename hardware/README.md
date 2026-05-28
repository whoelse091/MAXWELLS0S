# Tourist Beacon — Hardware

Schematic: [`beacon_schematic.pdf`](beacon_schematic.pdf)

The tourist beacon is the device a hiker carries. One button (`SW1A`) sends an SOS with GPS coordinates over LoRa. No configuration, no display, no pairing.

## Functional blocks

| Ref | Part | Function |
|---|---|---|
| **U1** | RAK3172 (STM32WL) | MCU + LoRa transceiver. Runs the SOS firmware and the radio. |
| **U2** | u-blox SAM-M10Q-00B | GNSS receiver (four constellations, anti-jamming / anti-spoofing). |
| **U3** | TI BQ25185DLHR | Single-cell battery charger (solar / USB input). |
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
- `L_PEAK ≈ 0.724 A` at V_IN = 2.5 V, V_OUT = 3.3 V, I_OUT = 400 mA, L = 1 µH, η ≈ 0.9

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

## BOM (skeleton — fill in package/MPN/qty)

| Ref | Value / Part | Package | Notes |
|---|---|---|---|
| U1 | RAK3172 | module | STM32WL + LoRa |
| U2 | SAM-M10Q-00B | LGA | u-blox GNSS |
| U3 | BQ25185DLHR | — | charger |
| U4 | TPS631010YBGR | — | buck-boost |
| L1 | 1 µH | — | regulator inductor |
| R8 | 600 Ω | — | sets charge current |
| R10, R13 | 220 Ω | — | LED current limit |
| R11, R12 | 100 kΩ | — | battery sense divider |
| C2 | 47 µF | — | regulator output |
| C6 | 100 µF | — | MCU bulk |
| BT1 | backup cell | — | GNSS V_BCKP |
| SW1A | button | — | SOS |
| D2, D3 | LED | — | status |

## Battery

The **tourist beacon** uses a **LiFePO4** cell, charged through the BQ25185 (U3).

The battery chemistry for the **relay/gateway nodes is not yet decided.** Candidates under consideration for cold-weather operation:

- **2S LTO** (e.g. Yinlong 40 Ah) + **BQ24650** MPPT + 10 W solar — charging down to −30 °C.
- **Li-SOCl₂** primary reserve (Tadiran / EVE ER34615) via **LTC4412** OR-ing.

## Open items

- [ ] Relay node power chain (solar charger + battery) schematic.
- [ ] Decide relay/gateway node battery chemistry (see Battery above).
- [ ] Final SOS destination: GSM gateway vs. satellite vs. base station.

## License

Hardware in this directory is licensed under **CERN-OHL-S v2**. See the top-level [`LICENSE`](../LICENSE).
