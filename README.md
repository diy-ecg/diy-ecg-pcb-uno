# diy-ecg-pcb-uno

# DIY ECG Amplifier Boards & Active Electrodes (Arduino Uno / Uno Q)

This repository contains the KiCad (v9) design files for **DIY ECG (Electrocardiogram) amplifier shields** and **switchable active/passive electrode boards**.
The boards are designed as **Arduino Uno / Uno Q–compatible shields** and are intended for **educational, experimental, and research use**.

## Sub-Projects

| Folder | Description | Status |
| :--- | :--- | :--- |
| **Root (`diy-ecg-pcb-uno.*`)** | Original single-lead differential ECG shield (MCP6004) | Tested |
| **`Cinch_Switch/`** | Cinch switch port adapter board | Tested |
| **`ECG_Amplifier_v4_RCA_Contact/`** | **v4 Arduino Shield**: 2× onboard `Same Sky RCJ-012` RCA jacks, solid bottom GND plane, PPG header (`A1`), and **DC electrode contact-resistance monitoring** (`A2` right / `A3` left) + JLCPCB Gerber ZIP | Current |
| **`Active_Electrode_THT_v2/`** | **Switchable Active/Passive Electrode (THT, inverted-T PCB, `35.6 × 40.0 mm`)**: `MCP6041` unity-gain buffer, CR1220 coin cell, `3.5 mm` screw terminal, `Same Sky RCJ-012` RCA jack, and vertical SPDT slide switch (`ACTIVE` / `PASSIVE`) + JLCPCB Gerber ZIP | Current |
| **`ECG_Einthoven_3Ch_v1/`** | **3-Channel Einthoven Direct-to-Digital Shield**: 3× single-ended channels (`RA`/`LA`/`LL` on `A0`–`A2`) + PPG (`A3`) + `VG` (`A4`) on a single `MCP6004` + JLCPCB Gerber ZIP | **Experimental / Untested** |
| **`Simulation/`** | KiCad SPICE equivalent circuit (`Ersatzschaltbild_EKG.kicad_sch`) with 4-electrode skin model, torso/heart source, 50 Hz mains coupling, and `ECG_Hardware_Handover_p5js.md` | Documentation |

## Overview
- Analog front-end for ECG signal acquisition
- Uses a **MCP6004** quad operational amplifier (and **MCP6041** on the active electrodes)
- Includes:
  - Differential ECG amplification (v4) or direct-to-digital 3-channel sampling (Einthoven 3-Ch)
  - Biasing to a virtual ground (mid-supply, `1.65 V` at `3.3 V`)
  - Common-mode / body reference feedback (`REF`)
  - Electrode contact-resistance measurement via `A2` / `A3` (v4)

The design is optimized for **low-cost components** and **didactic clarity**, making it suitable for
university courses, lab exercises, and DIY learning projects.

## Intended Use
These boards are **not medical devices** and must **not** be used for diagnostic or clinical purposes.
They are intended exclusively for:
- Education and teaching
- Private experimentation
- Research and prototyping

## License
This hardware design is licensed under the  
**CERN Open Hardware Licence Version 2 – Non-Commercial (CERN-OHL-NC v2)**.

You are free to study, modify, and manufacture the design for **private, educational, and research purposes**.
**Commercial use, sale, or mass production is not permitted** without explicit permission.

## Author
Jens Bongartz - info@diy-ecg.org
