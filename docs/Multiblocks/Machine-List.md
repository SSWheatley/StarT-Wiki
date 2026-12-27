---
title: Multiblock Machine List
author: SSWheatley
---

# Multiblock Machine List

Multiblocks grouped by what they run, with the bonuses they can use and what to upgrade to. Some machines from the pack's core mod, such as the Hellforge and gCrop machines, are not listed yet.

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
| Primitive Ore Factory (POF) | <ULV>ULV</ULV> | - | - | - | - | - | - | - | Electric Ore Factory |
| Steam Ore Factory (SOF) | Steam | - | - | - | - | - | - | - | Electric Ore Factory |
| Electric Ore Factory (EOF) | <LV>LV</LV> | - | - | - | - | - | - | 2 | Ore Processing Factory |
| Ore Processing Factory (OPF) | <HV>HV</HV> | - | ✓ | - | - | - | - | 1 | Ore Processing Plant |
| Ore Processing Plant (OPP) | <IV>IV</IV> | - | - | - | - | - | ✓ | 2 | Bulk Ore Processing Array |
| Bulk Ore Processing Array (BOPA) | <UHV>UHV</UHV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | Material Annihilation Array |
| Material Annihilation Array (MAA) | <UIV>UIV</UIV> | ✓ | - | - | ✓ | ✓ | ✓ | 2 | - |

## Electric Blast Furnace

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Electric Blast Furnace (EBF) | <LV>LV</LV> | ✓ | - | - | - | - | - | 2 | Hardened Industrial Furnace |
| Hardened Industrial Furnace (HIF) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Rotary Hearth Furnace |
| Rotary Hearth Furnace | <UHV>UHV</UHV> | ✓ | - | - | - | - | ✓ | 2 | Catalytic Hellfire Energized Furnace |
| Catalytic Hellfire Energized Furnace (CHEF) | <UXV>UXV</UXV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Alloy Blast Smelter

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Alloy Blast Smelter (ABS) | <IV>IV</IV> | ✓ | - | - | - | - | - | 2 | Chambered Alloy Transmuter |
| Chambered Alloy Transmuter (CAT) | <ZPM>ZPM</ZPM> | ✓ | ✓ | - | - | - | - | 1 | Hellfire Alloy Materializer |
| Hellfire Alloy Materializer (HAM) | <UEV>UEV</UEV> | ✓ | - | - | - | - | ✓ | 2 | Limitless Overactive Alloy Fuser |
| Limitless Overactive Alloy Fuser (LOAF) | <UIV>UIV</UIV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Vacuum Freezer

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Vacuum Freezer | <EV>EV</EV> | ✓ | - | - | - | - | - | 2 | Arctic Chilling Unit |
| Arctic Chilling Unit (ACU) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | Bulk Blast Chiller |
| Bulk Blast Chiller | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | Cryostate Quantum Chiller |
| Cryostate Quantum Chiller (CQC) | <UEV>UEV</UEV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |

## Chemistry

The ECR, ICR, Chemical Plant and Atomic Materialization Plant use the **chemical overclock**, where better heating coils make recipes faster and cheaper:

- **Speed:** 75% with Cupronickel coils, then +25% for each coil tier above it.
- **Energy:** 100% with Cupronickel coils, then -5% for each coil tier above it.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Large Chemical Reactor (LCR) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Extreme Chemical Reactor |
| Extreme Chemical Reactor (ECR) | <IV>IV</IV> (needs Naquadah) | ? | - | - | - | - | ✓ | ? | Incomprehensible Chemical Reactor |
| Incomprehensible Chemical Reactor (ICR) | <UIV>UIV</UIV> | ? | ✓ | - | ✓ | - | ✓ | 2 | - |
| Chemical Plant (CmP) | <UHV>UHV</UHV> | ? | - | - | - | - | ✓ | 2 | Atomic Materialization Plant |
| Atomic Materialization Plant (AMP) | <UXV>UXV</UXV> | ? | ✓ | - | ✓ | - | ✓ | 2 | - |
| Vacuum Chemical Reaction Chamber (VCRC) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | Dual-Chambered Vacuum Complex |
| Dual-Chambered Vacuum Complex (DcVC) | <UHV>UHV</UHV> | - | ✓ | - | - | - | - | 2 | Auroric Vacuum Isolation Reactor |
| Auroric Vacuum Isolation Reactor (AVIR) | <UIV>UIV</UIV> | - | - | - | - | - | ✓ | 2 | - |
| Advanced Synthesis Plant (ASP) | <UHV>UHV</UHV> | ✓ | - | - | - | - | ✓ | 2 | True Synthesis Array |
| True Synthesis Array (TSA) | <UXV>UXV</UXV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |

