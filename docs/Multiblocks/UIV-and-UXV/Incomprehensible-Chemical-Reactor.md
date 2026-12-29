---
title: Incomprehensible Chemical Reactor
author: SSWheatley
---

# Incomprehensible Chemical Reactor (ICR)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Incomprehensible Chemical Reactor runs **Large Chemical Reactor** recipes with Boosting, Bulking and Parallel Hatches together.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Large Chemical Reactor |
| **Overclock** | Chemical, better with better coils |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), Bulking, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 14 wide, 7 tall, 7 deep |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#chemical-reactors) |

## Good to know

- **Coils set the speed.** Cupronickel runs at 75%, and each better coil adds 25% speed and takes 5% off the energy.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/uiv_machine_hull.png){align=center width=25} <UIV>**UIV**</UIV> Machine Hull | 1 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_motor.png){align=center width=25} <UIV>**UIV**</UIV> Electric Motor | 4 |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_rotor.png){align=center width=25} Abyssal Alloy Rotor | 1 |
    | ![](../../assets/textures/pack/gtceu/nyanium_large_fluid_pipe.png){align=center width=25} Large Nyanium Fluid Pipe | 2 |
    | ![](../../assets/textures/pack/kubejs/uiv_universal_circuit.png){align=center width=25} <UIV>**UIV**</UIV> Circuit | 4 |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 1,872 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_dragon_breath.png){align=center width=25} Dragon Breath | 750 mB |

    **Time:** 60 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan an Extreme Chemical Reactor in a Research Station at 15,728,640 EU/t with 192 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/cattomolymer_casing.png){align=center width=25} Cattomolymer Casing | 198 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_heat_escape_casing.png){align=center width=25} Nyanium Heat Escape Casing | 36 |
    | ![](../../assets/textures/pack/gtceu/nyanium_frame.png){align=center width=25} Nyanium Frame | 24 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 27 |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 8 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 66 |
    | ![](../../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coils (any type, all the same) | 36 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 8 |
| Output Bus | up to 8 |
| Input Hatch | up to 8 |
| Output Hatch | up to 8 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
