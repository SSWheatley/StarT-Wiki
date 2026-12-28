---
title: Throughput Boosted Multiblocks
author: SSWheatley
---

# Throughput Boosted Multiblocks

These are the larger upgrades to a base machine. They run several recipes at once for less power, but only accept **one Energy Hatch**.

## How Throughput Boosting works

If the machine holds enough inputs for **4 recipes**, it runs all 4 together:

- the batch takes **1.6x** as long as one recipe
- it uses **0.95x** the EU/t of one recipe

That is **2.5x the speed** for about **38% of the energy per item**. With fewer than 4 recipes' worth of inputs there is no bonus.

The Energy Hatch can be any amperage, so a 16A hatch gives two more overclocks than a 2A hatch of the same tier. See [Parallelization](../Guides/GregTech/Parallelization.md) for when a Parallel Hatch machine takes over.

## Overview

| Machine | Get at | Runs | Upgrade to |
|---|---|---|---|
| [Industrial Extraction Chamber (IEC)](Throughput-Boosted/Industrial-Extraction-Chamber.md) | <HV>HV</HV> | Extractor | Large Extraction Machine |
| [Ore Processing Factory (OPF)](Throughput-Boosted/Ore-Processing-Factory.md) | <HV>HV</HV> | Ore Processing | Ore Processing Plant |
| [Large Cutter (LCt)](Throughput-Boosted/Large-Cutter.md) | <EV>EV</EV> | Cutter | Large Cutting Saw |
| [Distillery Column (DC)](Throughput-Boosted/Distillery-Column.md) | <IV>IV</IV> | Distillery | Large Fractionating Distillery |
| [Industrial Brewing Station (IBS)](Throughput-Boosted/Industrial-Brewing-Station.md) | <IV>IV</IV> | Brewery | Large Brewing Vat |
| [Hardened Industrial Furnace (HIF)](Throughput-Boosted/Hardened-Industrial-Furnace.md) | <IV>IV</IV> | Electric Blast Furnace | Rotary Hearth Furnace |
| [Arctic Chilling Unit (ACU)](Throughput-Boosted/Arctic-Chilling-Unit.md) | <LuV>LuV</LuV> | Vacuum Freezer | Bulk Blast Chiller |
| [Thermal Decomposition Array (TDA)](Throughput-Boosted/Thermal-Decomposition-Array.md) | <LuV>LuV</LuV> | Pyrolyse Oven | - |
| [Fractional Disruption Furnace (SDF)](Throughput-Boosted/Fractional-Disruption-Furnace.md) | <LuV>LuV</LuV> | Cracker | - |
| [Compression Gas Siphon (CGS)](Throughput-Boosted/Compression-Gas-Siphon.md) | <LuV>LuV</LuV> | Gas Collector, Void Gas Collector | Exotic Gas Siphon |
| [Industrial Accumulation Vessel (IAV)](Throughput-Boosted/Industrial-Accumulation-Vessel.md) | <LuV>LuV</LuV> | Industrial Barrel (aqueous and magmatic) | Ultra Barrel |
| [Chambered Alloy Transmuter (CAT)](Throughput-Boosted/Chambered-Alloy-Transmuter.md) | <ZPM>ZPM</ZPM> | Alloy Blast Smelter | Hellfire Alloy Materializer |

!!! note "Reading the material lists"
    Casing counts are the total number of casing positions. Every hatch or bus you place takes one of those positions, so you need fewer casings than listed. Each machine also needs a Maintenance Hatch and one Energy Hatch.

## Industrial Extraction Chamber (IEC)