## Heat Chambers

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Heat Chamber (HC) | <ZPM>ZPM</ZPM> | ✓ | - | - | - | - | ✓ | 2 | Super-Compact Heat Chamber |
| Super-Compact Heat Chamber (SCHC) | <UHV>UHV</UHV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |
| Super Pressure Heat Chamber (SPHC) | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | Omega Pressure Heat Chamber |
| Omega Pressure Heat Chamber (OPHC) | <UEV>UEV</UEV> | ✓ | ✓ | - | - | - | ✓ | 2 | - |

## Smelting and implosion

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Limitless Smelter (LSm) | <LuV>LuV</LuV> | - | - | ✓ | - | - | ✓ | 2 | - |
| High Intensity Imploder (HII) | <LuV>LuV</LuV> | - | - | ✓ | - | - | - | 1 | - |

## Barrels and gas

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Industrial Barrel (IB) | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Industrial Accumulation Vessel |
| Industrial Accumulation Vessel (IAV) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | ✓ | 1 | Ultra Barrel |
| Ultra Barrel (UB) | <UHV>UHV</UHV> | ✓ | ✓ | - | ✓ | - | ✓ | 2 | - |
| Compression Gas Siphon (CGS) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | Exotic Gas Siphon |
| Exotic Gas Siphon (EGS) | <UEV>UEV</UEV> | ✓ | - | - | - | - | ✓ | 2 | - |

## Basic multiblocks

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Pyrolyse Oven | <MV>MV</MV> | ✓ | - | - | - | - | - | 2 | Thermal Decomposition Array |
| Cracker | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | Fractional Disruption Furnace |
| Multi Smelter | <HV>HV</HV> | - | - | ✓ | - | - | - | 2 | Limitless Smelter |
| Implosion Compressor | <HV>HV</HV> | ✓ | - | - | - | - | - | 2 | High Intensity Imploder |
| Distillation Tower | <EV>EV</EV> | ✓ | - | - | - | - | - | 2 | Large Fractionating Distillery |
| Assembly Line | <IV>IV</IV> | - | - | - | - | - | - | 2 | Compact Assembly Line |

## Other boosted machines

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Industrial Extraction Chamber (IEC) | <HV>HV</HV> | ✓ | ✓ | - | - | - | - | 1 | Large Extraction Machine |
| Large Cutter (LCt) | <EV>EV</EV> | - | ✓ | - | - | - | - | 1 | Large Cutting Saw |
| Distillery Column (DC) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Large Fractionating Distillery |
| Industrial Brewing Station (IBS) | <IV>IV</IV> | ✓ | ✓ | - | - | - | - | 1 | Large Brewing Vat |
| Thermal Decomposition Array (TDA) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | - |
| Fractional Disruption Furnace (SDF) | <LuV>LuV</LuV> | ✓ | ✓ | - | - | - | - | 1 | - |

