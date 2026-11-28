# Multi-Range Analog Voltmeter

Team QuadX designed and built a three-range DC voltmeter that uses a single 0–5 V analog panel meter. A rotary switch selects the input range: 0–1 V, 0–5 V, or 0–25 V. The circuit amplifies, buffers, or attenuates the input so that each range uses the full sweep of the needle.

<p align="center">
  <a href="docs/voltmeter.jpeg">
    <img src="docs/voltmeter.jpeg" alt="Finished analog voltmeter with rotary range selector and test probes" width="350">
  </a>
</p>

## How to read the meter

Read the needle on the 0–5 scale and apply the multiplier for the selected range. For example, a needle reading of **3** represents a different input voltage on each range.

| Selected range | Signal conditioning | Multiply the scale reading by | A reading of 3 means |
| --- | --- | --- | --- |
| 0–1 V | LM358 amplifier with a nominal gain of 5 | 0.2 | 0.6 V |
| 0–5 V | Unity-gain signal path | 1 | 3 V |
| 0–25 V | Resistive divider with nominal 5:1 attenuation | 5 | 15 V |

## Circuit design

The design uses LM358 op-amps for signal conditioning and buffering. On the 0–25 V range, a buffer isolates the high-resistance divider from the panel meter so the meter movement does not load the divider. Onboard trimmers allow the ranges to be calibrated against a known DC input.

The protection circuit uses a 5.1 V Zener diode and a transistor cutoff stage intended to limit current through the meter during an overload. Separate LEDs indicate overvoltage and reversed probe polarity.

<p align="center">
  <a href="docs/schematic.png">
    <img src="docs/schematic.png" alt="Circuit schematic showing the range selector, signal conditioning, protection, and panel meter connections" width="500">
  </a>
</p>

## PCB and enclosure

The circuit was simulated in **NI Multisim** and tested on a breadboard before the two-layer PCB was designed in **Altium Designer**. The enclosure was modeled in **SOLIDWORKS** and 3D-printed in PLA. Its front panel holds the analog meter, rotary selector, indicator LEDs, and probe terminals.

<p align="center">
  <a href="docs/voltmeter%20inside.jpeg">
    <img src="docs/voltmeter%20inside.jpeg" alt="Internal view of the assembled voltmeter showing the PCB and panel wiring" width="350">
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
| [Documentation and photos](docs/) | Schematic image and photographs of the assembled instrument |

## Team

**Team QuadX**  
Department of Electronic and Telecommunication Engineering, University of Moratuwa, Sri Lanka

- [Tharusha Samaranayake](https://github.com/TharushaGS)
- H. W. K. K. Hansakodi
- H. N. D. Hapuarachchi
- W. G. I. D. Jayathissa
