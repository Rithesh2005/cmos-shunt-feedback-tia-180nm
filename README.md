# Inverter-Based Shunt-Feedback Transimpedance Amplifier (180 nm CMOS)

**Author:** R S Rithesh (`CH.EN.P2VID26009`)  
**Programme:** M.Tech VLSI Design, Amrita Vishwa Vidyapeetham  
**Technology & EDA Tools:** UMC 180 nm CMOS (`VDD = 1.8 V`) | Cadence Virtuoso, Spectre, ViVA XL

---

## 1. Overview
This repository presents the **Phase 1 schematic design, hand analysis, and Spectre verification** of a low-power, high-bandwidth **CMOS inverter-based shunt-feedback transimpedance amplifier (TIA)** for a **1 Gb/s NRZ optical receiver front-end** interfacing with a photodiode junction capacitance of `Cpd = 0.5 pF` (`500 fF`).

Using a self-biased complementary push-pull CMOS inverter (`Wn = 16 um`, `Wp = 44 um`, `L = 180 nm`) with a `2.2 kΩ` resistive shunt-feedback loop (`Rf`), the circuit achieves **current reuse** (`gm,eff = gm1 + gm0 = 13.897 mS`) on a single `1.853 mA` DC branch (`3.335 mW`), eliminating auxiliary biasing networks while reducing closed-loop input impedance to `122.6 Ω`.

---

## 2. Circuit Schematic & Architecture

![Closed-Loop Inverter-Based Shunt-Feedback TIA Schematic](images/01_tia_schematic.png)

### Key Design Equations
* **Open-Loop Inverter Gain:** $A = (g_{m1} + g_{m0}) \cdot (r_{o1} \parallel r_{o0}) = 16.94\text{ V/V}\;(24.58\text{ dB})$
* **Closed-Loop DC Transimpedance & Input Resistance:** $Z_T(0) = \frac{A}{1 + A} R_f = 2077.4\;\Omega\;(66.35\text{ dB}\Omega)$, $\;R_{\text{in}} \approx \frac{R_f}{1 + A} = 122.6\;\Omega$
* **Dominant Input Pole:** $f_{p1} = \frac{1}{2\pi R_{\text{in}} (C_{\text{pd}} + C_{gg1} + C_{gg0} + C_M)} = 1.317\text{ GHz}$

---

## 3. Phase 1 Performance Summary (TT Corner, 27 °C)

| Parameter | Target Specification | Achieved (Simulated) | Status |
| :--- | :---: | :---: | :---: |
| **Low-Frequency Transimpedance Gain $Z_T(0)$** | $\ge 65\text{ dB}\Omega$ ($\ge 1.78\text{ k}\Omega$) | **66.35 dBΩ (2077.4 Ω)** | Met (+1.35 dBΩ margin) |
| **-3 dB Bandwidth $f_{-3\text{dB}}$ (`Cpd = 0.5 pF`)** | $\ge 1.0\text{ GHz}$ | **1.224 GHz** | Met (+22.4% margin) |
| **Midband Input-Referred Noise (10–300 MHz)** | $\le 15\text{ pA}/\sqrt{\text{Hz}}$ | **~2.83 pA/√Hz** | Met (5.3x below limit) |
| **High-Frequency Input Noise Density (1 GHz)** | Report | **~5.8 pA/√Hz** | Verified |
| **Integrated RMS Input Noise (1.224 GHz BW)** | Report | **114.6 nArms** | Verified |
| **Optical Sensitivity (`BER = 10^-12`, `R = 0.8 A/W`)** | Report | **-30.0 dBm** (-24.3 dBm @ 6 dB ER) | Verified |
| **Total DC Power Dissipation $P_{DC}$** | $\le 15\text{ mW}$ | **3.335 mW** (1.853 mA @ 1.8 V) | Met (4.5x below limit) |
| **Transient Pulse / Eye Opening (1 Gb/s)** | Open eye ($t_{r,f} \le 350\text{ ps}$) | **~200 mVpp** (0.880 V ↔ 1.080 V), $t_{r,f} < 250\text{ ps}$ | Met |
| **Figure of Merit ($\text{FoM}_{\text{TIA}}$)** | Baseline | **762.4 Ω·GHz/mW** (381.2 Ω·GHz·pF/mW) | Baseline Established |

---

## 4. Simulation Results

### A. Feedback Resistor ($R_f$) Parametric Sweep (1.0 kΩ – 4.0 kΩ)
![Rf Parametric Sweep](images/03_rf_parametric_sweep.png)

### B. Closed-Loop AC Bode Response & Bandwidth
| AC Bode Plot (100 kHz – 30 GHz) | ViVA XL Bandwidth Evaluation |
| :---: | :---: |
| ![AC Bode Plot](images/04_ac_bode_response.png) | ![AC Bandwidth Calculator](images/05_ac_bw_calculator.png) |

### C. Input-Referred Current Noise Spectral Density (`VNINO`)
![Input-Referred Current Noise](images/06_input_referred_noise.png)

### D. Transient 1 Gb/s Eye Diagrams (`eye_vout`)
| 1-UI Folding Window (2 ns) | 2-UI Folding Window (4 ns) |
| :---: | :---: |
| ![1-UI Eye Diagram](images/07_eye_diagram_1ui.png) | ![2-UI Eye Diagram](images/08_eye_diagram_2ui.png) |

---

## 5. Repository Structure & Phase 2 Roadmap

```text
cmos-shunt-feedback-tia-180nm/
├── README.md                                                     # Project overview, equations, tables & plots
├── .gitignore                                                    # Excludes Cadence lock files, PSF data & PDKs
├── docs/
│   └── CH.EN.P2VID26009_Phase1_Report_Shunt_Feedback_TIA.pdf     # Complete 8-page Phase 1 technical report
├── images/                                                       # Exported Cadence schematic & ViVA XL plots
└── scripts/
    ├── tia_tb_pdk_free.scs                                       # PDK-free Spectre testbench template
    └── measure_tia.ocn                                           # OCEAN script for Gain_dB and -3 dB BW
```

### Planned Phase 2 Extensions
* **Bandwidth Extension:** Series/shunt inductive peaking and regulated-cascode (RGC) input buffering to decouple `Cpd = 0.5 pF` and push bandwidth beyond `2.5 GHz`.
* **PVT & Variability Verification:** Corner simulations (`TT`, `FF`, `SS`, `FS`, `SF`, `VDD ± 10%`, `-40 °C` to `125 °C`) and 200-run Monte Carlo mismatch analysis.
* **Physical Layout & PEX:** DRC/LVS-clean UMC 180 nm layout with interdigitated multi-finger devices (`Nf = 8` / `Nf = 22`) and post-layout parasitic extraction.
