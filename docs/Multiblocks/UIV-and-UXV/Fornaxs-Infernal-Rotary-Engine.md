---
title: Fornaxs Infernal Rotary Engine
author: SSWheatley
---

# Fornaxs Infernal Rotary Engine (FIRE)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Fornaxs Infernal Rotary Engine (FIRE) is the boosted **Hell Forge**, and keeps its heat better.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Infernal Forging |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) |
| **Size** | 21 wide, 40 tall, 21 deep |
| **Upgrade from** | [Hell Forge](../UHV-and-UEV/Hell-Forge.md) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- Pump in **heating fluids** to heat the crucible. Each one has a highest temperature it can reach.
- It loses 3 MK every 10 seconds, and 72 MK more while it is **not running**.
- Every 450 MK over what the recipe needs **doubles** how many recipes run at once.
- It heats itself to 925 MK, so you only need fluids above that.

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

!!! abstract "Controller recipe (Riftic Infusion Assemblying Unit)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/hvga_steel_frame.png){align=center width=25} Hyper Voidic Graviton Aborition Steel Frame | 3 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 8 |
    | ![](../../assets/textures/pack/kubejs/uiv_high_strength_panel.png){align=center width=25} <UIV>**UIV**</UIV> High Strength Panel | 24 |
    | ![](../../assets/textures/pack/gtceu/nyanium_nonuple_fluid_pipe.png){align=center width=25} Nonuple Nyanium Fluid Pipe | 12 |
    | ![](../../assets/textures/gtceu/icon/uiv_field_generator.png){align=center width=25} <UIV>**UIV**</UIV> Field Generator | 12 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 8 |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_rotor.png){align=center width=25} Primordial Shadowyrm Rotor | 12 |
    | ![](../../assets/textures/pack/gtceu/hvga_steel_screw.png){align=center width=25} Hyper Voidic Graviton Aborition Steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_neutrindium_soldering_alloy.png){align=center width=25} Neutrindium Soldering Alloy | 17,280 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_borealic_concentrate.png){align=center width=25} Borealic Concentrate | 5,400 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_pure_dragon_breath.png){align=center width=25} Pure Dragon Breath | 22,500 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_riftic_concentrate.png){align=center width=25} Riftic Concentrate | 28,500 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_corefire_nectar.png){align=center width=25} Corefire Nectar | 1,000,000 mB |

    **Time:** 90 s | **Power:** 31,457,280 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a Hell Forge in a Research Station with 500 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/aberration_casing.png){align=center width=25} Aberration Casing | 672 |
    | ![](../../assets/textures/pack/kubejs/absolute_temperature_smelting_casing.png){align=center width=25} Absolute Temperature Smelting Casing | 1,988 positions |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_frame.png){align=center width=25} Primordial Shadowyrm Frame | 184 |
    | ![](../../assets/textures/thermal_extra/icon/dragonsteel_glass.png){align=center width=25} Dragonsteel Glass | 224 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 84 |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 80 |
    | ![](../../assets/textures/pack/kubejs/infernally_reinforced_casing.png){align=center width=25} Infernally Reinforced Casing | 360 |
    | ![](../../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 226 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 112 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 36 |
    | ![](../../assets/textures/thermal/icon/enderium_glass.png){align=center width=25} Enderium Glass | 4 |
    | ![](../../assets/textures/pack/kubejs/runic_stabilization_casing.png){align=center width=25} Stabilization Enscribed, Runically Inscribed Casing | 8 |
    | ![](../../assets/textures/pack/kubejs/soul_of_the_flame.png){align=center width=25} Soul Of The Flame | 1 |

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
