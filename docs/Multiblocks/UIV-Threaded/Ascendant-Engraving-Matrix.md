---
title: Ascendant Engraving Matrix
author: SSWheatley
---

# Ascendant Engraving Matrix (AEM)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Runs **laser engraver and rune** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Laser Engraver, Runic Circuitry Assembly Station, Runic Inscriber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 17 wide, 17 tall, 17 deep |
| **Upgrade from** | [Large Engraving Laser](../IV-Large-Parallel/Large-Engraving-Laser.md), [Runic Circuitry Assembly Station](../ZPM-and-UV/Runic-Circuitry-Assembly-Station.md), [Runic Inscriber and Manifold Manipulator](../UHV-and-UEV/Runic-Inscriber-and-Manifold-Manipulator.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/trikoductive_neutro_steel_frame.png){align=center width=25} Trikoductive Neutro-steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 36 |
    | ![](../../assets/textures/gtceu/icon/uiv_laser_engraver.png){align=center width=25} <UIV>**UIV**</UIV> Laser Engraver | 8 |
    | Runic Circuitry Assembly Station | 16 |
    | Runic Inscriber and Manifold Manipulator | 16 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 9 |
    | ![](../../assets/textures/gtceu/icon/uiv_emitter.png){align=center width=25} <UIV>**UIV**</UIV> Emitter | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_field_generator.png){align=center width=25} <UIV>**UIV**</UIV> Field Generator | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_catalyst_core.png){align=center width=25} <UIV>**UIV**</UIV> Catalyst Core | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/trikoductive_neutro_steel_screw.png){align=center width=25} Trikoductive Neutro-steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Laser Engraver in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/nyanium_heat_escape_casing.png){align=center width=25} Nyanium Heat Escape Casing | 21 |
    | ![](../../assets/textures/pack/kubejs/ionic_engraving_casing.png){align=center width=25} Ionic Engraving Casing | 602 positions |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 612 |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 429 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 20 |
    | ![](../../assets/textures/gtceu/icon/superconducting_coil.png){align=center width=25} Superconducting Coil Block | 60 |
    | ![](../../assets/textures/gtceu/icon/palladium_substation.png){align=center width=25} Secure Pallaridium Machine Casing | 96 |
    | ![](../../assets/textures/pack/gtceu/expetidalloy_d_17_frame.png){align=center width=25} Expetidalloy D-17 Frame | 72 |
    | ![](../../assets/textures/pack/kubejs/melodium_casing.png){align=center width=25} Reinforced Melodium Casing | 24 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 36 |
    | ![](../../assets/textures/pack/kubejs/inscribe_casing.png){align=center width=25} Keelagraver Manipulator & Acuancentrator Capable Runicalium Casing | 1 |
    | ![](../../assets/textures/pack/kubejs/laser_casing.png){align=center width=25} Schrubblaser Beam Concentrator & Emitter Capable Prismalium Casing | 6 |
    | Threading Controller | 1 |
    | Threading blocks (your choice, they set the threading stats) | 9 |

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
