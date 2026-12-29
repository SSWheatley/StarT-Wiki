---
title: Aqueous Transformation Processing Center
author: SSWheatley
---

# Aqueous Transformation Processing Center (ATPC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Runs **extractor, canner and fluid solidifier** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Extractor, Canner, Fluid Solidifier |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 19 wide, 9 tall, 17 deep |
| **Upgrade from** | [Large Extraction Machine](../IV-Large-Parallel/Large-Extraction-Machine.md), [Large Solidification Array](../IV-Large-Parallel/Large-Solidification-Array.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/mythrotight_carbide_steel_frame.png){align=center width=25} Mythrotight-Carbide Steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | ![](../../assets/textures/gtceu/icon/uiv_extractor.png){align=center width=25} <UIV>**UIV**</UIV> Extractor | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_canner.png){align=center width=25} <UIV>**UIV**</UIV> Canner | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_solidifier.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Solidifier | 8 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_field_generator.png){align=center width=25} <UIV>**UIV**</UIV> Field Generator | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_microfluidic_flow_valve.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Fluidic Flow Valve | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/mythrotight_carbide_steel_screw.png){align=center width=25} Mythrotight-Carbide Steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Extractor in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/subatomically_secure_casing.png){align=center width=25} Subatomically Secure Casing | 723 positions |
    | ![](../../assets/textures/pack/kubejs/rhenotax_coil.png){align=center width=25} Rhenotax Coil | 18 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 49 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 39 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 66 |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_frame.png){align=center width=25} Abyssal Alloy Frame | 11 |
    | ![](../../assets/textures/pack/kubejs/nyanium_heat_escape_casing.png){align=center width=25} Nyanium Heat Escape Casing | 9 |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 4 |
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
