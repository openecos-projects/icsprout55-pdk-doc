# Standard Cell Library

## Library Overview

The ICS55 standard cell library is located under `IP/STD_cell/ics55_LLSC_H7C_V1p10C100/` and is identified as:

- **Library Family**: LLSC (Low-Leakage Standard Cell)
- **Cell Height**: H7C — 7-track cell height (1.4 µm at 0.2 µm MET1 pitch)
- **Version**: V1.10 (C100)
- **Core Voltage**: 1.2 V (VDD)

The library provides three threshold voltage (Vt) variants to enable power-performance trade-offs:

| Sub-library | Suffix | Vt Type | Cell Count | Description |
| --- | --- | --- | --- | --- |
| `ics55_LLSC_H7CL` | H7L | Low-Vt (LVT) | 747 | Fastest cells, higher leakage |
| `ics55_LLSC_H7CR` | H7R | Regular-Vt (RVT) | 747 | Balanced speed and leakage |
| `ics55_LLSC_H7CH` | H7H | High-Vt (HVT) | 748 | Lowest leakage, slower |

!!! note
    While `cell_list/ics55_LLSC_H7CH.txt` lists 748 cell names (including `SDFFRX0P5H7H`), all three sub-libraries provide exactly **747 timing-characterized cells** in their Liberty (`.lib`) models (`SDFFRX0P5` is not characterized in Liberty). In LEF and Verilog, all three variants include `SDFFRX0P5`, `SDFFRX1`, `SDFFRX2`, and `SDFFRX3`.

!!! warning "PDK File Notice"
    In `ics55_LLSC_H7CL`, macro `ADDFX1H7L` is defined in `cell_list`, Verilog, Liberty, `_ecos.lef`, and `_ant.lef`, but was inadvertently omitted from the upstream standard `ics55_LLSC_H7CL.lef` (which contains 784 macros instead of 785).

## Datasheet Scope

Typical-corner databooks (`.pdf`) are supplied for **all three sub-libraries** under their respective `doc/` directories:
- `ics55_LLSC_H7CH/doc/ics55_LLSC_H7CH_TYPICAL_V1P2_T25.pdf` (High-Vt)
- `ics55_LLSC_H7CL/doc/ics55_LLSC_H7CL_TYPICAL_V1P2_T25.pdf` (Low-Vt)
- `ics55_LLSC_H7CR/doc/ics55_LLSC_H7CR_TYPICAL_V1P2_T25.pdf` (Regular-Vt)

Their characterization headers identify process `ICsprout_55LLULP1233`, voltage `1.20 V`, and temperature `25 C`. For each documented cell, the databook may provide:

- A logic truth table.
- Cell footprint area.
- Input pin capacitance and maximum output capacitance.
- Minimum, average, and maximum leakage values.
- Rising and falling propagation-delay arcs for each relevant input/output path.
- Conditional internal switching power for output transitions.

These databook values describe the supplied typical characterization point. They are
not substitutes for the selected Liberty corner during multi-corner synthesis or STA.
Use the Liberty files for tool-based timing, capacitance, leakage, and power analysis.

## Cell Naming Convention

Standard cell names follow the pattern:

```
<Function><DriveStrength><CellHeight><VtType>
```

For example: **`NAND2X4H7R`**

| Field | Example | Meaning |
| --- | --- | --- |
| Function | `NAND2` | 2-input NAND gate |
| Drive Strength | `X4` | 4× drive strength |
| Cell Height | `H7` | 7-track height |
| Vt Type | `R` | Regular-Vt |

Drive strengths include: `X0P5` (0.5×), `X0P7` (0.7×), `X1` (1×), `X1P4` (1.4×), `X2` (2×), `X2P5` (2.5×), `X3` (3×), `X3P5` (3.5×), `X4`, `X5`, `X6`, `X7`, `X8`, `X10`, `X12`, `X16`, `X20`.

## Deliverables Per Sub-library

Each Vt variant provides the following file deliverables:

### Liberty Timing Files (`.lib`)

