# Multi-Range Analog Voltmeter

Team QuadX designed and built a three-range DC voltmeter around a single 0–5 V analog panel meter. A rotary switch selects the 0–1 V, 0–5 V, or 0–25 V range. The design includes an overload protection circuit and separate front-panel indicators for overload and reversed probe polarity.

<p align="center">
  <a href="docs/voltmeter.jpeg">
    <img src="docs/voltmeter.jpeg" alt="Finished analog voltmeter with its panel meter, rotary range selector, warning LEDs, and test probes" width="350">
  </a>
</p>

## How to read the meter

Select the range, read the needle on the 0–5 scale, and multiply the reading by the corresponding factor.

| Selected range | Signal conditioning | Scale multiplier | A needle reading of 3 means |
| --- | --- | --- | --- |
| 0–1 V | LM358 amplifier with a nominal gain of 5 | × 0.2 | 0.6 V |
| 0–5 V | Unity-gain signal path | × 1 | 3 V |
| 0–25 V | Resistive divider with nominal 5:1 attenuation | × 5 | 15 V |

## Circuit design

The circuit uses LM358 op-amps for signal conditioning and buffering. On the 0–25 V range, an output buffer isolates the resistive divider from the panel meter so the meter movement does not load the divider. Onboard trimmers allow the ranges to be calibrated against a known DC voltage.

### Protection and indicators

| Feature | Purpose |
| --- | --- |
| **Overload protection** | A 5.1 V Zener diode and transistor cutoff stage are designed to interrupt current to the meter movement when the selected range is exceeded. |
| **Overload indicator (MAX)** | The MAX LED warns the user when the input voltage is too high for the selected range. |
| **Reverse-voltage indicator (REV)** | The REV LED warns the user when the probes are connected with reversed polarity. |

<p align="center">
  <a href="docs/schematic.png">
    <img src="docs/schematic.png" alt="Voltmeter schematic showing the range selector, signal conditioning stages, protection circuit, and panel meter connections" width="500">
  </a>
</p>

## PCB and enclosure

The team simulated the circuit in **NI Multisim** and tested it on a breadboard before designing the two-layer PCB in **Altium Designer**. The enclosure was modeled in **SOLIDWORKS** and 3D-printed in PLA. Its front panel holds the analog meter, rotary selector, O/L and REV indicators, and probe terminals.

<p align="center">
  <a href="docs/voltmeter%20inside.jpeg">
    <img src="docs/voltmeter%20inside.jpeg" alt="Internal view of the assembled voltmeter showing the PCB and front-panel wiring" width="350">
  </a>
</p>

## Project files

| File or folder | Contents |
| --- | --- |
| [Multisim simulation](simulation/Voltmeter_final.ms14) | Circuit model for NI Multisim 14 |
| [Altium project](hardware/Analog_Voltmeter.PrjPcb) | PCB project entry point |
| [Schematic source](hardware/Voltmeter_schematic.SchDoc) | Editable Altium schematic |
| [PCB layout](hardware/final_PCB.PcbDoc) | Two-layer board layout |
| [PCB STEP model](hardware/final_PCB.step) | 3D model of the circuit board |
| [Documentation and photos](docs/) | Schematic image and photographs of the assembled voltmeter |

## Team

**Team QuadX**  
Department of Electronic and Telecommunication Engineering, University of Moratuwa, Sri Lanka

- [Tharusha Samaranayake](https://github.com/TharushaGS)
- [H. W. K. K. Hansakodi](https://github.com/Kalhara-Hfor)
- [H. N. D. Hapuarachchi](https://github.com/NxWxM)
- [W. G. I. D. Jayathissa](https://github.com/ishara-mora)
