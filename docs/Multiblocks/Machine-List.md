---
title: Multiblock Machine List
author: SSWheatley
---

# Multiblock Machine List

Multiblocks grouped by what they run, with the bonuses they can use and what to upgrade to. Click a name to open its page. Some machines, such as the Hell Forge and the gCrop machines, are only listed on the category pages in the menu.

To see how much faster each upgrade is, read [When to Upgrade](When-to-Upgrade.md).

??? info "What the columns mean"

    - **Subtick**: once a recipe reaches 1 tick, further overclocks run more recipes at once instead of being wasted.
    - **Boosting**: [Throughput Boosting](Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), 4 recipes at once for 1.6x the time and 0.95x the EU/t.
    - **Coil parallels**: better heating coils run more recipes at once.
    - **Bulking**: runs a larger batch for slightly less time per recipe.
    - **Threading**: can run more than one recipe at the same time.
    - **Parallel Hatch**: accepts a [Parallel Hatch](../Guides/GregTech/Parallelization.md).
    - **Energy Hatches**: the most it accepts.
    - **Get at**: roughly when you can build the controller, based on the power or circuits its recipe needs.
    - A **?** means the value still needs checking in game.

??? info "Batch mode"

    A button on most electric multiblocks. When a recipe takes less than 5 seconds, the machine joins several runs into one that lasts up to 5 seconds.

    - It is not faster and does not save power. It helps with lag, because the machine starts recipes less often.
    - Each batch uses all its ingredients at the start and gives all its products at the end.

## Ore Processing

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Primitive Ore Factory](Primitive-and-Steam/Primitive-Ore-Factory.md) (POF) | <ULV>ULV</ULV> | - | - | - | - | - | - | - | Electric Ore Factory |
| [Steam Ore Factory](Primitive-and-Steam/Steam-Ore-Factory.md) (SOF) | Steam | - | - | - | - | - | - | - | Electric Ore Factory |
| [Electric Ore Factory](LV-to-EV/Electric-Ore-Factory.md) (EOF) | <LV>LV</LV> | - | - | - | - | - | - | 2 | Ore Processing Factory |
| [Ore Processing Factory](Throughput-Boosted/Ore-Processing-Factory.md) (OPF) | <HV>HV</HV> | - | ✓ | - | - | - | - | 1 | Ore Processing Plant |
| [Ore Processing Plant](IV-and-LuV/Ore-Processing-Plant.md) (OPP) | <IV>IV</IV> | - | - | - | - | - | ✓ | 2 | Bulk Ore Processing Array |
| [Bulk Ore Processing Array](UHV-and-UEV/Bulk-Ore-Processing-Array.md) (BOPA) | <UHV>UHV</UHV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | Material Annihilation Array |
| [Material Annihilation Array](UIV-Threaded/Material-Annihilation-Array.md) (MAA) | <UIV>UIV</UIV> | ✓ | - | - | ✓ | ✓ | ✓ | 2 | - |

## Electric Blast Furnace

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Electric Blast Furnace](LV-to-EV/Electric-Blast-Furnace.md) (EBF) | <LV>LV</LV> | ✓ | - | - | - | - | - | 2 | Hardened Industrial Furnace |
| [Hardened Industrial Furnace](Throughput-Boosted/Hardened-Industrial-Furnace.md) (HIF) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Rotary Hearth Furnace |
| [Rotary Hearth Furnace](UHV-and-UEV/Rotary-Hearth-Furnace.md) | <UHV>UHV</UHV> | ✓ | - | - | - | - | ✓ | 2 | Catalytic Hellfire Energized Furnace |
| [Catalytic Hellfire Energized Furnace](UIV-and-UXV/Catalytic-Hellfire-Energized-Furnace.md) (CHEF) | <UXV>UXV</UXV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Alloy Blast Smelter

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Alloy Blast Smelter](IV-and-LuV/Alloy-Blast-Smelter.md) (ABS) | <IV>IV</IV> | ✓ | - | - | - | - | - | 2 | Chambered Alloy Transmuter |
| [Chambered Alloy Transmuter](Throughput-Boosted/Chambered-Alloy-Transmuter.md) (CAT) | <ZPM>ZPM</ZPM> | ✓ | ✓ | - | - | - | - | 1 | Hellfire Alloy Materializer |
| [Hellfire Alloy Materializer](UHV-and-UEV/Hellfire-Alloy-Materializer.md) (HAM) | <UEV>UEV</UEV> | ✓ | - | - | - | - | ✓ | 2 | Limitless Overactive Alloy Fuser |
| [Limitless Overactive Alloy Fuser](UIV-and-UXV/Limitless-Overactive-Alloy-Fuser.md) (LOAF) | <UIV>UIV</UIV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Vacuum Freezer

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Vacuum Freezer](LV-to-EV/Vacuum-Freezer.md) | <EV>EV</EV> | ✓ | - | - | - | - | - | 2 | Arctic Chilling Unit |
| [Arctic Chilling Unit](Throughput-Boosted/Arctic-Chilling-Unit.md) (ACU) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | Bulk Blast Chiller |
| [Bulk Blast Chiller](ZPM-and-UV/Bulk-Blast-Chiller.md) | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | Cryostate Quantum Chiller |
| [Cryostate Quantum Chiller](UHV-and-UEV/Cryostate-Quantum-Chiller.md) (CQC) | <UEV>UEV</UEV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Chemistry

