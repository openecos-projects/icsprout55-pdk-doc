# 宏单元（SRAM、ROM、PLL）

## 概述与开芯工厂门户

ICSprout 55nm（ICS55）工艺的硬核宏单元——包括编译型 SRAM、编译型 ROM 以及模拟锁相环（PLL）——均通过 **[开芯工厂（ECOS Factory）](https://factory.openecos.com/)** 平台进行发布与维护。

| 资源 | 用途 | 链接 |
| --- | --- | --- |
| **开芯工厂（ECOS Factory）** | 芯片设计、流片班次与制造交付平台 | [factory.openecos.com](https://factory.openecos.com/) |
| **ECOS IP 库** | ICS55 工艺硅验证与可配置硬核 IP 核心门户 | [factory.openecos.com/ip](https://factory.openecos.com/ip) |
| **SRAM 在线生成器** | 自定义单端口 SRAM 宏单元在线编译器 | [factory.openecos.com/ip/sram](https://factory.openecos.com/ip/sram) |
| **ROM 在线生成器** | 自定义单读端口 ROM 宏单元在线编译器 | [factory.openecos.com/ip/rom](https://factory.openecos.com/ip/rom) |
| **ICS55 PLL 仓库** | 500–1200 MHz 模拟 PLL 硬核宏单元集成包 | [openecos-projects/ics55_ecos_pll](https://github.com/openecos-projects/ics55_ecos_pll) |
| **预编译 SRAM 发布包** | 标准编译单端口 SRAM 宏单元交付包 | [openecos-projects/ics55_ecos_sram](https://github.com/openecos-projects/ics55_ecos_sram/releases) |
| **预编译 ROM 发布包** | 标准编译 VIA ROM 宏单元交付包 | [openecos-projects/ics55_ecos_rom](https://github.com/openecos-projects/ics55_ecos_rom/releases) |

!!! tip "开芯工厂平台与 PDK 文档的分工"
    - **[开芯工厂平台](https://factory.openecos.com/ip)** 是进行**自定义参数在线配置**（任意字深、位宽、列复用比例、阈值电压组合、功耗模式、冗余修复与电源环）及完整宏单元包下载的官方核心门户。
    - **本 PDK 文档页面** 为芯片设计与后端实现工程师提供宏单元的**体系结构参考与系统集成规范**（管脚接口定义、总线连接规则、Margin调节推荐值、频率计算公式、时序协议以及电源域划分）。

---

## SRAM（TMHDSPZ055ABA）

### 编译器能力与规格

SRAM 编译器（`TMHDSPZ055ABA`）基于 ICS55 55nm 低漏电（Low-Leakage）工艺生成同步高密度单端口 SRAM 宏单元：

- **宏容量**：单宏最大可配置至 **640 Kbit（80 KiB）**。
- **字深与位宽**：字深支持 32 至 4096 字；位宽支持 2 至 160 bit。
- **列复用比例（Column Mux）**：支持 Mux 4、8、16，用于优化长宽比、布线拥塞和访问延迟。
- **工作电压**：1.08 V 至 1.32 V（标称 1.20 V）。
- **阈值电压（VT）组合**：均衡（RVT）、高速（LVT/RVT）、低漏电（HVT）。
- **功耗模式**：标准工作、轻度休眠（`NAP`）、数据保持（`RET`）及断电（`PWD`），配合就绪标志（`PRDYB`）。
- **冗余修复**：支持可选列冗余及修复扫描链（`RSCEN`、`RSCLK`、`RSCIN`、`RSCRST`、`RSCOUT`）。
- **电源环配置**：可选 M3/M4 顶层电源环（`_ring`）或标准电源端口（`_ports`）。
- **写控制粒度**：支持逐 bit 写入使能（`WEB[n-1:0]`）或整字写入（`_ww`，由 `GWEB` 统一控制）。
- **在线编译器**：可直接在 [开芯工厂 SRAM 生成器](https://factory.openecos.com/ip/sram) 在线定制生成所需规格。

### 命名规则

预编译及在线生成的宏采用以下命名结构：

```text
ics55_ecos_<type>_<words>x<bits>_m<mux>[_options]
```

- `words`：字深（可寻址字数量）。
- `bits`：数据字位宽。
- `m<mux>`：列多路复用比例（`m4`、`m8`、`m16`）。
- `options`：实现特性后缀，例如 `ring`（电源环）、`ports`（电源端口）、`ww`（宽字/仅整字写）、`vt1_lp`/`vt2_lp`/`vt5_lp`（低功耗阈值组合）、`repair`（列冗余修复）和 `flat`。

### 预编译 SRAM 清单

官方在 [GitHub Releases](https://github.com/openecos-projects/ics55_ecos_sram/releases) 提供了以下 17 种标准参考配置：

| 宏 | 深度 x 宽度 | Mux | LEF尺寸（um） | 额外接口 |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_sram_32x2_m4_vt2_lp_ports` | 32 x 2 | 4 | 42.030 x 34.880 | `NAP`、`RET`、`PWD`、`PRDYB` |
| `ics55_ecos_sram_32x8_m4` | 32 x 8 | 4 | 63.630 x 30.535 | 无 |
| `ics55_ecos_sram_32x32_m4` | 32 x 32 | 4 | 164.430 x 30.535 | 无 |
| `ics55_ecos_sram_64x7_m4` | 64 x 7 | 4 | 59.430 x 34.535 | 无 |
| `ics55_ecos_sram_512x32_m4` | 512 x 32 | 4 | 164.430 x 90.535 | 无 |
| `ics55_ecos_sram_512x32_m4_ring` | 512 x 32 | 4 | 183.030 x 109.055 | Ring版本 |
| `ics55_ecos_sram_512x32_m8` | 512 x 32 | 8 | 298.830 x 51.555 | 无 |
| `ics55_ecos_sram_512x32_m16` | 512 x 32 | 16 | 567.630 x 35.555 | 无 |
| `ics55_ecos_sram_512x32_m16_ports` | 512 x 32 | 16 | 568.230 x 36.075 | Ports版本 |
| `ics55_ecos_sram_512x32_m16_ring` | 512 x 32 | 16 | 586.230 x 54.075 | Ring版本 |
| `ics55_ecos_sram_512x128_m4` | 512 x 128 | 4 | 567.630 x 90.535 | 无 |
| `ics55_ecos_sram_992x80_m4` | 992 x 80 | 4 | 370.615 x 151.535 | 非2的幂深度 |
| `ics55_ecos_sram_1024x80_m4` | 1024 x 80 | 4 | 370.615 x 155.535 | 无 |
| `ics55_ecos_sram_1024x80_m4_vt5_lp_repair_ring_ww_flat` | 1024 x 80 | 4 | 396.415 x 187.035 | 低功耗、修复、Ring、宽字/Flat |
| `ics55_ecos_sram_1024x80_m8_vt2_lp_repair_ring_ww_flat` | 1024 x 80 | 8 | 732.030 x 113.380 | 低功耗、修复、Ring、宽字/Flat |
| `ics55_ecos_sram_1024x128_m4` | 1024 x 128 | 4 | 572.215 x 155.535 | 无 |
| `ics55_ecos_sram_4096x64_m8_ww` | 4096 x 64 | 8 | 572.215 x 278.555 | 宽字版本 |

### SRAM 信号接口

| 端口 | 方向 | 极性 | 描述 |
| --- | --- | --- | --- |
| `CLK` | 输入 | 上升沿 | 存储器时钟。同步锁存地址、使能与写数据。 |
| `A[Addr-1:0]` | 输入 | 正逻辑 | 字地址。地址位宽为 `ceil(log2(words))`。未使用的地址空间（例如 `992x80` 上的 992–1023）必须由系统逻辑处理。 |
| `D[Bits-1:0]` | 输入 | 正逻辑 | 写数据总线。 |
| `Q[Bits-1:0]` | 输出 | 正逻辑 | 读数据总线。访问延迟 $t_{\\text{rcq}}$ 由 Liberty（`.lib`）定义。 |
| `CEB` | 输入 | 低有效 | 片选使能。读写操作时必须置低（`0`）；空闲保持置高（`1`）。 |
| `GWEB` | 输入 | 低有效 | 全局写使能。当 `CEB=0` 时，置低（`0`）进入写操作；置高（`1`）进入读操作。 |
| `WEB[Bits-1:0]` | 输入 | 低有效 | 逐 bit 写使能掩码。当 `GWEB=0` 时，`WEB[i]=0` 允许写入第 `i` 位；`WEB[i]=1` 保持原存储值。（*宽字 `ww` 宏无此端口*）。 |
| `MARE` | 输入 | 高有效 | Margin 测试调节使能。功能正常工作时接地（`0`）。 |
| `MAR[3:0]` | 输入 | 正逻辑 | Margin 测试调节总线。标准推荐默认值为 `4\x27b1000`（十进制 8）。 |
| `VDD`, `VSS` | 供电 | 电源 | 内核电源（1.2 V）与地。当编译定义 `-DPOWER_PIN` 时在 Verilog 端口中引出。 |

!!! warning "宽字（`ww`）宏无逐 bit 写使能（`WEB`）"
    所有 3 种宽字（`ww`）宏均省略了 `WEB` 端口：
    `4096x64_m8_ww`、`1024x80_m4_vt5_lp_repair_ring_ww_flat` 和 `1024x80_m8_vt2_lp_repair_ring_ww_flat`。
    这些宏仅支持通过 `GWEB` 控制的**整字写入**。

### 基本 RTL 实例化示例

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

- **写周期**：置 `CEB=0`、`GWEB=0`，并将对应待写位的 `WEB` 置为 `0`。
- **读周期**：置 `CEB=0`、`GWEB=1`，地址 `A` 在建立/保持时间内保持稳定。
- **待机休眠**：置 `CEB=1`。

---

## ROM（TMVROMZ055AAA）

### 编译器能力与规格

ROM 编译器（`TMVROMZ055AAA`）生成同步高密度 VIA 编程掩膜 ROM 宏单元：

- **宏容量**：单宏最大可配置至 **1 Mbit（128 KiB）**。
- **Bank 结构**：支持 1、2 或 4 个内部 Bank，平衡读出速度与宏长宽比。
- **工作电压**：1.2 V +/- 10%（1.08 V 至 1.32 V）。
- **内容镜像**：发布包中附带全 0 的 `verilog/*.romcode` 镜像文件，供系统级集成与仿真。
- **在线编译器**：可直接在 [开芯工厂 ROM 生成器](https://factory.openecos.com/ip/rom) 定制生成。

### 预编译 ROM 清单

发布于 [GitHub Releases](https://github.com/openecos-projects/ics55_ecos_rom/releases)：

| 宏 | 深度 x 宽度 | Mux | LEF尺寸（um） | 额外接口 |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_rom_256x128_m8_b1_ring` | 256 x 128 | 8 | 566.360 x 44.025 | Ring版本；名称标记`b1` |
| `ics55_ecos_rom_1024x32_m8_b1` | 1024 x 32 | 8 | 162.680 x 50.985 | 名称标记`b1` |
| `ics55_ecos_rom_4096x128_m8_b2` | 4096 x 128 | 8 | 548.360 x 162.215 | 名称标记`b2` |
| `ics55_ecos_rom_4096x128_m8_b2_ring` | 4096 x 128 | 8 | 566.360 x 180.215 | Ring版本；名称标记`b2` |
| `ics55_ecos_rom_32768x32_m32_b4_vt1_lp` | 32768 x 32 | 32 | 548.360 x 325.305 | 低功耗；名称标记`b4`；`PWD`、`PRDYB` |

### ROM 信号接口

| 端口 | 方向 | 极性 | 描述 |
| --- | --- | --- | --- |
| `CLK` | 输入 | 上升沿 | 存储器时钟。同步锁存地址与片选。 |
| `A[Addr-1:0]` | 输入 | 正逻辑 | 字地址。 |
| `Q[Bits-1:0]` | 输出 | 正逻辑 | 读数据输出，时序特性符合 Liberty 弧度。 |
| `CEB` | 输入 | 低有效 | 片选使能。读操作时置低（`0`）。 |
| `MARE` | 输入 | 高有效 | Margin 调节使能。功能正常工作时置 `0`。 |
| `MAR[3:0]` | 输入 | 正逻辑 | Margin 调节总线。标准推荐默认值为 `4\x27b0111`（十进制 7），低功耗 ROM 为 `4\x27b1000`（十进制 8）。 |
| `PWD` | 输入 | 高有效 | 低功耗版本（`32768x32`）上的掉电控制。 |
| `PRDYB` | 输出 | 低有效 | 低功耗版本（`32768x32`）上的电源就绪指示。 |
| `VDD`, `VSS` | 供电 | 电源 | 内核电源（1.2 V）与地。 |

---

## PLL（PLL_TOP / ics55_ecos_pll）

### 概述与流片验证状态

ICS55 PLL 集成包开源托管于 [openecos-projects/ics55_ecos_pll](https://github.com/openecos-projects/ics55_ecos_pll)，提供 `PLL_TOP` 模拟硬核宏单元（库版本 `PLL_V02p1`）：

- **流片状态**：已作为真实 SoC 芯片的一部分完成流片制造，并在板级调试中成功点亮与验证。
- **物理尺寸**：LEF（`PLL_TOP.lef`）定义尺寸为 **200 um x 120 um**。
- **工作环境**：内核电压 1.08 V 至 1.32 V（标称 1.20 V），结温 -40 °C 至 125 °C。

### 电气与频率指标

| 参数 | 符号 | 最小值 | 典型值 | 最大值 | 单位 |
| --- | --- | ---: | ---: | ---: | --- |
| 参考时钟输入频率 | $F_{\\text{REFCLK}}$ | 5 | — | 40 | MHz |
| VCO 振荡工作范围 | $F_{\\text{VCO}}$ | 500 | — | 1200 | MHz |
| 反馈分频比 | $N$ | 17 | — | 255 | 整数 |
| 输出后级分频比 | $D_{\\text{OUT}}$ | 1 | — | 8 | 1、2、4、8 |
| 锁相环启动时间 | $T_{\\text{lock}}$ | — | 15 | — | us |
| 典型工作电流 | $I_{\\text{DD}}$ | — | 1500 | — | uA |
| 周期抖动 | $J_{\\text{per}}$ | — | 30 | — | ps |

### 频率计算公式与工作模式

PLL 输出频率由输入参考时钟、反馈分频比 `N`、倍频选择因子 `SELECT` 以及后级分频 `OD` 共同决定：

$$\\begin{aligned}
K_{\\text{SELECT}} &= (\\text{SELECT} == 0)\\; ?\\; 1 : 2 \\\\
D_{\\text{OUT}} &= \\begin{cases} 1 & \\text{若 } \\text{OD} = 00_2 \\\\ 2 & \\text{若 } \\text{OD} = 01_2 \\\\ 4 & \\text{若 } \\text{OD} = 10_2 \\\\ 8 & \\text{若 } \\text{OD} = 11_2 \\end{cases} \\\\
F_{\\text{VCO}} &= F_{\\text{REFCLK}} \\times N \\times K_{\\text{SELECT}}
\\end{aligned}$$

- **PLL 合成工作模式（`BP = 0`）**：
  $$F_{\\text{CKOUT1}} = F_{\\text{CKOUT2}} = \\frac{F_{\\text{VCO}}}{D_{\\text{OUT}}}$$
- **旁路测试模式（`BP = 1`）**：
  主输出 `CKOUT1` 与 `CKOUT2` 直接旁路跟随输入参考时钟 `REFCLK`，用于初期芯片启动与时钟链路验证。
- **测试分频时钟（`CKTST`）**：
  提供经过 64 分频的 VCO 监视时钟：
  $$F_{\\text{CKTST}} = \\frac{F_{\\text{VCO}}}{64}$$

### PLL 管脚接口定义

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

| 分组 | 信号 | 方向 | 描述 |
| --- | --- | --- | --- |
| **供电域** | `AVDD`, `AVSS` | 供电 / inout | 模拟内核供电域（标称 1.2 V，建议连接低噪声模拟电源）。 |
| | `DVDD`, `DVSS` | 供电 / inout | 数字内核供电域（标称 1.2 V）。 |
| | `DVDD_DRV`, `DVSS_DRV` | 供电 / inout | 时钟输出驱动级供电域（标称 1.2 V）。 |
| **输入控制** | `REFCLK` | 输入 | 参考时钟输入（5 MHz 至 40 MHz）。 |
| | `EN` | 输入 | 高有效使能。置高启动 VCO 并开始锁定。 |
| | `BP` | 输入 | 旁路控制：`1` 为旁路到 `REFCLK`，`0` 为正常 PLL 频率合成模式。 |
| | `N[7:0]` | 输入 | 8 位反馈分频比（取值范围 17 至 255）。 |
| | `SELECT` | 输入 | VCO 倍频因子选择：`0` 对应 $K=1$；`1` 对应 $K=2$。 |
| | `OD[1:0]` | 输入 | 2 位输出分频：`00` (/1)、`01` (/2)、`10` (/4)、`11` (/8)。 |
| **输出时钟** | `CKOUT1`, `CKOUT2` | 输出 | 双路同相位合成输出时钟。 |
| | `CKTST` | 输出 | 监视测试时钟（$F_{\\text{VCO}} / 64$）。 |

### 电源隔离与上电锁定序列

1. **电源去耦与隔离**：`AVDD`/`AVSS` 必须通过专用低通 RC/磁珠滤波器或独立电源通道与强翻转的数字逻辑噪声隔离。
2. **控制信号配置**：在置高使能 `EN` 之前，先稳定驱动 `N[7:0]`、`SELECT`、`OD[1:0]` 和 `BP`。
3. **上电与锁定时间**：置高 `EN = 1` 后，必须预留至少 **15 us** 的锁定等待时间，随后方可释放下游系统时钟复位或切换时钟选择器。

### PLL RTL 实例化示例

```verilog
PLL_TOP u_pll (
    // 供电管脚（编译开启 POWER_PIN 时生效）
    .AVDD     (avdd_1p2),
    .AVSS     (avss),
    .DVDD     (dvdd_1p2),
    .DVSS     (dvss),
    .DVDD_DRV (dvdd_drv_1p2),
    .DVSS_DRV (dvss_drv),

    // 控制信号
    .REFCLK   (refclk_24m),
    .EN       (pll_en),
    .BP       (1\x27b0),              // 0: PLL 正常合成模式
    .N        (8\x27d40),             // 24 MHz * 40 = 960 MHz VCO
    .SELECT   (1\x27b0),              // KSELECT = 1
    .OD       (2\x27b01),             // /2 分频 -> 480 MHz 输出

    // 时钟输出
    .CKOUT1   (pll_clkout1),
    .CKOUT2   (pll_clkout2),
    .CKTST    (pll_cktst)
);
```

---

## 交付视图说明

发布的存储器与硬核宏包均提供符合开源 EDA 流程规范的交付文件：

| 视图 | 路径格式 | 用途说明 |
| --- | --- | --- |
| 物理 LEF | `lef/<macro>.lef` | 宏单元外框、管脚位置、金属层与阻塞区几何。布局布线权威依据。 |
| 时序 Liberty | `lib/<macro>_<corner>.lib` | 管脚负载电容、建立/保持时间窗口、访问延迟及功耗模型。 |
| 行为仿真模型 | `verilog/<macro>.v` | 顶层 Verilog 功能仿真模型。 |
| 内核行为模型 | `verilog/<macro>_core.v` | 顶层模型调用的内部底层存储与逻辑行为。 |
| 综合黑盒模型 | `verilog/<macro>_stub.v` / `*.blackbox.v` | 综合与语法检查阶段使用的模块空壳声明。 |
| 功耗意图 | `power/<macro>.cpf` | 通用电源格式（CPF）定义，供低功耗感知流程使用。 |
| ROM 内容镜像 | `verilog/<macro>.romcode` | 仿真中用于初始化 ROM 数据的十六进制/二进制镜像。 |
| 编译器数据手册 | `doc/<macro>.ds` | 宏单元电气、时序、漏电报告及编译器参数说明。 |

---

## 时序特征角

编译型 SRAM 和 ROM 包提供 8 个 Liberty（`.lib`）工艺特征角：

| 文件标记 | 工作电压 | 工作结温 | 工艺特征角说明 |
| --- | ---: | ---: | --- |
| `tt1p2v25cctyp` | 1.20 V | 25 °C | 典型角（标称工况） |
| `tt1p2v85cctyp` | 1.20 V | 85 °C | 典型角（高温） |
| `ss1p08v0ccmax` | 1.08 V | 0 °C | 慢速角（低温） |
| `ss1p08v125ccmax` | 1.08 V | 125 °C | 慢速角（最恶劣建立时间检查） |
| `ss1p08vm40ccmax` | 1.08 V | -40 °C | 慢速角（超低温） |
| `ff1p32v0ccmin` | 1.32 V | 0 °C | 快速角（低温保持时间检查） |
| `ff1p32v125ccmin` | 1.32 V | 125 °C | 快速角（高温） |
| `ff1p32vm40ccmin` | 1.32 V | -40 °C | 快速角（最恶劣保持时间检查） |

PLL 软件包提供 `PLL_TOP_typ.lib`，提供标称工况 `ics55_typ`（1.20 V, 25 °C）下的单元外框与管脚负载定义。