## Resource production

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Rock Filtrator (RF) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Rock Sifter |
| Rock Sifter (RSf) | <LuV>LuV</LuV> | - | - | - | - | - | ✓ | 2 | - |
| Mechanical Sieve (MSv) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Large Sieve |
| Large Sieve (LSv) | <IV>IV</IV> | - | - | - | - | - | ✓ | 2 | - |
| Void Extractor (VET) | <LV>LV</LV> | - | - | - | - | - | - | 1 | Void Excavator |
| Void Excavator (VEC) | <LuV>LuV</LuV> | - | - | - | - | - | ✓ | 2 | - |
| Dimensional Destabiliser (DD) | <LuV>LuV</LuV> | - | ✓ | - | - | - | - | 2 | - |
| Molten Destabiliser (MD) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| Exotic Tectonic Formation Apparatus (ETFA) | <UV>UV</UV> | ✓ | - | - | - | - | ✓ | 2 | - |
| Bacteria Synthesizer (BS) | <UHV>UHV</UHV> | - | - | - | - | - | ✓ | 2 | - |
| Folding Akreyrium Stabiliser (FAS) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | Abyssal Akreyriadix Stabiliser |
| Abyssal Akreyriadix Stabiliser (AAS) | <UIV>UIV</UIV> | - | - | - | - | - | ✓ | 2 | - |
| Advanced Fluid Drilling Rig | <MV>MV</MV> | - | - | - | - | - | - | 2 | Advanced Fluid Drilling Rig II |
| Advanced Fluid Drilling Rig II | <HV>HV</HV> | - | - | - | - | - | - | 2 | Advanced Fluid Drilling Rig III |
| Advanced Fluid Drilling Rig III | <EV>EV</EV> | - | - | - | - | - | - | 2 | Elite Fluid Drilling Rig III |
| Elite Fluid Drilling Rig III | <UV>UV</UV> | - | - | - | - | - | - | 2 | - |

## Farming

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Greenhouse | <MV>MV</MV> | - | - | - | - | - | - | 2 | Tree Synthesizer (trees only) |
| Tree Synthesizer (TS) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| Hydroponic Garden (HG) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| Industrial Fishery (IF) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |
| Composting Factory (CF) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Fermenting Arboreal Rejuvenation Monstrosity |

## Primitive and steam machines

| Machine | Get at | Runs | Upgrade to |
|---|---|---|---|
| Kiln | <ULV>ULV</ULV> | Kiln | Steam Kiln |
| Steam Kiln | Steam | Kiln | - |
| Solid Blast Furnace (SBF) | Steam | Steel making | - |
| High Pressure Steam Hammer (HPSH) | Steam | Forge Hammer | Large Material Press |
| Large Barrel (LBl) | <ULV>ULV</ULV> | Barrel transformations | Industrial Barrel |
| Large Stone Barrel (LSBl) | <ULV>ULV</ULV> | Stone barrel transformations | Industrial Barrel |
| Large Farm (LF) | <ULV>ULV</ULV> | Crop farming | Greenhouse |

