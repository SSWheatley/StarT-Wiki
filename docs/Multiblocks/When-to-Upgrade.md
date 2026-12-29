---
title: When to Upgrade
author: SSWheatley
---

# When to Upgrade

How much faster each multiblock is than the one before it, and when it is worth building.

## Quick answer

- **Boosted machines:** build one when you would need **3** of the older machine. One does the work of 2.5, uses about 38% of the energy, and needs one Energy Hatch.
- **Parallel Hatch machines:** wait for a <LuV>LuV</LuV> Parallel Hatch or better. The <IV>IV</IV> one is slower than a boosted machine.
- **Machines with both:** build them for speed and power savings. They do not always save blocks.

## What each bonus gives

| Bonus | Speed | Energy per item | Spare tiers needed |
|---|:-:|:-:|:-:|
| [Throughput Boosting](Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) | 2.5x | 38% | 0 |
| Bulking (any size) | 1.23x | 81% | 0 |
| <IV>IV</IV> [Parallel Hatch](../Guides/GregTech/Parallelization.md#parallel-hatches) | 2x | 25% | 2 |
| <LuV>LuV</LuV> Parallel Hatch | 4x | 25% | 2 |
| <ZPM>ZPM</ZPM> Parallel Hatch | 8x | 12.5% | 3 |
| <UV>UV</UV> Parallel Hatch | 16x | 6.25% | 4 |
| <UHV>UHV</UHV> Parallel Hatch | 32x | 3.1% | 5 |
| <UEV>UEV</UEV> Parallel Hatch | 32x | 1.6% | 6 |
| <UIV>UIV</UIV> Parallel Hatch | 64x | 1.6% | 6 |

If a machine has more than one bonus, multiply them. Boosting and Bulking together give 3.1x for 31% of the energy.

**Spare tiers** are how far your Energy Hatch is above the recipe. A 16A hatch counts as two tiers higher. With fewer spare tiers than the table says, a Parallel Hatch gives less.

## How to read the tables

- **Speed** is compared with the first machine in the table on the **same Energy Hatch**, unless the section says otherwise.
- **<LuV>LuV</LuV> to <UIV>UIV</UIV>** are the sizes of Parallel Hatch. <UEV>UEV</UEV> is as fast as <UHV>UHV</UHV>, so it has no column.
- **Blocks** include the controller, hatches and buses.
- **Fewer blocks?** says if one machine takes fewer blocks than enough of the **previous** machine to match its speed. If both take a Parallel Hatch, they have the same one.

!!! warning "Keep the inputs full"
    These are top speeds. Boosting needs inputs for **4 recipes** at once, and Bulking needs at least 4 more times that. Both count after the Parallel Hatch. With a <UV>UV</UV> hatch, a boosted machine needs 1,024 recipes' worth of inputs, and one with Bulking needs 4,096.

## Electric Blast Furnace

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Electric Blast Furnace](LV-to-EV/Electric-Blast-Furnace.md) | <LV>LV</LV> | 34 | 1x | - | - | - | - | - | - |
| [Hardened Industrial Furnace](Throughput-Boosted/Hardened-Industrial-Furnace.md) | <IV>IV</IV> | 138 | 2.5x | - | - | - | - | - | No |
| [Rotary Hearth Furnace](UHV-and-UEV/Rotary-Hearth-Furnace.md) | <UHV>UHV</UHV> | 867 | 1x | 4x | 8x | 16x | 32x | 64x | With <UV>UV</UV> or better |
| [Catalytic Hellfire Energized Furnace](UIV-and-UXV/Catalytic-Hellfire-Energized-Furnace.md) | <UXV>UXV</UXV> | 3,429 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | No |

Every machine here has the **same coils**. If your coils are 1,800 K or more above the recipe, some overclocks are already perfect. A Parallel Hatch then helps less, so the Hardened Industrial Furnace stays useful for longer.

