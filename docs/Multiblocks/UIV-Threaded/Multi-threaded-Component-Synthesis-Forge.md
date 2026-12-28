---
title: Multi-threaded Component Synthesis Forge
author: SSWheatley
---

# Multi-threaded Component Synthesis Forge (MtCSF)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Makes **components and component parts** faster than anything else.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Component Synthesis, Component Part Synthesis |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Threading |
| **Size** | 29 wide, 41 tall, 29 deep |

## Good to know

- Makes 64 at a time, for only **75% of the normal materials**.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.
- Needs a **<UHV>UHV</UHV> Stabilization Module** in one of the casing slots.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/core_casing.png){align=center width=25} Ultra Purpur Powered Core & Draconic Designation Ready Infusion Casing | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 144 |
    | Component Nexus | 72 |
    | Component Part Hub | 72 |
    | ![](../../assets/textures/gtceu/icon/uiv_assembler.png){align=center width=25} <UIV>**UIV**</UIV> Assembler | 40 |
    | ![](../../assets/textures/gtceu/icon/uiv_scanner.png){align=center width=25} <UIV>**UIV**</UIV> Scanner | 40 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 36 |
    | ![](../../assets/textures/gtceu/icon/uiv_field_generator.png){align=center width=25} <UIV>**UIV**</UIV> Field Generator | 36 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 56 |
    | ![](../../assets/textures/pack/kubejs/uipic_chip.png){align=center width=25} UIPIC Chip | 640 |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_screw.png){align=center width=25} Primordial Shadowyrm Screw | 48 |
    | ![](../../assets/textures/pack/gtceu/rhenium_super_composite_alloy_screw.png){align=center width=25} Rhenium Super-Composite Alloy Screw | 48 |
    | ![](../../assets/textures/pack/gtceu/hvga_steel_screw.png){align=center width=25} Hyper Voidic Graviton Aborition Steel Screw | 48 |
    | ![](../../assets/textures/pack/gtceu/nyanium_screw.png){align=center width=25} Nyanium Screw | 48 |
    | ![](../../assets/textures/pack/gtceu/fluid_nyanium.png){align=center width=25} Nyanium | 2,400,000 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_pure_dragon_breath.png){align=center width=25} Pure Dragon Breath | 540,000 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 540,000 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 432,432 mB |

    **Time:** 1,800 s | **Power:** 31,457,280 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a Component Nexus in a Research Station at 7,864,320 EU/t with 256 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/sturdy_machine_casing.png){align=center width=25} Sturdy HSS-E Machine Casing | 410 |
    | ![](../../assets/textures/pack/kubejs/advanced_assembly_casing.png){align=center width=25} Advanced Assembly Casing | 1,165 |
    | ![](../../assets/textures/pack/kubejs/draco_assembly_grating.png){align=center width=25} Draconic-Assembly Grating | 268 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 383 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 80 |
    | ![](../../assets/textures/pack/start_core/fusion_casing_mk4.png){align=center width=25} Fusion Casing MK IV | 166 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_machine_casing.png){align=center width=25} Superdense Assembly Machine Casing | 320 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 53 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 332 |
    | <UIV>**UIV**</UIV> Rotor Holder | 8 |
    | ![](../../assets/textures/gtceu/icon/palladium_substation.png){align=center width=25} Secure Pallaridium Machine Casing | 192 |
    | ![](../../assets/textures/pack/kubejs/draco_ware_casing.png){align=center width=25} Draconicware Casing | 244 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 18 |
    | ![](../../assets/textures/pack/kubejs/superdense_assembly_control_casing.png){align=center width=25} Superdense Assembly Control Casing | 76 |
    | Threading Controller | 1 |
    | Threading blocks (your choice, they set the threading stats) | 24 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | as many as you need |
| Output Bus | as many as you need |
| Input Hatch | as many as you need |
| Optical Data Reception Hatch | exactly 1 |
| <UHV>**UHV**</UHV> Stabilization Module | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
