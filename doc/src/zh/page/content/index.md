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

### 存储器宏

SRAM和ROM宏以独立压缩包发布。当前发布包括：

- 17个同步单端口SRAM配置，从`32x2`到`4096x64`。
- 7个ROM发布压缩包，对应5个不同宏配置，从`256x128`到`32768x32`。
- 多种mux比例、Ring版本、低功耗版本和修复版本。

存储器数据手册将SRAM标识为`TMHDSPZ055ABA`，将ROM标识为`TMVROMZ055AAA`。当前压缩包提供LEF、Liberty、Verilog、CPF和数据手册视图；存储器发布中不提供GDS或CDL。

每个压缩包解压后对应一个宏目录。详见[存储器宏](../memory/index.md)。

---

各组件的详细信息请参阅：

- [工艺层定义](../layers/index.md)——金属叠层、布线规则、通孔定义和站点定义
- [标准单元库](../stdcells/index.md)——单元系列、命名规则、时序角和完整单元列表
- [存储器宏](../memory/index.md)——SRAM/ROM宏清单、接口、交付视图和集成方法
- [I/O焊盘库](../io/index.md)——I/O焊盘单元、时序角和单元列表