The LCR, ECR, ICR, Chemical Plant and Atomic Materialization Plant use the **chemical overclock**, where better heating coils make recipes faster and cheaper:

- **Speed:** 75% with Cupronickel coils, then +25% for each coil tier above it.
- **Energy:** 100% with Cupronickel coils, then -5% for each coil tier above it.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Large Chemical Reactor](LV-to-EV/Large-Chemical-Reactor.md) (LCR) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Extreme Chemical Reactor |
| Extreme Chemical Reactor (ECR) | <IV>IV</IV> (needs Naquadah) | ? | - | - | - | - | ✓ | ? | Incomprehensible Chemical Reactor |
| [Incomprehensible Chemical Reactor](UIV-and-UXV/Incomprehensible-Chemical-Reactor.md) (ICR) | <UIV>UIV</UIV> | ? | ✓ | - | ✓ | - | ✓ | 2 | - |
| [Chemical Plant](UHV-and-UEV/Chemical-Plant.md) (CmP) | <UHV>UHV</UHV> | ? | - | - | - | - | ✓ | 2 | Atomic Materialization Plant |
| [Atomic Materialization Plant](UIV-and-UXV/Atomic-Materialization-Plant.md) (AMP) | <UXV>UXV</UXV> | ? | ✓ | - | ✓ | - | ✓ | 2 | - |
| [Vacuum Chemical Reaction Chamber](ZPM-and-UV/Vacuum-Chemical-Reaction-Chamber.md) (VCRC) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | Dual-Chambered Vacuum Complex |
| [Dual-Chambered Vacuum Complex](UHV-and-UEV/Dual-Chambered-Vacuum-Complex.md) (DcVC) | <UHV>UHV</UHV> | - | ✓ | - | - | - | - | 2 | Auroric Vacuum Isolation Reactor |
| [Auroric Vacuum Isolation Reactor](UIV-and-UXV/Auroric-Vacuum-Isolation-Reactor.md) (AVIR) | <UIV>UIV</UIV> | - | - | - | - | - | ✓ | 2 | - |
| [Advanced Synthesis Plant](UHV-and-UEV/Advanced-Synthesis-Plant.md) (ASP) | <UHV>UHV</UHV> | ✓ | - | - | - | - | ✓ | 2 | True Synthesis Array |
| [True Synthesis Array](UIV-and-UXV/True-Synthesis-Array.md) (TSA) | <UXV>UXV</UXV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |

## Heat Chambers

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Heat Chamber](ZPM-and-UV/Heat-Chamber.md) (HC) | <ZPM>ZPM</ZPM> | ✓ | - | - | - | - | ✓ | 2 | Super-Compact Heat Chamber |
| [Super-Compact Heat Chamber](UHV-and-UEV/Super-Compact-Heat-Chamber.md) (SCHC) | <UHV>UHV</UHV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |
| [Super Pressure Heat Chamber](ZPM-and-UV/Super-Pressure-Heat-Chamber.md) (SPHC) | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | Omega Pressure Heat Chamber |
| [Omega Pressure Heat Chamber](UHV-and-UEV/Omega-Pressure-Heat-Chamber.md) (OPHC) | <UEV>UEV</UEV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |

