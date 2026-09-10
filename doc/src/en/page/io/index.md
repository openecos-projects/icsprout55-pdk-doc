# I/O Pad Library

## Library Overview

The ICS55 I/O pad library is located under `IP/IO/ICsprout_55LLULP1233_IO_251013/` and is identified as:

- **Library Name**: ICSIOA_N55_3P3
- **Process**: 55nm Low-Leakage Ultra-Low-Power (55LLULP)
- **Metal Option**: 1P6M1TM (1 Poly, 6 Metal, 1 Thick Metal)
- **I/O Voltage**: 3.3 V
- **Core Voltage**: 1.2 V
- **Total Cells**: 23

The application datasheet describes this library as a 1.2 V core / 3.3 V I/O library.
Its recommended operating limits are 1.08 V to 1.30 V for the core supply and
2.97 V to 3.63 V for the I/O supply, over -40 C to 125 C. The datasheet specifies
50 kohm pull-up and pull-down options, Schmitt-trigger input thresholds, and
programmable output drive levels of 2 mA, 8 mA, 10 mA, and 16 mA. Note that the
drive-strength bits `DS0` and `DS1` in `P65_1233_PBMUX` are **active-low** (`00`: 16 mA,
`01`: 10 mA, `10`: 8 mA, `11`: 2 mA), and output enable `OE` is positive-true.
These values are datasheet-level operating guidance; use the individual Liberty and
cell sections for cell-specific timing and electrical limits.

## Deliverables

| Directory | File(s) | Description |
| --- | --- | --- |
| `liberty/` | 6 `.lib` files | Liberty timing for 6 PVT corners (12 cells) |
| `lef/` | `ICSIOA_N55_3P3_1P6M1TM.lef`, `..._ecos.lef` | Cell LEF (standard and ECOS-adapted, 23 cells) |
| `gds/` | `ICSIOA_N55_3P3_1P6M1TM.gds` | GDSII layout (23 cells) |
| `cdl/` | `ICSIOA_N55_3P3.cdl` | CDL netlist for LVS (23 cells + subckts) |
| `verilog/` | `icsIOA_N55_3P3.v` | Behavioral Verilog model (13 functional modules) |
| `cell_list/` | `ICSIOA_N55_3P3.txt` | Plain-text cell listing (23 cells) |
| `doc/` | `ICSIOA_N55_3P3_Application_Datasheet_1P6M.pdf` | Application datasheet |

!!! note "View Distribution Across Formats"
    - **LEF, GDS, CDL, cell_list**: All 23 physical cells.
    - **Verilog (`icsIOA_N55_3P3.v`)**: 13 modules (`P65_1233_CORNER` and the 9 physical filler cells omit behavioral models; `CUT` is modeled).
    - **Liberty (`.lib`)**: 12 characterized cells (`CORNER`, the 9 fillers, and `CUT` lack timing arcs and are omitted).

## Timing Corners

| Corner File | Process | Core V (V) | I/O V (V) | Temp (°C) |
| --- | --- | --- | --- | --- |
| `ICSIOA_N55_3P3_tt_1p2_3p3_25c.lib` | Typical | 1.20 | 3.30 | 25 |
| `ICSIOA_N55_3P3_ss_1p08_2p97_125c.lib` | Slow | 1.08 | 2.97 | 125 |
| `ICSIOA_N55_3P3_ss_1p08_2p97_m40c.lib` | Slow | 1.08 | 2.97 | −40 |
| `ICSIOA_N55_3P3_ff_1p32_3p63_125c.lib` | Fast | 1.32 | 3.63 | 125 |
| `ICSIOA_N55_3P3_ff_1p32_3p63_m40c.lib` | Fast | 1.32 | 3.63 | −40 |
| `ICSIOA_N55_3P3_ff_1p32_3p63v_0c.lib` | Fast | 1.32 | 3.63 | 0 |

## I/O Cell List

The library provides the following 23 I/O cells:

### Pad Cells

| Cell Name | Description |
| --- | --- |
| `P65_1233_PAR` | Analog I/O pad with nominal 300 ohm series resistance; Verilog exposes `A` and `PAD` |
| `P65_1233_PAR_5` | Analog I/O pad with nominal 5 ohm series resistance; Verilog exposes `A` and `PAD` |
| `P65_1233_PBMUX` | Bidirectional I/O cell with analog pin, 50 kohm pull-up/pull-down resistors, input enable, output enable, and active-low drive-strength controls (`DS0`, `DS1`) |
| `P65_1233_PWE` | Crystal oscillator cell with high-true enable and low-frequency operation around 20 MHz; Verilog exposes `E`, `XIN`, `XOUT`, and `XC` |

### Corner Cell

| Cell Name | Description |
| --- | --- |
| `P65_1233_CORNER` | Corner cell for pad-ring construction; present in LEF/GDS, not in the Verilog model |
| `P65_1233_CUT` | Cut cell for pad-ring power-domain isolation (corresponds to datasheet `POWER CUT1`; `POWER CUT 2` and `POWER CUT 3` are available upon request) |

### Power / Ground Pads

| Cell Name | Description |
| --- | --- |
| `P65_1233_VDD1` | Core power pad (VDD 1.2 V) |
| `P65_1233_VDD1A` | Core power pad (VDD 1.2 V, analog) |
| `P65_1233_VDD3` | I/O power pad (VDD 3.3 V) |
| `P65_1233_VDDIO3` | I/O ring power pad (VDDIO 3.3 V) |
| `P65_1233_VSS1` | Core ground pad |
| `P65_1233_VSS1A` | Core ground pad (analog) |
| `P65_1233_VSS3` | I/O ground pad |
| `P65_1233_VSSIO3` | I/O ring ground pad |

### Filler Cells

| Cell Name | Width |
| --- | --- |
| `P65_1233_FILLER50` | 50 µm |
| `P65_1233_FILLER20` | 20 µm |
| `P65_1233_FILLER10` | 10 µm |
| `P65_1233_FILLER5` | 5 µm |
| `P65_1233_FILLER2` | 2 µm |
| `P65_1233_FILLER1` | 1 µm |
| `P65_1233_FILLER01` | 0.1 µm |
| `P65_1233_FILLER001` | 0.01 µm |
| `P65_1233_FILLER0005` | 0.005 µm |

!!! note
    Filler cells are used to fill gaps in the I/O pad ring to ensure continuity of the power/ground rails and meet DRC requirements. A range of sizes from 50 µm down to 0.005 µm is provided for fine-grained gap filling.
