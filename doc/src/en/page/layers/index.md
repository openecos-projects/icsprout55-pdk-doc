# Technology Layers

This page documents the complete metal stack and layer definitions of the ICS55 PDK as specified in the technology LEF files (`N551P6M.lef` / `N551P6M_ecos.lef`).

The technology name **N551P6M** denotes: **N55** (55nm node), **1P** (1 poly), **6M** (5 thin metals + 1 thick top metal). An additional **RDL** (Re-Distribution Layer) is defined for bump/pad connectivity.

## General Parameters

| Parameter | Value |
| --- | --- |
| LEF Version | 5.7 |
| Database Units | 1000 (1 µm = 1000 database units) |
| Manufacturing Grid | 0.001 µm |

## Layer Stack

The process layer stack is organized bottom-up as follows.

### Base Layers (MASTERSLICE)

These non-routing layers represent the transistor-level structures:

| Layer | Type | Description |
| --- | --- | --- |
| ACT | MASTERSLICE | Active (diffusion) region |
| NP | MASTERSLICE | N-type implant |
| PP | MASTERSLICE | P-type implant |
| NW1 | MASTERSLICE | N-Well |
| POLY | MASTERSLICE | Polysilicon gate |

### Contact Layer

| Layer | Type | Width (µm) | Spacing (µm) | Enclosure (Above) | DC Current Density (mA) |
| --- | --- | --- | --- | --- | --- |
| CT | CUT | 0.09 | 0.11 | 0.04 / 0 | 0.29 |

### Thin Metal Routing Layers

