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

## Good to know

- Items and fluids must be put in **in the order of the recipe**.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | <UIV>**UIV**</UIV> Machine Hull | 1 |
    | <UIV>**UIV**</UIV> Sensor | 4 |
    | <UIV>**UIV**</UIV> Robot Arm | 4 |
    | <UIV>**UIV**</UIV> Fluid Regulator | 4 |
    | Abyssal Alloy Rotor | 2 |
    | Large Nyanium Fluid Pipe | 6 |
    | <UIV>**UIV**</UIV> Circuit | 6 |
    | Lepton-Resonant Thallium Antimonide Spring | 2 |
    | Naquadated Soldering Alloy | 1,872 mB |
    | Dragon Breath | 1,750 mB |

    **Time:** 60 s | **Power:** 62,914,560 EU/t (<UXV>**UXV**</UXV>)

    **Research:** scan an Advanced Synthesis Plant in a Research Station at 15,728,640 EU/t with 256 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Cattomolymer Casing | 480 positions |
    | Nyanium Heat Escape Casing | 54 |
    | Draconyallium Frame | 97 |
    | Nyanium Pipe Casing | 104 |
    | Nyinsane Engine Intake Casing | 77 |
    | Rhenotax Coil | 96 |
    | Meowgnificent Nyanium Machine Casing | 12 |
    | Nyanium Firebox Casing | 24 |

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
