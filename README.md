# Multi-Range Analog Voltmeter

Team QuadX designed and built a three-range DC voltmeter around a single 0–5 V analog panel meter. A rotary switch selects the measurement range, and the circuit scales the input so the same needle can display voltages across all three ranges.

## How the ranges work

| Selected range | Signal conditioning | Example at full scale |
| --- | --- | --- |
| 0–1 V | An LM358 amplifier applies a gain of 5. | 1 V input → 5 V at the meter |
| 0–5 V | The signal uses a unity-gain path. | 5 V input → 5 V at the meter |
| 0–25 V | A resistor divider attenuates the input by a factor of 5. | 25 V input → 5 V at the meter |

## Design and fabrication

- **Circuit simulation:** Multisim was used to evaluate the input divider and op-amp stages before breadboard testing.
- **PCB:** The schematic and two-layer board were designed in Altium Designer.
- **Enclosure:** The housing was modeled in SOLIDWORKS and 3D-printed in PLA with cutouts for the panel meter and controls.
- **Calibration and protection:** The design includes onboard trimmers, an overvoltage cutoff circuit, and indicators for overload and reversed probe polarity.

## Team

**Team QuadX** · Department of Electronic and Telecommunication Engineering, University of Moratuwa, Sri Lanka

Tharusha Samaranayake · H. W. K. K. Hansakodi · H. N. D. Hapuarachchi · W. G. I. D. Jayathissa
