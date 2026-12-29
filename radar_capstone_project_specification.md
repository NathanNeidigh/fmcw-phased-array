# 2.4 GHz FMCW 4×4 MIMO Phased Array Radar — System Specification

**Status:** RF Front-End & Staggered-Chirp Waveform Locked (Rev 1.2)  
**Band / Regulatory:** FCC Part 97 Amateur Radio (13 cm band, 2390–2450 MHz)  
**IEEE Radar Classification:** S-Band (2–4 GHz) / ITU-R Band 9 UHF

---

## 1. Core Radar & Staggered Waveform Parameters

| Parameter | Frame A (Fast Chirp) | Frame B (Long Chirp) | Combined / System Notes |
|---|---|---|---|
| **Center Frequency ($f_0$)** | 2.42 GHz | 2.42 GHz | Within 2390–2450 MHz amateur allocation |
| **Sweep Bandwidth ($B$)** | 60 MHz (~56 MHz w/ guards) | 60 MHz (~56 MHz w/ guards) | $\Delta R = c/2B = 2.50\text{ m}$ (2.68 m at 56 MHz) |
| **Chirp Duration ($T_c$)** | **0.75 ms** | **1.00 ms** | Alternating frame-to-frame (3:4 coprime TDM ratio) |
| **TDM Frame Period ($4T_c$)** | **3.00 ms** | **4.00 ms** | 4-TX sequential TDM-MIMO ($\text{TX}_1 \rightarrow \text{TX}_4$) |
| **ADC Samples / Chirp ($N$)** | 144 samples (pad to 256) | 192 samples (pad to 256) | At 192 kHz sample rate (96 kHz Nyquist IF) |
| **Max Unambiguous Range ($R_{\max}$)** | **180 m** | **240 m** | **240 m** unambiguous range across frame pair |
| **Max Unambiguous Velocity ($v_{\max}$)** | $\pm 10.33\text{ m/s}$ (single) | $\pm 7.75\text{ m/s}$ (single) | **$\pm 31.0\text{ m/s}$ (~69 mph)** via CRT unwrapping |
| **Array Configuration** | 4 TX × 4 RX TDM-MIMO (16 virtual) | Collinear virtual spacing $d = \lambda/2 \approx 6.15\text{ cm}$ |
| **Angular Resolution ($\theta_{3\text{dB}}$)** | ~6.3° broadside | ~92 cm virtual aperture |
| **Transmit Power (Conducted)** | 1 W to 2 W (+30 to +33 dBm) | Option A (5 V rail); well below 1.5 kW PEP Part 97 ceiling |
| **Receiver Sensitivity ($P_{r,\min}$)** | -110 to -118 dBm (post-integration) | ~-100 dBm unprocessed IF floor; detects 1 m² RCS past 100–200 m |

---

## 2. Hardware Architecture (Single-Board 4×4 RF + Bridge)

* **Board Topology:** Single 4-layer FR-4 PCB housing all 4 TX channels, 4 RX channels, RF synthesizer, ADCs, and RP2350 bridge (controlled-impedance stackup such as JLC04161H-7628 or 3313, 50 Ω CPWG traces, ENIG finish).
* **Antennas (8× Off-the-Shelf via SMA):**
  * 8× **50 Ω SMA Female edge-launch jacks** mounted on the PCB (4 TX, 4 RX) for external antennas and direct VNA/test gear connection (no external matching transformers required).
  * *Polarity check:* Standard SMA Female accepts SMA Male plugs; use SMA-to-RP-SMA adapters if off-the-shelf Wi-Fi antennas use RP-SMA.