## Alloy Blast Smelter

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Alloy Blast Smelter](IV-and-LuV/Alloy-Blast-Smelter.md) | <IV>IV</IV> | 78 | 1x | - | - | - | - | - | - |
| [Chambered Alloy Transmuter](Throughput-Boosted/Chambered-Alloy-Transmuter.md) | <ZPM>ZPM</ZPM> | 435 | 2.5x | - | - | - | - | - | No |
| [Hellfire Alloy Materializer](UHV-and-UEV/Hellfire-Alloy-Materializer.md) | <UEV>UEV</UEV> | 2,081 | 1x | 4x | 8x | 16x | 32x | 64x | With <UV>UV</UV> or better |
| [Limitless Overactive Alloy Fuser](UIV-and-UXV/Limitless-Overactive-Alloy-Fuser.md) | <UIV>UIV</UIV> | 4,112 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | Yes |

The coil rule from the Electric Blast Furnace applies here too.

## Vacuum Freezer

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Vacuum Freezer](LV-to-EV/Vacuum-Freezer.md) | <EV>EV</EV> | 26 | 1x | - | - | - | - | - | - |
| [Arctic Chilling Unit](Throughput-Boosted/Arctic-Chilling-Unit.md) | <LuV>LuV</LuV> | 91 | 2.5x | - | - | - | - | - | No |
| [Bulk Blast Chiller](ZPM-and-UV/Bulk-Blast-Chiller.md) | <UV>UV</UV> | 307 | 1x | 4x | 8x | 16x | 32x | 64x | With <UV>UV</UV> or better |
| [Cryostate Quantum Chiller](UHV-and-UEV/Cryostate-Quantum-Chiller.md) | <UEV>UEV</UEV> | 2,781 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | No |

## Chemical reactors

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Large Chemical Reactor](LV-to-EV/Large-Chemical-Reactor.md) | <HV>HV</HV> | 27 | 1x | - | - | - | - | - | - |
| Extreme Chemical Reactor | <IV>IV</IV> | 113 | 1x | 4x | 8x | 16x | 32x | 64x | With <ZPM>ZPM</ZPM> or better |
| [Incomprehensible Chemical Reactor](UIV-and-UXV/Incomprehensible-Chemical-Reactor.md) | <UIV>UIV</UIV> | 396 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | No |

Every machine here has the **same coils**.

## Chemical Plant

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Chemical Plant](UHV-and-UEV/Chemical-Plant.md) | <UHV>UHV</UHV> | 110 | 1x | 4x | 8x | 16x | 32x | 64x | - |
| [Atomic Materialization Plant](UIV-and-UXV/Atomic-Materialization-Plant.md) | <UXV>UXV</UXV> | 521 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | No |

Both have the **same coils**.

## Vacuum chemistry

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Vacuum Chemical Reaction Chamber](ZPM-and-UV/Vacuum-Chemical-Reaction-Chamber.md) | <ZPM>ZPM</ZPM> | 272 | 1x | - | - | - | - | - | - |
| [Dual-Chambered Vacuum Complex](UHV-and-UEV/Dual-Chambered-Vacuum-Complex.md) | <UHV>UHV</UHV> | 517 | 2.5x | - | - | - | - | - | Yes |
| [Auroric Vacuum Isolation Reactor](UIV-and-UXV/Auroric-Vacuum-Isolation-Reactor.md) | <UIV>UIV</UIV> | 1,708 | 1x | 4x | 8x | 16x | 32x | 64x | With <UV>UV</UV> or better |

These figures leave out the time the pumps need to reach the vacuum.

## Synthesis

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Advanced Synthesis Plant](UHV-and-UEV/Advanced-Synthesis-Plant.md) | <UHV>UHV</UHV> | 260 | 1x | 4x | 8x | 16x | 32x | 64x | - |
| [True Synthesis Array](UIV-and-UXV/True-Synthesis-Array.md) | <UXV>UXV</UXV> | 948 | 2.5x | 10x | 20x | 40x | 80x | 160x | No |

## Heat Chambers

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Heat Chamber](ZPM-and-UV/Heat-Chamber.md) | <ZPM>ZPM</ZPM> | 698 | 1x | 4x | 8x | 16x | 32x | 64x | - |
| [Super-Compact Heat Chamber](UHV-and-UEV/Super-Compact-Heat-Chamber.md) | <UHV>UHV</UHV> | 198 | 2.5x | 10x | 20x | 40x | 80x | 160x | Yes |

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Super Pressure Heat Chamber](ZPM-and-UV/Super-Pressure-Heat-Chamber.md) | <UV>UV</UV> | 802 | 1x | 4x | 8x | 16x | 32x | 64x | - |
| [Omega Pressure Heat Chamber](UHV-and-UEV/Omega-Pressure-Heat-Chamber.md) | <UEV>UEV</UEV> | 386 | 2.5x | 10x | 20x | 40x | 80x | 160x | Yes |

