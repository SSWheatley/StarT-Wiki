---
title: Fermenting Arboreal Rejuvenation Monstrosity
author: SSWheatley
---

# Fermenting Arboreal Rejuvenation Monstrosity (FARM)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Grows things: **crops, trees, fish and bonemeal** in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Hydroponic Garden, Industrial Fishery, Tree Greenhouse, Composting Factory |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 7 tall, 19 deep |
| **Upgrade from** | [Tree Synthesizer](../IV-and-LuV/Tree-Synthesizer.md), [Hydroponic Garden](../IV-and-LuV/Hydroponic-Garden.md), [Industrial Fishery](../IV-and-LuV/Industrial-Fishery.md), [Composting Factory](../IV-and-LuV/Composting-Factory.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#farming-me-and-runic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/soul_ascendant_cuperite_frame.png){align=center width=25} Soul Ascendant Cuperite Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | Hydroponic Garden | 64 |
    | Tree Synthesizer | 64 |
    | Industrial Fishery | 64 |
    | Composting Factory | 64 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_robot_arm.png){align=center width=25} <UIV>**UIV**</UIV> Robot Arm | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_microfluidic_flow_valve.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Fluidic Flow Valve | 24 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/soul_ascendant_cuperite_screw.png){align=center width=25} Soul Ascendant Cuperite Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a Hydroponic Garden in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/chaotixic_alloy_frame.png){align=center width=25} Chaotixic Alloy Frame | 166 |
    | ![](../../assets/textures/pack/kubejs/true_revitilization_casing.png){align=center width=25} True Revitilization Casing | 630 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 4 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 11 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 44 |
    | ![](../../assets/textures/minecraft/fluids/water.png){align=center width=25} Water | 43 |
    | ![](../../assets/textures/farmersdelight/icon/rich_soil_farmland.png){align=center width=25} Rich Soil Farmland | 54 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 123 |
    | ![](../../assets/textures/minecraft/icon/podzol.png){align=center width=25} Podzol | 25 |
    | ![](../../assets/textures/minecraft/icon/spruce_fence.png){align=center width=25} Spruce Fence | 4 |
    | ![](../../assets/textures/minecraft/icon/spruce_leaves.png){align=center width=25} Spruce Leaves | 8 |
    | Threading Controller | 1 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Output Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
