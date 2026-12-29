---
title: Catalytic Hellfire Energized Furnace
author: SSWheatley
---

# Catalytic Hellfire Energized Furnace (CHEF)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Catalytic Hellfire Energized Furnace is the best **blast furnace**, with Boosting, Bulking and Parallel Hatches together.

| | |
|---|---|
| **Get at** | <UXV>**UXV**</UXV> |
| **Runs** | Electric Blast Furnace |
| **Overclock** | Regular, or perfect with hot enough coils |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), Bulking, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 33 tall, 21 deep |
| **Upgrade from** | [Rotary Hearth Furnace](../UHV-and-UEV/Rotary-Hearth-Furnace.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#electric-blast-furnace) |

## Good to know

- **Hotter coils save power.** Every 900 K over the recipe takes 5% off the energy, and every 1,800 K makes one overclock **perfect**.
- Each tier of power above <MV>**MV**</MV> adds 100 K.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_frame.png){align=center width=25} Abyssal Alloy Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uiv_universal_circuit.png){align=center width=25} <UIV>**UIV**</UIV> Circuit | 8 |
    | ![](../../assets/textures/pack/gtceu/dense_draco_abyssal_plate.png){align=center width=25} Dense Primordial Shadowyrm Plate | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_field_generator.png){align=center width=25} <UIV>**UIV**</UIV> Field Generator | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 4 |
    | ![](../../assets/textures/pack/gtceu/borealic_steel_gear.png){align=center width=25} Borealic Steel Gear | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_motor.png){align=center width=25} <UIV>**UIV**</UIV> Electric Motor | 4 |
    | ![](../../assets/textures/pack/gtceu/small_ultispestalloy_cmsh_gear.png){align=center width=25} Small Ultispestalloy C/MSH Gear | 18 |
    | ![](../../assets/textures/pack/gtceu/lepton_resonant_thallium_antimonide_spring.png){align=center width=25} Lepton-Resonant Thallium Antimonide Spring | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_microfluidic_flow_valve.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Fluidic Flow Valve | 4 |
    | ![](../../assets/textures/pack/gtceu/fine_rhenium_super_composite_alloy_wire.png){align=center width=25} Fine Rhenium Super-Composite Alloy Wire | 32 |
    | ![](../../assets/textures/pack/gtceu/zeroidic_trinate_steel_screw.png){align=center width=25} Zeroidic Trinate-steel Screw | 16 |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 24,768 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 19,008 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_corefire_nectar.png){align=center width=25} Corefire Nectar | 100,000 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_dragon_breath.png){align=center width=25} Dragon Breath | 12,500 mB |

    **Time:** 90 s | **Power:** 62,914,560 EU/t (<UXV>**UXV**</UXV>)

    **Research:** scan a Rotary Hearth Furnace in a Research Station at 15,728,640 EU/t with 192 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/reinforced_brimstone_casing.png){align=center width=25} Reinforced Brimstone Casing | 840 |
    | ![](../../assets/textures/pack/kubejs/extreme_temperature_smelting_casing.png){align=center width=25} Extreme Temperature Smelting Casing | 1,092 positions |
    | ![](../../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 148 |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_frame.png){align=center width=25} Abyssal Alloy Frame | 436 |
    | ![](../../assets/textures/pack/kubejs/nyanium_firebox_casing.png){align=center width=25} Nyanium Firebox Casing | 92 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 468 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 124 |
    | <UEV>**UEV**</UEV> Rotor Holder | 4 |
    | ![](../../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coils (any type, all the same) | 212 |
    | ![](../../assets/textures/pack/kubejs/nyanium_machine_casing.png){align=center width=25} Meowgnificent Nyanium Machine Casing | 8 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 8 |
| Output Bus | up to 8 |
| Input Hatch | up to 8 |
| Output Hatch | up to 8 |
| Maintenance Hatch | exactly 1 |
| Muffler Hatch | exactly 4 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
