# Macros (SRAM, ROM, PLL)

## Overview & ECOS Factory Portal

Hard macros for the ICSprout 55nm (ICS55) process—including compiled SRAM, compiled ROM, and analog Phase-Locked Loops (PLL)—are published and maintained through the **[ECOS Factory](https://factory.openecos.com/)** platform.

| Resource | Purpose | Link |
| --- | --- | --- |
| **ECOS Factory** | Silicon design, shuttle schedules, and manufacturing platform | [factory.openecos.com](https://factory.openecos.com/) |
| **ECOS IP Library** | Central catalog of silicon-proven and configurable ICS55 hard IP | [factory.openecos.com/ip](https://factory.openecos.com/ip) |
| **Online SRAM Generator** | Interactive memory compiler for custom single-port SRAM kits | [factory.openecos.com/ip/sram](https://factory.openecos.com/ip/sram) |
| **Online ROM Generator** | Interactive memory compiler for custom single-port ROM kits | [factory.openecos.com/ip/rom](https://factory.openecos.com/ip/rom) |
| **ICS55 PLL Repository** | Silicon-proven 500–1200 MHz analog PLL hard macro package | [openecos-projects/ics55_ecos_pll](https://github.com/openecos-projects/ics55_ecos_pll) |
| **Pre-compiled SRAM Releases** | Standard compiled single-port SRAM release packages | [openecos-projects/ics55_ecos_sram](https://github.com/openecos-projects/ics55_ecos_sram/releases) |
| **Pre-compiled ROM Releases** | Standard compiled VIA ROM release packages | [openecos-projects/ics55_ecos_rom](https://github.com/openecos-projects/ics55_ecos_rom/releases) |

!!! tip "ECOS Factory vs. PDK Documentation"
    - **[ECOS Factory](https://factory.openecos.com/ip)** is the official source of truth for **generating custom configurations** (arbitrary word depths, bit widths, column muxing, threshold voltages, power-gating modes, repair options, and power rings) and downloading complete macro kits.
    - **This documentation page** provides the **architectural reference and integration guidelines** (pin interfaces, bus connectivity, margin adjustment defaults, frequency equations, clocking rules, and power domains) needed by RTL and physical design engineers integrating these macros into an SoC.

---

## SRAM (TMHDSPZ055ABA)

### Compiler Capabilities

The SRAM compiler (`TMHDSPZ055ABA`) generates synchronous high-density single-port SRAM macros on the ICS55 55nm Low-Leakage process:

- **Capacity**: Configurable up to **640 Kbit (80 KiB)** per macro.
- **Word depth & width**: Depth from 32 to 4096 words; data width from 2 to 160 bits.
- **Column Mux ratios**: Mux 4, 8, or 16 to optimize aspect ratio, routing congestion, and access latency.
- **Operating voltage**: 1.08 V to 1.32 V (1.20 V nominal).
- **Threshold VT options**: Balanced (RVT), High-Speed (LVT/RVT), Low-Leakage (HVT).
- **Power modes**: Standard, light-sleep (`NAP`), data retention (`RET`), and power-down (`PWD`) with ready flag (`PRDYB`).
- **Redundancy & repair**: Optional column redundancy and repair scan chains (`RSCEN`, `RSCLK`, `RSCIN`, `RSCRST`, `RSCOUT`).
- **Power rings**: Optional M3/M4 top-level power ring (`_ring`) or standard power pins (`_ports`).
- **Write granularities**: Bit-write (`WEB[n-1:0]`) or word-write (`_ww`, write enabled globally via `GWEB`).
- **Online generator**: Configure and generate custom macro kits directly at [ECOS Factory SRAM Generator](https://factory.openecos.com/ip/sram).

### Choosing a Macro & Naming Convention

Pre-compiled and generated macros follow this naming scheme:

```text
ics55_ecos_<type>_<words>x<bits>_m<mux>[_options]
```

- `words`: Word depth (number of addressable words).
- `bits`: Data word width in bits.
- `m<mux>`: Column multiplexer ratio (`m4`, `m8`, `m16`).
- `options`: Implementation features such as `ring`, `ports`, `ww` (wide-word / word-write only), `vt1_lp`/`vt2_lp`/`vt5_lp` (low-power Vt mix), `repair` (column redundancy), and `flat`.

### Pre-compiled SRAM Inventory

The following 17 pre-compiled reference configurations are published on [GitHub Releases](https://github.com/openecos-projects/ics55_ecos_sram/releases):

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

### SRAM Signal Interface

| Port | Direction | Polarity | Description |
| --- | --- | --- | --- |
| `CLK` | input | Rising edge | Memory clock. Synchronously captures address, enables, and write data. |
| `A[Addr-1:0]` | input | Positive-true | Word address. Address bus width is `ceil(log2(words))`. Unused address space (e.g. addresses 992–1023 on `992x80`) must be managed by system logic. |
| `D[Bits-1:0]` | input | Positive-true | Write data bus. |
| `Q[Bits-1:0]` | output | Positive-true | Read data bus. Access delay $t_{\\text{rcq}}$ is specified in Liberty (`.lib`). |
| `CEB` | input | Active-low | Chip enable. Must be low (`0`) during read and write operations; keep high (`1`) to deselect. |
| `GWEB` | input | Active-low | Global write enable. When `CEB=0`, driving `GWEB=0` selects write operation; `GWEB=1` selects read operation. |
| `WEB[Bits-1:0]` | input | Active-low | Per-bit write enable mask. When `GWEB=0`, driving `WEB[i]=0` writes bit `i`; driving `WEB[i]=1` preserves the stored bit. *(Omitted on wide-word `ww` macros).* |
| `MARE` | input | Active-high | Margin adjustment mode enable. Tie to `0` during functional operation. |
| `MAR[3:0]` | input | Positive-true | Margin test adjustment bus. Characterized default is `4\x27b1000` (binary 8). |
| `VDD`, `VSS` | inout | Power | Core power (1.2 V) and ground. Exposed in Verilog models when compiled with `-DPOWER_PIN`. |

!!! warning "Wide-Word (`ww`) Macros Omit `WEB`"
    All three wide-word (`ww`) macros omit per-bit write enables (`WEB`):
    `4096x64_m8_ww`, `1024x80_m4_vt5_lp_repair_ring_ww_flat`, and `1024x80_m8_vt2_lp_repair_ring_ww_flat`.
    These macros support **word-write only** controlled entirely by `GWEB`.

### Basic SRAM Instantiation Example

```verilog
logic [8:0]  sram_a;
logic [31:0] sram_d;
logic [31:0] sram_q;
logic [31:0] sram_web;
logic        sram_ce_n;
logic        sram_gwe_n;

ics55_ecos_sram_512x32_m4 u_sram (
    .A    (sram_a),
    .D    (sram_d),
    .Q    (sram_q),
    .CEB  (sram_ce_n),
    .CLK  (clk),
    .GWEB (sram_gwe_n),
    .WEB  (sram_web),
    .MARE (1\x27b0),
    .MAR  (4\x27b1000)
);
```

- **Write Cycle**: Assert `CEB=0`, `GWEB=0`, and set active-low `WEB` bits to `0` for the targeted bits/bytes.
- **Read Cycle**: Assert `CEB=0`, keep `GWEB=1`, and hold `A` stable through setup/hold times.
- **Deselect / Standby**: Keep `CEB=1`.

---

## ROM (TMVROMZ055AAA)

### Compiler Capabilities

The ROM compiler (`TMVROMZ055AAA`) generates synchronous high-density VIA-programmable ROM macros:

- **Capacity**: Configurable up to **1 Mbit (128 KiB)**.
- **Bank structure**: 1, 2, or 4 internal banks to optimize access speed and aspect ratio.
- **Operating voltage**: 1.2 V +/- 10% (1.08 V to 1.32 V).
- **Contents image**: Release archives include an all-zero `verilog/*.romcode` image for functional integration and simulation.
- **Online generator**: Configure custom ROM packages directly at [ECOS Factory ROM Generator](https://factory.openecos.com/ip/rom).

### Pre-compiled ROM Inventory

Published on [GitHub Releases](https://github.com/openecos-projects/ics55_ecos_rom/releases):

| Macro | Depth x width | Mux | LEF size (um) | Extra interface |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_rom_256x128_m8_b1_ring` | 256 x 128 | 8 | 566.360 x 44.025 | Ring variant; name token `b1` |
| `ics55_ecos_rom_1024x32_m8_b1` | 1024 x 32 | 8 | 162.680 x 50.985 | Name token `b1` |
| `ics55_ecos_rom_4096x128_m8_b2` | 4096 x 128 | 8 | 548.360 x 162.215 | Name token `b2` |
| `ics55_ecos_rom_4096x128_m8_b2_ring` | 4096 x 128 | 8 | 566.360 x 180.215 | Ring variant; name token `b2` |
| `ics55_ecos_rom_32768x32_m32_b4_vt1_lp` | 32768 x 32 | 32 | 548.360 x 325.305 | Low-power; name token `b4`; `PWD`, `PRDYB` |

### ROM Signal Interface

| Port | Direction | Polarity | Description |
| --- | --- | --- | --- |
| `CLK` | input | Rising edge | Memory clock. Synchronously latches address and chip enable. |
| `A[Addr-1:0]` | input | Positive-true | Word address. |
| `Q[Bits-1:0]` | output | Positive-true | Read data output according to Liberty timing arcs. |
| `CEB` | input | Active-low | Chip enable. Assert low (`0`) to read. |
| `MARE` | input | Active-high | Margin adjustment mode enable. Tie to `0` in functional operation. |
| `MAR[3:0]` | input | Positive-true | Margin test adjustment bus. Characterized default is `4\x27b0111` (binary 7) for standard ROM, or `4\x27b1000` (binary 8) for low-power ROM. |
| `PWD` | input | Active-high | Power-down control on low-power variant (`32768x32`). |
| `PRDYB` | output | Active-low | Power-ready indication on low-power variant (`32768x32`). |
| `VDD`, `VSS` | inout | Power | Core power (1.2 V) and ground. |

---

## PLL (PLL_TOP / ics55_ecos_pll)

### Overview & Silicon Status

The ICS55 PLL integration package is hosted at [openecos-projects/ics55_ecos_pll](https://github.com/openecos-projects/ics55_ecos_pll). It provides the `PLL_TOP` hard macro (library package version `PLL_V02p1`):

- **Silicon Status**: Silicon-proven in SoC test silicon and verified during hardware bring-up.
- **Physical Size**: **200 um x 120 um** in LEF (`PLL_TOP.lef`).
- **Operating Conditions**: Core voltage 1.08 V to 1.32 V (1.20 V nominal), junction temperature -40 °C to 125 °C.

### Electrical & Frequency Specifications

| Parameter | Symbol | Min | Typ | Max | Unit |
| --- | --- | ---: | ---: | ---: | --- |
| Reference Clock Frequency | $F_{\\text{REFCLK}}$ | 5 | — | 40 | MHz |
| VCO Operating Range | $F_{\\text{VCO}}$ | 500 | — | 1200 | MHz |
| Feedback Divider Ratio | $N$ | 17 | — | 255 | integer |
| Output Post-Dividers | $D_{\\text{OUT}}$ | 1 | — | 8 | 1, 2, 4, 8 |
| Phase Lock Startup Time | $T_{\\text{lock}}$ | — | 15 | — | us |
| Operating Current | $I_{\\text{DD}}$ | — | 1500 | — | uA |
| Period Jitter | $J_{\\text{per}}$ | — | 30 | — | ps |

### Frequency Calculation & Modes

Output frequency is determined by the reference clock, feedback divider `N`, multiplier factor `SELECT`, and output divider `OD`:

$$\\begin{aligned}
K_{\\text{SELECT}} &= (\\text{SELECT} == 0)\\; ?\\; 1 : 2 \\\\
D_{\\text{OUT}} &= \\begin{cases} 1 & \\text{if } \\text{OD} = 00_2 \\\\ 2 & \\text{if } \\text{OD} = 01_2 \\\\ 4 & \\text{if } \\text{OD} = 10_2 \\\\ 8 & \\text{if } \\text{OD} = 11_2 \\end{cases} \\\\
F_{\\text{VCO}} &= F_{\\text{REFCLK}} \\times N \\times K_{\\text{SELECT}}
\\end{aligned}$$

- **PLL Mode (`BP = 0`)**:
  $$F_{\\text{CKOUT1}} = F_{\\text{CKOUT2}} = \\frac{F_{\\text{VCO}}}{D_{\\text{OUT}}}$$
- **Bypass Mode (`BP = 1`)**:
  Both `CKOUT1` and `CKOUT2` follow `REFCLK` directly for testing and clock bring-up.
- **Clock Test Output (`CKTST`)**:
  Provides a divided test monitor clock:
  $$F_{\\text{CKTST}} = \\frac{F_{\\text{VCO}}}{64}$$

### PLL Pin Interface

```text
                             +-------------------+
             AVDD, AVSS -----|                   |
             DVDD, DVSS -----|                   |
     DVDD_DRV, DVSS_DRV -----|                   |----- CKOUT1
                 REFCLK -----|      PLL_TOP      |----- CKOUT2
                     EN -----|                   |----- CKTST
                     BP -----|                   |
                 N[7:0] -----|                   |
                 SELECT -----|                   |
                OD[1:0] -----|                   |
                             +-------------------+
```

| Group | Signal | Direction | Description |
| --- | --- | --- | --- |
| **Supplies** | `AVDD`, `AVSS` | inout / power | Analog core power domain (1.2 V nominal, dedicated quiet supply). |
| | `DVDD`, `DVSS` | inout / power | Digital core power domain (1.2 V nominal). |
| | `DVDD_DRV`, `DVSS_DRV` | inout / power | Output driver power domain (1.2 V nominal). |
| **Inputs** | `REFCLK` | input | Reference clock (5 MHz to 40 MHz). |
| | `EN` | input | Active-high PLL enable. Assert high to start the VCO and lock loop. |
| | `BP` | input | Bypass control: `1` bypasses VCO and routes `REFCLK` to outputs; `0` enables PLL synthesis mode. |
| | `N[7:0]` | input | 8-bit feedback divider ratio (range 17 to 255). |
| | `SELECT` | input | VCO multiplier select: `0` selects $K=1$, `1` selects $K=2$. |
| | `OD[1:0]` | input | 2-bit output divider: `00` (/1), `01` (/2), `10` (/4), `11` (/8). |
| **Outputs** | `CKOUT1`, `CKOUT2` | output | Dual synchronized synthesized clock outputs. |
| | `CKTST` | output | Divided test monitor clock ($F_{\\text{VCO}} / 64$). |

### Integration & Power Sequencing

1. **Power Isolation**: Keep `AVDD`/`AVSS` isolated from noisy digital logic with dedicated RC/ferrite filter networks or dedicated analog power routing.
2. **Configuration Setup**: Drive stable values on `N[7:0]`, `SELECT`, `OD[1:0]`, and `BP` before asserting `EN`.
3. **Startup & Lock Time**: Assert `EN = 1` and allow a minimum of **15 us** startup time before releasing downstream clock reset or switching clock muxes to `CKOUT1`/`CKOUT2`.

### PLL RTL Instantiation Example

```verilog
PLL_TOP u_pll (
    // Power supplies (when compiled with POWER_PIN)
    .AVDD     (avdd_1p2),
    .AVSS     (avss),
    .DVDD     (dvdd_1p2),
    .DVSS     (dvss),
    .DVDD_DRV (dvdd_drv_1p2),
    .DVSS_DRV (dvss_drv),

    // Controls
    .REFCLK   (refclk_24m),
    .EN       (pll_en),
    .BP       (1\x27b0),              // 0 = PLL synthesis mode
    .N        (8\x27d40),             // 24 MHz * 40 = 960 MHz VCO
    .SELECT   (1\x27b0),              // KSELECT = 1
    .OD       (2\x27b01),             // /2 divider -> 480 MHz CKOUT

    // Clock outputs
    .CKOUT1   (pll_clkout1),
    .CKOUT2   (pll_clkout2),
    .CKTST    (pll_cktst)
);
```

---

## Delivered Package Views

Every published memory and hard macro release contains standard views matching open PDK EDA tooling requirements:

| View | Path | Description / Usage |
| --- | --- | --- |
| Physical LEF | `lef/<macro>.lef` | Cell bounding box, pin locations, layers, obstruction geometry. Authority for floorplanning and P&R. |
| Timing Liberty | `lib/<macro>_<corner>.lib` | Characterized pin capacitances, setup/hold windows, access delays, power models. |
| Simulation Model | `verilog/<macro>.v` | Top-level Verilog functional simulation model. |
| Behavioral Core | `verilog/<macro>_core.v` | Core storage/logic modeling used by top-level Verilog. |
| Blackbox Model | `verilog/<macro>_stub.v` / `*.blackbox.v` | Synthesis blackbox declaration for synthesis and lint elaboration. |
| Power Intent | `power/<macro>.cpf` | Common Power Format definitions for multi-voltage / power-aware tools. |
| ROM Code Image | `verilog/<macro>.romcode` | Hex/binary image used to initialize ROM content in simulation. |
| Compiler Datasheet | `doc/<macro>.ds` | Macro-specific electrical, timing, and leakage report generated by compiler. |

---

## Timing Corners

Compiled SRAM and ROM packages include eight characterization corners in Liberty (`.lib`):

| Corner Token | Voltage | Temperature | Process Corner |
| --- | ---: | ---: | --- |
| `tt1p2v25cctyp` | 1.20 V | 25 °C | Typical-Typical (nominal) |
| `tt1p2v85cctyp` | 1.20 V | 85 °C | Typical-Typical (hot) |
| `ss1p08v0ccmax` | 1.08 V | 0 °C | Slow-Slow (cold) |
| `ss1p08v125ccmax` | 1.08 V | 125 °C | Slow-Slow (worst-case setup) |
| `ss1p08vm40ccmax` | 1.08 V | -40 °C | Slow-Slow (sub-zero) |
| `ff1p32v0ccmin` | 1.32 V | 0 °C | Fast-Fast (cold hold) |
| `ff1p32v125ccmin` | 1.32 V | 125 °C | Fast-Fast (hot) |
| `ff1p32vm40ccmin` | 1.32 V | -40 °C | Fast-Fast (worst-case hold) |

The PLL package provides `PLL_TOP_typ.lib` targeting nominal `ics55_typ` (1.20 V, 25 °C) cell and pin loading specifications.
