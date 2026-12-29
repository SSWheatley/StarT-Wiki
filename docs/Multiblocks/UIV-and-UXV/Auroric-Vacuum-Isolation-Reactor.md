---
title: Auroric Vacuum Isolation Reactor
author: SSWheatley
---

# Auroric Vacuum Isolation Reactor (AVIR)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Auroric Vacuum Isolation Reactor is the **vacuum chemistry** machine with Parallel Hatches.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Vacuum Chemical Reaction Chamber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Bonuses** | [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 33 wide, 15 tall, 7 deep |
| **Upgrade from** | [Dual-Chambered Vacuum Complex](../UHV-and-UEV/Dual-Chambered-Vacuum-Complex.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#vacuum-chemistry) |

## Good to know

- **Vacuum matters.** Recipes need no vacuum (0 to 80%), partial (80 to 100%) or full (100%).
- The vacuum drops by half when a recipe finishes, then climbs again.
- Your **Vacuum Pump** sets how fast it climbs, and how high it can go. Use the same tier for every pump.

| Vacuum Pump | Most vacuum | Speed |
| --- | --- | --- |
| <ZPM>**ZPM**</ZPM> | 80% | 5 |
| <UV>**UV**</UV> | 85% | 10 |
| <UHV>**UHV**</UHV> | 90% | 15 |
| <UEV>**UEV**</UEV> | 95% | 20 |
| <UIV>**UIV**</UIV> | 100% | 25 |

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_frame.png){align=center width=25} Primordial Shadowyrm Frame | 8 |
    | Dual-Chambered Vacuum Complex | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_universal_circuit.png){align=center width=25} <UIV>**UIV**</UIV> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_pump.png){align=center width=25} <UIV>**UIV**</UIV> Electric Pump | 16 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 4 |
    | ![](../../assets/textures/pack/gtceu/nyanium_quadruple_fluid_pipe.png){align=center width=25} Quadruple Nyanium Fluid Pipe | 16 |
    | ![](../../assets/textures/pack/gtceu/nyanium_huge_fluid_pipe.png){align=center width=25} Huge Nyanium Fluid Pipe | 4 |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 9,216 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 4,320 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 3,168 mB |

    **Time:** 400 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a Dual-Chambered Vacuum Complex in a Research Station at 3,932,160 EU/t with 200 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/draco_abyssal_frame.png){align=center width=25} Primordial Shadowyrm Frame | 156 |
    | ![](../../assets/textures/pack/kubejs/aberration_casing.png){align=center width=25} Aberration Casing | 847 |
    | ![](../../assets/textures/pack/kubejs/absolute_annihilation_casing.png){align=center width=25} Absolute Annihilation Casing | 500 positions |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 66 |
    | ![](../../assets/textures/pack/kubejs/nyanium_heat_escape_casing.png){align=center width=25} Nyanium Heat Escape Casing | 3 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 56 |
    | Vacuum Pumps (all the same tier) | 8 |
    | ![](../../assets/textures/pack/kubejs/rhenotax_coil.png){align=center width=25} Rhenotax Coil | 16 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 50 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 5 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 2 |
| Output Bus | up to 2 |
| Input Hatch | up to 8 |
| Output Hatch | up to 2 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |
| Redstone Variadic Interface | up to 4 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
