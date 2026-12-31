# Ready-to-Drive-Sound (RTDS) & Low-Voltage Control PCB (v2)

A 2-layer, schematic-driven automotive PCB designed in **KiCad 9** for **Piranha Racing** (Formula / eBAJA electric vehicle). This v2 revision upgrades a field-proven v1 board into a DRC-clean, production-ready hardware package with inductive transient protection, current-sized power routing, and a continuous ground plane.

![RTDS v2 3D Render](docs/RTDS_v2.png)
![RTDS v2 3D Render](docs/RTDS_v2-pic2.png)

## System Overview & Circuit Architecture
The board interfaces the vehicle's low-voltage (12V) wiring harness via a **35-pin TE Connectivity AMPSEAL (`1-776231-4`)** automotive header to manage Ready-to-Drive interlocks, high-voltage contactor enabling, Tractive System Active Light (TSAL) signaling, and audible alerts:

* **NE555 Monostable / Power-On Timer:** Configured with a fixed `10 kΩ` series resistor, a `20 kΩ` Bourns 3296W multi-turn trimmer potentiometer (`RV1`), and a `100 µF 25V` electrolytic timing capacitor (`C1`) to tune the RTDS buzzer duration ($T \approx 1.1 \cdot (R_1 + RV_1) \cdot C_1$) between `1.1 s` and `3.3 s` for technical inspection compliance.
* **Relay Switching & Latching Logic:** Integrates two SPDT automotive relays (`K1`, `K2`) and one double-coil latching DPDT relay (`K3`, KEMET `EC2-12TNU`) to handle Master Switch, Kill Switch 1/2, Brake Switch, Push Button, HV Contactor, TSAL, and Reverse Light/Buzzer interlocks.
* **Inductive Flyback & Noise Protection:** Places `1N4007` flyback diodes (`D1–D4`) in parallel across every relay coil (including both Set and Reset coils on `K3`) to clamp reverse-EMF voltage spikes and protect the `NE555P` timer IC from false resets or damage.

## Key Engineering Upgrades (v1 → v2)
| Feature | v1 (Direct Layout) | v2 (Schematic-Driven) |
| :--- | :--- | :--- |
| **Design Flow** | Routed directly in PCBnew (`net 0`) | Full Eeschema capture with ERC (`0` errors) and forward-annotated netlist |
| **Coil Protection** | None | `4× 1N4007` flyback diodes (`D1–D4`) across all relay coils |
| **Trace Widths** | Uniform `0.5 mm` tracks | Net-class rules: **`1.0 mm`** for `+12V`/load nets, **`0.4 mm`** for logic signals |
| **Ground Return** | Point-to-point `0.5 mm` traces | Solid **`B.Cu` `GND` copper pour** with thermal-relief pad connections |
| **Verification** | Manual visual check | Automated KiCad **DRC (`0` errors, `0` unconnected items)** |

## Schematic
![RTDS v2 Schematic](docs/rtds_v2_schematic.png)

## Manufacturing Specifications
* **Board Dimensions:** `92.18 mm × 71.03 mm` (2-layer FR-4, `1.6 mm` thickness, `1 oz / 35 µm` copper)
* **Minimum Trace / Clearance:** `0.4 mm` signal / `1.0 mm` power / `0.25 mm` clearance
* **Fabrication Output:** Ready-to-order Gerber & Excellon drill package located in [`manufacturing/RTDS_v2_Gerbers.zip`](manufacturing/RTDS_v2_Gerbers.zip)
