# Memory Macros

## Scope

The ECOS memory releases provide hard macros for the ICS55 1.2 V core domain. SRAM
macros are synchronous, single-port memories with a registered read/write interface.
ROM macros are synchronous, one-port, fixed-content memories. Both families are
delivered as release archives rather than as part of the standard-cell PDK tree.

The SRAM datasheets specify clocked address, chip-enable, write-enable, and data inputs
at the rising clock edge. They also specify synchronous read/write operation, write-through,
bit-write and word-write operation, margin adjustment, power-gating support, and column
redundancy on applicable configurations. The stated SRAM operating-voltage range is
1.08 V to 1.32 V.

The ROM datasheets describe a synchronous VIA ROM with clocked address and chip-enable
inputs, margin control, automatic leakage control, and power-gating support. The stated
ROM operating voltage is 1.2 V +/- 10%. Current ROM archives contain an all-zero
`.romcode` image; this is delivered content, not a user-programmable ROM image.

Download sources:

- [SRAM releases](https://github.com/openecos-projects/ics55_ecos_sram/releases)
- [ROM releases](https://github.com/openecos-projects/ics55_ecos_rom/releases)

Extract each archive without renaming its top-level directory. Current archives
contain LEF, Liberty, Verilog, CPF, and datasheet views. ROM archives also include
a `*.romcode` file. GDS and CDL are not present in the current memory releases.

## Choosing a macro

Macro names use a compact form:

```text
ics55_ecos_<type>_<words>x<bits>_m<mux>[_options]
```

`words` is depth, `bits` is data width, and `m` is the compiler mux ratio. The remaining
tokens identify implementation options such as `ring`, `ports`, `ww`, `vt1_lp`,
`vt2_lp`, `vt5_lp`, `repair`, and `flat`. Treat those tokens as part of the macro
identity; they are not interchangeable packaging labels.

## SRAM inventory

| Macro | Depth x width | Mux | LEF size (um) | Extra interface |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_sram_32x2_m4_vt2_lp_ports` | 32 x 2 | 4 | 42.030 x 34.880 | `NAP`, `RET`, `PWD`, `PRDYB` |
| `ics55_ecos_sram_32x8_m4` | 32 x 8 | 4 | 63.630 x 30.535 | None |
| `ics55_ecos_sram_32x32_m4` | 32 x 32 | 4 | 164.430 x 30.535 | None |
| `ics55_ecos_sram_64x7_m4` | 64 x 7 | 4 | 59.430 x 34.535 | None |
| `ics55_ecos_sram_512x32_m4` | 512 x 32 | 4 | 164.430 x 90.535 | None |
| `ics55_ecos_sram_512x32_m4_ring` | 512 x 32 | 4 | 183.030 x 109.055 | Ring variant |
| `ics55_ecos_sram_512x32_m8` | 512 x 32 | 8 | 298.830 x 51.555 | None |
| `ics55_ecos_sram_512x32_m16` | 512 x 32 | 16 | 567.630 x 35.555 | None |
| `ics55_ecos_sram_512x32_m16_ports` | 512 x 32 | 16 | 568.230 x 36.075 | Ports variant |
| `ics55_ecos_sram_512x32_m16_ring` | 512 x 32 | 16 | 586.230 x 54.075 | Ring variant |
| `ics55_ecos_sram_512x128_m4` | 512 x 128 | 4 | 567.630 x 90.535 | None |
| `ics55_ecos_sram_992x80_m4` | 992 x 80 | 4 | 370.615 x 151.535 | Non-power-of-two depth |
| `ics55_ecos_sram_1024x80_m4` | 1024 x 80 | 4 | 370.615 x 155.535 | None |
| `ics55_ecos_sram_1024x80_m4_vt5_lp_repair_ring_ww_flat` | 1024 x 80 | 4 | 396.415 x 187.035 | Low-power, repair, ring, wide-word/flat variant |
| `ics55_ecos_sram_1024x80_m8_vt2_lp_repair_ring_ww_flat` | 1024 x 80 | 8 | 732.030 x 113.380 | Low-power, repair, ring, wide-word/flat variant |
| `ics55_ecos_sram_1024x128_m4` | 1024 x 128 | 4 | 572.215 x 155.535 | None |
| `ics55_ecos_sram_4096x64_m8_ww` | 4096 x 64 | 8 | 572.215 x 278.555 | Wide-word variant |

Dimensions come from each macro LEF and are in micrometres. Use LEF as the authority
for final dimensions, pin locations, blockage geometry, and legal orientations.

## ROM inventory

| Macro | Depth x width | Mux | LEF size (um) | Extra interface |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_rom_256x128_m8_b1_ring` | 256 x 128 | 8 | 566.360 x 44.025 | Ring variant; name token `b1` |
| `ics55_ecos_rom_1024x32_m8_b1` | 1024 x 32 | 8 | 162.680 x 50.985 | Name token `b1` |
| `ics55_ecos_rom_4096x128_m8_b2` | 4096 x 128 | 8 | 548.360 x 162.215 | Name token `b2` |
| `ics55_ecos_rom_4096x128_m8_b2_ring` | 4096 x 128 | 8 | 566.360 x 180.215 | Ring variant; name token `b2` |
| `ics55_ecos_rom_32768x32_m32_b4_vt1_lp` | 32768 x 32 | 32 | 548.360 x 325.305 | Low-power; name token `b4`; `PWD`, `PRDYB` |

The ROM archive includes a `verilog/*.romcode` file. The compiler datasheet describes
this file as an all-zero image. Keep the `.romcode` file with the same macro release
used for the LEF and Liberty views. The Verilog `Bank` parameter is `1` on the current
ROM macros; `b1`, `b2`, and `b4` are name tokens, not that parameter.

## Common interface

### SRAM

The ordinary SRAM interface is:

| Port | Direction | Meaning |
| --- | --- | --- |
| `A[Addr-1:0]` | input | Word address. Address width is `ceil(log2(words))`; `992x80` therefore has 10 address bits and unused addresses must be handled by system logic. |
| `D[Bits-1:0]` | input | Write data. |
| `Q[Bits-1:0]` | output | Read data. Timing is defined by Liberty, not by an RTL-level assumption. |
| `CLK` | input | Active clock edge for memory operations. |
| `CEB` | input | Active-low chip enable. Keep high when macro is not selected. |
| `GWEB` | input | Global write-enable control. A high value selects read behavior; write conditions also require active-low `WEB` bits. |
| `WEB[Bits-1:0]` | input | Active-low per-bit write enables. Present on normal write-capable variants. |
| `MARE` | input | Margin/test address mode enable. Keep low during normal operation. |
| `MAR[3:0]` | input | Margin/test address controls. Drive only in the supported test mode. |
| `VDD`, `VSS` | power | Optional Verilog power pins when compiled with `POWER_PIN`. |

All three wide-word (`ww`) macros omit `WEB` (word-write only via `GWEB`):
`4096x64_m8_ww`, `1024x80_m4_vt5_lp_repair_ring_ww_flat`, and
`1024x80_m8_vt2_lp_repair_ring_ww_flat`. The repair/low-power variants also add
power management and repair scan ports. Always use the exact stub and Liberty pin list
for the selected macro rather than applying the ordinary interface blindly.

### ROM

ROM uses the same synchronous control convention but has no data input or write enable:

| Port | Direction | Meaning |
| --- | --- | --- |
| `A[Addr-1:0]` | input | Word address. |
| `Q[Bits-1:0]` | output | Fixed ROM word returned according to the Liberty timing arcs. |
| `CLK` | input | Active clock edge for read access. |
| `CEB` | input | Active-low chip enable. |
| `MARE`, `MAR[3:0]` | input | Margin/test controls; keep inactive in functional operation. |
| `PWD` | input | Power-down control on the `32768x32` low-power variant. |
| `PRDYB` | output | Power-ready indication on the `32768x32` low-power variant. |
| `VDD`, `VSS` | power | Optional Verilog power pins when compiled with `POWER_PIN`. |

## Basic RTL instantiation

Use the macro's exact module name and bus widths. This example shows a normal SRAM;
control polarity is explicit so it is not hidden by an adapter's naming convention.

```verilog
logic [8:0]  sram_a;
logic [31:0] sram_d;
logic [31:0] sram_q;
logic [31:0] sram_web;

ics55_ecos_sram_512x32_m4 u_sram (
    .A    (sram_a),
    .D    (sram_d),
    .Q    (sram_q),
    .CEB  (sram_ce_n),
    .CLK  (clk),
    .GWEB (sram_gwe),
    .WEB  (sram_web),
    .MARE (1'b0),
    .MAR  (4'b0)
);
```

For a write, assert `CEB=0`, select write mode with `GWEB=0`, and assert the relevant
active-low `WEB` bits (`0` means write that bit). For a read, assert `CEB=0` and keep
`GWEB=1`. Hold controls stable for the setup and hold windows in the selected Liberty
file. Use an adapter module when the system uses different polarity or byte-enable
naming.

## Low-power and repair controls

Optional pins are not generic enables:

- `NAP` is a nap or light-sleep control on selected SRAMs.
- `RET` requests retention behavior on selected SRAMs.
- `PWD` requests power-down on selected SRAMs and ROMs that expose it.
- `PRDYB` reports readiness and must be included in wake-up sequencing where present.
- `RSCEN`, `RSCLK`, `RSCIN`, `RSCRST`, `RSCOUT` are repair scan-chain signals on the
  1024x80 repair variants.
- `MARE` and `MAR` are margin/test controls, not normal address bits. When `MARE=1`,
  `MAR[3:0] = 4'b0000` provides the largest margin (slowest speed) and `4'b1111`
  provides the smallest margin (fastest speed). When `MARE=0`, the macros operate at
  their default characterized operating points:
  - SRAM macros default to `MAR[3:0] = 4'b1000` (binary 8).
  - Standard ROM macros default to `MAR[3:0] = 4'b0111` (binary 7).
  - Low-power ROM (`32768x32_m32_b4_vt1_lp`) defaults to `MAR[3:0] = 4'b1000` (binary 8).

The Liberty files contain conditional timing arcs showing which controls are legal in
each mode. Tie unused functional-mode controls to inactive values only after checking
the selected macro's Liberty and datasheet. Do not mix power-down behavior between
macro variants simply because their logical depth and width match.

## Delivered views

Every macro archive normally contains:

| View | Path | Use |
| --- | --- | --- |
| Abstract layout | `lef/<macro>.lef` | Placement, routing, pin and blockage abstraction |
| Timing | `lib/<macro>_<corner>.lib` | Synthesis and static timing analysis |
| Full model | `verilog/<macro>.v` | Functional simulation where supported |
| Core model | `verilog/<macro>_core.v` | Internal behavioral model used by the full model |
| Stub | `verilog/<macro>_stub.v` | Elaboration/synthesis black-box model |
| Power intent | `power/<macro>.cpf` | Macro power-domain reference |
| ROM contents | `verilog/<macro>.romcode` | ROM data image; ROM only |
| Datasheet | `doc/<macro>.ds` | Compiler and macro-specific reference |

Use the `*_stub.v` model for synthesis and black-box compilation. Include exactly one
functional model per macro instance in simulation to avoid duplicate module definitions.

## Timing corners

Each macro provides eight Liberty files:

| Filename token | Voltage | Temperature |
| --- | ---: | ---: |
| `tt1p2v25cctyp` | 1.20 V | 25 C |
| `tt1p2v85cctyp` | 1.20 V | 85 C |
| `ss1p08v0ccmax` | 1.08 V | 0 C |
| `ss1p08v125ccmax` | 1.08 V | 125 C |
| `ss1p08vm40ccmax` | 1.08 V | -40 C |
| `ff1p32v0ccmin` | 1.32 V | 0 C |
| `ff1p32v125ccmin` | 1.32 V | 125 C |
| `ff1p32vm40ccmin` | 1.32 V | -40 C |
