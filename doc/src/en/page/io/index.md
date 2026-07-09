# I/O Pad Library

## Library Overview

The ICS55 I/O pad library is located under `IP/IO/ICsprout_55LLULP1233_IO_251013/` and is identified as:

- **Library Name**: ICSIOA_N55_3P3
- **Process**: 55nm Low-Leakage Ultra-Low-Power (55LLULP)
- **Metal Option**: 1P6M1TM (1 Poly, 6 Metal, 1 Thick Metal)
- **I/O Voltage**: 3.3 V
- **Core Voltage**: 1.2 V
- **Total Cells**: 23

## Deliverables

| Directory | File(s) | Description |
| --- | --- | --- |
| `liberty/` | 6 `.lib` files | Liberty timing for 6 PVT corners |
| `lef/` | `ICSIOA_N55_3P3_1P6M1TM.lef`, `..._ecos.lef` | Cell LEF (standard and ECOS-adapted) |
| `gds/` | `ICSIOA_N55_3P3_1P6M1TM.gds` | GDSII layout |
| `cdl/` | `ICSIOA_N55_3P3.cdl` | CDL netlist for LVS |
| `verilog/` | `icsIOA_N55_3P3.v` | Behavioral Verilog model |
| `cell_list/` | `ICSIOA_N55_3P3.txt` | Plain-text cell listing |
| `doc/` | `ICSIOA_N55_3P3_Application_Datasheet_1P6M.pdf` | Application datasheet |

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
| `P65_1233_PAR` | General-purpose I/O pad |
| `P65_1233_PAR_5` | General-purpose I/O pad (variant) |
| `P65_1233_PBMUX` | Pad with multiplexer |
| `P65_1233_PWE` | Pad with write-enable |

### Corner Cell

| Cell Name | Description |
| --- | --- |
| `P65_1233_CORNER` | Corner pad cell for pad ring construction |
| `P65_1233_CUT` | Cut cell for pad ring |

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
