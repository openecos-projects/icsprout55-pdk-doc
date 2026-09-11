# 内容组成

## 概览

浙江创芯55nm开源PDK（ICS55）是一套基于 **N55 1P6M1TM** 金属叠层的**数字设计工艺套件**——包含一层多晶硅、五层薄金属层和一层厚顶层金属层。PDK按以下两个顶层目录组织：

```
icsprout55-pdk/
├── IP/                  # 知识产权模块
│   ├── STD_cell/        # 标准单元库
│   └── IO/              # I/O焊盘库
└── prtech/              # 布局布线工艺文件
    └── techLEF/         # 工艺LEF定义
```

## 工艺文件（`prtech/`）

`prtech/techLEF/` 目录包含工艺LEF文件，定义了金属叠层、布线层、通孔定义、通孔生成规则以及用于布局布线工具的放置站点。

| 文件 | 描述 |
| --- | --- |
| `N551P6M.lef` | 标准工艺LEF（LEF 5.7） |
| `N551P6M_ecos.lef` | ECOS适配版工艺LEF，添加了寄生电容数据（CPERSQDIST、EDGECAPACITANCE），用于开源EDA工具兼容 |

两个文件定义了相同的层叠结构、通孔定义、通孔生成规则和站点定义。`_ecos` 版本额外添加了每层的**面积电容**和**边缘电容**值，并使用非零布线偏移量，以提高与开源布局布线工具的兼容性。

## IP模块（`IP/`）

### 标准单元库

位于 `IP/STD_cell/ics55_LLSC_H7C_V1p10C100/`，库版本号为 **V1.10**（C100），提供三种阈值电压变体：

| 子库 | 标识符 | 阈值类型 | 单元数量 |
| --- | --- | --- | --- |
| `ics55_LLSC_H7CL` | H7L | 低阈值（LVT） | 747 |
| `ics55_LLSC_H7CR` | H7R | 常规阈值（RVT） | 747 |
| `ics55_LLSC_H7CH` | H7H | 高阈值（HVT） | 748 |

每个子库包含以下交付文件：

| 目录 | 内容 |
| --- | --- |
| `liberty/` | Liberty时序文件（.lib）——每库7个PVT角；`delay_model : table_lookup`，文件名采用NLDM标记 |
| `lef/` | 单元LEF文件——标准版、ECOS适配版和天线规则标注版 |
| `gds/` | GDSII版图数据 |
| `cdl/` | CDL（电路描述语言）网表，用于LVS验证 |
| `verilog/` | 行为级Verilog模型 |
| `cell_list/` | 纯文本单元名称列表 |
| `doc/` | 典型角数据手册（PDF） |

### I/O焊盘库

位于 `IP/IO/ICsprout_55LLULP1233_IO_251013/`，这是一套 **3.3V I/O焊盘库**（ICSIOA_N55_3P3），适用于1P6M1TM金属选项。共包含23个I/O单元，交付文件类型与标准单元库相同（liberty、lef、gds、cdl、verilog、cell_list、doc）。

!!! note "命名说明"
    IO库名称 `55LLULP1233` 表示55nm低漏电超低功耗工艺，1.2V内核/3.3V I/O电压域。

### 宏单元（SRAM、ROM、PLL）

ICS55硬核宏通过[开芯工厂（ECOS Factory）](https://factory.openecos.com/)生态系统进行发布与维护：

- **[ECOS Factory IP 库](https://factory.openecos.com/ip)**：ICS55 55nm工艺硅验证通过与可配置IP包的核心门户。
- **[ICS55 单端口 SRAM 在线生成器](https://factory.openecos.com/ip/sram)**：交互式编译器，可生成容量最高达 640 Kbit（80 KiB）的同步单端口SRAM宏（`TMHDSPZ055ABA`），支持自定义字数、位宽（2–160 bit）、列复用比例、阈值电压（均衡/高速/低漏电）、功耗模式（支持休眠/保持/断电）、列冗余修复以及M3/M4电源环。标准预编译包可直接从 [SRAM 发布仓库](https://github.com/openecos-projects/ics55_ecos_sram/releases) 下载（共17种配置）。
- **[ICS55 ROM 在线生成器](https://factory.openecos.com/ip/rom)**：交互式编译器，可生成容量最高达 1 Mbit（128 KiB）的同步单读端口VIA ROM宏（`TMVROMZ055AAA`），支持1、2或4个Bank以及断电模式。包含仿真用romcode的预编译集成包可从 [ROM 发布仓库](https://github.com/openecos-projects/ics55_ecos_rom/releases) 下载（共5种配置）。
- **[ICS55 PLL 硬核宏 (`PLL_TOP`)](https://github.com/openecos-projects/ics55_ecos_pll)**：已流片验证的模拟时钟生成硬核宏（`PLL_V02p1`，尺寸 200 x 120 um），支持 5–40 MHz 参考时钟输入与 500–1200 MHz VCO输出，提供双路分频时钟输出以及独立隔离的模拟/数字/驱动供电域。

当前发布的压缩包提供 LEF、Liberty、Verilog、CPF 和数据手册视图；GDS 和 CDL 通过流片班次统一维护。详细宏清单、管脚接口定义、Margin推荐值、频率计算公式及SoC集成方法请参阅 [宏单元](../memory/index.md)。

---

各组件的详细信息请参阅：

- [工艺层定义](../layers/index.md)——金属叠层、布线规则、通孔定义和站点定义
- [标准单元库](../stdcells/index.md)——单元系列、命名规则、时序角和完整单元列表
- [宏单元](../memory/index.md)——SRAM、ROM与PLL宏清单、接口规范、开芯工厂生成链接与集成方法
- [I/O焊盘库](../io/index.md)——I/O焊盘单元、时序角和单元列表
