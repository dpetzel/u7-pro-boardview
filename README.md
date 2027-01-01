# Ubiquiti U7-Pro main board reconstruction (work in progress)

A KiCad 10 reverse-engineering project for the main board of the Ubiquiti UniFi U7 Pro access point: part placement and
identification from photos, published as an interactive boardview for repair work.

**[Open the boardview](https://www.dpetzel.info/u7-pro-boardview/)**

> [!WARNING]
> **Unofficial, incomplete and possibly wrong.**
> * **Not official.** Not made, endorsed or checked by Ubiquiti Inc., and not based on official schematics or layout
>   files. "Ubiquiti" is a trademark of Ubiquiti Inc.; this project is not affiliated with it.
> * **Made by a hobbyist.** Reverse engineered by an untrained hobbyist from photos, not by an electronics
>   professional.
> * **Incomplete and possibly wrong.** No copper is traced and most nets are not drawn. Positions, values, part
>   numbers and connections may be wrong, and your board version may differ.
> * **Use at your own risk.** Board-level repair can destroy hardware and can be dangerous; the PoE section carries
>   about 54 V. Check everything against your own board, your own measurements and the manufacturers' datasheets before
>   you solder or apply power. Provided "as is" with no warranty of any kind; the authors and contributors accept no
>   liability for any damage or injury.

## Board

| Board | PCB number | KiCad board | State |
|---|---|---|---|
| Main board | `11-01272-05` | `11-01272-05.kicad_pcb` | Top: photo, outline, and the larger power, PoE and Ethernet parts. Bottom: only the two status LEDs, at approximate positions |

The PCB number is printed on the top silkscreen, above the heat-spreader plate. The board is round, about 167 x 148 mm.

## Repository

| Path | What |
|---|---|
| `11-01272-05.kicad_*` | Board and root schematic. The top photo is embedded on `Eco1.User` |
| `11-01272-05_power.kicad_sch` | PoE input and power stage |
| `11-01272-05_top-parts.kicad_sch` | Other top side parts; no nets traced |
| `symbols/`, `U7-PRO.pretty/` | Custom symbols and footprints (MP8009, PT-024560, LK24148SN) |
| `boardview/11-01272-05-readings.csv` | Known meter readings, shown on their pads in the boardview |
| `boardview.toml`, `.github/workflows/boardview.yml` | Boardview settings and build, using [kicad-boardview](https://github.com/dpetzel/kicad-boardview) |

## Main parts

| Ref | Part | Notes |
|---|---|---|
| J14 | RJ45 jack | PoE input. The footprint is a stand-in; its pad positions are not confirmed |
| T2 | FPE LK24148SN | Ethernet magnetics, 24 pins. No public datasheet found |
| BBR1, BBR2 | KMB210SH | PoE input bridges. Pins 1 and 2 = AC, 3 = +, 4 = - |
| PR101, PR102 | 0 ohm 0805 | Links on the PL36 choke position. PR101 is in series between the bridge + outputs and PD10 |
| PD10 | SMCJ58A (marked GGG) | PoE input TVS |
| PR83 | 24.9 kohm | 24.9 kohm is the standard PoE detection value |
| PU17 | MPS MP8009 | PoE powered-device interface and flyback controller |
| PQ2 | N-channel MOSFET, marked E65 N20 | Part number not confirmed |
| PT1 | LI TAI PT-024560 | Flyback transformer. No public datasheet found |
| PL19, PL20, PL45 / PL46 | 1.5 uH / 2.2 uH | Supply inductors |
| J9 | 4-pin 2.54 mm header | 1.8 V UART, no header fitted. Pin 1 is the square pad |

PoE input path: J14, T2, BBR1/BBR2, PR101, PD10.

## Accuracy

* Positions come from one photo, scaled on the J9 header (2.54 mm pitch). Expect 1-2 % scale error.
* Small parts have a value only where it is printed on the part. Parts whose reference could not be read with certainty are
  left out, so a part missing here may still be on the board.
* D31 and D44 (status LEDs, bottom side) are placed to within 1-2 mm, and their rotation is not confirmed.
* The edge under J14 is estimated, because the jack covers it.
* The brand logo is covered in the embedded photo.

## Not done yet

* The bottom side
* PU4, PU7, PU18, PU19, U33, D9, D47, the rectifier next to PT1, J15, the antenna connectors, and everything under the shield cans
* Nets and copper

Corrections are welcome: please open an issue.

## License

[CC BY-SA 4.0](LICENSE) for the original work here. Third-party symbols and footprints keep their own terms.
