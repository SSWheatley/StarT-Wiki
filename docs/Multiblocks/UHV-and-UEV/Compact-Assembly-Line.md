---
title: Compact Assembly Line
author: SSWheatley
---

# Compact Assembly Line (CAL)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Compact Assembly Line is a boosted **Assembly Line**.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Assembly Line |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) |
| **Size** | 3 tall, 5 deep, 5 to 17 wide |
| **Upgrade from** | [Assembly Line](../IV-and-LuV/Assembly-Line.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#assembly-and-infusion) |

## Good to know

- Takes Input Buses bigger than <ULV>**ULV**</ULV>. Items must still go in **in order**.
- If a stocking bus has to hold more than 64 of one item, rename some of the items so they count as different ones.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/assembly_line.png){align=center width=25} Assembly Line | 4 |
    | ![](../../assets/textures/pack/kubejs/uhv_universal_circuit.png){align=center width=25} <UHV>**UHV**</UHV> Circuit | 8 |
    | ![](../../assets/textures/gtceu/icon/uv_robot_arm.png){align=center width=25} <UV>**UV**</UV> Robot Arm | 8 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_pump.png){align=center width=25} <UHV>**UHV**</UHV> Electric Pump | 2 |
    | ![](../../assets/textures/gtceu/icon/fine_trinaquadalloy_wire.png){align=center width=25} Fine Trinaquadalloy Wire | 32 |
    | ![](../../assets/textures/gtceu/icon/pure_netherite_screw.png){align=center width=25} Pure Netherite Screw | 16 |
    | ![](../../assets/textures/gtceu/icon/uhpic_chip.png){align=center width=25} UHPIC Chip | 96 |
    | ![](../../assets/textures/gtceu/fluids/indium_tin_lead_cadmium_soldering_alloy.png){align=center width=25} Indium-Tin-Lead-Cadmium Soldering Alloy | 14,688 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_tungsten_disulfide.png){align=center width=25} Tungsten Disulfide | 9,504 mB |
    | ![](../../assets/textures/gtceu/fluids/naquadria.png){align=center width=25} Naquadria | 1,152 mB |

    **Time:** 75 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan an Assembly Line in a Research Station at 245,760 EU/t with 128 CWU/t.

??? abstract "Material list"

    | Block | At the smallest size | Each extra slice |
    | --- | --- | --- |
    | ![](../../assets/textures/pack/kubejs/superdense_machine_casing.png){align=center width=25} Superdense Machine Casing | 37 positions | 4 |
    | ![](../../assets/textures/gtceu/icon/fusion_glass.png){align=center width=25} Fusion Glass | 6 | 2 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_machine_casing.png){align=center width=25} Superdense Assembly Machine Casing | 5 | 1 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_control_casing.png){align=center width=25} Superdense Assembly Control Casing | 6 | 2 |
    | ![](../../assets/textures/gtceu/icon/superconducting_coil.png){align=center width=25} Superconducting Coil Block | 3 | 1 |
    | ![](../../assets/textures/gtceu/icon/lv_input_bus.png){align=center width=25} Input Bus | 4 | 1 |
    | ![](../../assets/textures/gtceu/icon/lv_output_bus.png){align=center width=25} Output Bus | 1 | - |
    | ![](../../assets/textures/gtceu/icon/assembly_line_grating.png){align=center width=25} Assembly Line Grating | 12 | 4 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | exactly 1 |
| Input Bus | exactly 4 |
| Output Bus | exactly 1 |
| Input Hatch | up to 4 |
| Optical Data Reception Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
