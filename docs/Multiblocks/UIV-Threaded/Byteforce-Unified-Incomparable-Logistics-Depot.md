---
title: Byteforce Unified Incomparable Logistics Depot
author: SSWheatley
---

# Byteforce Unified Incomparable Logistics Depot (BUILD)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Builds things: **assembler, circuit assembler and ME assembler** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Assembler, Circuit Assembler, ME Assembler |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 9 tall, 11 deep |
| **Upgrade from** | [Large Assembling Factory](../IV-Large-Parallel/Large-Assembling-Factory.md), [Large Circuit Assembling Facility](../IV-Large-Parallel/Large-Circuit-Assembling-Facility.md), [Large ME Assembler](../IV-and-LuV/Large-ME-Assembler.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/expetidalloy_d_17_frame.png){align=center width=25} Expetidalloy D-17 Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 48 |
    | ![](../../assets/textures/gtceu/icon/uiv_assembler.png){align=center width=25} <UIV>**UIV**</UIV> Assembler | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_circuit_assembler.png){align=center width=25} <UIV>**UIV**</UIV> Circuit Assembler | 8 |
    | <UIV>**UIV**</UIV> ME Assembler | 8 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 12 |
    | ![](../../assets/textures/gtceu/icon/uiv_robot_arm.png){align=center width=25} <UIV>**UIV**</UIV> Robot Arm | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_computational_matrix.png){align=center width=25} <UIV>**UIV**</UIV> Computational Matrix | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/expetidalloy_d_17_screw.png){align=center width=25} Expetidalloy D-17 Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Assembler in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/advanced_assembly_casing.png){align=center width=25} Advanced Assembly Casing | 862 positions |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 156 |
    | Threading blocks (your choice, they set the threading stats) | 12 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 54 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 183 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 72 |
    | Threading Controller | 1 |
    | <UIV>**UIV**</UIV> Rotor Holder | 5 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_machine_casing.png){align=center width=25} Superdense Assembly Machine Casing | 78 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_control_casing.png){align=center width=25} Superdense Assembly Control Casing | 33 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | exactly 1 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Output Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
