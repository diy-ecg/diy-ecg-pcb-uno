# ECG Einthoven 3-Channel Shield v1.0 (Experimental / Untested)

> **Status: Experimental / Not yet hardware-tested.**
> The schematic and PCB pass KiCad ERC/DRC, but the circuit has not yet been built and verified on real hardware.

## Concept
- 3× independent non-inverting front-end channels (`RA` on `A0`, `LA` on `A1`, `LL` on `A2`, gain `101`, `0.48 Hz – 48 Hz`) plus 1× virtual ground buffer (`VG` = `1.65 V`, routed to `A4`) on a single **MCP6004**
- 3× `Same Sky RCJ-012` RCA jacks along the top edge
- 4th ADC channel (`A3`) broken out to 3-pin header `J10` for a PPG sensor
- Einthoven Leads I, II, III (and Goldberger aVR, aVL, aVF) are computed digitally in software on the Arduino Uno Q / p5.js