| | |
|---|---|
| **Get at** | <HV>HV</HV> |
| **Runs** | Extractor |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 5 wide, 5 deep, 5 tall |
| **Hatches** | 1 fluid input, 1 fluid output |
| **Upgrade to** | Large Extraction Machine |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/clean_machine_casing.png){align=center width=25} Clean Machine Casing | 19 positions (at least 10 casings) |
    | ![](../assets/textures/pack/kubejs/stainless_steel_firebox_casing.png){align=center width=25} Stainless Steel Firebox Casing | 12 |
    | ![](../assets/textures/gtceu/icon/heatproof_machine_casing.png){align=center width=25} Heatproof Machine Casing | 8 |
    | ![](../assets/textures/gtceu/icon/titanium_pipe_casing.png){align=center width=25} Titanium Pipe Casing | 4 |
    | ![](../assets/textures/gtceu/icon/black_steel_frame.png){align=center width=25} Black Steel Frame | 13 |

    **Controller** - Crafting table: HV Extractor, 2x HV Electric Pump, Tempered Glass, Lumium Quadruple Wire, 2x Stainless Steel Plate, 2x HV Circuit

## Ore Processing Factory (OPF)

| | |
|---|---|
| **Get at** | <HV>HV</HV> |
| **Runs** | Ore Processing |
| **Overclock** | Regular |
| **Size** | 5 wide, 5 deep, 7 tall |
| **Hatches** | any number of buses and fluid inputs |
| **Upgrade to** | Ore Processing Plant |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/clean_machine_casing.png){align=center width=25} Clean Machine Casing | 52 positions (at least 5 casings) |
    | ![](../assets/textures/gtceu/icon/steel_firebox_casing.png){align=center width=25} Steel Firebox Casing | 12 |
    | ![](../assets/textures/gtceu/icon/stainless_steel_gearbox.png){align=center width=25} Stainless Steel Gearbox | 4 |
    | ![](../assets/textures/gtceu/icon/steel_machine_casing.png){align=center width=25} Steel Machine Casing | 4 |
    | ![](../assets/textures/gtceu/icon/steel_pipe_casing.png){align=center width=25} Steel Pipe Casing | 4 |
    | ![](../assets/textures/gtceu/icon/lv_muffler_hatch.png){align=center width=25} Muffler Hatch | 1 |

    **Controller** - Crafting table: HV Machine Hull, HV Circuit, 2x Blue Steel Gear, 3x Black Steel Plate, 2x Gold Cable

## Large Cutter (LCt)

| | |
|---|---|
| **Get at** | <EV>EV</EV> |
| **Runs** | Cutter |
| **Overclock** | Regular |
| **Size** | 5 wide, 3 deep, 3 tall |
| **Hatches** | any number of buses and fluid inputs |
| **Upgrade to** | Large Cutting Saw |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/pack/kubejs/beryllium_bronze_casing.png){align=center width=25} Beryllium Bronze Casing | 35 positions (at least 5 casings) |
    | ![](../assets/textures/gtceu/icon/steel_pipe_casing.png){align=center width=25} Steel Pipe Casing | 1 |
    | ![](../assets/textures/gtceu/icon/stainless_steel_gearbox.png){align=center width=25} Stainless Steel Gearbox | 2 |
    | ![](../assets/textures/gtceu/icon/tempered_glass.png){align=center width=25} Tempered Glass | 6 |

    **Controller** - Crafting table: HV Cutter, 2x EV Circuit, 2x Blue Steel Buzz Saw Blade, 2x Gold Cable, HV Electric Pump, HV Conveyor Module

## Distillery Column (DC)

