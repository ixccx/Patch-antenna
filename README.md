# Microstrip Patch Antenna Design & Optimization at 1.2 GHz

**King Abdulaziz University | EE424 | 2025**

## Overview
Designed and simulated a microstrip patch antenna fed by a 50-ohm transmission line operating at 1.2 GHz. The project involved a step-by-step optimization process, starting from a basic patch to implementing an **Inset-fed matching technique** to resolve initial impedance mismatching issues.

## Methods Implemented
- **Initial Design:** Analytical calculation of patch dimensions (W = 76.78 mm, L = 60.233 mm) and baseline simulation.
- **TL Redesign:** Adjusting the width of the microstrip transmission line in an attempt to match the patch impedance.
- **Inset-fed Matching:** Cutting into the patch ($Y_0 = 24.33$ mm, gap = 0.68 mm) to lower the input impedance and achieve a deep resonance match.

## Results
The project successfully demonstrated the effectiveness of the inset-fed technique in improving the reflection coefficient ($S_{11}$):

| Matching Method | Gain (dBi) | S11 (Magnitude) | Conclusion |
|--------|----------|------|----------------------|
| Initial Design | 2.98 dBi | -4.0 dB | Poor performance / Mismatched |
| Redesigned TL | 3.85 dBi | -6.0 dB | Slight improvement |
| **Inset-Fed Technique** | **3.32 dBi** | **-31.86 dB** | **Perfectly matched** |

## Tools
- CST Studio Suite (3D EM Simulation)
- Impedance Matching Analytical Calculations
