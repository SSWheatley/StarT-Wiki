---
title: Electromagnetic Material Ripper
author: SSWheatley
---

# Electromagnetic Material Ripper (EMR)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Runs **electrolyzer, magnetic separator and polarizer** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Polarizer, Electromagnetic Separator, Electrolyzer |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 20 wide, 10 tall, 9 deep |
| **Upgrade from** | [Large Electrolysis Chamber](../IV-Large-Parallel/Large-Electrolysis-Chamber.md), [Large Electromagnet](../IV-Large-Parallel/Large-Electromagnet.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/borealic_steel_frame.png){align=center width=25} Borealic Steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 40 |
    | ![](../../assets/textures/gtceu/icon/uiv_electrolyzer.png){align=center width=25} <UIV>**UIV**</UIV> Electrolyzer | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_polarizer.png){align=center width=25} <UIV>**UIV**</UIV> Polarizer | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_electromagnetic_separator.png){align=center width=25} <UIV>**UIV**</UIV> Electromagnetic Separator | 8 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 10 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_super_magnetic_core.png){align=center width=25} <UIV>**UIV**</UIV> Super Magnetic Core | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_emitter.png){align=center width=25} <UIV>**UIV**</UIV> Emitter | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/borealic_steel_screw.png){align=center width=25} Borealic Steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Electrolyzer in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/aurouric_resilient_casing.png){align=center width=25} Aurouric Resilient Casing | 662 positions |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_frame.png){align=center width=25} Primordial Shadowyrm Frame | 66 |
    | ![](../../assets/textures/pack/kubejs/aurouric_polarization_cell.png){align=center width=25} Aurouric Polarization Cell | 114 |
    | Threading blocks (your choice, they set the threading stats) | 10 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 122 |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 40 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 20 |
    | Threading Controller | 1 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 3 |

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