7 PVT (Process-Voltage-Temperature) corners are provided per sub-library. Liberty files use `delay_model : table_lookup` and NLDM filenames:

| Corner | Process | RC | Voltage (V) | Temperature (°C) |
| --- | --- | --- | --- | --- |
| `typ_tt_1p2_25` | Typical | Typical | 1.20 | 25 |
| `ss_rcworst_1p08_125` | Slow | RC-worst | 1.08 | 125 |
| `ss_rcworst_1p2_m40` | Slow | RC-worst | 1.20 | −40 |
| `ss_cworst_1p08_m40` | Slow | C-worst | 1.08 | −40 |
| `ff_rcbest_1p32_m40` | Fast | RC-best | 1.32 | −40 |
| `ff_rcbest_1p08_125` | Fast | RC-best | 1.08 | 125 |
| `ff_cbest_1p32_125` | Fast | C-best | 1.32 | 125 |

### LEF Files

| File | Description |
| --- | --- |
| `ics55_LLSC_H7C{L,R,H}.lef` | Standard cell macro LEF |
| `ics55_LLSC_H7C{L,R,H}_ecos.lef` | ECOS-adapted cell LEF for open-source EDA tools |
| `ics55_LLSC_H7C{L,R,H}_ant.lef` | Antenna-rule-annotated cell LEF |

### Other Deliverables

| Directory | File | Description |
| --- | --- | --- |
| `gds/` | `.gds`, `_M2.gds` | GDSII layout (full and MET2-limited variants) |
| `cdl/` | `.cdl` | Circuit Description Language netlist for LVS verification |
| `verilog/` | `.v` | Behavioral Verilog models for simulation |
| `cell_list/` | `.txt` | Plain-text list of all cell names |
| `doc/` | `.pdf` | Datasheet at typical corner (1.2 V, 25 °C) |

## Cell Families

The library contains the following functional cell families (highly consistent across the three Vt variants, with HVT containing one unique `SDFFR` cell variant):

### Combinational Logic

| Family | Description | Input Count |
| --- | --- | --- |
| INV | Inverter | 1 |
| BUF | Buffer | 1 |
| NAND2 / NAND3 / NAND4 | NAND gates | 2 / 3 / 4 |
| NAND2B / NAND3B / NAND4B | NAND with one inverted input | 2 / 3 / 4 |
| NAND3BB / NAND4BB | NAND with two inverted inputs | 3 / 4 |
| NOR2 / NOR3 / NOR4 | NOR gates | 2 / 3 / 4 |
| NOR2B / NOR3B / NOR4B | NOR with one inverted input | 2 / 3 / 4 |
| NOR4BB | NOR with two inverted inputs | 4 |
| AND2 / AND3 / AND4 | AND gates | 2 / 3 / 4 |
| OR2 / OR3 / OR4 | OR gates | 2 / 3 / 4 |
| XOR2 / XOR3 | Exclusive OR | 2 / 3 |
| XNOR2 / XNOR3 | Exclusive NOR | 2 / 3 |

### Complex / Compound Gates

| Family | Description |
| --- | --- |
| AO21 / AO22 / AO31 | AND-OR compound gates |
| AO211 / AO221 / AO222 | AND-OR compound gates (wider) |
| AOI21 / AOI22 / AOI31 / AOI32 / AOI33 | AND-OR-Invert gates |
| AOI211 / AOI221 / AOI222 | AND-OR-Invert (wider) |
| AOI21B / AOI2BB1 / AOI2BB2 / AOI2XB1 | AND-OR-Invert with inverted inputs |
| OA21 / OA22 / OA31 | OR-AND compound gates |
| OA211 / OA221 / OA222 | OR-AND compound gates (wider) |
| OAI21 / OAI22 / OAI31 / OAI32 / OAI33 | OR-AND-Invert gates |
| OAI211 / OAI221 / OAI222 | OR-AND-Invert (wider) |
| OAI21B / OAI2BB1 / OAI2BB2 / OAI2XB1 | OR-AND-Invert with inverted inputs |
| AOA211 / AOAI211 | AND-OR-AND / AND-OR-AND-Invert |
| OAO211 / OAOI211 | OR-AND-OR / OR-AND-OR-Invert |

