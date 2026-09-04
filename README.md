# Two-Stage CMOS Operational Amplifier in 65 nm

A transistor-level design and simulation of a two-stage CMOS operational amplifier in Cadence Virtuoso.

## Design approach

- Built an approximately 80 µA bias circuit from a 1.2 V supply.
- Sized the differential and gain-stage devices using the **gm/Id methodology**.
- Used 325 nm channel lengths to meet gain and operating-region targets.
- Added compensation and load components, then verified that all MOSFETs remained in saturation.
- Generated a reusable schematic symbol and confirmed the integrated pre-layout response.

## Reported results

- Approximately **60 dB gain** in the passband
- Stable phase response in the reported operating region
- Approximately **0.7 V output swing**
- Pre-layout symbol simulation matched the original circuit response

## Repository contents

- [`Analog Project Report.pdf`](Analog%20Project%20Report.pdf) — design method, device sizing, and results
- [`Project.zip`](Project.zip) — original Cadence project database

## Technology

`Analog IC Design` · `Cadence Virtuoso` · `65 nm CMOS` · `gm/Id` · `Circuit Simulation`