## Barrels

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Industrial Barrel](LV-to-EV/Industrial-Barrel.md) | <HV>HV</HV> | 90 | 1x | - | - | - | - | - | - |
| [Industrial Accumulation Vessel](Throughput-Boosted/Industrial-Accumulation-Vessel.md) | <LuV>LuV</LuV> | 327 | 2.5x | 10x | 20x | 40x | 80x | 160x | With <LuV>LuV</LuV> or better |
| [Ultra Barrel](UHV-and-UEV/Ultra-Barrel.md) | <UHV>UHV</UHV> | 347 | 3.1x | 12.3x | 24.6x | 49.2x | 98.5x | 197x | Yes |

## Gas collecting

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Compression Gas Siphon](Throughput-Boosted/Compression-Gas-Siphon.md) | <LuV>LuV</LuV> | 163 | 2.5x | - | - | - | - | - | - |
| [Exotic Gas Siphon](UHV-and-UEV/Exotic-Gas-Siphon.md) | <UEV>UEV</UEV> | 813 | 1x | 4x | 8x | 16x | 32x | 64x | With <UV>UV</UV> or better |

1x is a single block Gas Collector of the same tier.

## Pyrolyse Oven and Cracker

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Pyrolyse Oven](LV-to-EV/Pyrolyse-Oven.md) | <MV>MV</MV> | 34 | 1x | - | - | - | - | - | - |
| [Thermal Decomposition Array](Throughput-Boosted/Thermal-Decomposition-Array.md) | <LuV>LuV</LuV> | 177 | 2.5x | - | - | - | - | - | No |

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Cracker](LV-to-EV/Cracker.md) | <HV>HV</HV> | 42 | 1x | - | - | - | - | - | - |
| [Fractional Disruption Furnace](Throughput-Boosted/Fractional-Disruption-Furnace.md) | <LuV>LuV</LuV> | 229 | 2.5x | - | - | - | - | - | No |

Each pair has the **same coils**.

## Distillation Tower

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Distillation Tower](LV-to-EV/Distillation-Tower.md) | <EV>EV</EV> | 26 to 106 | 1x | - | - | - | - | - | - |
| [Large Fractionating Distillery](IV-Large-Parallel/Large-Fractionating-Distillery.md) | <IV>IV</IV> | 51 to 150 | 1x | 4x | 8x | 16x | 32x | 64x | With <LuV>LuV</LuV> or better |

Block counts depend on the height.

## Ore Factory

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Electric Ore Factory](LV-to-EV/Electric-Ore-Factory.md) | <LV>LV</LV> | 78 | 1x | - | - | - | - | - | - |
| [Ore Processing Factory](Throughput-Boosted/Ore-Processing-Factory.md) | <HV>HV</HV> | 78 | 2.5x | - | - | - | - | - | Yes |

## Assembly and infusion

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Assembly Line](IV-and-LuV/Assembly-Line.md) | <IV>IV</IV> | 50 to 170 | 1x | - | - | - | - | - | - |
| [Compact Assembly Line](UHV-and-UEV/Compact-Assembly-Line.md) | <UHV>UHV</UHV> | 75 to 255 | 2.5x | - | - | - | - | - | Yes |

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Component Part Assembly](ZPM-and-UV/Component-Part-Assembly.md) | <ZPM>ZPM</ZPM> | 91 | 1x | - | - | - | - | - | - |
| [Component Part Hub](UIV-and-UXV/Component-Part-Hub.md) | <UIV>UIV</UIV> | 337 | 2.5x | - | - | - | - | - | No |

| Machine | Get at | Blocks | No Parallel Hatch | <LuV>LuV</LuV> | <ZPM>ZPM</ZPM> | <UV>UV</UV> | <UHV>UHV</UHV> | <UIV>UIV</UIV> | Fewer blocks? |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Draconic Infusion Array](UIV-and-UXV/Draconic-Infusion-Array.md) | <UIV>UIV</UIV> | 519 | 1x | - | - | - | - | - | - |
| [Primordial Infusion Array](UIV-and-UXV/Primordial-Infusion-Array.md) | <UXV>UXV</UXV> | 519 | 2.5x | - | - | - | - | - | Yes |

