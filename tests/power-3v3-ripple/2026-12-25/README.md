# +3.3 V rail ripple and switching noise — 2026-12-25

Bench measurement of the +3.3 V rail made by the TPS631010 buck-boost converter (U4)
on the LORASOS board. Pre-compliance / engineering check only, not a standards test.

## Setup

| Item | Value |
|---|---|
| Board | LORASOS (hand-assembled), powered from battery input |
| Load | on-board only: RAK3172 + SAM-M10Q running (no external load) |
| Test point | output capacitor **C2**, probe tip on +, **spring ground** on C2 ground pad |
| Instrument | Hantek DSO2D15 (150 MHz, 1 GSa/s), FW 3.0.1 |
| Coupling | AC |
| Series A | BW limit **20 MHz ON**, 10 mV/div — captures 01–06 |
| Series B | BW limit **OFF** (full bandwidth), 50 mV/div — captures 07–09 |
| Trigger | edge, rising, NORMAL, 8 mV (A) / 18 mV (B) |
| Memory | 40 kpts |

Notes:

- Probe attenuation for series A (01–06) was not recorded (×1 was planned). The scope scales
  readings to the menu setting, and the values agree with the ×10 data, but a repeat is pending.
  If it was ×1, the probe itself limits bandwidth to ~6 MHz, so series A under-reads fast edges.
- Series B (07–09) was taken with the probe at ×10.
- The built-in generator output was off. The `G 10.00MHz` panel on the screen only shows its settings.
- The scope clock is not set, so file timestamps (`dso_01_01_…`) are meaningless.
- Earlier attempts with a long ground clip and no BW limit showed ±100 mV+ spikes clipping the ADC.
  With the spring ground the picture became much cleaner — most of that was probe pickup.

## Results

The converter runs in power-save (PFM) mode at this light load. Two operating patterns were seen,
depending on what the load was doing at the time:

| Pattern | What it looks like | Result |
|---|---|---|
| Low current | single pulses, quiet in between | ±1–2 mV between pulses, pulses ~80.6 kHz (12.4 µs) — measured earlier, see below |
| Higher current | bursts that recharge the output, then a linear sag | sawtooth **~52–55 mV pp**, burst interval **52–63 µs (~16–19 kHz)** |

Switching ringing after every pulse:

| Quantity | BW 20 MHz | Full BW |
|---|---|---|
| Ringing frequency | **~22–24 MHz** | — |
| Ringing amplitude (initial) | ~40 mV pp | **~110–130 mV pp typical, 150–154 mV max** |
| Rail RMS (10 µs/div) | ~11–12 mV (sawtooth pattern) | **~3.3 mV** (low-current pattern) |

### Captures

**Series A** — BW limit 20 MHz, 10 mV/div

#### 01 · Sawtooth overview
<sub>10 µs/div · BW 20 MHz</sub>

<img src="01_sawtooth_overview_10us_bw20.jpg" alt="01 Sawtooth overview" width="720">

PkPk avg **71 mV** / max 102 mV, RMS **~11–12 mV**.

#### 02 · Sawtooth height — Y cursors
<sub>10 µs/div · BW 20 MHz</sub>

<img src="02_sawtooth_cursorY_10us_bw20.jpg" alt="02 Sawtooth height — Y cursors" width="720">

**54.8 mV** on the largest tooth (bottom cursor ~2 mV below the trace → ~52–55 mV).

#### 03 · Burst interval — X cursors
<sub>10 µs/div · BW 20 MHz</sub>

<img src="03_sawtooth_cursorX_10us_bw20.jpg" alt="03 Burst interval — X cursors" width="720">

**62.6 µs → 16.0 kHz** between two bursts.

#### 04 · One switching pulse
<sub>500 ns/div · BW 20 MHz</sub>

<img src="04_pulse_500ns_bw20.jpg" alt="04 One switching pulse" width="720">

