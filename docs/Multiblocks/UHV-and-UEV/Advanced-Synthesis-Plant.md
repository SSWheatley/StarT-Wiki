---
title: Advanced Synthesis Plant
author: SSWheatley
---

# Advanced Synthesis Plant (ASP)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Advanced Synthesis Plant makes complex chemicals by adding ingredients **in a set order**.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Ordered Chemistry Synthesis |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 9 wide, 6 tall, 9 deep |
| **Upgrade to** | [True Synthesis Array](../UIV-and-UXV/True-Synthesis-Array.md) |

## Good to know

- Items and fluids must be put in **in the order of the recipe**.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | <ZPM>**ZPM**</ZPM> Machine Hull | 1 |
    | <ZPM>**ZPM**</ZPM> Sensor | 4 |
    | <ZPM>**ZPM**</ZPM> Robot Arm | 4 |
    | <ZPM>**ZPM**</ZPM> Fluid Regulator | 4 |
    | Naquadah Alloy Rotor | 2 |
    | Large Niobium Titanium Fluid Pipe | 6 |
    | <UV>**UV**</UV> Circuit | 6 |
    | Soldering Alloy | 1,872 mB |
    | Naquadria | 288 mB |

    **Time:** 60 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan a <ZPM>**ZPM**</ZPM> Chemical Reactor in a Research Station at 245,760 EU/t with 64 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | PEEK Casing | 144 positions |
    | Heat Vent | 24 |
    | Molybdenum Disilicide Coil Block | 16 |
    | Supreme Engine Intake Casing | 18 |
    | PTFE Pipe Casing | 21 |
    | Tungsten Frame | 31 |
    | Laminated Glass | 3 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | 1 position, shared with Input Hatch |
| Output Bus | 1 position, shared with Output Hatch |
| Input Hatch | 1 position, shared with Input Bus |
| Output Hatch | 1 position, shared with Output Bus |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
