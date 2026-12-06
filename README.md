# 9-bit Differential SAR ADC — TSMC 65nm

> Full custom IC design, layout, post-layout verification, and silicon characterization of a 9-bit differential Successive Approximation Register (SAR) ADC in TSMC 65nm, featuring a Razavi-style bootstrapped sampling network. Taped out as part of a 6-group collaborative top chip and tested at 8 MS/s using a chip-on-board evaluation setup.

---

## Table of Contents

- [Overview](#overview)
- [Specifications](#specifications)
- [Architecture](#architecture)
- [Block-Level Design](#block-level-design)
  - [Bootstrapped Sampling Switch](#bootstrapped-sampling-switch)
  - [Capacitive DAC (CDAC)](#capacitive-dac-cdac)
  - [Comparator](#comparator)
  - [SAR Controller](#sar-controller)
  - [Output Buffers](#output-buffers)
- [Layout Methodology](#layout-methodology)
- [Verification & Simulation](#verification--simulation)
- [Top-Level Tape-Out](#top-level-tape-out)
- [Silicon Testing](#silicon-testing)
  - [Hardware Setup](#hardware-setup)
  - [Test Conditions](#test-conditions)
  - [Characterization](#characterization)
- [Results](#results)
- [Datasheet](#datasheet)
- [Tools Used](#tools-used)

---

## Overview

This project implements a **9-bit differential SAR ADC** designed and verified in TSMC 65nm using Cadence Virtuoso. The ADC uses a charge-redistribution CDAC architecture with a dynamic comparator and a fully synthesized digital SAR controller. A key focus of the design was improving linearity and SFDR through a custom bootstrapped sampling network, which holds the gate-source voltage of the input switches nearly constant across the full input swing.

The design was completed as part of a multi-group course project (ECE 266A) and was subsequently merged into a **6-ADC top-level chip for tape-out**, where I also contributed the output multiplexer, buffer array, and top-level physical verification. The follow-up ECE 266B work characterized the fabricated chip using a wire-bonded daughterboard and a motherboard with input conditioning, filters, and buffers.

---

## Specifications

The values below describe the design and simulation results. Full-ADC post-layout results use the TT process corner, a 1 V supply, and 27 °C. Measured silicon performance is reported separately under [Results](#results).

| Parameter | Value |
|---|---|
| Resolution | 9-bit differential |
| Technology | TSMC 65nm |
| Supply Voltage | 1 V |
| SNDR (post-layout, with fillers) | 50.5 dB |
| SFDR (post-layout) | 59.5 dB |
| Power Consumption (post-layout) | 233.3 µW |
| ADC Core Area | 399.2 × 341.5 µm |
| Comparator Offset (MC mean, FF) | < 3.2 mV |
| Comparator Offset (MC mean, SS) | < 1.8 mV |
| CDAC Capacitor Mismatch | < ±0.2% |
| Bootstrapped Switch V_GS Variation | ~25 mV |
| SFDR before bootstrapping | 43 dB |
| SFDR after bootstrapping | 59 dB (switch only) → 59.5 dB (full ADC) |

---

## Architecture

The ADC follows a standard **charge-redistribution SAR** architecture:

```
          ┌─────────────────────────────────────────────────┐
VIN+ ─────┤                                                 ├──── DOUT[8:0]
          │   Bootstrap  →  CDAC  →  Comparator  →  SAR     │
VIN- ─────┤ Switch Network           (dynamic)   Controller │
          └─────────────────────────────────────────────────┘
```

On each conversion cycle:
1. **Sample phase (CLK/S = SAMP):** The bootstrapped switches connect VIN to the top plates of the CDAC, sampling the differential input.
2. **Hold phase (CLKB/SB = HOLD):** The switches open; the CDAC top plates are held while the SAR controller performs a binary search by switching CDAC bottom plates between VDD and VSS.
3. **Comparison:** The comparator resolves the residue voltage at each bit cycle, feeding the result back to the SAR controller.
4. **Output:** The 9-bit result is available at DOUT after N comparison cycles.

---

## Block-Level Design

### Bootstrapped Sampling Switch

**Motivation:** In a standard NMOS sampling switch, the on-resistance R_ON depends on V_GS = V_G − V_IN. As V_IN swings, R_ON changes, introducing signal-dependent distortion that directly degrades SFDR. At 65nm supply voltages (1V), this effect is especially pronounced.

**Implementation:** Referencing [B. Razavi, "The Bootstrapped Switch," *IEEE Solid-State Circuits Magazine*, 2015](https://www.seas.ucla.edu/brweb/papers/Journals/BRSummer15Switch.pdf), a bootstrapped network was designed to dynamically boost the gate voltage in proportion to the input signal, holding V_GS approximately constant regardless of V_IN.

Key design features:
- A MOM capacitor (CB) is pre-charged to VDD during the hold phase across `cap_t` and `cap_b` nodes
- During the sample phase (CLK/S = SAMP), CB is stacked on top of VIN, driving the gate to VIN + VDD
- A "hot well" connection ties the body of the PMOS (M5) to its drain to prevent latch-up under boosted gate conditions
- A deep N-well NMOS (pwdnw) diode clamps against overvoltage on the gate node
- Switch array uses `nch` devices M2, M4, M8 as the core sampling transistors

<p align="center">
  <img src="images/bootstrap_schematic_black.png">
</p>

**Result:** V_GS variation was reduced to approximately **~25 mV** across the full input swing. The bootstrapped switch network alone improved SFDR from **43 dB to 59 dB**.

<p align="center">
  <img src="images/vgs.png">
</p>

<p align="center">
  <img src="images/switch_bs_comparison.png">
</p>

The red spectrum is with the bootstrapping network.

---

### Capacitive DAC (CDAC)

The CDAC uses a **binary-weighted capacitor array** with a unit capacitor derived from the TSMC 65nm MOM cap (crtmom). The differential structure uses two identical arrays for the positive and negative rails.

**Layout approach:** Rather than placing capacitors by hand, the CDAC array was generated using **Cadence SKILL scripts** (LLM-assisted scripting for layout automation). This allowed rapid iteration on placement and spacing while maintaining strict matching constraints.

Matching techniques applied:
- **Dummy capacitor ring** surrounding the entire array to give edge capacitors the same fringe environment as interior ones
- Iterative simulation-driven refinement to correct systematic gradients
- Final mismatch across all binary-weighted caps: **< ±0.2%** from ideal ratios except one of the lower bit cap

<p align="center">
  <img src="images/DAC_black.png">
</p>

<p align="center">
  <img src="images/CDAC_mismatch.png" width="700">
</p>

---

### Comparator

A **dynamic two-stage comparator [(Van Elzakker, JSSC 2010)](https://ris.utwente.nl/ws/files/6425321/VanElzakker-JSSC2010.pdf)** topology was used for the comparator, chosen for its zero static power and energy-efficient two-stage architecture, where a first-stage preamplifier reduces input-referred noise of the positive-feedback second stage, making it well-suited for SAR operation.

**Layout techniques:**
- **Common-centroid** placement of the differential input pair (M1/M2) to cancel first-order systematic offset due to process gradients
- **Dummy devices** placed around all active transistors and back-annotated into the schematic for accurate post-layout simulation
- **Guard rings** on all NMOS and PMOS wells to suppress substrate noise coupling from the digital SAR controller switching

**Simulation:**
- ADE L used to characterize propagation delay across process corners (global variation)
- ADE XL Monte Carlo (device mismatch + global process variation) run at FF and SS corners with N = 100 iterations

| Corner | Mean Offset | Propagation Delay |
|--------|------------|------------------|
| FF | < 3.20 mV | 261.0 ps |
| SS | < 1.80 mV | 491.2 ps |
| TT | < 2.48 mV | 342.2 ps |

<p align="center">
  <img src="images/comparator_black_annotated.png">
</p>

<p align="center">
  <img src="images/mc_offset.png">
</p>

---

### SAR Controller

The digital SAR controller implements the binary search algorithm, generating the CDAC switching sequence and capturing the comparator output at each bit cycle.

**Design flow:**
- RTL written in **VerilogA**
- Synthesized using **Cadence Genus**
- Place-and-routed in **Cadence Innovus**
- **IO pin locations customized** to align with the comparator output and CDAC control inputs, minimizing routing length and reducing the area needed for interconnect

**6-to-1 Output MUX:** For the top-level tape-out, a **6-to-1 multiplexer** was also designed in VerilogA to select the nine ADC data bits and EOC signal from any of the six SAR ADCs on the top chip for readout through the shared pad ring.

<p align="center">
  <img src="images/SAR_controller_black_annotated.png">
</p>

<p align="center">
  <img src="images/chip_short.png">
</p>

Top-chip level simulation using MUX's output, verifying the functionality of the SAR ADC with everything set up.

---

### Output Buffers

A **10-bit buffer array** uses ten BUFFD8 library cells to drive the long on-chip traces from the SAR ADC digital outputs to the pad ring. Without buffering, signal integrity degrades along resistive metal traces at the distances involved in the top chip floorplan. Its operation was verified through top-level post-layout simulation.

---

## Layout Methodology

Consistent layout practices were applied across all blocks:

| Practice | Purpose |
|---|---|
| Odd metal layers routed vertically | Minimize routing conflicts, match PDK conventions |
| Even metal layers routed horizontally | Orthogonal routing for clean DRC |
| Digital traces routed away from analog | Suppress switching noise coupling onto sensitive analog nodes |
| Matched trace lengths on analog nets | Equal RC delay and parasitics for differential signals |
| Guard rings on all well boundaries | Substrate noise isolation between analog and digital domains |
| Dummy devices on active blocks | Consistent local environment for every transistor |
| Common-centroid on differential pairs | First-order gradient cancellation for offset matching |

**Final ADC footprint:** 399.2 × 341.5 µm

<p align="center">
  <img src="images/SAR_ADC_black_annotated.png">
</p>

---

## Verification & Simulation

### Parasitic Extraction
Full **R + C + Cc** extraction was performed on all blocks using Calibre xRC prior to post-layout simulation.

### Simulation Runs

| Simulation | Tool | Purpose |
|---|---|---|
| SNDR & SFDR | ADE L (post-layout) | Full ADC performance with extracted parasitics, metal fillers, and DCAP cells |
| Comparator delay | ADE L | Propagation delay vs overdrive across corners |
| Comparator offset | ADE XL Monte Carlo | Device mismatch + global variation across FF and SS corners |
| CDAC mismatch | ADE L | Capacitor ratio deviation from ideal binary weights |

### DRC / LVS
- **DRC:** Passed (Calibre), including density and antenna rules
- **LVS:** Passed (Calibre), full schematic-vs-layout match on all blocks and top level

<p align="center">
  <img src="images/fft_spectrum.png">
</p>

---

## Top-Level Tape-Out

The ADC was merged with five other groups' designs into a **6-ADC top chip** for physical tape-out.

**My contributions at the top level:**

- **6-to-1 output MUX** (VerilogA) — selects the nine ADC data bits and EOC signal from the desired ADC for testing
- **10-bit buffer array** — restores signal strength on long traces from ADC outputs to pads
- **Full chip DRC/LVS closure** — ran and helped resolving violations including density and antenna

<p align="center">
  <img src="images/floor_plan.png">
</p>

<p align="center">
  <img src="images/adc_chip_black_annotated.png">
</p>

Top-level chip layout with annotated devices, pins, and DCAPs.

---

## Silicon Testing

### Hardware Setup

The motherboard and daughterboard schematics and PCB layouts were designed in **Altium Designer**.

The fabricated die was tested in a **chip-on-board (COB)** assembly. The die is wire-bonded to a daughterboard with local decoupling capacitors, which plugs into a motherboard containing filters, buffers, and the connections for power, analog inputs, clock, and digital readout.

The measurements use **core 1**, the second ADC core from the top in the die layout. The shared 6:1 output MUX routes the selected core's **OUT[8:0] and EOC** signals to the output pads. Core 1 is selected with **S2 S1 S0 = 100**.

**Hardware figures**

<p align="center">
  <img src="images/test_pcb.png">
</p>

<p align="center">
  <img src="images/motherboard_sch.png">
</p>

<p align="center">
  <img src="images/daughterboard_sch.png">
</p>

<p align="center">
  <img src="images/daughterboard_pcb.png">
</p>

<p align="center">
  <img src="images/daughterboard_wirebond.png">
</p>

### Test Conditions

| Parameter | Setting |
|---|---|
| Selected ADC | Core 1 |
| Analog/core supply | 1 V |
| Digital supply, DVDD | 1 V |
| ESD supply, DVDDESD | 2.5 V |
| Sampling rate | 8 MS/s |
| Applied clock | 8 MHz, 0–2.5 V, 20% duty cycle |
| Ambient condition | Room temperature |
| Spectral test input frequencies | 2 kHz and 250 kHz |

### Characterization

The testing covered dynamic performance, static linearity, and power consumption:

- **FFT analysis:** Measured SNR, SNDR, SFDR, THD, and ENOB with differential sine-wave inputs at 2 kHz and 250 kHz.
- **Input-frequency sweep:** Characterized SNR, SNDR, and SFDR versus input frequency.
- **Static linearity:** Evaluated INL and DNL across the output-code range and identified missing codes.
- **Power sweep:** Measured power consumption versus sampling frequency, including the 8 MS/s operating point.

<p align="center">
  <img src="images/measured_spectrum_2khz.png">
</p>

<p align="center">
  <img src="images/measured_spectrum_250khz.png">
</p>

<p align="center">
  <img src="images/SNR_SNDR_sweep.png">
</p>

<p align="center">
  <img src="images/SFDR_sweep.png">
</p>

<p align="center">
  <img src="images/INL_DNL.png">
</p>

<p align="center">
  <img src="images/power_sweep.png">
</p>

---

## Results

### Measured Silicon Performance

At **8 MS/s**, the ADC achieved **45.95 dB SNDR**, **49.23 dBc SFDR**, and **7.34-bit ENOB** with a 2 kHz input. Measured power consumption at this sampling rate was **201.62 µW**.

| Metric | 2 kHz input | 250 kHz input |
|---|---|---|
| SNR | 48.73 dB | 49.72 dB |
| SNDR | 45.95 dB | 45.87 dB |
| SFDR | 49.23 dBc | 48.65 dBc |
| THD | 0.3467% | 0.3898% |
| ENOB | 7.34 bits | 7.33 bits |

| Static / Power Metric | Measured Value |
|---|---|
| INL range | −2.20 to +2.78 LSB |
| DNL range | −1.00 to +2.68 LSB |
| Missing output codes | 19, 469, 471, 490 |
| Power at 8 MS/s | 201.62 µW |

These values follow the electrical-characteristics table in the final datasheet. The missing codes and DNL minimum of −1 LSB identify a static-linearity limitation of the measured converter.

### Post-Layout Simulation

At **TT, 1 V, and 27 °C**, post-layout simulation produced **50.5 dB SNDR**, **59.5 dB SFDR**, and **233.3 µW** power consumption. The ADC core occupies **399.2 × 341.5 µm** within the shared six-core chip.

The measured 2 kHz results are 4.55 dB lower in SNDR and 10.27 dB lower in SFDR than the reported post-layout results. The simulation and bench results are reported separately because their input and sampling conditions are not fully matched; these differences alone do not isolate a cause.

---

## Datasheet

[SAR9 datasheet (PDF)](docs/SAR9_datasheet.pdf) — device overview, die-pad configuration, measured electrical characteristics, FFT spectra, frequency sweeps, INL/DNL, and power measurements.

---

## Tools Used

| Tool | Usage |
|---|---|
| Cadence Virtuoso | Schematic entry, layout, analog simulation setup |
| Spectre / ADE L | DC, AC, transient, and post-layout simulation |
| ADE XL | Monte Carlo (mismatch + PVT corners) |
| Calibre xRC | R+C+Cc parasitic extraction |
| Calibre DRC / LVS | Design rule check and layout-vs-schematic |
| Cadence SKILL | CDAC array layout automation (LLM-assisted scripting) |
| VerilogA | SAR controller RTL, 6-to-1 MUX |
| Cadence Genus | SAR controller and MUX synthesis |
| Cadence Innovus | SAR controller and MUX place-and-route |
| Altium Designer | Motherboard and daughterboard schematic capture and PCB layout |

---

*9-bit Differential SAR ADC · TSMC 65nm · ECE 266A / ECE 266B, UC San Diego*