## Smelting and implosion

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Limitless Smelter](IV-and-LuV/Limitless-Smelter.md) (LSm) | <LuV>LuV</LuV> | - | - | ✓ | - | - | ✓ | 2 | - |
| [High Intensity Imploder](IV-and-LuV/High-Intensity-Imploder.md) (HII) | <LuV>LuV</LuV> | - | - | ✓ | - | - | - | 1 | - |

## Barrels and gas

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Industrial Barrel](LV-to-EV/Industrial-Barrel.md) (IB) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Industrial Accumulation Vessel |
| [Industrial Accumulation Vessel](Throughput-Boosted/Industrial-Accumulation-Vessel.md) (IAV) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | ✓ | 1 | Ultra Barrel |
| [Ultra Barrel](UHV-and-UEV/Ultra-Barrel.md) (UB) | <UHV>UHV</UHV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |
| [Compression Gas Siphon](Throughput-Boosted/Compression-Gas-Siphon.md) (CGS) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | Exotic Gas Siphon |
| [Exotic Gas Siphon](UHV-and-UEV/Exotic-Gas-Siphon.md) (EGS) | <UEV>UEV</UEV> | ✓ | - | - | - | - | ✓ | 2 | - |

## Basic multiblocks

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Pyrolyse Oven](LV-to-EV/Pyrolyse-Oven.md) | <MV>MV</MV> | ✓ | - | - | - | - | - | 2 | Thermal Decomposition Array |
| [Cracker](LV-to-EV/Cracker.md) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Fractional Disruption Furnace |
| [Multi Smelter](LV-to-EV/Multi-Smelter.md) | <HV>HV</HV> | - | - | ✓ | - | - | - | 2 | Limitless Smelter |
| [Implosion Compressor](LV-to-EV/Implosion-Compressor.md) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | High Intensity Imploder |
| [Distillation Tower](LV-to-EV/Distillation-Tower.md) | <EV>EV</EV> | ✓ | - | - | - | - | - | 2 | Large Fractionating Distillery |
| [Assembly Line](IV-and-LuV/Assembly-Line.md) | <IV>IV</IV> | - | - | - | - | - | - | 2 | Compact Assembly Line |

## Other boosted machines

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Industrial Extraction Chamber](Throughput-Boosted/Industrial-Extraction-Chamber.md) (IEC) | <HV>HV</HV> | ✓ | ✓ | - | - | - | - | 1 | Large Extraction Machine |
| [Large Cutter](Throughput-Boosted/Large-Cutter.md) (LCt) | <EV>EV</EV> | - | ✓ | - | - | - | - | 1 | Large Cutting Saw |
| [Distillery Column](Throughput-Boosted/Distillery-Column.md) (DC) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Large Fractionating Distillery |
| [Industrial Brewing Station](Throughput-Boosted/Industrial-Brewing-Station.md) (IBS) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Large Brewing Vat |
| [Thermal Decomposition Array](Throughput-Boosted/Thermal-Decomposition-Array.md) (TDA) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | - |
| [Fractional Disruption Furnace](Throughput-Boosted/Fractional-Disruption-Furnace.md) (SDF) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | - |

