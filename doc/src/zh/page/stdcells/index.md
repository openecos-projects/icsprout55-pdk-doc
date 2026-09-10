# 标准单元库

## 库概览

ICS55标准单元库位于 `IP/STD_cell/ics55_LLSC_H7C_V1p10C100/`，标识如下：

- **库系列**：LLSC（低漏电标准单元）
- **单元高度**：H7C——7轨单元高度（MET1间距0.2 µm下为1.4 µm）
- **版本**：V1.10（C100）
- **内核电压**：1.2 V（VDD）

该库提供三种阈值电压（Vt）变体，以支持功耗与性能的折中优化：

| 子库 | 后缀 | 阈值类型 | 单元数量 | 描述 |
| --- | --- | --- | --- | --- |
| `ics55_LLSC_H7CL` | H7L | 低阈值（LVT） | 747 | 速度最快，漏电较高 |
| `ics55_LLSC_H7CR` | H7R | 常规阈值（RVT） | 747 | 速度与漏电平衡 |
| `ics55_LLSC_H7CH` | H7H | 高阈值（HVT） | 748 | 漏电最低，速度较慢 |

!!! note "注意"
    虽然 `cell_list/ics55_LLSC_H7CH.txt` 列出了748个单元（包含 `SDFFRX0P5H7H`），但三个子库在 Liberty（`.lib`）模型中均仅包含 **747个经时序特征化的单元**（`SDFFRX0P5` 未在 Liberty 中特征化）。在 LEF 和 Verilog 视图中，三个变体均包含 `SDFFRX0P5`、`SDFFRX1`、`SDFFRX2` 和 `SDFFRX3`。

!!! warning "PDK文件说明"
    在 `ics55_LLSC_H7CL` 中，宏单元 `ADDFX1H7L` 已在 `cell_list`、Verilog、Liberty、`_ecos.lef` 以及 `_ant.lef` 中完整定义，但在上游标准 `ics55_LLSC_H7CL.lef` 中缺失（致使该文件仅包含784个宏，而非785个）。

## 数据手册范围

每个子库在其对应的 `doc/` 目录下均提供专属的典型角数据手册（PDF）：
- `ics55_LLSC_H7CH/doc/ics55_LLSC_H7CH_TYPICAL_V1P2_T25.pdf`（高阈值HVT）
- `ics55_LLSC_H7CL/doc/ics55_LLSC_H7CL_TYPICAL_V1P2_T25.pdf`（低阈值LVT）
- `ics55_LLSC_H7CR/doc/ics55_LLSC_H7CR_TYPICAL_V1P2_T25.pdf`（常规阈值RVT）

数据手册的表头标明：工艺为 `ICsprout_55LLULP1233`，电压为 `1.20 V`，温度为 `25 C`。对于数据手册收录的单元，通常提供：

- 逻辑真值表。
- 单元面积。
- 输入管脚电容和最大输出电容。
- 最小、平均和最大漏电流。
- 各相关输入到输出路径的上升和下降传播延迟。
- 输出翻转条件下的条件内部开关功耗。

这些数据手册数值对应所示典型特征化条件，不能替代多角综合或STA中选定的Liberty角。工具时序、电容、漏电和功耗分析应使用对应的Liberty文件。

## 单元命名规则

标准单元名称遵循以下模式：

```
<功能><驱动强度><单元高度><阈值类型>
```

示例：**`NAND2X4H7R`**

| 字段 | 示例 | 含义 |
| --- | --- | --- |
| 功能 | `NAND2` | 2输入与非门 |
| 驱动强度 | `X4` | 4倍驱动强度 |
| 单元高度 | `H7` | 7轨高度 |
| 阈值类型 | `R` | 常规阈值 |

驱动强度包括：`X0P5`（0.5×）、`X0P7`（0.7×）、`X1`（1×）、`X1P4`（1.4×）、`X2`（2×）、`X2P5`（2.5×）、`X3`（3×）、`X3P5`（3.5×）、`X4`、`X5`、`X6`、`X7`、`X8`、`X10`、`X12`、`X16`、`X20`。

## 各子库交付物

每种阈值电压变体提供以下文件交付物：