| | |
|---|---|
| **Get at** | <IV>IV</IV> |
| **Runs** | Distillery |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 5 wide, 5 deep, 6 tall |
| **Hatches** | 1 fluid input, 1 fluid output |
| **Upgrade to** | Large Fractionating Distillery |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/stable_machine_casing.png){align=center width=25} Stable Machine Casing | 27 positions (at least 10 casings) |
    | ![](../assets/textures/gtceu/icon/titanium_firebox_casing.png){align=center width=25} Titanium Firebox Casing | 12 |
    | ![](../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 9 |
    | ![](../assets/textures/gtceu/icon/black_steel_frame.png){align=center width=25} Black Steel Frame | 24 |
    | ![](../assets/textures/gtceu/icon/tempered_glass.png){align=center width=25} Tempered Glass | 16 |

    **Controller** - Crafting table: EV Distillery, 2x IV Circuit, Tempered Glass, 2x Titanium Fluid Pipe, 2x Aluminium Quadruple Cable, EV Electric Pump

## Industrial Brewing Station (IBS)

| | |
|---|---|
| **Get at** | <IV>IV</IV> |
| **Runs** | Brewery |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 5 wide, 5 deep, 4 tall |
| **Hatches** | 1 fluid input, 1 fluid output |
| **Upgrade to** | Large Brewing Vat |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/titanium_firebox_casing.png){align=center width=25} Titanium Firebox Casing | 20 positions (at least 6 casings) |
    | ![](../assets/textures/gtceu/icon/stable_machine_casing.png){align=center width=25} Stable Machine Casing | 8 |
    | ![](../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 3 |
    | ![](../assets/textures/gtceu/icon/black_steel_frame.png){align=center width=25} Black Steel Frame | 24 |
    | ![](../assets/textures/gtceu/icon/laminated_glass.png){align=center width=25} Laminated Glass | 24 |

    **Controller** - Crafting table: EV Brewery, 2x EV Electric Pump, Laminated Glass, Aluminium Quadruple Cable, 2x Titanium Plate, 2x IV Circuit

## Hardened Industrial Furnace (HIF)

Works like the [EBF]: higher tier coils raise the temperature, which lowers EU/t and unlocks perfect overclocks.

| | |
|---|---|
| **Get at** | <IV>IV</IV> |
| **Runs** | Electric Blast Furnace |
| **Overclock** | Heating coil, with subtick parallels |
| **Size** | 5 wide, 5 deep, 7 tall |
| **Hatches** | any number of buses and fluid hatches |
| **Upgrade to** | Rotary Hearth Furnace |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/high_temperature_smelting_casing.png){align=center width=25} High Temperature Smelting Casing | 32 positions (at least 5 casings) |
    | ![](../assets/textures/gtceu/icon/steel_firebox_casing.png){align=center width=25} Steel Firebox Casing | 24 |
    | ![](../assets/textures/gtceu/icon/black_steel_frame.png){align=center width=25} Black Steel Frame | 20 |
    | ![](../assets/textures/gtceu/icon/steel_pipe_casing.png){align=center width=25} Steel Pipe Casing | 8 |
    | ![](../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 12 |
    | ![](../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coil (any tier, all matching) | 40 |
    | ![](../assets/textures/gtceu/icon/lv_muffler_hatch.png){align=center width=25} Muffler Hatch | 1 |

    **Controller** - Crafting table: Electric Blast Furnace, 2x IV Circuit, 2x Aluminium Double Cable, Double Black Steel Plate, 2x Small Tungsten Spring, EV Sensor

## Arctic Chilling Unit (ACU)

| | |
|---|---|
| **Get at** | <LuV>LuV</LuV> |
| **Runs** | Vacuum Freezer |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 5 wide, 4 deep, 5 tall |
| **Hatches** | any number of buses and fluid hatches |
| **Upgrade to** | Bulk Blast Chiller |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/frostproof_machine_casing.png){align=center width=25} Frostproof Machine Casing | 69 positions (at least 5 casings) |
    | ![](../assets/textures/gtceu/icon/extreme_engine_intake_casing.png){align=center width=25} Extreme Engine Intake Casing | 6 |
    | ![](../assets/textures/gtceu/icon/tungstensteel_pipe_casing.png){align=center width=25} Tungstensteel Pipe Casing | 9 |
    | ![](../assets/textures/gtceu/icon/tempered_glass.png){align=center width=25} Tempered Glass | 6 |

    **Controller** - Assembly Line (research: Vacuum Freezer, in a Scanner): Aluminium Frame, 2x LuV Circuit, 4x Double Kanthal Plate, 2x IV Fluid Regulator, 8x Stainless Steel Tiny Fluid Pipe, 4x Niobium Titanium Screw, 432 mB Soldering Alloy

## Thermal Decomposition Array (TDA)

Works like the Pyrolyse Oven: higher tier coils shorten the recipe.

| | |
|---|---|
| **Get at** | <LuV>LuV</LuV> |
| **Runs** | Pyrolyse Oven |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 5 wide, 9 deep, 5 tall |
| **Hatches** | up to 2 fluid inputs and 2 fluid outputs |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/robust_machine_casing.png){align=center width=25} Robust Machine Casing | 80 positions |
    | ![](../assets/textures/gtceu/icon/tungsten_steel_frame.png){align=center width=25} Tungstensteel Frame | 32 |
    | ![](../assets/textures/gtceu/icon/extreme_engine_intake_casing.png){align=center width=25} Extreme Engine Intake Casing | 8 |
    | ![](../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coil (any tier, all matching) | 48 |
    | ![](../assets/textures/gtceu/icon/tungstensteel_pipe_casing.png){align=center width=25} Tungstensteel Pipe Casing | 7 |
    | ![](../assets/textures/gtceu/icon/lv_muffler_hatch.png){align=center width=25} Muffler Hatch | 1 |

    **Controller** - Crafting table: Pyrolyse Oven, 2x LuV Circuit, 2x IV Electric Piston, 2x IV Electric Pump, 2x Graphene Quadruple Cable

## Fractional Disruption Furnace (SDF)

Works like the Cracker: higher tier coils lower the EU/t.

| | |
|---|---|
| **Get at** | <LuV>LuV</LuV> |
| **Runs** | Cracker |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 13 wide, 5 deep, 5 tall |
| **Hatches** | up to 2 fluid inputs and 2 fluid outputs |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | Palladium Substation Casing | 130 positions |
    | ![](../assets/textures/gtceu/icon/birmabright_frame.png){align=center width=25} Birmabright Frame | 24 |
    | ![](../assets/textures/pack/kubejs/pallaridium_firebox_casing.png){align=center width=25} Pallaridium Firebox Casing | 12 |
    | ![](../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coil (any tier, all matching) | 48 |
    | Pallaridium Engine Intake Casing | 2 |
    | ![](../assets/textures/pack/kubejs/pallaridium_pipe_casing.png){align=center width=25} Pallaridium Pipe Casing | 11 |
    | ![](../assets/textures/gtceu/icon/lv_muffler_hatch.png){align=center width=25} Muffler Hatch | 1 |

    **Controller** - Crafting table: Cracker, 2x LuV Circuit, 2x IV Electric Pump, 2x Graphene Octal Cable, 2x HSS-G Coil Block

## Compression Gas Siphon (CGS)

| | |
|---|---|
| **Get at** | <LuV>LuV</LuV> |
| **Runs** | Gas Collector, Void Gas Collector |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 7 wide, 7 deep, 7 tall |
| **Hatches** | 1 fluid output |
| **Upgrade to** | Exotic Gas Siphon |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/clean_machine_casing.png){align=center width=25} Clean Machine Casing | 52 positions (at least 10 casings) |
    | ![](../assets/textures/pack/kubejs/pallaridium_pipe_casing.png){align=center width=25} Pallaridium Pipe Casing | 17 |
    | ![](../assets/textures/gtceu/icon/laminated_glass.png){align=center width=25} Laminated Glass | 6 |
    | ![](../assets/textures/gtceu/icon/iridium_frame.png){align=center width=25} Iridium Frame | 16 |
    | ![](../assets/textures/gtceu/icon/molybdenum_disilicide_coil_block.png){align=center width=25} Molybdenum Disilicide Coil Block | 12 |
    | ![](../assets/textures/gtceu/icon/inert_machine_casing.png){align=center width=25} Inert Machine Casing | 41 |
    | Pallaridium Engine Intake Casing | 8 |
    | ![](../assets/textures/gtceu/icon/high_power_casing.png){align=center width=25} High Power Casing | 10 |

    **Controller** - Assembly Line (research: IV Gas Collector, in a Scanner): 8x Iridium Frame, 4x Double Iridium Plate, 16x Stainless Steel Plate, 6x Iridium Large Fluid Pipe, 4x IV Fluid Regulator, 4x HSS-G Spring, 4x LuV Circuit, 8x Niobium Titanium Double Cable, 1152 mB Soldering Alloy

## Industrial Accumulation Vessel (IAV)

The only machine here that also takes a **Parallel Hatch**, so both bonuses apply.

| | |
|---|---|
| **Get at** | <LuV>LuV</LuV> |
| **Runs** | Industrial Barrel (aqueous and magmatic) |
| **Overclock** | Regular, with subtick parallels |
| **Size** | 11 wide, 11 deep, 5 tall |
| **Hatches** | up to 2 fluid inputs, 2 fluid outputs and 1 Parallel Hatch |
| **Upgrade to** | Ultra Barrel |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | Palladium Substation Casing | 185 positions |
    | ![](../assets/textures/pack/gtceu/rhodium_plated_palladium_frame.png){align=center width=25} Rhodium Plated Palladium Frame | 24 |
    | Pallaridium Engine Intake Casing | 3 |
    | ![](../assets/textures/gtceu/icon/clean_machine_casing.png){align=center width=25} Clean Machine Casing | 68 |
    | ![](../assets/textures/pack/kubejs/pallaridium_pipe_casing.png){align=center width=25} Pallaridium Pipe Casing | 21 |
    | ![](../assets/textures/gtceu/icon/fusion_glass.png){align=center width=25} Fusion Glass | 25 |

    **Controller** - Assembly Line (research: Industrial Barrel, in a Scanner): 8x Rhodium Plated Palladium Frame, 4x Double Niobium Titanium Plate, 16x Stainless Steel Plate, 4x Niobium Titanium Huge Fluid Pipe, 6x Niobium Titanium Large Fluid Pipe, 4x LuV Fluid Regulator, 4x HSS-G Spring, 4x LuV Circuit, 8x Niobium Titanium Double Cable, 1152 mB Soldering Alloy

## Chambered Alloy Transmuter (CAT)

Works like the [ABS]: higher tier coils raise the temperature, which lowers EU/t and unlocks perfect overclocks.

| | |
|---|---|
| **Get at** | <ZPM>ZPM</ZPM> |
| **Runs** | Alloy Blast Smelter |
| **Overclock** | Heating coil, with subtick parallels |
| **Size** | 9 wide, 9 deep, 11 tall |
| **Hatches** | any number of buses and fluid hatches |
| **Upgrade to** | Hellfire Alloy Materializer |

??? abstract "Material list"

    | Block | Amount |
    |---|---|
    | ![](../assets/textures/gtceu/icon/high_temperature_smelting_casing.png){align=center width=25} High Temperature Smelting Casing | 99 positions (at least 5 casings) |
    | ![](../assets/textures/gtceu/icon/tungsten_frame.png){align=center width=25} Tungsten Frame | 48 |
    | ![](../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 96 |
    | ![](../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coil (any tier, all matching) | 76 |
    | ![](../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 98 |
    | Enriched Naquadah Engine Intake Casing | 16 |
    | ![](../assets/textures/gtceu/icon/lv_muffler_hatch.png){align=center width=25} Muffler Hatch | 1 |

    **Controller** - Assembly Line (research: Alloy Blast Smelter, in a Research Station): ZPM Alloy Smelter, 2x ZPM Circuit, 2x Double Naquadah Plate, 2x ZPM Emitter, 4x Europium Spring, 8x Vanadium Gallium Cable, 4x Naquadria Screw, 1008 mB Soldering Alloy, 432 mB Polybenzimidazole

<!-- Short names: hover shows the full name. When a machine gets its own page, change its link here. -->

[EBF]: Machine-List.md#electric-blast-furnace "Electric Blast Furnace"
[ABS]: Machine-List.md#alloy-blast-smelter "Alloy Blast Smelter"