## Resource production

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Rock Filtrator](LV-to-EV/Rock-Filtrator.md) (RF) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Rock Sifter |
| [Rock Sifter](IV-and-LuV/Rock-Sifter.md) (RSf) | <LuV>LuV</LuV> | - | - | - | - | - | ✓ | 2 | - |
| [Mechanical Sieve](LV-to-EV/Mechanical-Sieve.md) (MSv) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Large Sieve |
| [Large Sieve](IV-and-LuV/Large-Sieve.md) (LSv) | <IV>IV</IV> | - | - | - | - | - | ✓ | 2 | - |
| [Void Extractor](LV-to-EV/Void-Extractor.md) (VET) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Void Excavator |
| [Void Excavator](IV-and-LuV/Void-Excavator.md) (VEC) | <LuV>LuV</LuV> | - | - | - | - | - | ✓ | 2 | - |
| [Dimensional Destabiliser](IV-and-LuV/Dimensional-Destabiliser.md) (DD) | <LuV>LuV</LuV> | - | ✓ | - | - | - | - | 2 | - |
| [Molten Destabiliser](ZPM-and-UV/Molten-Destabiliser.md) (MD) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| [Exotic Tectonic Formation Apparatus](ZPM-and-UV/Exotic-Tectonic-Formation-Apparatus.md) (ETFA) | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | - |
| [Bacteria Synthesizer](UHV-and-UEV/Bacteria-Synthesizer.md) (BS) | <UHV>UHV</UHV> | - | - | - | - | - | ✓ | 2 | - |
| [Folding Akreyrium Stabiliser](ZPM-and-UV/Folding-Akreyrium-Stabiliser.md) (FAS) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | Abyssal Akreyriadix Stabiliser |
| [Abyssal Akreyriadix Stabiliser](UIV-and-UXV/Abyssal-Akreyriadix-Stabiliser.md) (AAS) | <UIV>UIV</UIV> | - | - | - | - | - | ✓ | 2 | - |
| [Advanced Fluid Drilling Rig](<../Resources/Resource-Production-Machines-Lines/Drilling Rigs.md>) | <MV>MV</MV> | - | - | - | - | - | - | 2 | Advanced Fluid Drilling Rig II |
| [Advanced Fluid Drilling Rig II](<../Resources/Resource-Production-Machines-Lines/Drilling Rigs.md>) | <HV>HV</HV> | - | - | - | - | - | - | 2 | Advanced Fluid Drilling Rig III |
| [Advanced Fluid Drilling Rig III](<../Resources/Resource-Production-Machines-Lines/Drilling Rigs.md>) | <EV>EV</EV> | - | - | - | - | - | - | 2 | Elite Fluid Drilling Rig III |
| [Elite Fluid Drilling Rig III](<../Resources/Resource-Production-Machines-Lines/Drilling Rigs.md>) | <UV>UV</UV> | - | - | - | - | - | - | 2 | - |

## Farming

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Greenhouse](LV-to-EV/Greenhouse.md) | <MV>MV</MV> | - | - | - | - | - | - | 2 | Tree Synthesizer (trees only) |
| [Tree Synthesizer](IV-and-LuV/Tree-Synthesizer.md) (TS) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| [Hydroponic Garden](IV-and-LuV/Hydroponic-Garden.md) (HG) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| [Industrial Fishery](IV-and-LuV/Industrial-Fishery.md) (IF) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| [Composting Factory](IV-and-LuV/Composting-Factory.md) (CF) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |

## Primitive and steam machines

| Machine | Get at | Runs | Upgrade to |
|---|---|---|---|
| [Kiln](Primitive-and-Steam/Kiln.md) | <ULV>ULV</ULV> | Kiln | Steam Kiln |
| [Steam Kiln](Primitive-and-Steam/Steam-Kiln.md) | Steam | Kiln | - |
| [Solid Blast Furnace](Primitive-and-Steam/Solid-Blast-Furnace.md) (SBF) | Steam | Steel making | - |
| [High Pressure Steam Hammer](Primitive-and-Steam/High-Pressure-Steam-Hammer.md) (HPSH) | Steam | Forge Hammer | Large Material Press |
| [Large Barrel](Primitive-and-Steam/Large-Barrel.md) (LBl) | <ULV>ULV</ULV> | Barrel transformations | Industrial Barrel |
| [Large Stone Barrel](Primitive-and-Steam/Large-Stone-Barrel.md) (LSBl) | <ULV>ULV</ULV> | Stone barrel transformations | Industrial Barrel |
| [Large Farm](Primitive-and-Steam/Large-Farm.md) (LF) | <ULV>ULV</ULV> | Crop farming | Greenhouse |