### Liberty时序文件（`.lib`）

每个子库提供7个PVT（工艺-电压-温度）角。Liberty文件使用`delay_model : table_lookup`，文件名采用NLDM标记：

| 角名 | 工艺 | RC | 电压（V） | 温度（°C） |
| --- | --- | --- | --- | --- |
| `typ_tt_1p2_25` | 典型 | 典型 | 1.20 | 25 |
| `ss_rcworst_1p08_125` | 慢速 | RC最差 | 1.08 | 125 |
| `ss_rcworst_1p2_m40` | 慢速 | RC最差 | 1.20 | −40 |
| `ss_cworst_1p08_m40` | 慢速 | C最差 | 1.08 | −40 |
| `ff_rcbest_1p32_m40` | 快速 | RC最优 | 1.32 | −40 |
| `ff_rcbest_1p08_125` | 快速 | RC最优 | 1.08 | 125 |
| `ff_cbest_1p32_125` | 快速 | C最优 | 1.32 | 125 |

### LEF文件

| 文件 | 描述 |
| --- | --- |
| `ics55_LLSC_H7C{L,R,H}.lef` | 标准单元宏LEF |
| `ics55_LLSC_H7C{L,R,H}_ecos.lef` | ECOS适配版单元LEF，用于开源EDA工具 |
| `ics55_LLSC_H7C{L,R,H}_ant.lef` | 天线规则标注版单元LEF |

### 其他交付物

| 目录 | 文件 | 描述 |
| --- | --- | --- |
| `gds/` | `.gds`、`_M2.gds` | GDSII版图（完整版和MET2限制版） |
| `cdl/` | `.cdl` | CDL网表，用于LVS验证 |
| `verilog/` | `.v` | 行为级Verilog模型 |
| `cell_list/` | `.txt` | 纯文本单元名称列表 |
| `doc/` | `.pdf` | 典型角数据手册（1.2 V、25 °C） |

## 单元系列

该库包含以下功能单元系列（三种阈值电压变体基本一致，其中 HVT 库包含一个特有的 `SDFFR` 单元系列成员）：

### 组合逻辑

| 系列 | 描述 | 输入数 |
| --- | --- | --- |
| INV | 反相器 | 1 |
| BUF | 缓冲器 | 1 |
| NAND2 / NAND3 / NAND4 | 与非门 | 2 / 3 / 4 |
| NAND2B / NAND3B / NAND4B | 单反相输入与非门 | 2 / 3 / 4 |
| NAND3BB / NAND4BB | 双反相输入与非门 | 3 / 4 |
| NOR2 / NOR3 / NOR4 | 或非门 | 2 / 3 / 4 |
| NOR2B / NOR3B / NOR4B | 单反相输入或非门 | 2 / 3 / 4 |
| NOR4BB | 双反相输入或非门 | 4 |
| AND2 / AND3 / AND4 | 与门 | 2 / 3 / 4 |
| OR2 / OR3 / OR4 | 或门 | 2 / 3 / 4 |
| XOR2 / XOR3 | 异或门 | 2 / 3 |
| XNOR2 / XNOR3 | 同或门 | 2 / 3 |

### 复合门

| 系列 | 描述 |
| --- | --- |
| AO21 / AO22 / AO31 | 与或复合门 |
| AO211 / AO221 / AO222 | 与或复合门（扩展） |
| AOI21 / AOI22 / AOI31 / AOI32 / AOI33 | 与或非门 |
| AOI211 / AOI221 / AOI222 | 与或非门（扩展） |
| AOI21B / AOI2BB1 / AOI2BB2 / AOI2XB1 | 带反相输入的与或非门 |
| OA21 / OA22 / OA31 | 或与复合门 |
| OA211 / OA221 / OA222 | 或与复合门（扩展） |
| OAI21 / OAI22 / OAI31 / OAI32 / OAI33 | 或与非门 |
| OAI211 / OAI221 / OAI222 | 或与非门（扩展） |
| OAI21B / OAI2BB1 / OAI2BB2 / OAI2XB1 | 带反相输入的或与非门 |
| AOA211 / AOAI211 | 与或与门/与或与非门 |
| OAO211 / OAOI211 | 或与或门/或与或非门 |

