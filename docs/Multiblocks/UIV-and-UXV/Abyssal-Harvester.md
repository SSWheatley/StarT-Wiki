---
title: Abyssal Harvester
author: SSWheatley
---

# Abyssal Harvester (AH)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Abyssal Harvester pulls **abyssal fluids** out of the End.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Abyssal Harvesting |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 13 wide, 17 tall, 13 deep |

## Good to know

- **Saturation** goes up by 0.55% every 5 seconds, to at most 120%. Each recipe takes off 5%.
- What you get depends on the saturation.
- Within 5% of **22.5%, 52.5% or 82.5%** it runs 2 recipes at once for free.
- A Redstone Variadic Interface can read the saturation.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/draneko_casing.png){align=center width=25} Draneko Casing | 1 |
    | ![](../../assets/textures/gtceu/icon/uev_field_generator.png){align=center width=25} <UEV>**UEV**</UEV> Field Generator | 12 |
    | ![](../../assets/textures/gtceu/icon/uev_emitter.png){align=center width=25} <UEV>**UEV**</UEV> Emitter | 2 |
    | ![](../../assets/textures/gtceu/icon/uev_sensor.png){align=center width=25} <UEV>**UEV**</UEV> Sensor | 2 |
    | ![](../../assets/textures/gtceu/icon/uev_electric_pump.png){align=center width=25} <UEV>**UEV**</UEV> Electric Pump | 8 |
    | ![](../../assets/textures/pack/kubejs/uepic_chip.png){align=center width=25} UEPIC Chip | 176 |
    | ![](../../assets/textures/pack/gtceu/void_foil.png){align=center width=25} Void Foil | 128 |
    | ![](../../assets/textures/gtceu/fluids/indium_tin_lead_cadmium_soldering_alloy.png){align=center width=25} Indium-Tin-Lead-Cadmium Soldering Alloy | 57,600 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 21,600 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_dragon_breath.png){align=center width=25} Dragon Breath | 500 mB |

    **Time:** 120 s | **Power:** 31,457,280 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UEV>**UEV**</UEV> Gas Collector in a Research Station at 7,864,320 EU/t with 216 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/draneko_casing.png){align=center width=25} Draneko Casing | 351 positions (at least 80 casings) |
    | ![](../../assets/textures/pack/kubejs/abyssal_drill_1.png){align=center width=25} Mythrolic Drill Casing | 110 |
    | ![](../../assets/textures/pack/kubejs/abyssal_drill_2.png){align=center width=25} Starium Drill Casing | 46 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 16 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_engine_intake_casing.png){align=center width=25} Supreme Engine Intake Casing | 10 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 15 |
    | ![](../../assets/textures/pack/gtceu/void_frame.png){align=center width=25} Void Frame | 128 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Buses and hatches for its recipes | as many as you need |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |
| Redstone Variadic Interface | up to 4 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