## Assembly and components

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Large ME Assembler](IV-and-LuV/Large-ME-Assembler.md) (LMEA) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Byteforce Unified Incomparable Logistics Depot |
| [Compact Assembly Line](UHV-and-UEV/Compact-Assembly-Line.md) (CAL) | <UHV>UHV</UHV> | ✓ | ✓ | - | - | - | - | 1 | - |
| [Component Part Assembly](ZPM-and-UV/Component-Part-Assembly.md) (CPA) | <ZPM>ZPM</ZPM> | ✓ | - | - | - | - | - | 2 | Component Part Hub |
| [Component Part Hub](UIV-and-UXV/Component-Part-Hub.md) (CPH) | <UIV>UIV</UIV> | ✓ | ✓ | - | - | - | - | 1 | - |
| [Component Nexus](UHV-and-UEV/Component-Nexus.md) (CN) | <UEV>UEV</UEV> | ✓ | ✓ | - | - | - | - | 1 | - |
| [Runic Circuitry Assembly Station](ZPM-and-UV/Runic-Circuitry-Assembly-Station.md) (RCAS) | <ZPM>ZPM</ZPM> | - | - | - | - | - | ✓ | 2 | Ascendant Engraving Matrix |
| [Draconic Circuit Assembler](UIV-and-UXV/Draconic-Circuit-Assembler.md) (DCA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | ✓ | 2 | - |

## Other late game processing

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Manifold Centrifuge](ZPM-and-UV/Manifold-Centrifuge.md) (MC) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| [Injection Mixer](ZPM-and-UV/Injection-Mixer.md) (IM) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| [Cyclonic Sifter](ZPM-and-UV/Cyclonic-Sifter.md) (CSf) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| [Titan Forge](ZPM-and-UV/Titan-Forge.md) (TF) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| [Draconic Infusion Array](UIV-and-UXV/Draconic-Infusion-Array.md) (DIA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | Primordial Infusion Array |
| [Primordial Infusion Array](UIV-and-UXV/Primordial-Infusion-Array.md) (PIA) | <UXV>UXV</UXV> | ✓ | ✓ | - | - | - | - | 1 | - |

## Stargate and special machines

The Stargate Component Assembly, Runic Inscriber and Catto Shrine use perfect overclocks.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Catto Shrine](ZPM-and-UV/Catto-Shrine.md) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| [Dimensional Finder](ZPM-and-UV/Dimensional-Finder.md) (DF) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| [Large Rotor Machine](ZPM-and-UV/Large-Rotor-Machine.md) (LRM) | <ZPM>ZPM</ZPM> | - | - | - | - | - | ✓ | 2 | - |
| [Stargate Component Assembly](ZPM-and-UV/Stargate-Component-Assembly.md) (SCA) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| [Runic Inscriber and Manifold Manipulator](UHV-and-UEV/Runic-Inscriber-and-Manifold-Manipulator.md) (RIMM) | <UHV>UHV</UHV> | - | - | - | - | - | - | 2 | Ascendant Engraving Matrix |

