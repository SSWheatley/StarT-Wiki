---
title: Superior Particulate Isolation Nexus
author: SSWheatley
---

# Superior Particulate Isolation Nexus (SPIN)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Separates things: **sifter and centrifuge** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Sifter, Centrifuge, Thermal Centrifuge |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 13 wide, 17 tall, 13 deep |
| **Upgrade from** | [Large Centrifugal Unit](../IV-Large-Parallel/Large-Centrifugal-Unit.md), [Large Sifting Funnel](../IV-Large-Parallel/Large-Sifting-Funnel.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/vastaqalloy_cr_4200x_frame.png){align=center width=25} Vastaqalloy CR-4200X Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | ![](../../assets/textures/gtceu/icon/uiv_centrifuge.png){align=center width=25} <UIV>**UIV**</UIV> Centrifuge | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_thermal_centrifuge.png){align=center width=25} <UIV>**UIV**</UIV> Thermal Centrifuge | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_sifter.png){align=center width=25} <UIV>**UIV**</UIV> Sifter | 8 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_motor.png){align=center width=25} <UIV>**UIV**</UIV> Electric Motor | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_transmission_assembly.png){align=center width=25} <UIV>**UIV**</UIV> Transmission Assembly | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_emitter.png){align=center width=25} <UIV>**UIV**</UIV> Emitter | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/vastaqalloy_cr_4200x_screw.png){align=center width=25} Vastaqalloy CR-4200X Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Centrifuge in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/tectonic_defiance_casing.png){align=center width=25} Tectonic Defiance Casing | 560 positions |
    | ![](../../assets/textures/pack/gtceu/melastrium_mox_frame.png){align=center width=25} Melastrium MOX Frame | 204 |
    | Threading Controller | 1 |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 72 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 40 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 122 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 114 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | ![](../../assets/textures/pack/start_core/auxiliary_boosted_fusion_casing_mk2.png){align=center width=25} Auxiliary Boosted Fusion Casing MK II | 40 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 32 |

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