## Assembly and components

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Large ME Assembler (LMEA) | <IV>IV</IV> | ✓ | - | - | - | - | ✓ | 2 | Byteforce Unified Incomparable Logistics Depot |
| Compact Assembly Line (CAL) | <UHV>UHV</UHV> | ✓ | ✓ | - | - | - | - | 1 | - |
| Component Part Assembly (CPA) | <ZPM>ZPM</ZPM> | ✓ | - | - | - | - | - | 2 | Component Part Hub |
| Component Part Hub (CPH) | <UIV>UIV</UIV> | ✓ | ✓ | - | - | - | - | 1 | - |
| Component Nexus (CN) | <UEV>UEV</UEV> | ✓ | ✓ | - | - | - | - | 1 | - |
| Runic Circuitry Assembly Station (RCAS) | <ZPM>ZPM</ZPM> | - | - | - | - | - | ✓ | 2 | Ascendant Engraving Matrix |
| Draconic Circuit Assembler (DCA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | ✓ | 2 | - |

## Other late game processing

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Manifold Centrifuge (MC) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| Injection Mixer (IM) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| Cyclonic Sifter (CSf) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| Titan Forge (TF) | <UV>UV</UV> | - | - | - | - | - | ✓ | 2 | - |
| Draconic Infusion Array (DIA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | Primordial Infusion Array |
| Primordial Infusion Array (PIA) | <UXV>UXV</UXV> | ✓ | ✓ | - | - | - | - | 1 | - |

## Stargate and special machines

The Stargate Component Assembly, Runic Inscriber and Catto Shrine use perfect overclocks.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Catto Shrine | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| Dimensional Finder (DF) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| Large Rotor Machine (LRM) | <ZPM>ZPM</ZPM> | - | - | - | - | - | ✓ | 2 | - |
| Stargate Component Assembly (SCA) | <ZPM>ZPM</ZPM> | - | - | - | - | - | - | 2 | - |
| Runic Inscriber and Manifold Manipulator (RIMM) | <UHV>UHV</UHV> | - | - | - | - | - | - | 2 | Ascendant Engraving Matrix |

## Riftic machines

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Riftion Accelerator (RA) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| Riftion Injector (RI) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| Riftion Slammer (RSl) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |
| Kaleidoscopic Fractalizer (KF) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | 2 | - |

## Komaru modules

These do not take their own Energy Hatch.

| Machine | Get at | Subtick | Boosting | Coil parallels | Bulking | Threading | Parallel Hatch | Energy Hatches | Upgrade to |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Magmatic Drilling Unit (MDU) | <UXV>UXV</UXV> | ✓ | - | - | - | - | ✓ | - | - |
| Voidic Refinement Unit (VRU) | <UXV>UXV</UXV> | ✓ | - | - | - | - | ✓ | - | - |
| Rimula Extraction Unit (RmEU) | <UIV>UIV</UIV> | ✓ | - | - | - | - | ✓ | - | - |
| Riftic Infusion Assemblying Unit (RIA) | <UXV>UXV</UXV> | ✓ | - | - | - | - | - | - | - |
| Riftic Enhancing Unit (RfEU) | <UIV>UIV</UIV> | ✓ | - | - | - | - | - | - | - |

## Power and utility

| Machine | Get at | Notes |
|---|---|---|
| Compound Generator | <LV>LV</LV> to <HV>HV</HV> | Combustion, gas and steam turbine fuels; up to 8 slices |
| Nuclear Reactor (NR) | <IV>IV</IV> | Nuclear fission; accepts a Parallel Hatch |
| Supreme Plasma Turbine (SPT) | <UHV>UHV</UHV> | Boosted plasma turbine, up to 6x parallels |
| Nyinsane Plasma Turbine (NPT) | <UIV>UIV</UIV> | Boosted plasma turbine, up to 12x parallels |
| Network Hub (NH) | <UV>UV</UV> | Network switch; extends for more computation hatches |

## Perfect Overclock cubes

The 17 cubes share one set of rules: from <HV>HV</HV>, one 2A Energy Hatch and no other bonuses. They are listed on [Perfect Overclock Multiblocks](Perfect-Overclock-Multiblocks.md).

## Large Parallel Multiblocks

All of these are available from <IV>IV</IV> (the Large Packaging Machine from <EV>EV</EV>), have subtick parallels and accept a Parallel Hatch. They accept up to two Energy Hatches, except the Large Assembling Factory and Large Circuit Assembling Facility, which accept one.

| Machine | Runs | Upgrade to |
|---|---|---|
| Large Maceration Tower | Macerator, Pulverizer | [MAA] |
| Large Chemical Bath | Ore Washer, Chemical Bath | [MIX] |
| Large Centrifugal Unit | Centrifuge, Thermal Centrifuge | [SPIN] |
| Large Mixing Vessel | Mixer | [MIX] |
| Large Electrolysis Chamber | Electrolyzer | [EMR] |
| Large Electromagnet | Electromagnetic Separator, Polarizer | [EMR] |
| Large Packaging Machine | Packer | [GCC] |
| Large Assembling Factory | Assembler | [BUILD] |
| Large Circuit Assembling Facility | Circuit Assembler | [BUILD] |
| Large Arc Smelter | Arc Furnace | [MAA] |
| Large Engraving Laser | Laser Engraver | [AEM] |
| Large Sifting Funnel | Sifter | [SPIN] |
| Large Crystallization Chamber | Autoclave | [MIX] |
| Large Material Press | Bender, Compressor, Forge Hammer, Forming Press | [GCC] |
| Large Brewing Vat | Brewery, Fermenter, Fluid Heater | [YEAST] |
| Large Cutting Saw | Cutter, Lathe | [SPLIT] |
| Large Fractionating Distillery | Distillation Tower, Distillery | [YEAST] |
| Large Extraction Machine | Extractor, Canner | [ATPC] |
| Large Extrusion Machine | Extruder | [SPLIT] |
| Large Solidification Array | Fluid Solidifier | [ATPC] |
| Large Wire Factory | Wiremill | [SPLIT] |

## Threaded Multiblocks

The final upgrade for most machines, available from <UIV>UIV</UIV>. They have subtick parallels, Threading and Bulking, and accept a Parallel Hatch and up to two Energy Hatches. [BUILD] only accepts one Energy Hatch, and [MtCSF] has no Bulking or Parallel Hatch.

| Machine | Runs |
|---|---|
| Material Annihilation Array (MAA) | Ore Processing, Arc Furnace, Macerator, Pulverizer |
| Superior Particulate Isolation Nexus (SPIN) | Sifter, Centrifuge, Thermal Centrifuge |
| Molecular Inducing Xanadu (MIX) | Autoclave, Mixer, Ore Washer, Chemical Bath |
| Electromagnetic Material Ripper (EMR) | Polarizer, Electromagnetic Separator, Electrolyzer |
| Gravitational Compression Chamber (GCC) | Bender, Compressor, Forge Hammer, Forming Press, Packer |
| Byteforce Unified Incomparable Logistics Depot (BUILD) | Assembler, Circuit Assembler, ME Assembler |
| Ascendant Engraving Matrix (AEM) | Laser Engraver, Runic Circuitry Assembly Station, Runic Inscriber |
| Yielding Excression Advanced Seperation Transformator (YEAST) | Distillation Tower, Distillery, Brewery, Fermenter, Fluid Heater |
| Subatomic Particle Lattice Isolation Terminal (SPLIT) | Cutter, Lathe, Wiremill, Extruder |
| Aqueous Transformation Processing Center (ATPC) | Extractor, Canner, Fluid Solidifier |
| Fermenting Arboreal Rejuvenation Monstrosity (FARM) | Hydroponic Garden, Industrial Fishery, Tree Greenhouse, Composting Factory |
| Multi-threaded Component Synthesis Forge (MtCSF) | Component Synthesis, Component Part Synthesis |

<!-- Short names: hover shows the full name. When a machine gets its own page, change its link here. -->

[MAA]: #threaded-multiblocks "Material Annihilation Array"
[SPIN]: #threaded-multiblocks "Superior Particulate Isolation Nexus"
[MIX]: #threaded-multiblocks "Molecular Inducing Xanadu"
[EMR]: #threaded-multiblocks "Electromagnetic Material Ripper"
[GCC]: #threaded-multiblocks "Gravitational Compression Chamber"
[BUILD]: #threaded-multiblocks "Byteforce Unified Incomparable Logistics Depot"
[AEM]: #threaded-multiblocks "Ascendant Engraving Matrix"
[YEAST]: #threaded-multiblocks "Yielding Excression Advanced Seperation Transformator"
[SPLIT]: #threaded-multiblocks "Subatomic Particle Lattice Isolation Terminal"
[ATPC]: #threaded-multiblocks "Aqueous Transformation Processing Center"
[MtCSF]: #threaded-multiblocks "Multi-threaded Component Synthesis Forge"
