# Mainboard Design Review — Eurorack Mixer Module

**Project:** Eurorack Mixer Mainboard (`mainboard.kicad_sch`, `mainboard.kicad_pcb`)  
**Format:** KiCad 9.0  
**Board Specs:** 28.0 mm × 110.0 mm (5HP Eurorack width), 2-layer PCB  
**Date:** 2026-08-21  
**Analyzers Run:** `analyze_schematic.py`, `analyze_pcb.py --full`, `cross_analysis.py`, `analyze_thermal.py`  

---

## Overview

The **Eurorack Mixer Mainboard** is a 3-channel audio mixer module designed in the standard 5HP Eurorack form factor (28 mm × 110 mm). It features:
- **Audio Signal Path:** 3 mono audio inputs (`IN1`, `IN2`, `IN3`) with individual attenuator potentiometers (`RV1`, `RV2`, `RV3`).
- **Summing & Output Stages:** Powered by a quad JFET-input operational amplifier (`TL074`, `U1`).
  - **U1A:** Inverting summing amplifier producing `INV_OUT` (Inverted Mix Output).
  - **U1B:** Inverting unity-gain buffer producing `OUT` (Normal Mix Output).
  - **U1C:** Soft-clipping gain stage (+13.4 dB recovery gain) driven by an anti-parallel diode pair (`D5`, `D6`) and variable trimmer (`RV4`), producing `CLIP_OUT`.
  - **U1D:** Unused op-amp section properly terminated in unity gain to GND.
- **Power Architecture:** Standard 10-pin Eurorack power connector (`J1`, ±12V rails) with 10 Ω current-limiting resistors (`R14`, `R16`), series Schottky reverse-polarity protection diodes (`D1`, `D2`), LED power indicators (`D3`, `D4`), and local bulk/bypass decoupling (`C1`–`C6`).

> [!IMPORTANT]
> **Datasheet Verification Notice:** No manufacturer MPNs are defined in the schematic BOM and no local `datasheets/` directory was present. Consequently, all pinout, electrical, and functional findings in this review are **consistency checks against KiCad symbol and footprint libraries**, rather than datasheet-verified against manufacturer component specifications.

---

## Critical Findings

