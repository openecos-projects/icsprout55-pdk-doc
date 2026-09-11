# 存储器宏

## 范围

ECOS提供适用于ICS55 1.2V内核电源域的硬宏。SRAM为同步单端口存储器，ROM为同步单端口固定内容存储器。宏以独立压缩包发布，不属于标准单元PDK目录。

SRAM数据手册说明：地址、片选、写使能和数据输入在时钟上升沿锁存；支持同步读写、写穿透、bit write和word write，并提供适用配置下的裕量调节、掉电控制和列冗余功能。数据手册给出的SRAM工作电压范围为1.08V至1.32V。

ROM数据手册将其定义为同步VIA ROM，地址和片选在时钟控制下工作，并支持裕量控制、自动漏电控制和掉电控制。数据手册给出的ROM工作电压为1.2V +/- 10%。当前ROM压缩包中的`.romcode`为全0镜像，是交付内容，不是用户可编程ROM镜像。

- [SRAM发布页](https://github.com/openecos-projects/ics55_ecos_sram/releases)
- [ROM发布页](https://github.com/openecos-projects/ics55_ecos_rom/releases)

解压后不要重命名宏的顶层目录。当前压缩包包含LEF、Liberty、Verilog、CPF和数据手册。ROM压缩包还包含`*.romcode`。当前存储器发布中不包含GDS和CDL。

## 宏命名

```text
ics55_ecos_<type>_<words>x<bits>_m<mux>[_options]
```

`words`表示深度，`bits`表示数据宽度，`m`表示编译器mux比例。`ring`、`ports`、`ww`、`vt1_lp`、`vt2_lp`、`vt5_lp`、`repair`和`flat`等后缀属于宏身份的一部分，不是可忽略的打包标签。

## SRAM宏清单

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

尺寸来自各宏LEF，单位为微米。最终尺寸、管脚位置、阻塞区和合法方向以LEF为准。

## ROM宏清单

| 宏 | 深度 x 宽度 | Mux | LEF尺寸（um） | 额外接口 |
| --- | ---: | ---: | ---: | --- |
| `ics55_ecos_rom_256x128_m8_b1_ring` | 256 x 128 | 8 | 566.360 x 44.025 | Ring版本；名称标记`b1` |
| `ics55_ecos_rom_1024x32_m8_b1` | 1024 x 32 | 8 | 162.680 x 50.985 | 名称标记`b1` |
| `ics55_ecos_rom_4096x128_m8_b2` | 4096 x 128 | 8 | 548.360 x 162.215 | 名称标记`b2` |
| `ics55_ecos_rom_4096x128_m8_b2_ring` | 4096 x 128 | 8 | 566.360 x 180.215 | Ring版本；名称标记`b2` |
| `ics55_ecos_rom_32768x32_m32_b4_vt1_lp` | 32768 x 32 | 32 | 548.360 x 325.305 | 低功耗；名称标记`b4`；`PWD`、`PRDYB` |

ROM压缩包包含`verilog/*.romcode`。编译器数据手册将其描述为全0镜像。该文件应与同一发布中的LEF和Liberty一起使用。当前ROM宏的Verilog `Bank`参数均为`1`；`b1`、`b2`、`b4`是名称标记，不是该参数。

## 接口和极性

普通SRAM接口包括：`A`地址、`D`写数据、`Q`读数据、`CLK`时钟、低有效片选`CEB`、全局写使能`GWEB`、低有效逐bit写使能`WEB`、测试控制`MARE`和`MAR[3:0]`。电源管脚`VDD`和`VSS`是否出现在Verilog接口中取决于是否定义`POWER_PIN`。

需要特别注意：所有带 `ww`（Wide-Word，宽字）标记的宏均不提供逐bit写使能 `WEB`，仅通过 `GWEB` 支持整字写入。当前发布的3个宽字宏为：
- `ics55_ecos_sram_4096x64_m8_ww`
- `ics55_ecos_sram_1024x80_m4_vt5_lp_repair_ring_ww_flat`
- `ics55_ecos_sram_1024x80_m8_vt2_lp_repair_ring_ww_flat`

低功耗与修复变体额外提供电源管理（`NAP`、`RET`、`PWD`、`PRDYB`）和修复扫描链（`RSCEN`、`RSCLK`、`RSCIN`、`RSCRST`、`RSCOUT`）端口。

ROM没有`D`和`WEB`，接口为`A`、`Q`、`CLK`、`CEB`、`MARE`和`MAR`。`32768x32`低功耗ROM额外提供`PWD`和`PRDYB`。

正常工作时保持`MARE=0`，此时宏处于默认特征化工作点：
- SRAM宏默认特征化值为 `MAR[3:0] = 4'b1000`。
- 标准ROM宏默认特征化值为 `MAR[3:0] = 4'b0111`。
- 低功耗ROM（`32768x32_lp`）默认特征化值为 `MAR[3:0] = 4'b1000`。
当 `MARE=1` 时，`MAR[3:0] = 4'b0000` 提供最大裕量（速度最慢），`4'b1111` 提供最小裕量（速度最快）。

不要让测试、低功耗或修复管脚悬空。具体宏的Liberty包含条件时序弧，应以选定宏的Liberty和数据手册为准，不要仅根据宏名称推断控制时序。

## 交付视图

| 视图 | 路径 | 用途 |
| --- | --- | --- |
| 抽象版图 | `lef/<macro>.lef` | 放置、布线、管脚和阻塞区 |
| 时序 | `lib/<macro>_<corner>.lib` | 综合和静态时序分析 |
| 完整模型 | `verilog/<macro>.v` | 支持时的功能仿真 |
| 核心模型 | `verilog/<macro>_core.v` | 完整模型使用的内部行为模型 |
| Stub模型 | `verilog/<macro>_stub.v` | 综合和黑盒编译 |
| 电源意图 | `power/<macro>.cpf` | 宏电源域参考 |
| ROM内容 | `verilog/<macro>.romcode` | ROM数据镜像，仅ROM |
| 数据手册 | `doc/<macro>.ds` | 宏专用参考 |

综合和黑盒编译使用`*_stub.v`。仿真时每个宏实例只引入一个功能模型，避免模块重复定义。
