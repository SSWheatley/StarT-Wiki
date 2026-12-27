---
title: High Performance Computation Array
author: SSWheatley
---

# High Performance Computation Array (HPCA)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The High Performance Computation Array (HPCA) makes **computation (CWU/t)** for the Research Station.

| | |
|---|---|
| **Get at** | <ZPM>**ZPM**</ZPM> |
| **Runs** | Computation |
| **Size** | 2 wide, 5 tall, 5 deep |
| **Upgrade to** | [Improved High Performance Computation Array](Improved-High-Performance-Computation-Array.md) |

## Good to know

- The 9 middle slots hold **HPCA components**: computation, cooling and bridge parts.
- Computation makes **heat**. Too little cooling damages the parts.
- Best you can keep running early on: **48 CWU/t** with no bridge, or **36 CWU/t** with one. With Abydos parts, **68 CWU/t** with a bridge.
- You need a **Bridge Component** to connect it to a Network Switch.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Data Bank | 1 |
    | <ZPM>**ZPM**</ZPM> Circuit | 4 |
    | <LuV>**LuV**</LuV> Field Generator | 8 |
    | Data Orb | 1 |
    | Computer Monitor | 1 |
    | 2x Uranium Rhodium Dinaquadide Wire | 64 |
    | Optical Fiber Cable | 16 |
    | Soldering Alloy | 1,152 mB |
    | Vanadium Gallium | 1,152 mB |
    | PCB Coolant | 4,000 mB |

    **Time:** 60 s | **Power:** 100,000 EU/t (<ZPM>**ZPM**</ZPM>)

    **Research:** scan a Computer Monitor in a Scanner at 7,680 EU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Advanced Computer Casing | 13 |
    | Computer Heat Vent | 15 |
    | Computer Casing | 12 positions (at least 5 casings) |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Hatch | up to 1 |
| Maintenance Hatch | exactly 1 |
| HPCA component | exactly 9 |
| Computation Data Transmission Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
