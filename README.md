# 6T CNTFET SRAM Cell — Design & Simulation

> A 6-transistor Static Random Access Memory (SRAM) cell implemented using Carbon Nanotube Field-Effect Transistors (CNTFETs), designed and simulated in Cadence Virtuoso (IC617) with Spectre as the simulator.

---

## Table of Contents

- [Overview](#overview)
- [Background](#background)
- [Cell Architecture](#cell-architecture)
- [Transistor Technology](#transistor-technology)
- [Design Parameters](#design-parameters)
- [Simulation Setup](#simulation-setup)
- [Key Performance Metrics](#key-performance-metrics)
- [Tools & Environment](#tools--environment)

---

## Overview

This project presents the design, schematic capture, and SPICE-level simulation of a 6T SRAM cell using CNTFET technology. CNTFETs offer superior electrostatic control, near-ballistic transport, and lower power dissipation compared to conventional silicon MOSFETs, making them a promising candidate for next-generation memory circuits. The primary goals of this work are:

- To implement a functionally correct 6T SRAM cell using a CNTFET compact model.
- To characterize read stability, write margin, and static noise margin (SNM).
- To compare performance metrics with equivalent CMOS implementations.

---

## Background

### Why CNTFETs?

Carbon Nanotube Field-Effect Transistors exploit the quasi-one-dimensional structure of single-walled carbon nanotubes (SWCNTs) as the channel material. Key advantages over bulk silicon include:

- **Higher carrier mobility** — near-ballistic transport at nanoscale channel lengths.
- **Better electrostatic control** — cylindrical gate geometry reduces short-channel effects.
- **Lower supply voltage operation** — enabling significant dynamic power savings.
- **Thermal stability** — superior heat dissipation along the nanotube axis.

### Why 6T SRAM?

The 6T topology (two cross-coupled CMOS inverters + two access transistors) is the industry-standard SRAM bitcell due to its balance of area, stability, and speed. Replacing MOSFETs with CNTFETs in this cell directly leverages CNTFET strengths while retaining the well-understood 6T operational framework.

---

## Cell Architecture

The 6T CNTFET SRAM cell consists of:

| Transistor | Type | Role |
|-----------|------|------|
| PU1 (Pull-Up 1) | p-CNTFET | Left inverter load |
| PD1 (Pull-Down 1) | n-CNTFET | Left inverter driver |
| PU2 (Pull-Up 2) | p-CNTFET | Right inverter load |
| PD2 (Pull-Down 2) | n-CNTFET | Right inverter driver |
| PG1 (Pass-Gate 1) | n-CNTFET | Access transistor (BL side) |
| PG2 (Pass-Gate 2) | n-CNTFET | Access transistor (BLB side) |

**Nodes:**
- `Q` — storage node (true)
- `QB` — storage node (complementary)
- `BL` / `BLB` — bit-line / bit-line bar
- `WL` — word-line (access control)
- `VDD` / `GND` — power rails

**Operation Modes:**

- **Hold:** WL = 0. Cross-coupled inverters maintain stored state. Bitlines are precharged.
- **Read:** WL = 1, BL and BLB precharged to VDD. The stored value discharges one bitline; the sense amplifier detects the differential.
- **Write:** WL = 1, BL/BLB driven to the desired data. The stronger write driver overwrites the internal feedback state.

---

## Transistor Technology

The design uses the **Stanford CNTFET SPICE model** (Deng & Wong, 2007), which captures:

- Quantum capacitance of the nanotube
- Schottky barrier effects at metal–nanotube contacts
- Phonon scattering in both acoustic and optical modes
- Diameter-dependent threshold voltage: `Vth ≈ 0.436 / d (nm)`

**Model parameters used:**

| Parameter | Value |
|-----------|-------|
| Chirality vector | (19, 0) — semiconducting zigzag |
| Tube diameter | ~1.487 nm |
| Number of tubes per device | 1 (configurable) |
| Gate dielectric (EOT) | ~4 nm HfO₂ |
| Source/drain extension length | 32 nm |
| Physical channel length | 32 nm |
| Power supply (VDD) | 0.9 V |

---

## Design Parameters

| Parameter | Value |
|-----------|-------|
| Supply Voltage (VDD) | 0.9 V |
| Cell ratio (CR = W_PD / W_PG) | 2 |
| Pull-up ratio (PR = W_PU / W_PG) | 0.5 |
| Bitline precharge voltage | VDD |
| Word-line swing | 0 → VDD |
| Temperature | 27 °C |

> Cell ratio and pull-up ratio are the primary knobs for tuning read stability vs. write-ability. Sizing follows standard 6T SRAM design guidelines adapted for CNTFET drive-current characteristics.

---

## Simulation Setup

All simulations are performed in **Cadence ADE L** using **Spectre** as the engine.

### Netlist Inclusion

The Stanford CNTFET model file is included at the top of the testbench netlist:

```spice
include "/path/to/CNTFET.spi"
```

### Analyses Performed

**1. DC Operating Point**
- Verifies correct bistable states at Q and QB.
- Confirms pull-up and pull-down transistor bias conditions.

**2. Transient Analysis**
- Applies WL, BL, and BLB stimulus sequences to test:
  - Hold → Read → Hold → Write → Hold transitions.
- Typical simulation time window: 0 – 10 ns.
- Time step: 1 ps.

**3. Static Noise Margin (SNM) — DC Sweep**
- Two back-to-back DC sweeps on Q and QB to obtain the butterfly curve.
- SNM is extracted as the side length of the largest square fitting inside the butterfly.

**4. Write Margin**
- BL forced to 0 (or VDD for write-0 / write-1), WL raised.
- Write margin measured as the minimum bitline voltage that successfully flips the cell.

**5. N-curve / Read Current**
- WL = VDD, BLB = VDD, BL swept.
- Extracts static current (SINM) and voltage (SVNM) noise margins.

### Stimulus Example (Transient)

```
* Word-line pulse
VWL WL 0 PULSE(0 0.9 1n 50p 50p 2n 5n)

* Bit-lines precharged, then driven for write
VBL  BL  0 PULSE(0.9 0.9 0 0 0 10n 10n)   ; hold precharge
VBLB BLB 0 PULSE(0.9 0   3n 50p 50p 1n 5n) ; write '1' into Q
```

---

## Key Performance Metrics

| Metric | Description |
|--------|-------------|
| **SNM (Read)** | Static Noise Margin during read access — measures read stability |
| **SNM (Hold)** | SNM when WL = 0 — measures data retention robustness |
| **Write Margin** | Minimum bitline drive needed to flip the cell |
| **Read Current (I_read)** | Current through PD during read — determines sense-amp speed |
| **Leakage (I_leakage)** | Sub-threshold leakage in hold mode — determines standby power |
| **Access Time** | Time from WL rising to reliable bitline differential (≥50 mV) |
| **Power Dissipation** | Dynamic + static power at nominal VDD |

---

## Tools & Environment

| Tool | Version / Notes |
|------|----------------|
| Cadence Virtuoso | IC617 |
| Simulator | Spectre (ADE L) |
| OS | RHEL 6 |
| CNTFET Model | Stanford CNTFET SPICE model (Deng & Wong, 2007) |
| Schematic Entry | Virtuoso Schematic Editor |
| Waveform Viewer | Virtuoso Visualization & Analysis (VIVA) |

---

## References

1. J. Deng and H.-S. P. Wong, "A Compact SPICE Model for Carbon-Nanotube Field-Effect Transistors Including Nonidealities and Its Application—Part I: Model of the Intrinsic Channel Region," *IEEE Trans. Electron Devices*, vol. 54, no. 12, pp. 3186–3194, Dec. 2007.
2. J. Deng and H.-S. P. Wong, "A Compact SPICE Model for Carbon-Nanotube Field-Effect Transistors Including Nonidealities and Its Application—Part II: Full Device Model and Circuit Performance Benchmarking," *IEEE Trans. Electron Devices*, vol. 54, no. 12, pp. 3195–3205, Dec. 2007.
3. E. Seevinck, F. J. List, and J. Lohstroh, "Static-Noise Margin Analysis of MOS SRAM Cells," *IEEE J. Solid-State Circuits*, vol. SC-22, no. 5, pp. 748–754, Oct. 1987.
4. Stanford Nanofabrication Facility, "Stanford CNTFET Model," [Online]. Available: https://nano.stanford.edu/stanford-multi-walled-carbon-nanotube-field-effect-transistor-model
5. N. Weste and D. Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th ed. Addison-Wesley, 2011.

---

*Designed as part of an Electronics Engineering project on emerging semiconductor technologies — Hyderabad.*