### 算术单元

| 系列 | 描述 |
| --- | --- |
| ADDF | 全加器 |
| ADDH | 半加器 |

### 多路选择器

| 系列 | 描述 |
| --- | --- |
| MUX2 | 2选1多路选择器 |
| MUX4 | 4选1多路选择器 |
| MUXI2 | 输出取反的2选1多路选择器 |

### 时序单元——触发器

| 系列 | 描述 |
| --- | --- |
| DFF | D触发器（Q、QN输出） |
| DFFQ | D触发器（仅Q输出） |
| DFFR | 带异步复位D触发器 |
| DFFS | 带异步置位D触发器 |
| DFFSR | 带异步置位和复位D触发器 |
| DFFRQ | 带异步复位D触发器（仅Q输出） |
| DFFRQN | 带异步复位D触发器（仅QN输出） |
| DFFSQ | 带异步置位D触发器（仅Q输出） |
| DFFSQN | 带异步置位D触发器（仅QN输出） |
| DFFSRQ | 带异步置位/复位D触发器（仅Q输出） |
| DFFTRQ | 带异步复位和翻转使能D触发器（仅Q输出） |
| DFFN / DFFNQ / DFFNR / DFFNS / DFFNSR | 上述各类型的下降沿触发变体 |
| DFFNSRQ | 带异步置位和复位下降沿D触发器（仅Q输出） |
| EDFFQ | 带时钟使能D触发器（仅Q输出） |
| MDFFQ | 2选1多路选择输入D触发器（仅Q输出） |
| MSDFFQ | 2选1多路选择输入扫描D触发器（仅Q输出） |

### 时序单元——扫描触发器

| 系列 | 描述 |
| --- | --- |
| SDFF | 扫描D触发器 |
| SDFFQ | 扫描D触发器（仅Q输出） |
| SDFFN / SDFFNR / SDFFNS | 下降沿扫描触发器（带复位/置位） |
| SDFFNSR | 带异步置位和复位下降沿扫描D触发器 |
| SDFFR | 带异步复位扫描D触发器（LEF/Verilog物理存在Q/QN） |
| SDFFRQ | 带异步复位扫描D触发器（Liberty特征化仅Q输出） |
| SDFFSR / SDFFSRQ | 带异步置位/复位扫描D触发器 |
| SDFFS / SDFFSQ | 带异步置位扫描D触发器 |
| SDFFTRQ | 带异步复位和翻转使能扫描D触发器（仅Q输出） |

### 时序单元——锁存器

| 系列 | 描述 |
| --- | --- |
| LATH | 高电平透明锁存器 |
| LATHR | 带异步复位高电平锁存器 |
| LATHS | 带异步置位高电平锁存器 |
| LATHSR | 带异步置位和复位高电平锁存器 |
| LATL | 低电平透明锁存器 |
| LATLR | 带异步复位低电平锁存器 |
| LATLS | 带异步置位低电平锁存器 |
| LATLSR | 带异步置位和复位低电平锁存器 |

### 时钟单元

| 系列 | 描述 |
| --- | --- |
| ICG | 集成时钟门控单元（正使能） |
| ICGN | 集成时钟门控单元（负使能） |

### 特殊单元

| 系列 | 描述 |
| --- | --- |
| TIEHI | 逻辑高绑定单元（逻辑1） |
| TIELO | 逻辑低绑定单元（逻辑0） |
| TBUF | 三态缓冲器 |
| TINV | 三态反相器 |
| DLY1 / DLY2 / DLY3 / DLY4 | 延迟单元（1～4级） |
| FILLCAP4 / FILLCAP8 / FILLCAP16 / FILLCAP32 | 带去耦电容的填充单元 |
| FILLER1 / FILLER2 / FILLER4 / FILLER8 / FILLER16 / FILLER32 / FILLER64 | 基础物理填充单元（无电容） |
| FILLTAP | 阱接触/衬底接触单元（Well tap） |
| ANT2 / ANT4 | 天线保护二极管单元 |
| ESDFFQ | ESD保护D触发器（仅Q输出） |