## Riftic machines

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Riftion Accelerator](UIV-and-UXV/Riftion-Accelerator.md) (RA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| [Riftion Injector](UIV-and-UXV/Riftion-Injector.md) (RI) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| [Riftion Slammer](UIV-and-UXV/Riftion-Slammer.md) (RSl) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| [Kaleidoscopic Fractalizer](UIV-and-UXV/Kaleidoscopic-Fractalizer.md) (KF) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |

## Komaru modules

These do not take their own Energy Hatch.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| [Magmatic Drilling Unit](UIV-and-UXV/Magmatic-Drilling-Unit.md) (MDU) | <UXV>UXV</UXV> | ✓ | - | - | - | - | ✓ | - | - |
| [Voidic Refinement Unit](UIV-and-UXV/Voidic-Refinement-Unit.md) (VRU) | <UXV>UXV</UXV> | ✓ | - | - | - | - | ✓ | - | - |
| [Rimula Extraction Unit](UIV-and-UXV/Rimula-Extraction-Unit.md) (RmEU) | <UIV>UIV</UIV> | ✓ | - | - | - | - | ✓ | - | - |
| [Riftic Infusion Assemblying Unit](UIV-and-UXV/Riftic-Infusion-Assemblying-Unit.md) (RIA) | <UXV>UXV</UXV> | ✓ | - | - | - | - | - | - | - |
| [Riftic Enhancing Unit](UIV-and-UXV/Riftic-Enhancing-Unit.md) (RfEU) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | - | - |

## Power and utility

| Machine | Get at | Notes |
|---|---|---|
| [Compound Generator](LV-to-EV/Compound-Generator.md) | <LV>LV</LV> to <HV>HV</HV> | Combustion, gas and steam turbine fuels; up to 8 slices |
| [Nuclear Reactor](IV-and-LuV/Nuclear-Reactor.md) (NR) | <IV>IV</IV> | Nuclear fission; accepts a Parallel Hatch |
| [Supreme Plasma Turbine](<../Energy-Generation/Plasma Turbine.md>) (SPT) | <UHV>UHV</UHV> | Boosted plasma turbine, up to 6x parallels |
| [Nyinsane Plasma Turbine](<../Energy-Generation/Plasma Turbine.md>) (NPT) | <UIV>UIV</UIV> | Boosted plasma turbine, up to 12x parallels |
| [Network Hub](ZPM-and-UV/Network-Hub.md) (NH) | <UV>UV</UV> | Network switch; extends for more computation hatches |

## Perfect Overclock cubes

The 17 cubes share one set of rules: from <HV>HV</HV>, one 2A Energy Hatch and no other bonuses. They are listed on [Perfect Overclock Multiblocks](Perfect-Overclock-Multiblocks.md).

## Large Parallel Multiblocks

All of these are available from <IV>IV</IV> (the Large Packaging Machine from <EV>EV</EV>), have subtick parallels and accept a Parallel Hatch. They accept up to two Energy Hatches, except the Large Assembling Factory and Large Circuit Assembling Facility, which accept one.

| Machine | Runs | Upgrade to |
|---|---|---|
| [Large Maceration Tower](IV-Large-Parallel/Large-Maceration-Tower.md) | Macerator, Pulverizer | [MAA] |
| [Large Chemical Bath](IV-Large-Parallel/Large-Chemical-Bath.md) | Ore Washer, Chemical Bath | [MIX] |
| [Large Centrifugal Unit](IV-Large-Parallel/Large-Centrifugal-Unit.md) | Centrifuge, Thermal Centrifuge | [SPIN] |
| [Large Mixing Vessel](IV-Large-Parallel/Large-Mixing-Vessel.md) | Mixer | [MIX] |
| [Large Electrolysis Chamber](IV-Large-Parallel/Large-Electrolysis-Chamber.md) | Electrolyzer | [EMR] |
| [Large Electromagnet](IV-Large-Parallel/Large-Electromagnet.md) | Electromagnetic Separator, Polarizer | [EMR] |
| [Large Packaging Machine](IV-Large-Parallel/Large-Packaging-Machine.md) | Packer | [GCC] |
| [Large Assembling Factory](IV-Large-Parallel/Large-Assembling-Factory.md) | Assembler | [BUILD] |
| [Large Circuit Assembling Facility](IV-Large-Parallel/Large-Circuit-Assembling-Facility.md) | Circuit Assembler | [BUILD] |
| [Large Arc Smelter](IV-Large-Parallel/Large-Arc-Smelter.md) | Arc Furnace | [MAA] |
| [Large Engraving Laser](IV-Large-Parallel/Large-Engraving-Laser.md) | Laser Engraver | [AEM] |
| [Large Sifting Funnel](IV-Large-Parallel/Large-Sifting-Funnel.md) | Sifter | [SPIN] |
| [Large Crystallization Chamber](IV-Large-Parallel/Large-Crystallization-Chamber.md) | Autoclave | [MIX] |
| [Large Material Press](IV-Large-Parallel/Large-Material-Press.md) | Bender, Compressor, Forge Hammer, Forming Press | [GCC] |
| [Large Brewing Vat](IV-Large-Parallel/Large-Brewing-Vat.md) | Brewery, Fermenter, Fluid Heater | [YEAST] |
| [Large Cutting Saw](IV-Large-Parallel/Large-Cutting-Saw.md) | Cutter, Lathe | [SPLIT] |
| [Large Fractionating Distillery](IV-Large-Parallel/Large-Fractionating-Distillery.md) | Distillation Tower, Distillery | [YEAST] |
| [Large Extraction Machine](IV-Large-Parallel/Large-Extraction-Machine.md) | Extractor, Canner | [ATPC] |
| [Large Extrusion Machine](IV-Large-Parallel/Large-Extrusion-Machine.md) | Extruder | [SPLIT] |
| [Large Solidification Array](IV-Large-Parallel/Large-Solidification-Array.md) | Fluid Solidifier | [ATPC] |
| [Large Wire Factory](IV-Large-Parallel/Large-Wire-Factory.md) | Wiremill | [SPLIT] |

## Threaded Multiblocks

The final upgrade for most machines, available from <UIV>UIV</UIV>. They have subtick parallels, Threading and Bulking, and accept a Parallel Hatch and up to two Energy Hatches. [BUILD] only accepts one Energy Hatch, and [MtCSF] has no Bulking or Parallel Hatch.

| Machine | Runs |
|---|---|
| [Material Annihilation Array](UIV-Threaded/Material-Annihilation-Array.md) (MAA) | Ore Processing, Arc Furnace, Macerator, Pulverizer |
| [Superior Particulate Isolation Nexus](UIV-Threaded/Superior-Particulate-Isolation-Nexus.md) (SPIN) | Sifter, Centrifuge, Thermal Centrifuge |
| [Molecular Inducing Xanadu](UIV-Threaded/Molecular-Inducing-Xanadu.md) (MIX) | Autoclave, Mixer, Ore Washer, Chemical Bath |
| [Electromagnetic Material Ripper](UIV-Threaded/Electromagnetic-Material-Ripper.md) (EMR) | Polarizer, Electromagnetic Separator, Electrolyzer |
| [Gravitational Compression Chamber](UIV-Threaded/Gravitational-Compression-Chamber.md) (GCC) | Bender, Compressor, Forge Hammer, Forming Press, Packer |
| [Byteforce Unified Incomparable Logistics Depot](UIV-Threaded/Byteforce-Unified-Incomparable-Logistics-Depot.md) (BUILD) | Assembler, Circuit Assembler, ME Assembler |
| [Ascendant Engraving Matrix](UIV-Threaded/Ascendant-Engraving-Matrix.md) (AEM) | Laser Engraver, Runic Circuitry Assembly Station, Runic Inscriber |
| [Yielding Excression Advanced Seperation Transformator](UIV-Threaded/Yielding-Excression-Advanced-Seperation-Transformator.md) (YEAST) | Distillation Tower, Distillery, Brewery, Fermenter, Fluid Heater |
| [Subatomic Particle Lattice Isolation Terminal](UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md) (SPLIT) | Cutter, Lathe, Wiremill, Extruder |
| [Aqueous Transformation Processing Center](UIV-Threaded/Aqueous-Transformation-Processing-Center.md) (ATPC) | Extractor, Canner, Fluid Solidifier |
| [Fermenting Arboreal Rejuvenation Monstrosity](UIV-Threaded/Fermenting-Arboreal-Rejuvenation-Monstrosity.md) (FARM) | Hydroponic Garden, Industrial Fishery, Tree Greenhouse, Composting Factory |
| [Multi-threaded Component Synthesis Forge](UIV-Threaded/Multi-threaded-Component-Synthesis-Forge.md) (MtCSF) | Component Synthesis, Component Part Synthesis |

<!-- Short names: hover shows the full name. -->

[MAA]: UIV-Threaded/Material-Annihilation-Array.md "Material Annihilation Array"
[SPIN]: UIV-Threaded/Superior-Particulate-Isolation-Nexus.md "Superior Particulate Isolation Nexus"
[MIX]: UIV-Threaded/Molecular-Inducing-Xanadu.md "Molecular Inducing Xanadu"
[EMR]: UIV-Threaded/Electromagnetic-Material-Ripper.md "Electromagnetic Material Ripper"
[GCC]: UIV-Threaded/Gravitational-Compression-Chamber.md "Gravitational Compression Chamber"
[BUILD]: UIV-Threaded/Byteforce-Unified-Incomparable-Logistics-Depot.md "Byteforce Unified Incomparable Logistics Depot"
[AEM]: UIV-Threaded/Ascendant-Engraving-Matrix.md "Ascendant Engraving Matrix"
[YEAST]: UIV-Threaded/Yielding-Excression-Advanced-Seperation-Transformator.md "Yielding Excression Advanced Seperation Transformator"
[SPLIT]: UIV-Threaded/Subatomic-Particle-Lattice-Isolation-Terminal.md "Subatomic Particle Lattice Isolation Terminal"
[ATPC]: UIV-Threaded/Aqueous-Transformation-Processing-Center.md "Aqueous Transformation Processing Center"
[MtCSF]: UIV-Threaded/Multi-threaded-Component-Synthesis-Forge.md "Multi-threaded Component Synthesis Forge"
