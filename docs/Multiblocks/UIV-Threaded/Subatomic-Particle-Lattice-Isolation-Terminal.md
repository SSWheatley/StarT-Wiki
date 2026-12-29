---
title: Subatomic Particle Lattice Isolation Terminal
author: SSWheatley
---

# Subatomic Particle Lattice Isolation Terminal (SPLIT)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Shapes things: **cutter, lathe, wiremill and extruder** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Cutter, Lathe, Wiremill, Extruder |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 7 tall, 11 deep |
| **Upgrade from** | [Large Cutting Saw](../IV-Large-Parallel/Large-Cutting-Saw.md), [Large Extrusion Machine](../IV-Large-Parallel/Large-Extrusion-Machine.md), [Large Wire Factory](../IV-Large-Parallel/Large-Wire-Factory.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/ultispestalloy_cmsh_frame.png){align=center width=25} Ultispestalloy C/MSH Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 48 |
    | ![](../../assets/textures/gtceu/icon/uiv_extruder.png){align=center width=25} <UIV>**UIV**</UIV> Extruder | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_lathe.png){align=center width=25} <UIV>**UIV**</UIV> Lathe | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_cutter.png){align=center width=25} <UIV>**UIV**</UIV> Cutter | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_wiremill.png){align=center width=25} <UIV>**UIV**</UIV> Wiremill | 6 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 12 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_piston.png){align=center width=25} <UIV>**UIV**</UIV> Electric Piston | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_robot_arm.png){align=center width=25} <UIV>**UIV**</UIV> Robot Arm | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_high_strength_panel.png){align=center width=25} <UIV>**UIV**</UIV> High Strength Panel | 24 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/ultispestalloy_cmsh_screw.png){align=center width=25} Ultispestalloy C/MSH Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_tungsten_disulfide.png){align=center width=25} Tungsten Disulfide | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Cutter in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/inoculated_nuclei_seperation_casing.png){align=center width=25} Inoculated Nuclei Seperation Casing | 1,034 positions |
    | Threading blocks (your choice, they set the threading stats) | 12 |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 38 |
    | Threading Controller | 1 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 77 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 36 |
    | ![](../../assets/textures/pack/kubejs/nuclei_seperators.png){align=center width=25} Nuclei Seperators | 36 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