Assembly Line block counts depend on the length.

## Basic machines

These start as single blocks. The number in brackets is the block count. Speeds are compared with one single block machine of the same tier:

| Type | Speed |
|---|---|
| Perfect Overclock cube | 2x for each spare tier: 2x, 4x, 8x and so on |
| Boosted | 2.5x |
| Large Parallel | from the Parallel Hatch: <IV>IV</IV> 2x, <LuV>LuV</LuV> 4x, <ZPM>ZPM</ZPM> 8x, <UV>UV</UV> 16x |
| Threaded | 1.23x a Large Parallel with the same hatch, before Threading |

Cubes only take a 2A Energy Hatch, so a Large Parallel with a **16A** hatch overtakes them on most recipes. See [Parallelization](../Guides/GregTech/Parallelization.md#perfect-overclock-cubes) for the exact point.

| Runs | Perfect Overclock cube | Boosted | Large Parallel | Threaded |
|---|---|---|---|---|
| Arc Furnace | [Large Arc Furnace](HV-Perfect-Overclock/Large-Arc-Furnace.md) (27) | - | [Large Arc Smelter](IV-Large-Parallel/Large-Arc-Smelter.md) (72) | [MAA](UIV-Threaded/Material-Annihilation-Array.md "Material Annihilation Array") (1,556) |
| Assembler | - | - | [Large Assembling Factory](IV-Large-Parallel/Large-Assembling-Factory.md) (72) | [BUILD](UIV-Threaded/Byteforce-Unified-Incomparable-Logistics-Depot.md "Byteforce Unified Incomparable Logistics Depot") (1,457) |
| Autoclave | [Large Autoclave](HV-Perfect-Overclock/Large-Autoclave.md) (27) | - | [Large Crystallization Chamber](IV-Large-Parallel/Large-Crystallization-Chamber.md) (45) | [MIX](UIV-Threaded/Molecular-Inducing-Xanadu.md "Molecular Inducing Xanadu") (1,414) |
| Bender | [Large Bender](HV-Perfect-Overclock/Large-Bender.md) (27) | - | [Large Material Press](IV-Large-Parallel/Large-Material-Press.md) (62) | [GCC](UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber") (1,622) |
| Brewery | - | [Industrial Brewing Station](Throughput-Boosted/Industrial-Brewing-Station.md) (80) | [Large Brewing Vat](IV-Large-Parallel/Large-Brewing-Vat.md) (77) | [YEAST](UIV-Threaded/Yielding-Excression-Advanced-Seperation-Transformator.md "Yielding Excression Advanced Seperation Transformator") (1,002) |
| Canner | - | - | [Large Extraction Machine](IV-Large-Parallel/Large-Extraction-Machine.md) (44) | [ATPC](UIV-Threaded/Aqueous-Transformation-Processing-Center.md "Aqueous Transformation Processing Center") (929) |
| Centrifuge | [Large Centrifuge](HV-Perfect-Overclock/Large-Centrifuge.md) (27) | - | [Large Centrifugal Unit](IV-Large-Parallel/Large-Centrifugal-Unit.md) (62) | [SPIN](UIV-Threaded/Superior-Particulate-Isolation-Nexus.md "Superior Particulate Isolation Nexus") (1,194) |
| Chemical Bath | - | - | [Large Chemical Bath](IV-Large-Parallel/Large-Chemical-Bath.md) (81) | [MIX](UIV-Threaded/Molecular-Inducing-Xanadu.md "Molecular Inducing Xanadu") (1,414) |
| Circuit Assembler | - | - | [Large Circuit Assembling Facility](IV-Large-Parallel/Large-Circuit-Assembling-Facility.md) (86) | [BUILD](UIV-Threaded/Byteforce-Unified-Incomparable-Logistics-Depot.md "Byteforce Unified Incomparable Logistics Depot") (1,457) |
| Compressor | - | - | [Large Material Press](IV-Large-Parallel/Large-Material-Press.md) (62) | [GCC](UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber") (1,622) |
| Cutter | - | [Large Cutter](Throughput-Boosted/Large-Cutter.md) (45) | [Large Cutting Saw](IV-Large-Parallel/Large-Cutting-Saw.md) (96) | [SPLIT](UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md "Subatomic Particle Lattice Isolation Terminal") (1,235) |
| Distillery | - | [Distillery Column](Throughput-Boosted/Distillery-Column.md) (89) | [Large Fractionating Distillery](IV-Large-Parallel/Large-Fractionating-Distillery.md) (51 to 150) | [YEAST](UIV-Threaded/Yielding-Excression-Advanced-Seperation-Transformator.md "Yielding Excression Advanced Seperation Transformator") (1,002) |
| Electrolyzer | [Large Electrolyzer](HV-Perfect-Overclock/Large-Electrolyzer.md) (27) | - | [Large Electrolysis Chamber](IV-Large-Parallel/Large-Electrolysis-Chamber.md) (60) | [EMR](UIV-Threaded/Electromagnetic-Material-Ripper.md "Electromagnetic Material Ripper") (1,039) |
| Electromagnetic Separator | [Large Electromagnetic Separator](HV-Perfect-Overclock/Large-Electromagnetic-Separator.md) (27) | - | [Large Electromagnet](IV-Large-Parallel/Large-Electromagnet.md) (60) | [EMR](UIV-Threaded/Electromagnetic-Material-Ripper.md "Electromagnetic Material Ripper") (1,039) |
| Extractor | - | [Industrial Extraction Chamber](Throughput-Boosted/Industrial-Extraction-Chamber.md) (57) | [Large Extraction Machine](IV-Large-Parallel/Large-Extraction-Machine.md) (44) | [ATPC](UIV-Threaded/Aqueous-Transformation-Processing-Center.md "Aqueous Transformation Processing Center") (929) |
| Extruder | [Large Extruder](HV-Perfect-Overclock/Large-Extruder.md) (27) | - | [Large Extrusion Machine](IV-Large-Parallel/Large-Extrusion-Machine.md) (71) | [SPLIT](UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md "Subatomic Particle Lattice Isolation Terminal") (1,235) |
| Fermenter, Fluid Heater | - | - | [Large Brewing Vat](IV-Large-Parallel/Large-Brewing-Vat.md) (77) | [YEAST](UIV-Threaded/Yielding-Excression-Advanced-Seperation-Transformator.md "Yielding Excression Advanced Seperation Transformator") (1,002) |
| Fluid Solidifier | - | - | [Large Solidification Array](IV-Large-Parallel/Large-Solidification-Array.md) (74) | [ATPC](UIV-Threaded/Aqueous-Transformation-Processing-Center.md "Aqueous Transformation Processing Center") (929) |
| Forge Hammer | - | - | [Large Material Press](IV-Large-Parallel/Large-Material-Press.md) (62) | [GCC](UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber") (1,622) |
| Forming Press | [Large Forming Press](HV-Perfect-Overclock/Large-Forming-Press.md) (27) | - | [Large Material Press](IV-Large-Parallel/Large-Material-Press.md) (62) | [GCC](UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber") (1,622) |
| Laser Engraver | - | - | [Large Engraving Laser](IV-Large-Parallel/Large-Engraving-Laser.md) (83) | [AEM](UIV-Threaded/Ascendant-Engraving-Matrix.md "Ascendant Engraving Matrix") (1,990) |
| Lathe | [Large Lathe](HV-Perfect-Overclock/Large-Lathe.md) (27) | - | [Large Cutting Saw](IV-Large-Parallel/Large-Cutting-Saw.md) (96) | [SPLIT](UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md "Subatomic Particle Lattice Isolation Terminal") (1,235) |
| Macerator | [Large Macerator](HV-Perfect-Overclock/Large-Macerator.md) (27) | - | [Large Maceration Tower](IV-Large-Parallel/Large-Maceration-Tower.md) (91) | [MAA](UIV-Threaded/Material-Annihilation-Array.md "Material Annihilation Array") (1,556) |
| Mixer | [Large Mixer](HV-Perfect-Overclock/Large-Mixer.md) (27) | - | [Large Mixing Vessel](IV-Large-Parallel/Large-Mixing-Vessel.md) (90) | [MIX](UIV-Threaded/Molecular-Inducing-Xanadu.md "Molecular Inducing Xanadu") (1,414) |
| Ore Washer | [Large Ore Washer](HV-Perfect-Overclock/Large-Ore-Washer.md) (27) | - | [Large Chemical Bath](IV-Large-Parallel/Large-Chemical-Bath.md) (81) | [MIX](UIV-Threaded/Molecular-Inducing-Xanadu.md "Molecular Inducing Xanadu") (1,414) |
| Packer | - | - | [Large Packaging Machine](IV-Large-Parallel/Large-Packaging-Machine.md) (42) | [GCC](UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber") (1,622) |
| Polarizer | - | - | [Large Electromagnet](IV-Large-Parallel/Large-Electromagnet.md) (60) | [EMR](UIV-Threaded/Electromagnetic-Material-Ripper.md "Electromagnetic Material Ripper") (1,039) |
| Pulverizer | [Large Pulverizer](HV-Perfect-Overclock/Large-Pulverizer.md) (27) | - | [Large Maceration Tower](IV-Large-Parallel/Large-Maceration-Tower.md) (91) | [MAA](UIV-Threaded/Material-Annihilation-Array.md "Material Annihilation Array") (1,556) |
| Sifter | [Large Sifter](HV-Perfect-Overclock/Large-Sifter.md) (27) | - | [Large Sifting Funnel](IV-Large-Parallel/Large-Sifting-Funnel.md) (87) | [SPIN](UIV-Threaded/Superior-Particulate-Isolation-Nexus.md "Superior Particulate Isolation Nexus") (1,194) |
| Thermal Centrifuge | [Large Thermal Centrifuge](HV-Perfect-Overclock/Large-Thermal-Centrifuge.md) (27) | - | [Large Centrifugal Unit](IV-Large-Parallel/Large-Centrifugal-Unit.md) (62) | [SPIN](UIV-Threaded/Superior-Particulate-Isolation-Nexus.md "Superior Particulate Isolation Nexus") (1,194) |
| Wiremill | [Large Wiremill](HV-Perfect-Overclock/Large-Wiremill.md) (27) | - | [Large Wire Factory](IV-Large-Parallel/Large-Wire-Factory.md) (40) | [SPLIT](UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md "Subatomic Particle Lattice Isolation Terminal") (1,235) |

## Farming, ME and runic machines

These all take a Parallel Hatch. The threaded upgrade is 1.23x as fast with the same hatch, before Threading.

| Machine | Blocks | Threaded upgrade |
|---|:-:|---|
| [Tree Synthesizer](IV-and-LuV/Tree-Synthesizer.md) | 616 | [Fermenting Arboreal Rejuvenation Monstrosity](UIV-Threaded/Fermenting-Arboreal-Rejuvenation-Monstrosity.md) (1,122) |
| [Hydroponic Garden](IV-and-LuV/Hydroponic-Garden.md) | 434 | [Fermenting Arboreal Rejuvenation Monstrosity](UIV-Threaded/Fermenting-Arboreal-Rejuvenation-Monstrosity.md) (1,122) |
| [Industrial Fishery](IV-and-LuV/Industrial-Fishery.md) | 254 | [Fermenting Arboreal Rejuvenation Monstrosity](UIV-Threaded/Fermenting-Arboreal-Rejuvenation-Monstrosity.md) (1,122) |
| [Composting Factory](IV-and-LuV/Composting-Factory.md) | 93 | [Fermenting Arboreal Rejuvenation Monstrosity](UIV-Threaded/Fermenting-Arboreal-Rejuvenation-Monstrosity.md) (1,122) |
| [Large ME Assembler](IV-and-LuV/Large-ME-Assembler.md) | 90 | [Byteforce Unified Incomparable Logistics Depot](UIV-Threaded/Byteforce-Unified-Incomparable-Logistics-Depot.md) (1,457) |
| [Runic Circuitry Assembly Station](ZPM-and-UV/Runic-Circuitry-Assembly-Station.md) | 645 | [Ascendant Engraving Matrix](UIV-Threaded/Ascendant-Engraving-Matrix.md) (1,990) |

## Not compared

- **Multi Smelter and Implosion Compressor:** their upgrades get parallels from heating coils, so there is no single number.
- **Ore Processing Plant and Bulk Ore Processing Array:** they use different recipes from the Ore Processing Factory.
- **Threading:** the gain depends on how you set the machine up.