Edge spike at t = 0, ringing starts ~0.6–0.7 µs later and lasts ~1 µs. Cursors on this frame are not meaningful.

#### 05 · Width of the first spike
<sub>500 ns/div · BW 20 MHz</sub>

<img src="05_pulse_width_cursorX_500ns_bw20.jpg" alt="05 Width of the first spike" width="720">

**~210 ns**.

#### 06 · Ringing frequency
<sub>100 ns/div · BW 20 MHz</sub>

<img src="06_ringing_freq_cursorX_100ns_bw20.jpg" alt="06 Ringing frequency" width="720">

**42 ns → 23.8 MHz** between adjacent peaks.

---

**Series B** — full bandwidth, probe ×10, 50 mV/div

#### 07 · Ringing amplitude, full bandwidth
<sub>100 ns/div · full BW · ×10</sub>

<img src="07_ringing_cursorY_100ns_fullbw.jpg" alt="07 Ringing amplitude, full bandwidth" width="720">

**130 mV pp** on the first peaks, ~23 MHz.

#### 08 · Ringing statistics, full bandwidth
<sub>100 ns/div · full BW · 204 triggers</sub>

<img src="08_ringing_stats_100ns_fullbw.jpg" alt="08 Ringing statistics, full bandwidth" width="720">

PkPk avg **112 mV**, max **150 mV**.

#### 09 · Rail overview, full bandwidth
<sub>10 µs/div · full BW · 263 triggers</sub>

<img src="09_overview_stats_10us_fullbw.jpg" alt="09 Rail overview, full bandwidth" width="720">

PkPk avg **118 mV**, max **154 mV**, RMS **~3.3 mV**.

The low-current pattern (single pulses at 80.6 kHz, ±1–2 mV between them, spikes ~40 mV pp at BW 20 MHz)
was measured on 2026-12-20 with the same setup; those frames were photographed with a phone and are not stored here.

## Interpretation

- **DC regulation is fine.** Even the worst spikes (~150 mV pp, ~4.5 % of 3.3 V) last only a few hundred ns,
  and the rail RMS is a few mV.
- **Ringing at ~22–24 MHz** is the resonance of the switch node: L1 (1 µH) with the parasitic capacitance
  of the switches and layout. f = 1/(2π√(LC)) gives C ≈ 44 pF. It appears when the inductor current reaches
  zero and the switches open (discontinuous conduction, normal in PFM). It is the main high-frequency
  content on the rail, and the BW 20 MHz limit hides about 2/3 of it.
- **Bursts at ~16–19 kHz** in the higher-current pattern sit at the top of the audible range, and their
  irregular timing spreads energy lower. This is the most likely source of the audible whine from the
  ceramic output capacitors (piezoelectric effect).
- 24 MHz falls inside the conducted-emission range (150 kHz – 30 MHz). Not an issue on an internal rail,
  but worth watching if it reaches external cables (USB charging).

## Open questions / next steps

0. **Unresolved:** in a later run the same evening, statistics showed rare frames clipping at ±250 mV
   (PkPk max 510 mV at 50 mV/div), and one frame at 200 mV/div showed every pulse at ~0.6–0.8 V pp.
   The pulses were the normal ones, so this is most likely a measurement change (ground spring contact
   or probe/menu attenuation mismatch), not the board. Those frames are not included here.
   Re-check with a firm ground and matched ×10 before trusting any value above ~150 mV.

1. **GNSS impact** — compare SAM-M10Q C/N0 and time-to-fix powered from U4 vs. a clean lab supply or LDO.
   If C/N0 drops noticeably, add a ferrite bead + capacitor on the SAM-M10Q supply.
2. Repeat series A and B with the built-in generator **off**, and confirm probe attenuation.
3. Measure at the module supply pins (RAK3172, SAM-M10Q), not only at C2.
4. Measure current per state with a shunt and correlate with the two ripple patterns.
5. Compare with the PFM ripple curves in the TPS631010 datasheet.