| Severity | Issue | Summary | Section |
|----------|-------|---------|---------|
| **CRITICAL** | `SS-001` / `DS-001` | BOM lacks Manufacturer Part Numbers (0/13 unique parts). Board is not ready for SMT fabrication ordering. | [Sourcing Audit](#sourcing-audit) |
| **ERROR** | `PM-002` | Connectors `J1`–`J7` pads/courtyards sit within 0.08 mm – 0.38 mm of the board edge. | [Footprint Edge Clearance](#footprint-placement) |
| **WARNING** | `VP-001` | 26 untented vias in SMD pads (`C1`–`C4`, `C6`, `D3`, `D4`, `R1`, `R2`, `R4`–`R8`, `R13`, `RV4`, `U1`). Solder wicking risk during reflow. | [Via Analysis](#via-analysis) |
| **WARNING** | `PS-002` | `+12V` power rail reported as split into disconnected islands on B.Cu copper pour. | [Power & Ground](#power--ground) |
| **WARNING** | `EP-AUD` | No ESD / TVS protection diodes on external audio input/output jacks (`J2`–`J7`). | [Protection Devices](#protection-devices) |

---

## Component Summary

| Component Type | Quantity | References |
|----------------|----------|------------|
| **Operational Amplifier** | 1 | `U1` (TL074, SOIC-14) |
| **Resistors (SMD)** | 14 | `R1`–`R16` (0805 & 1206) |
| **Potentiometers** | 4 | `RV1`–`RV3` (Alpha 100k THT), `RV4` (Bourns 20k SMT trimmer) |
| **Capacitors** | 6 | `C1`, `C2` (47 µF Elec SMD), `C3`–`C6` (0.1 µF 0805) |
| **Diodes** | 4 | `D1`, `D2` (20V Schottky SOD-323F), `D5`, `D6` (Signal SOD-123) |
| **LEDs** | 2 | `D3`, `D4` (Red 0805) |
| **Connectors** | 7 | `J1` (IDC 2x5 10-pin header), `J2`–`J7` (WQP-PJ398SM 3.5mm jacks) |
| **Test Points** | 9 | `TP1` (+12V), `TP2` (-12V), `TP3` (GND), `TP5` (GND), `TP7` (`INV_OUT`), `TP8` (`OUT`), `TP9` (`CLIP_OUT`) |

- **Total Component Count:** 47
- **Total Nets:** 28 (including power rails)
- **Power Rails:** `+12V`, `-12V`, `GND`

---

## Power Tree

```
Eurorack Bus Header (J1)
   │
   ├── [Pin 9,10] ─── R14 (10Ω 1206) ─── D1 (Schottky) ───► +12V Rail
   │                                                        ├── D3 + R1 (1kΩ) LED Indicator
   │                                                        ├── C1 (47µF) Bulk Cap
   │                                                        ├── C3 (0.1µF), C5 (0.1µF U1 Pin 4)
   │                                                        └── U1 TL074 V+ (Pin 4)
   │
   └── [Pin 1,2]  ─── R16 (10Ω 1206) ─── D2 (Schottky) ───► -12V Rail
                                                            ├── D4 + R2 (1kΩ) LED Indicator
                                                            ├── C2 (47µF) Bulk Cap
                                                            ├── C4 (0.1µF), C6 (0.1µF U1 Pin 11)
                                                            └── U1 TL074 V- (Pin 11)
```

---

## Signal Analysis Review

### Op-Amp Stage Summary (U1 TL074)

1. **U1A (Inverting Summing Amplifier):**
   - **Inputs:** `IN1` via `RV1` + `R3` (100 kΩ), `IN2` via `RV2` + `R4` (100 kΩ), `IN3` via `RV3` + `R5` (100 kΩ).
   - **Feedback:** `R6` (100 kΩ) from pin 1 to pin 2. Pin 3 connected to GND.
   - **Gain per channel:** \(A_v = -R_f / R_{in} = -100\text{k} / 100\text{k} = -1.0\) (0 dB at max potentiometer position).
   - **Output:** `INV_OUT` (Inverted mix). Driven to `J5` (`INV OUT`) through 1 kΩ buffer resistor `R9`.

### Potentiometer Pinout & Rotation Verification (`RV1`–`RV3`)
- **Pin 1 (CCW / Left):** Connected to `GND`.
- **Pin 2 (Wiper / Center):** Connected to summing resistors `R3`, `R4`, `R5` \(\rightarrow\) `U1A` inverting input.
- **Pin 3 (CW / Right):** Connected to input jacks `J2` (`IN1`), `J3` (`IN2`), `J4` (`IN3`).
- **Rotational Verification:**
  - **Counter-Clockwise (CCW / Min):** Wiper (Pin 2) connects to Pin 1 (`GND`) \(\rightarrow\) Muted (0V).
  - **Clockwise (CW / Max):** Wiper (Pin 2) connects to Pin 3 (Input Signal) \(\rightarrow\) Full volume (100% signal).
- **Status:** **CORRECT.** Potentiometers are wired for standard volume operation (turning clockwise increases volume).

2. **U1B (Inverting Buffer):**
   - **Input:** `INV_OUT` via `R7` (100 kΩ).
   - **Feedback:** `R8` (100 kΩ) from pin 7 to pin 6. Pin 5 connected to GND.
   - **Gain:** \(A_v = -100\text{k} / 100\text{k} = -1.0\) (Overall Gain from inputs to `OUT` = +1.0 / 0 dB).
   - **Output:** `OUT` (Normal mix). Driven to `J6` (`OUT`) through 1 kΩ buffer resistor `R10`.

3. **U1C (Soft-Clipper & Recovery Stage):**
   - **Input:** `OUT` via `R15` (100 kΩ) to non-inverting input pin 10 (`CLIP_DIODES`).
   - **Diode Shunt:** Anti-parallel pair `D5` & `D6` in series with variable resistor `RV4` (20 kΩ) to GND.
   - **Recovery Gain:** Non-inverting configuration with `R12` (100 kΩ feedback) and `R13` (27 kΩ to GND).
   - **Gain:** \(A_v = 1 + \frac{R12}{R13} = 1 + \frac{100\text{k}}{27\text{k}} = +4.70\) (+13.4 dB).
   - **Output:** `CLIP_OUT`. Driven to `J7` (`CLIP OUT`) through 1 kΩ buffer resistor `R11`.

4. **U1D (Unused Section Termination):**
   - Pin 12 (+) tied to `GND`. Pin 13 (-) tied to Pin 14 (output).
   - **Evaluation:** Ideal active termination. Prevents output oscillation and floating pin noise injection.

### Protection Devices
- **Status:** No TVS or ESD protection diodes on external jacks `J2`–`J7`.
- **Mitigation:** Series 1 kΩ resistors (`R9`, `R10`, `R11`) on outputs and 100 kΩ input resistors provide current limiting against ESD transients, but dedicated TVS arrays (e.g., ESDALC6V1) are recommended for high-reliability Eurorack patch environments.

### LED Circuits
- **+12V Indicator (`D3`):** Red LED with `R1` = 1 kΩ. Current \(I \approx 10\text{ mA}\). Dissipation in `R1` = 100 mW (within 120mW rating of 0805, but 2.2 kΩ would reduce heat and power consumption to ~4.5 mA).
- **-12V Indicator (`D4`):** Red LED with `R2` = 1 kΩ. Current \(I \approx 10\text{ mA}\). Dissipation in `R2` = 100 mW.

---

## Power Analysis

### Sleep & Quiescent Current
- **TL074 Quiescent Current:** Typical 5.6 mA total (1.4 mA per channel).
- **LED Indicators:** \(10\text{ mA} (+12\text{V}) + 10\text{ mA} (-12\text{V})\).
- **Total Estimated Quiescent Current:** ~15.6 mA (+12V rail), ~15.6 mA (-12V rail). Excellent low-power footprint for Eurorack systems.

### Inrush & Diode Protection
- **Current Limiting:** `R14` (10 Ω) and `R16` (10 Ω) limit peak inrush charging current into bulk capacitors `C1` and `C2` (47 µF).
- **Reverse Polarity Protection:** `D1` and `D2` (20V 1A Schottky diodes) prevent reverse power rail damage when Eurorack power cables are plugged in backward.

---

## PCB Layout Analysis

### Board Overview
- **Dimensions:** 28.0 mm × 110.0 mm (5HP Eurorack module standard).
- **Copper Layers:** 2 layers (F.Cu, B.Cu), 1.6 mm board thickness, 1 oz copper.
- **Component Side:** Top side contains THT potentiometers (`RV1`–`RV3`) and 3.5mm jacks (`J2`–`J7`) for front panel interface. Bottom side (B.Cu) contains SMD components (`U1`, resistors, capacitors, diodes, power header `J1`).

### Footprint Placement & Edge Clearances
- **Finding (`PM-002`):** Jacks `J2`–`J7` and header `J1` are flagged for edge clearances < 1.0 mm (pads as close as 0.08 mm to board edge).
- **Triage:** In 5HP Eurorack boards (28 mm width), 3.5 mm jacks mounted side-by-side span almost the entire board width. However, ensure edge routing / mouse-bite breakout tabs do not clip outer pads or expose copper edges.

### Via Analysis & Via-in-Pad (`VP-001`)
- **Finding:** 26 vias land inside SMD pads across `C1`–`C4`, `C6`, `D3`, `D4`, `R1`, `R2`, `R4`–`R8`, `R13`, `RV4`, and `U1`.
- **Risk:** During reflow soldering, solder paste can wick down un-capped via holes, leading to starved solder joints or component tombstoning.
- **Recommendation:** Shift vias slightly outside pad boundaries (dog-bone fanout) or set via tenting on solder mask layers.

### Power & Ground Plane Integrity (`PS-002`)
- **Finding:** The `+12V` rail is reported to have disconnected islands on B.Cu pour.
- **Recommendation:** Run KiCad's `Edit → Fill All Zones (Shortcut: B)` and inspect copper fill continuity. Ensure GND plane fill on F.Cu and B.Cu is continuous with adequate stitching vias around TL074 and audio jacks.

---

## Schematic ↔ PCB Cross-Reference

| Metric | Schematic | PCB Layout | Status |
|--------|-----------|------------|--------|
| **Component Count** | 47 | 47 | **MATCH (100%)** |
| **Net Count** | 28 | 28 | **MATCH (100%)** |
| **Unrouted Nets** | 0 | 0 | **PASSED (100% Routed)** |

---

## Quality & Manufacturing Readiness

### Sourcing Audit (`SS-001` / `DS-001`)
- **MPN Coverage:** 0% (0/13 unique BOM parts have specified Manufacturer Part Numbers).
- **Action Required:** Assign specific MPNs (e.g., Texas Instruments `TL074IDR` for SOIC-14, WQP `PJ-398SM` for jacks, Alpha `RD901F-40-00D` for pots) in schematic properties before generating JLCPCB/LCSC assembly files.

### Ordering & Fabrication Notes
- **Layer Count:** 2 layers, 1.6 mm thickness, HASL Lead-Free or ENIG.
- **Solder Mask / Silkscreen:** Green/Black mask, White silkscreen.
- **DFM Tier:** Standard PCB fab capability (Min trace width 0.2 mm, min drill 0.3 mm).

---

## Skipped / Not Performed Analyses

- **EMC Pre-Compliance Analysis:** Skipped — standalone EMC rule checker script not installed.
- **SPICE Circuit Simulation:** Skipped — `ngspice` simulator not installed on host environment.
- **Gerber File Audit:** Skipped — unzipped raw Gerber layers not present in production folder.
- **Component Lifecycle Audit:** Skipped — requires MPNs and distributor API credentials.

---

## Summary & Recommendations

### Positive Highlights
1. **Solid Analog Circuit Architecture:** Excellent 3-channel mixer design with dual inverted/non-inverted outputs and a soft-clipping gain stage.
2. **Proper Unused Op-Amp Termination:** `U1D` is correctly tied to GND in unity gain, eliminating risk of output oscillation.
3. **Power Protection Included:** Series 10 Ω current limiting resistors and reverse polarity Schottky diodes protect against Eurorack power miswiring.
4. **Clean Schematics & PCB Match:** 100% component and net count parity between schematic and layout.

### Recommended Actions Before Fabrication
1. **Assign MPNs:** Add Manufacturer Part Numbers to all BOM components (`SS-001`).
2. **Fix Via-in-Pad Routing:** Move vias outside SMD pads (`VP-001`) to avoid solder wicking during assembly.
3. **Verify Zone Fill:** Run `Fill All Zones (B)` in KiCad PCB Editor to clear stale plane split warnings (`PS-002`).
4. **Check Board Edge Clearances:** Ensure routing tabs leave 0.3 mm clearance from jack pad copper edges (`PM-002`).