| Layer | Type | Direction | Pitch (µm) | Min Width (µm) | Min Spacing (µm) | Min Area (µm²) | Max Width (µm) | Min Enclosed Area (µm²) | R<sub>sq</sub> (Ω/□) | DC Current (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MET1 | ROUTING | Horizontal | 0.2 | 0.09 | 0.09 | 0.042 | 10 | 0.18 | 0.1122 | 1.5 |
| MET2 | ROUTING | Vertical | 0.2 | 0.10 | 0.10 | 0.052 | 10 | 0.18 | 0.0914 | 1.7 |
| MET3 | ROUTING | Horizontal | 0.2 | 0.10 | 0.10 | 0.052 | 10 | 0.18 | 0.0914 | 1.7 |
| MET4 | ROUTING | Vertical | 0.2 | 0.10 | 0.10 | 0.052 | 10 | 0.18 | 0.0914 | 1.7 |
| MET5 | ROUTING | Horizontal | 0.2 | 0.10 | 0.10 | 0.052 | 10 | 0.18 | 0.0914 | 1.7 |

### Via Layers (Thin Metal Interconnects)

| Layer | Type | Width (µm) | Spacing (µm) | DC Current Density (mA) | Connects |
| --- | --- | --- | --- | --- | --- |
| VIA1 | CUT | 0.09 | 0.11 | 0.135 | MET1 ↔ MET2 |
| VIA2 | CUT | 0.09 | 0.11 | 0.135 | MET2 ↔ MET3 |
| VIA3 | CUT | 0.09 | 0.11 | 0.135 | MET3 ↔ MET4 |
| VIA4 | CUT | 0.09 | 0.11 | 0.135 | MET4 ↔ MET5 |

!!! note
    VIA4 defines an additional `ENCLOSURE BELOW 0.02 0.005` constraint.

### Thick Top Metal Layer

| Layer | Type | Direction | Pitch (µm) | Min Width (µm) | Min Spacing (µm) | Min Area (µm²) | Max Width (µm) | Min Enclosed Area (µm²) | R<sub>sq</sub> (Ω/□) | DC Current (mA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4M2 | ROUTING | Vertical | 0.8 | 0.4 | 0.4 | 0.4 | 20 | 0.6 | 0.0239 | 8.1 |

### Thick Top Metal Via

| Layer | Type | Width (µm) | Spacing (µm) | Enclosure (Below) | DC Current Density (mA) | Connects |
| --- | --- | --- | --- | --- | --- | --- |
| T4V2 | CUT | 0.36 | 0.34 | 0.02 / 0.02 | 3.2 | MET5 ↔ T4M2 |

### Redistribution Layer (RDL)

| Layer | Type | Direction | Pitch (µm) | Min Width (µm) | Min Spacing (µm) | R<sub>sq</sub> (Ω/□) |
| --- | --- | --- | --- | --- | --- | --- |
| RDL | ROUTING | Horizontal | 5.0 | 3.0 | 2.0 | 0.0151 |

### RDL Via

| Layer | Type | Width (µm) | Spacing (µm) | Enclosure (Below/Above) | Connects |
| --- | --- | --- | --- | --- | --- |
| RV | CUT | 3.0 | 3.0 | 1.5 / 1.5 (both) | T4M2 ↔ RDL |

## Parasitic Capacitance (ECOS Variant Only)

The `N551P6M_ecos.lef` file provides additional parasitic capacitance values for RC extraction with open-source EDA tools:

| Layer | C<sub>area</sub> (pF/µm²) | C<sub>edge</sub> (pF/µm) |
| --- | --- | --- |
| MET1 | 0.0007630 | 0.0000339 |
| MET2 | 0.0011069 | 0.0000391 |
| MET3 | 0.0011069 | 0.0000409 |
| MET4 | 0.0011069 | 0.0000409 |
| MET5 | 0.0006259 | 0.0000344 |
| T4M2 | 0.0001299 | 0.0000368 |
| RDL | 0.0000574 | 0.0000281 |

## Via Definitions

The technology LEF defines multiple fixed via variants for each metal pair, providing different metal enclosure shapes. All via-to-via resistances are specified as **2.5 Ω**.

| Via Name Pattern | Cut Layer | Via Count |
| --- | --- | --- |
| `MET2_MET1_VIA1_[0-8]` | VIA1 | 9 variants |
| `MET3_MET2_VIA2_[0-8]` | VIA2 | 9 variants |
| `MET4_MET3_VIA3_[0-8]` | VIA3 | 9 variants |
| `MET5_MET4_VIA4_[0-8]` | VIA4 | 9 variants |
| `T4M2_MET5` | T4V2 | 1 variant |
| `RDL_T4M2` | RV | 1 variant |

## Via Generation Rules (VIARULE GENERATE)

These rules allow P&R tools to automatically generate via arrays:

| Rule Name | Lower Metal | Upper Metal | Cut Layer | Cut Size (µm) | Cut Spacing (µm) |
| --- | --- | --- | --- | --- | --- |
| MET2_MET1 | MET1 | MET2 | VIA1 | 0.09 × 0.09 | 0.13 × 0.13 |
| MET3_MET2 | MET2 | MET3 | VIA2 | 0.09 × 0.09 | 0.13 × 0.13 |
| MET4_MET3 | MET3 | MET4 | VIA3 | 0.09 × 0.09 | 0.13 × 0.13 |
| MET5_MET4 | MET4 | MET5 | VIA4 | 0.09 × 0.09 | 0.13 × 0.13 |
| T4M2_MET5 | MET5 | T4M2 | T4V2 | 0.36 × 0.36 | 1.0 × 1.0 |
| RDL_T4M2 | T4M2 | RDL | RV | 3.0 × 3.0 | 6.0 × 6.0 |

## Site Definitions

The technology LEF defines the following placement sites for standard cell rows:

| Site Name | Width (µm) | Height (µm) | Class | Symmetry |
| --- | --- | --- | --- | --- |
| CoreSite | 0.200 | 1.400 | CORE | Y |
| core7 | 0.200 | 1.400 | CORE | Y |
| core9 | 0.200 | 1.800 | CORE | Y |

The standard cell height for the primary site (`CoreSite` / `core7`) is **1.4 µm** (7 MET1 tracks at 0.2 µm pitch). The `core9` site defines a taller **1.8 µm** cell height (9 MET1 tracks).

## Other Layers

| Layer | Type | Description |
| --- | --- | --- |
| OVERLAP | OVERLAP | Used to mark overlapping regions during placement |
