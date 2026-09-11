# PDK Contents

## Overview

The ICsprout 55nm Open Source PDK (ICS55) is a **digital-only** process design kit built on the **N55 1P6M1TM** metal stack — one polysilicon layer, five thin metal layers, and one thick top metal layer. The PDK is organized into two top-level directories:

```
icsprout55-pdk/
├── IP/                  # Intellectual Property blocks
│   ├── STD_cell/        # Standard cell libraries
│   └── IO/              # I/O pad libraries
└── prtech/              # Place & Route technology files
    └── techLEF/         # Technology LEF definitions
```

## Technology Files (`prtech/`)

The `prtech/techLEF/` directory contains the technology LEF files that define the metal stack, routing layers, via definitions, via generation rules, and placement sites for Place & Route tools.

| File | Description |
| --- | --- |
| `N551P6M.lef` | Standard technology LEF (LEF 5.7) |
| `N551P6M_ecos.lef` | ECOS-adapted technology LEF with added parasitic capacitance data (CPERSQDIST, EDGECAPACITANCE) for open-source EDA tool compatibility |

Both files define identical layer stacks, via definitions, via generation rules, and site definitions. The `_ecos` variant adds per-layer **capacitance** and **edge capacitance** values and uses non-zero routing offsets for improved compatibility with open-source P&R tools.

## IP Blocks (`IP/`)

### Standard Cell Library

Located under `IP/STD_cell/ics55_LLSC_H7C_V1p10C100/`, the library is versioned as **V1.10** (C100) and provides three threshold voltage variants:

| Sub-library | Identifier | Vt Type | Cell Count |
| --- | --- | --- | --- |
| `ics55_LLSC_H7CL` | H7L | Low-Vt (LVT) | 747 |
| `ics55_LLSC_H7CR` | H7R | Regular-Vt (RVT) | 747 |
| `ics55_LLSC_H7CH` | H7H | High-Vt (HVT) | 748 |

Each sub-library ships with the following deliverables:

| Directory | Contents |
| --- | --- |
| `liberty/` | Liberty timing files (.lib) — 7 PVT corners per library; `delay_model : table_lookup`, NLDM filenames |
| `lef/` | Cell LEF files — standard, ECOS-adapted, and antenna-annotated variants |
| `gds/` | GDSII layout data |
| `cdl/` | Circuit Description Language (CDL) netlists for LVS |
| `verilog/` | Behavioral Verilog models |
| `cell_list/` | Plain-text cell name listings |
| `doc/` | Datasheet (PDF) for the typical corner |

### I/O Pad Library

Located under `IP/IO/ICsprout_55LLULP1233_IO_251013/`, this is a **3.3 V I/O pad library** (ICSIOA_N55_3P3) for the 1P6M1TM metal option. It contains 23 I/O cells and ships with the same deliverable types as the standard cell library (liberty, lef, gds, cdl, verilog, cell_list, doc).

!!! note "Naming Convention"
    The IO library name `55LLULP1233` indicates a 55nm Low-Leakage Ultra-Low-Power process with 1.2 V core / 3.3 V I/O voltage domains.

### Macros (SRAM, ROM, PLL)

ICS55 hard macros are published and maintained through the [ECOS Factory](https://factory.openecos.com/) ecosystem:

- **[ECOS Factory IP Library](https://factory.openecos.com/ip)**: Central hub for silicon-proven and configurable IP packages for the ICS55 55nm process.
- **[ICS55 Single-Port SRAM Generator](https://factory.openecos.com/ip/sram)**: Interactive compiler generating synchronous single-port SRAM macros (`TMHDSPZ055ABA`) up to 640 Kbit (80 KiB) with customizable word depths, data widths (2–160 bits), column mux options, threshold voltages, power-gating modes, redundancy repair, and power rings. Standard pre-compiled packages are also available from [SRAM releases](https://github.com/openecos-projects/ics55_ecos_sram/releases) (17 configurations).
- **[ICS55 ROM Generator](https://factory.openecos.com/ip/rom)**: Interactive compiler generating synchronous VIA ROM macros (`TMVROMZ055AAA`) up to 1 Mbit (128 KiB) with 1, 2, or 4 banks. Pre-compiled integration kits with simulation romcode are available from [ROM releases](https://github.com/openecos-projects/ics55_ecos_rom/releases) (5 configurations).
- **[ICS55 PLL Macro (`PLL_TOP`)](https://github.com/openecos-projects/ics55_ecos_pll)**: Silicon-proven analog clock generator hard macro (`PLL_V02p1`, 200 x 120 um) providing a 500–1200 MHz VCO range from a 5–40 MHz reference clock, dual divided clock outputs, and separate analog/driver supply domains.

Current release archives provide LEF, Liberty, Verilog, CPF, and datasheet views; GDS and CDL are managed through tapeout shuttles. See [Macros](../memory/index.md) for macro inventories, pin interfaces, margin defaults, frequency formulas, and SoC integration details.

---

For detailed information on each component, see:

- [Technology Layers](../layers/index.md) — Metal stack, routing rules, via definitions, and site definitions
- [Standard Cell Library](../stdcells/index.md) — Cell families, naming convention, timing corners, and complete cell listing
- [Macros](../memory/index.md) — SRAM, ROM, and PLL inventories, interfaces, ECOS Factory links, and integration guidelines
- [I/O Pad Library](../io/index.md) — I/O pad cells, timing corners, and cell listing
