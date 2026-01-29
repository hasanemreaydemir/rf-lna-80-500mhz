# Wideband 80–500 MHz Low Noise Amplifier (LNA)

## Overview
This project presents the design and simulation of a wideband low-noise amplifier (LNA) operating between 80 and 500 MHz.  
The main objective is to achieve stable and reliable amplification over a wide frequency range rather than optimizing for minimum noise figure at a single frequency.

## Key Features
- Wideband operation from 80 MHz to 500 MHz
- Stability-oriented LNA design
- S-parameter (S11, S21, S22) analysis
- Noise Figure (NF) evaluation
- Microstrip-based input and output matching networks

## Design Approach
The LNA is designed using a single-stage BJT topology.  
Wideband matching networks are implemented using microstrip transmission lines and capacitive elements.  
The design prioritizes unconditional stability across the entire band, accepting a moderate noise figure as a trade-off for wideband performance.

## Tools & Technologies
- RF CAD simulation environment (Microwave Office)
- BJT-based LNA topology
- Microstrip transmission lines
- Smith chart and S-parameter analysis

## Results
- Stable operation across the full 80–500 MHz frequency range
- Flat and moderate gain response
- Acceptable noise figure for wideband applications
- No oscillation observed within the operating band

## Notes
This project focuses on practical RF design considerations such as stability, matching trade-offs, and realistic wideband behavior rather than theoretical minimum noise performance.
