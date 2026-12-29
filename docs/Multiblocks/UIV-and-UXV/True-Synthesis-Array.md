---
title: True Synthesis Array
author: SSWheatley
---

# True Synthesis Array (TSA)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The True Synthesis Array is a boosted **Advanced Synthesis Plant** with recipes of its own.

| | |
|---|---|
| **Get at** | <UXV>**UXV**</UXV> |
| **Runs** | Ordered Chemistry Synthesis, Supreme Chemistry Synthesis |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 19 wide, 8 tall, 19 deep |
| **Upgrade from** | [Advanced Synthesis Plant](../UHV-and-UEV/Advanced-Synthesis-Plant.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#synthesis) |

## Good to know

- Items and fluids must be put in **in the order of the recipe**.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/uiv_machine_hull.png){align=center width=25} <UIV>**UIV**</UIV> Machine Hull | 1 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_robot_arm.png){align=center width=25} <UIV>**UIV**</UIV> Robot Arm | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 4 |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_rotor.png){align=center width=25} Abyssal Alloy Rotor | 2 |
    | ![](../../assets/textures/pack/gtceu/nyanium_large_fluid_pipe.png){align=center width=25} Large Nyanium Fluid Pipe | 6 |
    | ![](../../assets/textures/pack/kubejs/uiv_universal_circuit.png){align=center width=25} <UIV>**UIV**</UIV> Circuit | 6 |
    | ![](../../assets/textures/pack/gtceu/lepton_resonant_thallium_antimonide_spring.png){align=center width=25} Lepton-Resonant Thallium Antimonide Spring | 2 |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 1,872 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_dragon_breath.png){align=center width=25} Dragon Breath | 1,750 mB |

    **Time:** 60 s | **Power:** 62,914,560 EU/t (<UXV>**UXV**</UXV>)

    **Research:** scan an Advanced Synthesis Plant in a Research Station at 15,728,640 EU/t with 256 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/cattomolymer_casing.png){align=center width=25} Cattomolymer Casing | 480 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_heat_escape_casing.png){align=center width=25} Nyanium Heat Escape Casing | 54 |
    | ![](../../assets/textures/pack/gtceu/draconyallium_frame.png){align=center width=25} Draconyallium Frame | 97 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 104 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 77 |
    | ![](../../assets/textures/pack/kubejs/rhenotax_coil.png){align=center width=25} Rhenotax Coil | 96 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 12 |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 24 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | 2 positions, shared with Input Hatch |
| Output Bus | 1 position, shared with Output Hatch |
| Input Hatch | 2 positions, shared with Input Bus |
| Output Hatch | 1 position, shared with Output Bus |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