* **TX Chain (Option A — ~2 W / +33 dBm):**
  * **Synthesizer:** **ADF4158** Fractional-N PLL with integrated chirp ramp engine + **25 MHz or 26 MHz TCXO** reference into $\text{REF}_{\text{IN}}$ ($f_{\text{PFD}} \le 32\text{ MHz}$). Set prescaler to **4/5** ($N_{\text{MIN}} = 23$) for 2.4 GHz operation.
  * **External VCO & Loop Filter:** 2.4 GHz VCO (2350–2500 MHz) feeding $\text{RF}_{\text{IN}}\text{A}$ at -15 to 0 dBm, with a passive/active loop filter (~150–200 kHz BW via ADIsimPLL) to cleanly track both $60\text{ GHz/s}$ and $80\text{ GHz/s}$ ramp slopes.
  * **LO Distribution Tree:** LO buffer amplifier (+15 to +16 dBm) driving a 1:4 Wilkinson power divider to feed **+7 dBm** to all four SIM-83+ mixers (with **2 dB resistive attenuator pads** on each mixer LO input).
  * **PA (Option A):** 5 V GaAs MMIC PA — **Skyworks SKY65135-21** (primary: 2.4–2.5 GHz, 33.5 dB gain, +31 dBm linear 802.11b / +32–33 dBm saturated CW) or **SKY65174-21** (2.4–2.5 GHz, 35 dB gain, +27 dBm linear / ~+32 dBm CW; LTB/discontinued, verify stock). Powered from a dedicated, LC-filtered 5 V rail (~0.8–1.2 A budget).
  * **TX Switch:** SP4T RF switch (rated ≥ +33 dBm) toggling $\text{TX}_1 \rightarrow \text{TX}_4$ strictly during chirp flyback/idle time.
* **RX Chain (×4 Parallel Channels):**
  * **Front-End Protection:** Bandpass filter / PIN-diode limiter placed directly at the SMA input.
  * **Dedicated RX LNA:** **Mini-Circuits PGA-103+** (SOT-89, 50 MHz–4.0 GHz, +5 V / ~97 mA typ, ~11 dB gain and ~0.9 dB NF at 2 GHz, +22.5 dBm OP1dB / +45 dBm OIP3). High input P1dB prevents saturation from direct TX-to-RX leakage.
  * **Impedance Matching Pad:** **2 dB resistive attenuator pad** on the RF port between the LNA and mixer (and on the LO port) to tame the SIM-83+'s 2.3–3.2:1 low-band VSWR down to ~1.7:1.
  * **Mixer:** **Mini-Circuits SIM-83+** passive double-balanced diode ring mixer (Level 7, +7 dBm LO, 2300–8000 MHz RF/LO, **DC–3000 MHz IF**, ~6.3–6.6 dB conversion loss and 34–38 dB L-R isolation at 2.3–2.5 GHz).
  * **Baseband IF Conditioning (Per Channel):** 50 Ω IF termination + DC-blocking capacitor (~10–50 Hz corner to strip static TX-to-RX leakage) → low-noise fully differential op-amp (e.g., **OPA1632** or **THS4521**) providing **20–26 dB gain** and a **2nd-order active LPF (~100–120 kHz cutoff)** for anti-aliasing above the 96 kHz Nyquist limit.
* **ADC Stage (High Dynamic Range):**
  * **2× TI TAA5242IRGER** (2-channel stereo audio ADCs, 24-pin VQFN, **119 dB differential dynamic range**, 24/32-bit, 5 kΩ ±20% input impedance).
  * Configured via **MD0–MD6 resistor straps** (no I²C/SPI boot driver required) in **Target TDM Mode** (`MD0` to GND via 4.7 kΩ), **4-channel daisy-chain** at **192 kHz**, using the low-latency decimation filter (`MD2=High, MD1=High`).
  * All 4 channels share a single common **BCLK** (24.576 MHz for 32-bit × 4 slots) and **FSYNC** (192 kHz) for simultaneous, phase-coherent sampling.
  * Digital HPF kept at lowest cutoff (~4 Hz at 192 kHz) to preserve near-zero-range beat tones.
