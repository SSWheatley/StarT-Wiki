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
    | ![](../../assets/textures/gtceu/icon/data_bank.png){align=center width=25} Data Bank | 1 |
    | ![](../../assets/textures/pack/kubejs/zpm_universal_circuit.png){align=center width=25} <ZPM>**ZPM**</ZPM> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/luv_field_generator.png){align=center width=25} <LuV>**LuV**</LuV> Field Generator | 8 |
    | ![](../../assets/textures/gtceu/icon/data_orb.png){align=center width=25} Data Orb | 1 |
    | ![](../../assets/textures/gtceu/icon/computer_monitor_cover.png){align=center width=25} Computer Monitor | 1 |
    | ![](../../assets/textures/gtceu/icon/uranium_rhodium_dinaquadide_double_wire.png){align=center width=25} 2x Uranium Rhodium Dinaquadide Wire | 64 |
    | ![](../../assets/textures/gtceu/icon/normal_optical_pipe.png){align=center width=25} Optical Fiber Cable | 16 |
    | ![](../../assets/textures/gtceu/fluids/soldering_alloy.png){align=center width=25} Soldering Alloy | 1,152 mB |
    | ![](../../assets/textures/gtceu/fluids/vanadium_gallium.png){align=center width=25} Vanadium Gallium | 1,152 mB |
    | ![](../../assets/textures/gtceu/fluids/pcb_coolant.png){align=center width=25} PCB Coolant | 4,000 mB |

    **Time:** 60 s | **Power:** 100,000 EU/t (<ZPM>**ZPM**</ZPM>)

    **Research:** scan a Computer Monitor in a Scanner at 7,680 EU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/advanced_computer_casing.png){align=center width=25} Advanced Computer Casing | 13 |
    | ![](../../assets/textures/gtceu/icon/computer_heat_vent.png){align=center width=25} Computer Heat Vent | 15 |
    | ![](../../assets/textures/gtceu/icon/computer_casing.png){align=center width=25} Computer Casing | 12 positions (at least 5 casings) |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Hatch | up to 1 |
| Maintenance Hatch | exactly 1 |
| HPCA component | exactly 9 |
| Computation Data Transmission Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