### Arithmetic

| Family | Description |
| --- | --- |
| ADDF | Full adder |
| ADDH | Half adder |

### Multiplexers

| Family | Description |
| --- | --- |
| MUX2 | 2-to-1 multiplexer |
| MUX4 | 4-to-1 multiplexer |
| MUXI2 | 2-to-1 multiplexer with inverted output |

### Sequential — Flip-Flops

| Family | Description |
| --- | --- |
| DFF | D flip-flop (Q, QN outputs) |
| DFFQ | D flip-flop (Q output only) |
| DFFR | D flip-flop with async reset |
| DFFS | D flip-flop with async set |
| DFFSR | D flip-flop with async set and reset |
| DFFRQ | D flip-flop with async reset (Q only) |
| DFFRQN | D flip-flop with async reset (QN only) |
| DFFSQ | D flip-flop with async set (Q only) |
| DFFSQN | D flip-flop with async set (QN only) |
| DFFSRQ | D flip-flop with async set/reset (Q only) |
| DFFTRQ | D flip-flop with async reset, toggle enable (Q only) |
| DFFN / DFFNQ / DFFNR / DFFNS / DFFNSR | Negative-edge-triggered variants of above |
| DFFNSRQ | Negative-edge D flip-flop with async set/reset (Q only) |
| EDFFQ | Clock-enabled D flip-flop (Q only) |
| MDFFQ | 2-to-1 multiplexed-input D flip-flop (Q only) |
| MSDFFQ | Multiplexed scan D flip-flop (Q only) |

### Sequential — Scan Flip-Flops

| Family | Description |
| --- | --- |
| SDFF | Scan D flip-flop |
| SDFFQ | Scan D flip-flop (Q only) |
| SDFFN / SDFFNR / SDFFNS | Negative-edge scan flip-flops (with reset/set) |
| SDFFNSR | Negative-edge scan D flip-flop with async set and reset |
| SDFFR | Scan D flip-flop with async reset (Q/QN, physical in LEF/Verilog) |
| SDFFRQ | Scan D flip-flop with async reset (Q only, characterized in Liberty) |
| SDFFSR / SDFFSRQ | Scan D flip-flop with async set/reset |
| SDFFS / SDFFSQ | Scan D flip-flop with async set |
| SDFFTRQ | Scan D flip-flop with async reset, toggle enable (Q only) |

### Sequential — Latches

| Family | Description |
| --- | --- |
| LATH | High-level transparent latch |
| LATHR | High-level latch with async reset |
| LATHS | High-level latch with async set |
| LATHSR | High-level latch with async set and reset |
| LATL | Low-level transparent latch |
| LATLR | Low-level latch with async reset |
| LATLS | Low-level latch with async set |
| LATLSR | Low-level latch with async set and reset |

### Clock

| Family | Description |
| --- | --- |
| ICG | Integrated clock gating cell (positive enable) |
| ICGN | Integrated clock gating cell (negative enable) |

### Special Cells

| Family | Description |
| --- | --- |
| TIEHI | Tie-high cell (logic 1) |
| TIELO | Tie-low cell (logic 0) |
| TBUF | Tri-state buffer |
| TINV | Tri-state inverter |
| DLY1 / DLY2 / DLY3 / DLY4 | Delay cells (1–4 stages) |
| FILLCAP4 / FILLCAP8 / FILLCAP16 / FILLCAP32 | Filler cells with decoupling capacitance |
| FILLER1 / FILLER2 / FILLER4 / FILLER8 / FILLER16 / FILLER32 / FILLER64 | Base physical filler cells (without capacitor) |
| FILLTAP | Substrate / N-well tap cell |
| ANT2 / ANT4 | Antenna protection diodes |
| ESDFFQ | ESD-protected D flip-flop (Q only) |
