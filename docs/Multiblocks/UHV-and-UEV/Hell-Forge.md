---
title: Hell Forge
author: SSWheatley
---

# Hell Forge (HF)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Hell Forge makes materials at millions of degrees. It needs both **power and hot fluids**.

| | |
|---|---|
| **Get at** | <UEV>**UEV**</UEV> |
| **Runs** | Infernal Forging |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Size** | 13 wide, 32 tall, 13 deep |
| **Upgrade to** | [Fornaxs Infernal Rotary Engine](../UIV-and-UXV/Fornaxs-Infernal-Rotary-Engine.md) |

## Good to know

- Pump in **heating fluids** to heat the crucible. Each one has a highest temperature it can reach.
- It loses 5 MK every 10 seconds, and 120 MK more while it is **not running**.
- Every 450 MK over what the recipe needs **doubles** how many recipes run at once.

| Heating fluid | Heats up to |
| --- | --- |
| Flamewake Solvent | 900 MK |
| Cinderbrew Solvent | 1,350 MK |
| Emberheart Nectar | 1,800 MK |
| Corefire Nectar | 2,250 MK |
| Igniferous Elixir | 2,700 MK |
| Infernum Elixir | 3,150 MK |
| Blazing Phlogiston | 3,600 MK |
| Hellfire Essence | 4,050 MK |

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/calamatium_frame.png){align=center width=25} Calamatium Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uev_universal_circuit.png){align=center width=25} <UEV>**UEV**</UEV> Circuit | 12 |
    | ![](../../assets/textures/pack/kubejs/uhv_high_strength_panel.png){align=center width=25} <UHV>**UHV**</UHV> High Strength Panel | 32 |
    | ![](../../assets/textures/gtceu/icon/neutronium_huge_fluid_pipe.png){align=center width=25} Huge Neutronium Fluid Pipe | 8 |
    | ![](../../assets/textures/gtceu/icon/uhv_field_generator.png){align=center width=25} <UHV>**UHV**</UHV> Field Generator | 32 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_pump.png){align=center width=25} <UHV>**UHV**</UHV> Electric Pump | 24 |
    | ![](../../assets/textures/pack/gtceu/calamatium_rotor.png){align=center width=25} Calamatium Rotor | 4 |
    | ![](../../assets/textures/pack/gtceu/isovol_screw.png){align=center width=25} Isovol Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_flamewake_solvent.png){align=center width=25} Flamewake Solvent | 240,000 mB |
    | ![](../../assets/textures/gtceu/fluids/utopian_akreyrium.png){align=center width=25} Utopian Akreyrium | 60,000 mB |

    **Time:** 140 s | **Power:** 7,864,320 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan a Heart of the Flame in a Research Station at 1,966,080 EU/t with 192 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/noble_mixing_casing.png){align=center width=25} Noble Mixing Casing | 346 |
    | ![](../../assets/textures/pack/gtceu/astrenalloy_nx_frame.png){align=center width=25} Astrenalloy NX Frame | 96 |
    | ![](../../assets/textures/thermal/icon/signalum_glass.png){align=center width=25} Signalum Glass | 76 |
    | ![](../../assets/textures/pack/kubejs/extreme_temperature_smelting_casing.png){align=center width=25} Extreme Temperature Smelting Casing | 289 positions |
    | ![](../../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 157 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 71 |
    | ![](../../assets/textures/pack/kubejs/reinforced_brimstone_casing.png){align=center width=25} Reinforced Brimstone Casing | 306 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_machine_casing.png){align=center width=25} Reinforced Enriched Naquadah Machine Casing | 193 |
    | ![](../../assets/textures/gtceu/icon/atomic_casing.png){align=center width=25} Atomic Casing | 108 |
    | ![](../../assets/textures/pack/kubejs/runic_stabilization_casing.png){align=center width=25} Stabilization Enscribed, Runically Inscribed Casing | 4 |
    | ![](../../assets/textures/thermal_extra/icon/shellite_glass.png){align=center width=25} Shellite Glass | 4 |
    | ![](../../assets/textures/pack/kubejs/heart_of_the_flame.png){align=center width=25} Heart of the Flame | 1 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 2 |
| Output Bus | up to 2 |
| Input Hatch | up to 8 |
| Output Hatch | up to 2 |
| Maintenance Hatch | exactly 1 |
| Redstone Variadic Interface | up to 4 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
