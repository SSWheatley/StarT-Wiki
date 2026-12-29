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
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#synthesis) |

## Good to know

- Items and fluids must be put in **in the order of the recipe**.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/zpm_machine_hull.png){align=center width=25} <ZPM>**ZPM**</ZPM> Machine Hull | 1 |
    | ![](../../assets/textures/gtceu/icon/zpm_sensor.png){align=center width=25} <ZPM>**ZPM**</ZPM> Sensor | 4 |
    | ![](../../assets/textures/gtceu/icon/zpm_robot_arm.png){align=center width=25} <ZPM>**ZPM**</ZPM> Robot Arm | 4 |
    | ![](../../assets/textures/gtceu/icon/zpm_fluid_regulator.png){align=center width=25} <ZPM>**ZPM**</ZPM> Fluid Regulator | 4 |
    | ![](../../assets/textures/gtceu/icon/naquadah_alloy_rotor.png){align=center width=25} Naquadah Alloy Rotor | 2 |
    | ![](../../assets/textures/gtceu/icon/niobium_titanium_large_fluid_pipe.png){align=center width=25} Large Niobium Titanium Fluid Pipe | 6 |
    | ![](../../assets/textures/pack/kubejs/uv_universal_circuit.png){align=center width=25} <UV>**UV**</UV> Circuit | 6 |
    | ![](../../assets/textures/gtceu/fluids/soldering_alloy.png){align=center width=25} Soldering Alloy | 1,872 mB |
    | ![](../../assets/textures/gtceu/fluids/naquadria.png){align=center width=25} Naquadria | 288 mB |

    **Time:** 60 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan a <ZPM>**ZPM**</ZPM> Chemical Reactor in a Research Station at 245,760 EU/t with 64 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/peek_casing.png){align=center width=25} PEEK Casing | 144 positions |
    | ![](../../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 24 |
    | ![](../../assets/textures/gtceu/icon/molybdenum_disilicide_coil_block.png){align=center width=25} Molybdenum Disilicide Coil Block | 16 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_engine_intake_casing.png){align=center width=25} Supreme Engine Intake Casing | 18 |
    | ![](../../assets/textures/gtceu/icon/ptfe_pipe_casing.png){align=center width=25} PTFE Pipe Casing | 21 |
    | ![](../../assets/textures/gtceu/icon/tungsten_frame.png){align=center width=25} Tungsten Frame | 31 |
    | ![](../../assets/textures/gtceu/icon/laminated_glass.png){align=center width=25} Laminated Glass | 3 |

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
