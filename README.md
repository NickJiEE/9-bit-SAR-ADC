# 9-bit 8-MS/s Differential SAR ADC — TSMC 65nm

> End-to-end custom IC design, layout, physical verification, tape-out, PCB development, and post-silicon characterization of a 9-bit differential Successive Approximation Register (SAR) ADC in TSMC 65nm, featuring a Razavi-style bootstrapped sampling network. Developed as part of an Apple-sponsored project at UC San Diego, fabricated in a collaborative six-core chip, and experimentally characterized at 8 MS/s using a chip-on-board (COB) evaluation platform.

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
- [PCB Development & Packaging](#pcb-development--packaging)
  - [Daughterboard & Wire-Bonding Design](#daughterboard--wire-bonding-design)
  - [Motherboard Design](#motherboard-design)
  - [Analog Front-End Filter Simulation](#analog-front-end-filter-simulation)
  - [PCB Assembly](#pcb-assembly)
- [Silicon Testing](#silicon-testing)
  - [Hardware Setup](#hardware-setup)
  - [Hardware Bring-Up & Debugging](#hardware-bring-up--debugging)
  - [Test Conditions](#test-conditions)
  - [Measurement Automation & Data Acquisition](#measurement-automation--data-acquisition)
  - [Characterization](#characterization)
- [Results](#results)
  - [Measured Silicon Performance](#measured-silicon-performance)
  - [Post-Layout Simulation](#post-layout-simulation)
- [My Contributions — Post-Silicon Development](#my-contributions--post-silicon-development)
- [Datasheet](#datasheet)
- [Tools & Equipment Used](#tools--equipment-used)

---

## Overview

This project implements a **9-bit differential SAR ADC** designed and verified in TSMC 65nm using Cadence Virtuoso. The ADC uses a charge-redistribution CDAC architecture with a dynamic comparator and a fully synthesized digital SAR controller. A key focus of the design was improving linearity and SFDR through a custom bootstrapped sampling network, which holds the gate-source voltage of the input switches nearly constant across the full input swing.

The design was completed as part of an **Apple-sponsored, two-quarter IC design and testing project (ECE 266A / ECE 266B)** at UC San Diego. The ADC was integrated into a **six-core collaborative chip** and fabricated in TSMC 65nm. I also contributed the shared output multiplexer, buffer array, and top-level physical verification.

Following fabrication, the project continued through PCB development, wire-bonding design, analog front-end simulation, hardware assembly, and post-silicon characterization using a custom COB evaluation platform.

The fabricated ADC achieved **45.95 dB SNDR, 49.23 dBc SFDR, and 7.34-bit ENOB at 8 MS/s** with a 2 kHz input, and measured power consumption of **201.62 µW** at this sampling rate.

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
| Comparator Offset (MC mean, TT) | < 2.48 mV |
| CDAC Capacitor Mismatch | < ±0.2% (all but one lower-bit capacitor) |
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
- Final mismatch across all binary-weighted capacitors: **< ±0.2%** from ideal ratios, except for one lower-bit capacitor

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
- ADE XL Monte Carlo (device mismatch + global process variation) run at the FF, SS, and TT corners with N = 100 iterations per corner, used to extract mean offset and propagation delay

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
- RTL written in **Verilog**
- Synthesized using **Cadence Genus**
- Place-and-routed in **Cadence Innovus**
- **IO pin locations customized** to align with the comparator output and CDAC control inputs, minimizing routing length and reducing the area needed for interconnect

**6-to-1 Output MUX:** For the top-level tape-out, a **6-to-1 multiplexer** was also designed in Verilog to select the nine ADC data bits and EOC signal from any of the six SAR ADCs on the top chip for readout through the shared pad ring.

<p align="center">
  <img src="images/SAR_controller_black_annotated.png">
</p>

<p align="center">
  <img src="images/chip_short.png">
</p>

Top-chip level simulation using MUX's output, verifying the functionality of the SAR ADC with everything set up.

---

### Output Buffers

A **10-signal buffer array** (nine data bits and EOC) uses ten BUFFD8 library cells to drive the long on-chip traces from the SAR ADC digital outputs to the pad ring. Without buffering, signal integrity degrades along resistive metal traces at the distances involved in the top chip floorplan. Its operation was verified through top-level post-layout simulation.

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
| Comparator delay & offset | ADE XL Monte Carlo | Propagation delay and offset (device mismatch + global variation) across FF, SS, and TT corners |
| Bootstrapped sampling network | ADE L | Functionality checks of the sampling switch |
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

- **6-to-1 output MUX** (Verilog) — selects the nine ADC data bits and EOC signal from the desired ADC for testing
- **10-signal buffer array** — restores signal strength on long traces carrying nine ADC data bits and EOC to the pads
- **Full chip DRC/LVS closure** — ran verification and helped resolve violations, including density and antenna rules

<p align="center">
  <img src="images/floor_plan.png">
</p>

<p align="center">
  <img src="images/adc_chip_black_annotated.png">
</p>

Top-level chip layout with annotated devices, pins, and DCAPs.

---

## PCB Development & Packaging

A custom evaluation platform was developed in **Altium Designer** to characterize the fabricated ADC using a daughterboard–motherboard configuration with **chip-on-board (COB) packaging**. My teammate Zhiheng Zhang and I designed the motherboard, with the analog filter simulation as my part. I also designed our team's daughterboard and wire-bonding plan, but the class selected Omar Cardoso's daughterboard design for fabrication.

### Daughterboard & Wire-Bonding Design

Each team independently designed a daughterboard and wire-bonding plan for the shared six-core die, following a common set of design requirements. The class selected Omar Cardoso's design for fabrication and final COB packaging; the figures below show that selected design, which was used for testing.

The daughterboard provides the electrical interface between the bare silicon die and the evaluation motherboard. Both my design and the selected design incorporate:

- Two-layer FR-4 PCB with an ENEPIG surface finish specified for wire bonding
- Bare-die placement, bond-pad routing, and die-to-pad clearance
- Wire-bonding diagram and pin mapping for the shared six-core die
- Local supply decoupling capacitors
- 100-mil headers for motherboard connectivity
- PCB design rule verification

<p align="center">
  <img src="images/daughterboard_sch.png" alt="Daughterboard schematic">
</p>
<p align="center"><em>Daughterboard schematic (selected design, by Omar Cardoso).</em></p>

<p align="center">
  <img src="images/daughterboard_pcb.png" alt="Daughterboard PCB layout">
</p>
<p align="center"><em>Daughterboard PCB layout (selected design, by Omar Cardoso).</em></p>

<p align="center">
  <img src="images/daughterboard_wirebond.png" width="600" alt="Wire-bonding diagram">
</p>
<p align="center"><em>Wire-bonding diagram for the shared six-core die (selected design, by Omar Cardoso).</em></p>

#### My Daughterboard Design

My own daughterboard and wire-bonding design followed the same requirements but was not selected for fabrication. Design choices included:

- DVDD supply ring
- VSS ground paddle with down bonds
- DCAPs placed close to the power and ground pins
- L-shaped alignment marker on the mechanical layer indicating die orientation

<p align="center">
  <img src="images/my_daughterboard_pcb.png" width="300" alt="My daughterboard PCB layout">
</p>
<p align="center"><em>My daughterboard PCB layout (not selected for fabrication).</em></p>

<p align="center">
  <img src="images/my_daughterboard_drc.png" width="700" alt="Altium design rule verification report">
</p>
<p align="center"><em>Altium design rule check for my daughterboard: 0 warnings, 0 rule violations.</em></p>

<p align="center">
  <img src="images/my_daughterboard_wirebond.png" width="450" alt="My wire-bonding diagram">
</p>
<p align="center"><em>My wire-bonding diagram. The alignment marker indicates die orientation; down bonds are shown in orange.</em></p>

<p align="center">
  <img src="images/fabricated_die_wirebonds.png" width="600" alt="Fabricated die with visible wire bonds">
</p>
<p align="center"><em>Close-up of the fabricated TSMC 65nm die and wire bonds before encapsulation.</em></p>

### Motherboard Design

The four-layer evaluation motherboard, designed by my teammate Zhiheng Zhang and me, provides analog signal conditioning, power distribution, clock input, and digital readout interfaces for silicon characterization. Its functional blocks include:

- Input voltage follower and second-order Sallen-Key anti-aliasing filter
- Single-ended-to-differential (SE-DE) converter, with the common-mode voltage (VCM) derived by dividing a 1.25 V reference for lower noise
- 1 V voltage regulation and supply decoupling
- Separate analog and digital ground regions, joined by a ferrite bead
- Digital output buffers with series termination, and switches and jumpers to select the ADC core
- SMA connectors for analog input, clock, and power supplies
- Test points and headers for hardware debugging and digital acquisition

<p align="center">
  <img src="images/motherboard_sch.png" alt="Evaluation motherboard schematic">
</p>
<p align="center"><em>Evaluation motherboard schematic.</em></p>

<p align="center">
  <img src="images/motherboard_pcb.png" alt="Evaluation motherboard PCB">
</p>
<p align="center"><em>Evaluation motherboard PCB layout.</em></p>

### Analog Front-End Filter Simulation

LTspice AC simulations were used to evaluate the frequency response of the motherboard's input chain, which consists of an input buffer, a second-order Sallen-Key anti-aliasing filter, and the single-ended-to-differential converter, and to guide resistor and capacitor selection. The filter's calculated cutoff frequency is f₀ = 1 / (2π√(R₁C₁R₂C₂)) = 937.8 kHz, and the simulated cutoff is about 934 kHz.

<p align="center">
  <img src="images/ltspice_filter_schematic.png" width="800" alt="LTspice schematic of the motherboard input chain">
</p>
<p align="center"><em>LTspice schematic of the input chain: input buffer (U1), Sallen-Key low-pass filter (U2), and single-ended-to-differential converter (U3).</em></p>

<p align="center">
  <img src="images/filter_frequency_response.png" width="800" alt="LTspice simulated frequency response of the input filter chain">
</p>
<p align="center"><em>Simulated AC response (solid: magnitude, dashed: phase) with a cutoff of about 934 kHz. Traces: V(inp) green, V(inn) blue, differential V(inn,inp) red.</em></p>

### PCB Assembly

The evaluation motherboard was manually assembled using SMD soldering, including the analog front-end circuitry, voltage regulator, digital output buffers, passive components, and associated connectors and headers. The fabricated die was wire-bonded to the selected daughterboard, which plugs into the motherboard for testing.

<p align="center">
  <img src="images/assembled_test_pcb.png" width="750" alt="Fully assembled ADC test PCB">
</p>
<p align="center"><em>Fully assembled evaluation motherboard with the COB daughterboard installed.</em></p>

---

## Silicon Testing

### Hardware Setup

The fabricated ADC was characterized using the custom evaluation motherboard and a wire-bonded COB daughterboard (designed by Omar Cardoso, selected by the class). Laboratory waveform generators provided the analog input and sampling clock, DC power supplies powered the evaluation platform, an oscilloscope was used for waveform verification, and a logic analyzer captured the parallel digital outputs.

The measurements use **core 1**, the second ADC core from the top in the die layout. The shared 6:1 output MUX routes the selected core's **OUT[8:0] and EOC** signals to the output pads. Core 1 is selected with **S2 S1 S0 = 100**.

<p align="center">
  <img src="images/measurement_setup.png" width="750" alt="Laboratory measurement setup">
</p>
<p align="center"><em>Laboratory setup for post-silicon ADC characterization.</em></p>

### Hardware Bring-Up & Debugging

During initial hardware bring-up and post-silicon 
characterization, the following board-level issues and 
signal-integrity observations were identified:

**Digital Voltage-Domain Mismatch**

A digital input connection on the evaluation platform was 
initially configured for 2.5 V instead of the required 1 V 
voltage domain. This was resolved by soldering an additional 
header pin onto an existing 1 V test point, providing the 
correct voltage connection without requiring a PCB redesign.

**Clock-Induced Noise Coupling**

Additional noise was observed on the analog input (VIN) when 
the sampling clock was active, suggesting potential coupling 
between digital switching activity and the analog signal path.

Potential improvements for future design iterations include:

- Improved isolation between clock and sensitive analog routing
- Optimization of power distribution and ground return paths
- Improved local supply decoupling
- Optimization of clock routing and termination

The exact coupling mechanism was not isolated, but the 
observation highlights opportunities for further signal-integrity 
optimization in future mixed-signal implementations.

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
| Input frequency sweep | 1–100 kHz |
| Sampling frequency sweep (power) | 1 kHz–10 MHz |

### Measurement Automation & Data Acquisition

Python-based scripts were used to automate instrument control, input-frequency sweeps, logic analyzer configuration, and digital data acquisition. The ADC's parallel digital outputs were captured and reconstructed into 9-bit conversion codes for subsequent numerical and spectral analysis.

The measurement workflow included:

1. Configure the waveform generator, supply voltages, and ADC operating conditions.
2. Apply the analog input stimulus and sampling clock.
3. Capture the digital output signals using the logic analyzer.
4. Reconstruct ADC conversion codes from the captured digital data.
5. Perform FFT-based spectral analysis and static linearity analysis.
6. Repeat measurements across the input- and sampling-frequency ranges.

### Characterization

The testing covered dynamic performance, static linearity, and power consumption:

- **FFT analysis:** Measured SNR, SNDR, SFDR, THD, and ENOB with differential sine-wave inputs at 2 kHz and 250 kHz.
- **Input-frequency sweep:** Characterized SNR, SNDR, and SFDR versus input frequency.
- **Static linearity:** Evaluated INL and DNL across the output-code range and identified missing codes.
- **Power sweep:** Measured power consumption versus sampling frequency, including the 8 MS/s operating point.

<p align="center">
  <img src="images/measured_spectrum_2khz.png" alt="Measured 2 kHz FFT spectrum">
</p>
<p align="center"><em>Measured FFT spectrum at a 2 kHz input.</em></p>

<p align="center">
  <img src="images/measured_spectrum_250khz.png" alt="Measured 250 kHz FFT spectrum">
</p>
<p align="center"><em>Measured FFT spectrum at a 250 kHz input.</em></p>

<p align="center">
  <img src="images/metrics_vs_frequency.png" alt="Measured SNR, SNDR and SFDR versus input frequency">
</p>
<p align="center"><em>Measured dynamic performance versus input frequency (1–100 kHz).</em></p>

<p align="center">
  <img src="images/INL_DNL.png" alt="Measured integral and differential nonlinearity">
</p>
<p align="center"><em>Measured INL and DNL across the ADC output-code range.</em></p>

<p align="center">
  <img src="images/power_vs_sampling_frequency.png" alt="Measured power versus sampling frequency">
</p>
<p align="center"><em>Measured power consumption versus sampling frequency (1 kHz–10 MHz).</em></p>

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
| Power at 10 MHz sampling clock | 242.49 µW |

These values follow the electrical-characteristics table in the final datasheet, except the 10 MHz power point, which comes from the final presentation. The missing codes and DNL minimum of −1 LSB identify a static-linearity limitation of the measured converter.

### Post-Layout Simulation

At **TT, 1 V, and 27 °C**, post-layout simulation produced **50.5 dB SNDR**, **59.5 dB SFDR**, and **233.3 µW** power consumption. The ADC core occupies **399.2 × 341.5 µm** within the shared six-core chip.

The measured 2 kHz results are 4.55 dB lower in SNDR and 10.27 dB lower in SFDR than the reported post-layout results. The simulation and bench results are reported separately because their input and sampling conditions are not fully matched; these differences alone do not isolate a cause.

---

## My Contributions — Post-Silicon Development

- **Daughterboard PCB Design** — Designed a two-layer COB daughterboard in Altium Designer, including bare-die placement, bond-pad routing, local supply decoupling, and motherboard connectivity. My design was not selected for fabrication.
- **Wire-Bonding Design** — Developed my own wire-bonding diagram and pin mapping for the shared six-core ADC die. Omar Cardoso's daughterboard design was selected for fabrication and final packaging.
- **Analog Filter Simulation** — Performed LTspice AC simulations of the motherboard's input chain (buffer, second-order Sallen-Key anti-aliasing filter, and single-ended-to-differential converter) to verify the roughly 934 kHz cutoff and guide resistor and capacitor selection (motherboard designed with my teammate Zhiheng Zhang).
- **PCB Assembly** — Hand-assembled the evaluation motherboard, including SMD components.
- **Post-Silicon Characterization** — Collaborated with my teammate Zhiheng Zhang on testing and characterization of the fabricated SAR ADC, including dynamic performance, static linearity, and power consumption.
- **Technical Documentation** — Contributed to the final technical presentation and preparation of the four-page SAR9 device datasheet, documenting the architecture, pin configuration, electrical characteristics, and measured silicon performance.

---

## Datasheet

[SAR9 datasheet (PDF)](SAR9_datasheet.pdf) — device overview, die-pad configuration, measured electrical characteristics, FFT spectra, frequency sweeps, INL/DNL, and power measurements.

---

## Tools & Equipment Used

| Tool | Usage |
|---|---|
| Cadence Virtuoso | Schematic entry, layout, analog simulation setup |
| Spectre / ADE L | DC, AC, transient, and post-layout simulation |
| ADE XL | Monte Carlo (mismatch + PVT corners) |
| Calibre xRC | R+C+Cc parasitic extraction |
| Calibre DRC / LVS | Design rule check and layout-vs-schematic |
| Cadence SKILL | CDAC array layout automation (LLM-assisted scripting) |
| Verilog | SAR controller RTL, 6-to-1 MUX |
| Cadence Genus | SAR controller and MUX synthesis |
| Cadence Innovus | SAR controller and MUX place-and-route |
| Altium Designer | Motherboard and daughterboard schematic capture and PCB layout |
| LTspice | AC simulation of the motherboard input filter chain and component selection |
| Python | Measurement automation, digital acquisition, and numerical analysis |
| PyVISA / SCPI | Laboratory instrument control |
| PyDSView | Logic analyzer configuration and digital acquisition |
| Keysight FG33532A waveform generator | Analog input and sampling clock generation |
| Keysight InfiniiVision MSOX3104G mixed-signal oscilloscope | Waveform verification |
| Keysight E36441A four-output autoranging DC power supply | Evaluation platform power and power measurement |
| DSLogic logic analyzer | Parallel ADC digital output capture |

---

*9-bit 8-MS/s Differential SAR ADC · TSMC 65nm · Apple-sponsored ECE 266A / ECE 266B project, UC San Diego*
