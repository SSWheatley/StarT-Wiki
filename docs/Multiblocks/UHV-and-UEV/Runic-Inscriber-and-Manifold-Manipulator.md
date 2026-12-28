---
title: Runic Inscriber and Manifold Manipulator
author: SSWheatley
---

# Runic Inscriber and Manifold Manipulator (RIMM)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Runic Inscriber and Manifold Manipulator writes **runes on top of each other** and builds them into blocks.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Runic Inscribtion and Manipulation |
| **Overclock** | [Perfect](../../Guides/GregTech/Overclock.md#perfect-overclock-poc) |
| **Size** | 15 wide, 15 tall, 15 deep |
| **Upgrade to** | [Ascendant Engraving Matrix](../UIV-Threaded/Ascendant-Engraving-Matrix.md) |

## Good to know

- Uses **perfect overclocks**.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/void_frame.png){align=center width=25} Void Frame | 1 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_piston.png){align=center width=25} <UHV>**UHV**</UHV> Electric Piston | 8 |
    | ![](../../assets/textures/gtceu/icon/uhv_emitter.png){align=center width=25} <UHV>**UHV**</UHV> Emitter | 16 |
    | ![](../../assets/textures/gtceu/icon/uhv_fluid_regulator.png){align=center width=25} <UHV>**UHV**</UHV> Fluid Regulator | 2 |
    | ![](../../assets/textures/pack/kubejs/uev_universal_circuit.png){align=center width=25} <UEV>**UEV**</UEV> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/uhv_field_generator.png){align=center width=25} <UHV>**UHV**</UHV> Field Generator | 8 |
    | ![](../../assets/textures/pack/kubejs/uepic_chip.png){align=center width=25} UEPIC Chip | 128 |
    | ![](../../assets/textures/gtceu/fluids/hsse.png){align=center width=25} HSS-E | 25,920 mB |
    | ![](../../assets/textures/gtceu/fluids/hssg.png){align=center width=25} HSS-G | 25,920 mB |
    | ![](../../assets/textures/gtceu/fluids/hsss.png){align=center width=25} HSS-S | 25,920 mB |

    **Time:** 270 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan a Runic Tablet (Unified) in a Research Station at 245,760 EU/t with 176 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/stellarium_casing.png){align=center width=25} Structurally Integral Stellarium Casing | 264 positions |
    | ![](../../assets/textures/pack/gtceu/void_frame.png){align=center width=25} Void Frame | 88 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_machine_casing.png){align=center width=25} Reinforced Enriched Naquadah Machine Casing | 349 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_engine_intake_casing.png){align=center width=25} Supreme Engine Intake Casing | 76 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 126 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_heat_escape_casing.png){align=center width=25} Enriched Naquadah Heat Escape Casing | 44 |
    | ![](../../assets/textures/pack/kubejs/reinforced_fusion_glass.png){align=center width=25} Reinforced Fusion Glass | 22 |
    | ![](../../assets/textures/pack/kubejs/ancient_runicalium_casing.png){align=center width=25} Infusion Enhanced Ancient Runicalium Casing | 96 |
    | ![](../../assets/textures/gtceu/icon/fusion_coil.png){align=center width=25} Fusion Coil Block | 10 |
    | ![](../../assets/textures/thermal_extra/icon/dragonsteel_glass.png){align=center width=25} Dragonsteel Glass | 2 |
    | ![](../../assets/textures/pack/kubejs/inscribe_casing.png){align=center width=25} Keelagraver Manipulator & Acuancentrator Capable Runicalium Casing | 1 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 2 |
| Output Bus | up to 1 |
| Input Hatch | up to 1 |
| Maintenance Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