* **Bridge & Host Interface:**
  * **RP2350** captures the 4-channel TDM stream, alternates ADF4158 `CLK1`/`STEP` registers between Frame A ($0.75\text{ ms}$) and Frame B ($1.00\text{ ms}$) during inter-frame idle gaps, synchronizes SP4T TX switching, and tags each SPI frame header (`frame_type`) sent to the **Raspberry Pi 4**.
  * **Initial Mode (No Offloading):** Raw pass-through of TDM/chirp frames to the Pi 4.
  * **Future Upgrade Path (Firmware-Only):** 1D Range FFT / DC removal can be offloaded to the RP2350 later with **no PCB or wiring changes**.

---

## 3. DSP & Visualization Pipeline (Raspberry Pi 4)

Because the RP2350 starts in pass-through mode, the **Raspberry Pi 4** initially executes the full 6-stage signal processing pipeline (with frame-to-frame CRT velocity unwrapping) and UI rendering:

1. **TDM-MIMO Demux & DC/Clutter Removal:** Separate chirps by active TX ($\text{TX}_1 \dots \text{TX}_4$) into 16 virtual channels using `frame_type` ($0.75\text{ ms}$ vs. $1.00\text{ ms}$); subtract chirp mean (MTI background subtraction) to strip DC/TX-to-RX leakage.
2. **Windowing & 1D Range FFT (Fast-Time):** Apply Hann/Blackman window across chirp samples (144 or 192 samples, zero-padded to $N = 256$) and compute real-to-complex Range FFT per virtual channel, scaling frequency bins to range using the active frame's chirp slope $S$.
3. **2D Doppler FFT (Slow-Time):** Apply window and complex FFT across $M$ chirps per TX (e.g., $M = 32$ or $64$) for every range bin.
4. **Dual-Frame CRT Velocity Unwrapping:** Associate range-angle detections across consecutive Frame A ($0.75\text{ ms}$) and Frame B ($1.00\text{ ms}$) pairs and solve the 3:4 Chinese Remainder Theorem fold congruence to recover unambiguous velocity up to **$\pm 31.0\text{ m/s}$**.
5. **TDM-MIMO Doppler Phase Compensation & 16-Element Beamforming:** Apply unwrapped velocity phase correction ($\Delta\phi = 2\pi f_{d,\text{true}} T_c$) to virtual channels 5–16, multiply by the 16-element boresight calibration vector ($w_{\text{cal}}[k]$), and run a zero-padded 64-point Angle FFT (or Capon/MUSIC).
6. **2D CFAR Detection & Display:** CA-CFAR / OS-CFAR thresholding on the Range-Doppler map, peak grouping, and real-time polar/heatmap plotting on the Pi 4.

---

## 4. Power, Regulatory & Engineering Standards

* **Power Supply:** Dedicated, LC-filtered 5 V rail (~1.0–1.2 A budget for TX PA + ~0.4 A for 4× PGA-103+ LNAs) isolated from analog 3.3 V rails feeding the ADF4158, VCO, and TAA5242 ADCs.
* **Thermal & Layout:** Stitch thermal vias under all exposed ground paddles (ADF4158, SKY65135-21 PA, PGA-103+ ground tabs, TAA5242 ADCs). Length-match all 4 RX and 4 TX 50 Ω CPWG traces within **±0.5 mm** ($\approx 1.5^\circ$ at 2.42 GHz). Stabilize TAA5242 `MD0–MD6` and power rails **≥ 2 ms before** starting `BCLK`/`FSYNC`.
* **Part 97 Compliance:** Licensed control operator present during transmission; transmit amateur callsign ID every 10 minutes; keep sweep strictly within 2390–2450 MHz.
* **Key Reference Standards:** IEEE Std 686 (Radar Definitions), IEEE Std 521 (Band Designations), IEEE Std 145/149 (Antennas & Measurements), IPC-2221/2141 (Controlled Impedance PCB), IEEE Std 287 (SMA Connectors), Philips/NXP I²S & TI TDM Audio Conventions.
```[cite: 1, 39, 92, 93, 94, 95, 96, 99, 100]
