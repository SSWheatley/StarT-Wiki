---
title: Material Annihilation Array
author: SSWheatley
---

# Material Annihilation Array (MAA)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Takes things apart: **ore processing, arc furnace and macerator** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Ore Processing, Arc Furnace, Macerator, Pulverizer |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 17 wide, 12 tall, 25 deep |
| **Upgrade from** | [Large Maceration Tower](../IV-Large-Parallel/Large-Maceration-Tower.md), [Large Arc Smelter](../IV-Large-Parallel/Large-Arc-Smelter.md), [Bulk Ore Processing Array](../UHV-and-UEV/Bulk-Ore-Processing-Array.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines), [ore processing](../When-to-Upgrade.md#ore-factory) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/zeroidic_trinate_steel_frame.png){align=center width=25} Zeroidic Trinate-steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | ![](../../assets/textures/gtceu/icon/uiv_macerator.png){align=center width=25} <UIV>**UIV**</UIV> Macerator | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_arc_furnace.png){align=center width=25} <UIV>**UIV**</UIV> Arc Furnace | 8 |
    | Bulk Ore Processing Array | 16 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_piston.png){align=center width=25} <UIV>**UIV**</UIV> Electric Piston | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_super_magnetic_core.png){align=center width=25} <UIV>**UIV**</UIV> Super Magnetic Core | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_robot_arm.png){align=center width=25} <UIV>**UIV**</UIV> Robot Arm | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/zeroidic_trinate_steel_screw.png){align=center width=25} Zeroidic Trinate-steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_tungsten_disulfide.png){align=center width=25} Tungsten Disulfide | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Macerator in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/absolute_annihilation_casing.png){align=center width=25} Absolute Annihilation Casing | 1,090 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 113 |
    | ![](../../assets/textures/pack/kubejs/nyanium_gearbox.png){align=center width=25} Nyanium Gearbox Casing | 140 |
    | ![](../../assets/textures/pack/kubejs/absolute_annihilators.png){align=center width=25} Absolute Annihilators | 75 |
    | ![](../../assets/textures/pack/gtceu/zeroidic_trinate_steel_frame.png){align=center width=25} Zeroidic Trinate-steel Frame | 123 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | ![](../../assets/textures/pack/kubejs/atomic_convergence_casing.png){align=center width=25} Atomic Convergence Casing | 4 |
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
| Muffler Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
