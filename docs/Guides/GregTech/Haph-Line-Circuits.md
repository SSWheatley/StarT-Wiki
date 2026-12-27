---
title: Circuits for Haph Lines
description: How to build a Haph line with stocking buses and toggle buses, and every programmed circuit number its machines need.
---

# Circuits for Haph Lines

A Haph line is an infinite parallelizing system built from AE2 and GregTech machines. One AE2 network feeds many machines at once and switches between circuits, molds and other non-consumed items by itself.

!!! info "Original guide by Haph"
    The design, guide and screenshots are by Haph. This page is an edited version for the wiki.

    **[Read the original guide on the Star Technology Discord](https://discord.com/channels/1177211394039484477/1440874995327959040/1440877256947007679)** (you need to be a member of the server)

This page has two parts:

- [Building the line](#building-the-line): Haph's guide, step by step.
- [Circuit quick reference](#circuit-quick-reference): every circuit number each single-block machine uses, so you know which slices to build.

!!! note "Checked against Theta 2 Hotfix 4"
    Numbers can change between versions. If a recipe does not run, check its circuit in EMI.

## How it works

ME Stocking Input Buses and Hatches become available around IV. With **Auto-Pull** on, they read what is in the attached AE2 network or subnetwork and match recipes against it directly. Items only leave the network when a recipe runs.

This means many machines can share one small network. The line is split into **slices**, one for each non-consumed item, and only one slice is connected to the machines at a time.

```mermaid
flowchart LR
    A[Pattern Provider] --> B[Storage slice]
    B --> C[Slice output]
    C --> D[Toggle bus chain]
    D --> E[Stocking buses and hatches]
    E --> F[Machines]
    F --> G[ME Output Buses and Hatches]
```

| Term | Meaning |
| --- | --- |
| Slice | One pattern provider, its storage and its output, for one non-consumed item |
| Non-consumed item | An item the recipe needs but does not use up, such as a circuit or an extruder mold |
| [0], [1], [2] | A programmed circuit set to that number |

## Building the line

### 1. Pattern providers

![Four pattern providers in a row, labelled Bender 1, 2, 9 and 10](Haph_img/1-pattern-providers.webp){ width="650" loading=lazy }

Each pattern provider holds the patterns for one group of recipes that share the same non-consumed items. It inserts into the slice for that group.

- **Bender:** one slice each for [1], [2], [9] and [10], as in the picture.
- **Extruder:** one slice each for the gear, small gear and bolt extruder molds.

### 2. Storage slices

**Parts:** Interfaces, cables in alternating colors, Quartz Fiber, drives, and terminals if the slice has non-consumed items.

1. Put an Interface on each pattern provider.

    ![An interface on the back of each pattern provider](Haph_img/2-interfaces.webp){ width="650" loading=lazy }

2. Run a cable up from each Interface. Alternate the colors so neighboring slices do not connect.

    ![Cables in alternating colors, one per slice](Haph_img/2-cables.webp){ width="650" loading=lazy }

3. Link the slices with Quartz Fiber. It shares power without joining the networks.

    ![Quartz fiber between the slices](Haph_img/2-quartz-fiber.webp){ width="650" loading=lazy }

4. Add a drive to each slice.

    ![One drive for each slice](Haph_img/2-drives.webp){ width="650" loading=lazy }

5. If a slice has non-consumed items, add a terminal to it.

    ![One terminal for each slice](Haph_img/2-terminals.webp){ width="650" loading=lazy }

6. Put the non-consumed items in by hand through that terminal. They should end up in that slice's drive.

    ![Terminal of the first slice holding one circuit set to 1](Haph_img/2-terminal-gui.webp){ width="400" loading=lazy }

    ![The same circuit stored in the cell in that slice's drive](Haph_img/2-drive-gui.webp){ width="500" loading=lazy }

The non-consumed items stay in the drive permanently. Leave them out of the patterns.

!!! warning "A freshly crafted circuit is not [0]"
    Circuit [0] looks the same as a circuit straight from crafting, but it is a different item. Open the circuit's GUI and set it to 0, as you would for any other number.

### 3. Slice outputs

**Parts:** Level Emitters, Interfaces, Storage Buses, cables in alternating colors.

1. Add a Level Emitter to the top of each slice.

    ![A level emitter at the top of each slice](Haph_img/3-level-emitters.webp){ width="650" loading=lazy }

2. Add an Interface to each slice, below the Level Emitter.

    ![An interface on each slice](Haph_img/3-interfaces.webp){ width="650" loading=lazy }

3. Put a Storage Bus against each Interface.

    ![A storage bus facing each interface](Haph_img/3-storage-buses.webp){ width="650" loading=lazy }

4. Put a cable on each Storage Bus. Alternate the colors again, so the outputs stay separate.

    ![Output cables in alternating colors](Haph_img/3-output-cables.webp){ width="650" loading=lazy }

5. Set each Storage Bus to **extract only**. This avoids slow network reboots and stops items being pushed back into the slice.

    ![Storage bus settings, with the setting buttons on the left](Haph_img/3-storage-bus-gui.webp){ width="400" loading=lazy }

6. Set each Level Emitter to **one more than the amount of non-consumed ingredients** in the slice. This slice holds one circuit, so it is set to 2.

    ![Level emitter set to 2](Haph_img/3-level-emitter-gui.webp){ width="500" loading=lazy }

The Level Emitter turns the slice's output on when there is something to craft.

| Non-consumed ingredients in the slice | Level Emitter |
| --- | --- |
| None | 1 |
| 1 item | 2 |
| 1 bucket of fluid | 1001 |

Fluids are counted in millibuckets, so one bucket counts as 1000.

### 4. Toggle bus chain

**Parts:** ME cable, Toggle Buses, Inverted Toggle Buses.

The chain repeats one Toggle Bus and one Inverted Toggle Bus per slice. It makes sure only one slice is selected at a time.

1. Run a line of cable along the slices, next to the Level Emitters.

    ![Cable running along the top of the slices](Haph_img/4-cable.webp){ width="650" loading=lazy }

2. Put Inverted Toggle Buses **between** the slices.

    ![Inverted toggle buses between the slices](Haph_img/4-inverted-toggle-buses.webp){ width="650" loading=lazy }

3. Put a normal Toggle Bus **down to each slice's output**.

    ![A toggle bus going down to each slice output](Haph_img/4-toggle-buses.webp){ width="650" loading=lazy }

When a slice's Level Emitter is on:

- its **Toggle Bus** connects that slice's Storage Bus to the output
- its **Inverted Toggle Bus** disconnects every slice after it

The chain behaves like a long if/elif statement:

```text
if (first level emitter):
    first storage bus
elif (second level emitter):
    second storage bus
elif (third level emitter):
    third storage bus
...
```

!!! warning "The chain only works in one direction"
    Connect your output to the end that has two toggle buses facing away from it and none facing towards it.

### 5. Crossing networks

Connect the root of the toggle bus chain to your machines with one of these:

=== "ME P2P Tunnel"

    For long distances.

    ![The chain connected to an ME P2P tunnel](Haph_img/5-p2p.webp){ width="650" loading=lazy }

=== "Wireless Connector"

    For long distances.

    ![The chain connected to a wireless connector](Haph_img/5-wireless-connector.webp){ width="650" loading=lazy }

=== "Cable"

    The simplest option.

    ![The chain connected to a plain cable](Haph_img/5-cable.webp){ width="650" loading=lazy }

Whichever you pick, power the output with a Quartz Fiber. Place it on the **output side** of the chain, or a toggle bus may disconnect it.

### 6. Connecting to machines

![A cable going into a stocking bus shared by two machines](Haph_img/6-stocking-bus.webp){ width="650" loading=lazy }

1. Give each machine one ME Stocking Input Bus, one ME Stocking Input Hatch, or both if its recipes use items and fluids. Machines can share them through walls.
2. Turn on **Auto-Pull** in each one.
3. Check that the network status says **Online**.

    ![Stocking bus showing Online, with the Auto-Pull button at the bottom left](Haph_img/6-auto-pull.webp){ width="650" loading=lazy }

Each stocking bus handles up to 16 item types, and each stocking hatch up to 16 fluid types. With Auto-Pull on, they take the 16 with the largest amounts.

If you need more types than that, use more than one bus or hatch per machine. This can happen on machines with many ingredients and no blocking, such as the Circuit Assembler.

!!! warning "Wallsharing more than one bus or hatch"
    If a machine has two or more stocking buses, every machine sharing one of them must share all of them. The same goes for two or more stocking hatches. One bus and one hatch do not need to be shared by the same machines.

![Four stocking buses on a pair of machines](Haph_img/6-multiple-buses.webp){ width="650" loading=lazy }

### 7. Handling outputs

![The underside of the machines, with the output bus connected to the main network](Haph_img/7-outputs.webp){ width="650" loading=lazy }

Use ME Output Buses and ME Output Hatches. They can be wallshared with almost no risk of losing items, because their internal storage is very large and holds many types.

### 8. Pattern programming

1. Encode the recipe **without** its non-consumed ingredients. In EMI these are marked **NC**.

    ![Bender recipe with the circuit marked NC](Haph_img/8-recipe.webp){ width="400" loading=lazy }

    ![The same recipe as a pattern, without the circuit](Haph_img/8-pattern.webp){ width="500" loading=lazy }

2. Put the pattern in the pattern provider for the slice that holds those ingredients.

Recipes with no non-consumed ingredients can go in some slices, but not always any slice. Haph puts them in [0], and knows of no conflicts there.

### 9. Blocking modes

The pattern provider has two blocking buttons:

- The first turns blocking on or off. It is off by default, and shown here turned on.

    ![The blocking mode button, second from the top](Haph_img/9-blocking-mode.webp){ width="650" loading=lazy }

- The second, added by Expanded AE, picks the type: **default**, **block from anything**, or **allow same pattern to be pushed**.

    ![The blocking type button, at the bottom](Haph_img/9-blocking-type.webp){ width="650" loading=lazy }

Which one to use depends on **recipe conflicts**. A conflict is when the ingredients of two recipes together also make a third recipe. The machine may then craft the third one instead.

| Slice | Blocking |
| --- | --- |
| No recipe conflicts | Off |
| Has conflicts, and its non-consumed items are only circuits | On, **allow same pattern to be pushed** |
| Has conflicts, and holds other non-consumed items | On, **default** |

**Allow same pattern to be pushed** is the fastest type of blocking, and almost always better than **block from anything**. To use it with non-consumed items that are not circuits, move those items to separate storage on the slice's output, such as this chest with its own Storage Bus:

![A chest on its own storage bus, connected to one slice's output cable](Haph_img/9-separate-storage.webp){ width="650" loading=lazy }

Slices that usually have no conflicts:

- **One consumed ingredient per recipe:** Wiremill, Bender, Lathe, Extruder, Fluid Solidifier.
- **Well-behaved Assembler slices:** [4], [5], [6] and [8].
- **Slices you limit on purpose:** for example, an Assembler [0] slice with only cable recipes that all use the same rubber.

### 10. Passive recipes

The same design can also prioritize passive recipes on the same machines. Haph suggests these targets:

- Fusion
- Extractor
- Rotary Hearth Furnace
- Mixing and Large Chemical Reactor
- Ore processing machines

Haph's [Discord post](https://discord.com/channels/1177211394039484477/1440874995327959040/1440877256947007679) has a world download with examples.

## Circuit quick reference

Build one slice for each circuit you want the line to cover.

| Machine | Circuits used |
| --- | --- |
| [Assembler](#assembler) | 1 to 16, 24 |
| [Distillery](#distillery) | 1 to 11 |
| [Chemical Reactor](#chemical-reactor) | 0, 1, 2, 3, 4, 5 |
| [Mixer](#mixer) | 1, 2, 3, 4 |
| [Bender](#bender) | 1, 2, 4, 9, 10, 12 |
| [Packer](#packer) | 1, 2, 3, 4, 8, 9, 16 |
| [Wiremill](#wiremill) | 1, 2, 3, 4, 8, 16 |
| [Ore Washer](#ore-washer) | 1, 2 |
| [Pulverizer](#pulverizer) | 0, 1 |
| [Fluid Heater](#fluid-heater) | 1, 6 |
| [Gas Collector](#gas-collector) | 1, 2, 3 |
| [Air Scrubber](#air-scrubber) | 1 |

Circuit 0 is a real setting. It is not the same as having no circuit.

Some recipes in these machines need no circuit at all. See [pattern programming](#8-pattern-programming) for where to put them.

## Assembler

| Circuit | Category | What it makes |
| --- | --- | --- |
| 1 | Input hatches and buses | Input Buses, Input Hatches, Dual Input Hatches, Dual ME Input Hatch |
| | Components | Conveyor Modules (ULV to IV), Emitters (LV to IV), Fluid Regulators, Voltage Coils, Vacuum Tubes, Phenolic Circuit Boards |
| | Storage and logistics | Metal Crates, Long Distance Pipeline Endpoints |
| | AE2 | Extended AE upgrades (Pattern Provider, Interface, IO Bus, Drive, Pattern Terminal), MEGA Fluid Cell Housing, Bulk Item Cell |
| | Vanilla | Rails, Powered Rails, Chains, Dispensers, Note Blocks, Compasses, Paintings |
| 2 | Output hatches and buses | Output Buses, Output Hatches, Dual Output Hatches, Dual ME Output Hatch |
| | Multiblock controllers | Large Miners, Fluid Drilling Rigs |
| | Storage and logistics | Drums, Wooden Barrel (GregTech), Long Distance Pipes, Large Wooden Pipes |
| | Power | Modular Conduit Nodes and Terminals (2A to 64A) |
| | AE2 | MEGA Item Cell Housing |
| | Vanilla | Fence Gates, Droppers, Heavy Weighted Pressure Plates |
| 3 | Power | Rotor Holders, Basic Energy Core, 2A Dream-Link Covers, Modular Auto Scaling Conduit Node and Terminal |
| | Vanilla | Wooden Trapdoors, Iron Bars, Redstone Torches, Nether Brick Fences, Light Weighted Pressure Plates |
| | Other | Voidic Saturation Sponge |
| 4 | Multiblock parts | Frames, Gearbox Casings, Redstone Variadic Interface |
| | Vanilla | Signs, Iron Trapdoors, White Wool, Crafting Tables, polished stone and stone bricks |
| 5 | Circuits | Universal Circuits (ULV to UXV) |
| | Machine parts | Bricked Bronze and Bricked Steel Hulls, Wooden Crate |
| | Vanilla | Hanging Signs, Detector Rails, Activator Rails, Quartz Pillars |
| 6 | Multiblock casings | Most multiblock casings, including solid, heatproof, frostproof, turbine, inert and large multiblock casings |
| | Resource multiblocks | Mythrolic and Starium Drill Casings, Treated Wood Reinforced Casing and Mesh |
| | Vanilla and pipes | Doors, Iron Doors, Banners, Normal Wooden Pipes |
| 7 | Steam machine parts | Bronze Hull, Steel Hull |
| | Infusion casings | The Prismalium, Runicalium and Draconic Designation Ready casings |
| | Vanilla building | Wooden and Stone Stairs, Wooden Pressure Plates, Ladders, Scaffolding, Cauldrons |
| | Vanilla workstations | Cartography Table, Fletching Table, Smithing Table, Grindstone, Loom, Smoker, Composter, Beehive |
| 8 | Machine casings | Tiered Machine Casings (ULV and up), Draneko Casing |
| | Multiblock parts | Maintenance Hatch |
| | Decoration and vanilla | Metal Sheets, Studs, Chests, Furnaces |
| 9 | Pipe casings | Pipe Casings |
| | Decoration and vanilla | Large Metal Sheets, Chiseled Bookshelves |
| 10 | Hermetic casings | Hermetic Casings |
| | Vanilla | Bows, Lecterns |
| 11 | Firebox casings | Firebox Casings |
| | Vanilla | Crossbows |
| 12 | Pipes | Small Wooden Pipes |
| 13 | Vanilla building | Wooden Fences, Stone Walls |
| 14 | Lamps only | See below |
| 15 | Vanilla | Boats |
| 16 | Vanilla | Boats with Chest, Fishing Rods |
| 24 | Vanilla | Barrels |

Lamps use a different circuit for each lamp variant:

- **1 to 8:** Lamps
- **9 to 16:** Borderless Lamps

Circuits 17 to 23 are not used.

## Distillery

The circuit picks which output of a Distillation Tower recipe you get. Circuit 1 gives the first output, circuit 2 gives the second, and so on.

These recipes are only in the Distillery:

| Input | Circuit | Output |
| --- | --- | --- |
| Toluene | 1 | Light Fuel |
| Heavy Fuel | 1 | Toluene |
| Heavy Fuel | 2 | Benzene |
| Heavy Fuel | 3 | Phenol |
| Water | 5 | Distilled Water |
| Enriched Bacterial Sludge | 1 | Mutagen |

Water also has a circuit 1 recipe for Distilled Water, which comes from the Distillation Tower.

??? example "Oil and fuel processing"

    | Input | 1 | 2 | 3 | 4 | 5 | 6 |
    | --- | --- | --- | --- | --- | --- | --- |
    | Oil, Light Oil, Heavy Oil, Raw Oil | Sulfuric Heavy Fuel | Sulfuric Light Fuel | Sulfuric Naphtha | Sulfuric Gas | | |
    | Refinery Gas | Butane | Propane | Ethane | Methane | Helium | |
    | Hydro-Cracked Heavy Fuel | Light Fuel | Naphtha | Butane | Propane | Ethane | Methane |
    | Hydro-Cracked Light Fuel | Naphtha | Octane | Butane | Propane | Ethane | Methane |
    | Hydro-Cracked Naphtha | Butane | Propane | Ethane | Methane | | |
    | Hydro-Cracked Gas | Methane | Hydrogen | Helium | | | |
    | Steam-Cracked Gas | Propene | Ethane | Ethylene | Methane | Helium | |
    | Hydrofined Kerosene | RP-1 | Light Fuel | Refinery Gas | | | |

    Lightly and severely cracked versions use the same circuits.

??? example "Steam-cracked fuels (circuits 1 to 11)"

    Lightly and severely cracked versions use the same circuits.

    | Circuit | Heavy Fuel | Light Fuel | Naphtha |
    | --- | --- | --- | --- |
    | 1 | Light Fuel | Heavy Fuel | Heavy Fuel |
    | 2 | Naphtha | Naphtha | Light Fuel |
    | 3 | Toluene | Toluene | Toluene |
    | 4 | Benzene | Benzene | Benzene |
    | 5 | Butene | Butene | Butene |
    | 6 | Butadiene | Butadiene | Butadiene |
    | 7 | Propane | Propane | Propane |
    | 8 | Propene | Propene | Propene |
    | 9 | Ethane | Ethane | Ethane |
    | 10 | Ethylene | Ethylene | Ethylene |
    | 11 | Methane | Methane | Methane |

??? example "Cracked gases"

    | Input | 1 | 2 | 3 | 4 | 5 |
    | --- | --- | --- | --- | --- | --- |
    | Hydro-Cracked Ethane | Methane | Hydrogen | | | |
    | Steam-Cracked Ethane | Ethylene | Methane | | | |
    | Hydro-Cracked Ethylene | Ethane | | | | |
    | Steam-Cracked Ethylene | Methane | | | | |
    | Hydro-Cracked Propene | Propane | Ethylene | Methane | | |
    | Steam-Cracked Propene | Ethylene | Methane | | | |
    | Hydro-Cracked Propane | Ethane | Methane | | | |
    | Steam-Cracked Propane | Ethylene | Methane | | | |
    | Hydro-Cracked Butane | Propane | Ethane | Methane | | |
    | Steam-Cracked Butane | Propane | Ethane | Ethylene | Methane | |
    | Hydro-Cracked Butene | Butane | Propene | Ethane | Ethylene | Methane |
    | Steam-Cracked Butene | Propene | Ethylene | Methane | | |
    | Hydro-Cracked Butadiene | Butene | Ethylene | | | |
    | Steam-Cracked Butadiene | Propene | Ethylene | Methane | | |

??? example "Wood, coal and biomass"

    | Input | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | Charcoal Byproducts | Wood Tar | Wood Vinegar | Wood Gas | Dimethylbenzene | | | |
    | Wood Tar | Creosote | Phenol | Benzene | Toluene | Dimethylbenzene | | |
    | Wood Vinegar | Acetic Acid | Water | Ethanol | Methanol | Acetone | Methyl Acetate | |
    | Wood Gas | Carbon Dioxide | Ethylene | Methane | Carbon Monoxide | Hydrogen | | |
    | Coal Gas | Coal Tar | Ammonia | Ethylbenzene | Carbon Dioxide | | | |
    | Coal Tar | Naphthalene | Creosote | Kerosene | Hydrogen Sulfide | Phenol | | |
    | Fermented Biomass | Acetic Acid | Water | Ethanol | Methanol | Ammonia | Carbon Dioxide | Methane |
    | Biomass | Ethanol | Water | | | | | |

??? example "Everything else"

    | Input | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
    | --- | --- | --- | --- | --- | --- | --- | --- |
    | Creosote, Seed Oil, Fish Oil | Lubricant | | | | | | |
    | Raw Silkworm Oil | Refined Silkworm Oil | Lubricant | | | | | |
    | Diluted Hydrochloric Acid | Hydrochloric Acid | Water | | | | | |
    | Diluted Sulfuric Acid | Sulfuric Acid | Water | | | | | |
    | Fuming Nitric Acid | White Fuming Nitric Acid | Nitrogen Dioxide | | | | | |
    | Acetone | Ethenone | Methane | | | | | |
    | Dissolved Calcium Acetate | Acetone | Carbon Dioxide | Water | | | | |
    | Concentrated Bromine Solution | Chlorine | Bromine | | | | | |
    | Acidic Osmium Solution | Hydrochloric Acid | Water | | | | | |
    | Enriched Naquadah Waste | Sulfuric Acid | Enriched Naquadah Solution | Naquadria Solution | | | | |
    | Naquadria Waste | Sulfuric Acid | Naquadria Solution | Enriched Naquadah Solution | | | | |
    | Molten Ore Mixture | Bauxite | Pitchblende | Molybdenite | Ilmenite | Bastnasite | Tungstate | Cooperite |
    | Light Tau Infusion Flux | Superlight Tau Infusion Flux | Heavy Tau Infusion Flux | | | | | |
    | Mono-Phase Electron Infusion Flux | Lepton Coalescing Superalloy | | | | | | |

    The Molten Ore Mixture outputs are all molten ores.

Liquid Air, Liquid Nether Air, Liquid Ender Air and Acidic Water cannot be processed this way. They need a Distillation Tower.

## Chemical Reactor

The Large Chemical Reactor runs these recipes with the same circuits. It also has extra recipes of its own, which are not listed here.

| Circuit | Output |
| --- | --- |
| 0 | Ethylene Glycol, 12-Crown-4 |
| 1 | **Polymers:** Polyethylene, Polyvinyl Chloride, Polytetrafluoroethylene, Polyvinyl Acetate, Raw Rubber |
| | **Acids:** Nitric Acid (Nitrogen Dioxide + Water), Hypochlorous Acid |
| | **Gases:** Ammonia, Nitric Oxide, Nitrogen Dioxide, Carbon Monoxide, Carbon Dioxide (from Methane), Sulfur Dioxide (from Hydrogen Sulfide), Methane |
| | **Organics:** Methanol (from Carbon Monoxide), Chloromethane (from Methanol), Chloroform, Vinyl Chloride (Ethylene + Chlorine), Dichloroethane (from Ethane), Allyl Chloride, Chlorobenzene, Cumene, Bisphenol A, Biphenyl, Methyl Acetate, Dissolved Calcium Acetate, Methylamine, Diethylene Glycol, 15-Crown-5, Hexafluorobutadiene |
| | **Other:** Hydrogen Peroxide, Monochloramine, Iron III Chloride, Sodium Bisulfate, Phosphorus Pentoxide, Quicklime |
| 2 | Sulfuric Acid (from Hydrogen Sulfide), Sulfur Dioxide (from Sulfur), Acetic Acid (from Ethylene or Carbon Monoxide), Methanol (from Carbon Dioxide), Carbon Dioxide (from Carbon, Coal or Charcoal), Dinitrogen Tetroxide (from Nitrogen Dioxide), Dimethylamine, Dichlorobenzene, Dichloroethane (from Ethylene), Vinyl Chloride (from Ethane), Polydimethylsiloxane, Sodium Diphenoxide, Triethylene Glycol, 18-Crown-6 |
| 3 | Nitric Acid (Nitrogen Dioxide + Water + Oxygen), Dinitrogen Tetroxide (from Ammonia), Methanol (from Carbon), Chloromethane (from Methane), Vinyl Chloride (from Hydrochloric Acid), Vinyl Acetate, Isoprene (from Propene), Styrene (from Benzene) |
| 4 | Nitrous Oxide, Acetic Acid (from Carbon, Hydrogen and Oxygen) |
| 5 | Ethylene Oxide |

## Mixer

All outputs are dusts unless noted.

| Circuit | Output |
| --- | --- |
| 1 | **Alloys:** Bronze, Brass, Bismuth Bronze, Black Bronze, Beryllium Bronze, Silicon Bronze, Cobalt Brass, Invar, Electrum, Sterling Silver, Cupronickel, Kanthal, Tin Alloy, Battery Alloy, Magnalium, Black Steel, Red Steel, Blue Steel, Stainless Steel (from Invar), Vanadium Steel, Tungstensteel, Ultimet, Osmiridium, Ruridit, Rhodium Plated Palladium, HSS-G, HSS-E, RTM Alloy, Vanadium Gallium, Niobium Titanium, Beryllium Aluminium Alloy |
| | **Other:** Gallium Arsenide, Indium Gallium Phosphide, Borosilicate Glass, Graphene, Electrotine, Energium, Ender Pearl, Gunpowder, Mud (block), Raw Growth Medium (fluid) |
| 2 | Red Alloy, Blue Alloy, Nichrome, Ferrite Mixture, Tungsten Carbide, HSS-S, Naquadah Alloy, Yttrium Barium Cuprate, Lapotron, Hydronalium, Polonium-Bismide, Neutronium-Silicon Carbide |
| 3 | Soldering Alloy, Potin, Rose Gold, Stainless Steel (from Iron and Nickel), Titanium Carbide, Signalum, Osthendah, Birmabright, Kovar, Zamak |
| 4 | **Superconductors:** Manganese Phosphide, Magnesium Diboride, Mercury Barium Calcium Cuprate, Uranium Triplatinum, Samarium Iron Arsenic Oxide, Indium Tin Barium Titanium Cuprate, Uranium Rhodium Dinaquadide, Enriched Naquadah Trinium Europium Duranide, Ruthenium Trinium Americium Neutronate |
| | **Other:** Duralumin, Tumbaga, Manganin, Galvanized Steel, Cerium Tritelluride, Thorium Plut-Duranide 241, Sky Stone Dust |

## Bender

| Circuit | Input | Output |
| --- | --- | --- |
| 1 | Ingot | Plate |
| 1 | Plate | Foil |
| 1 | Rod | Small Spring |
| 1 | Long Rod | Spring |
| 2 | 2 Plates or 2 Ingots | Double Plate |
| 4 | 4 Steel Plates | Empty Mold |
| 4 | 16 Dense Zalloy Plates | Zalloyic Empty Mold |
| 9 | 9 Plates or 9 Ingots | Dense Plate |
| 10 | Ingot | Foil |
| 12 | Plates | Buckets, Fluid Cells |

## Packer

| Circuit | What it does |
| --- | --- |
| 1 | 4 Small Dusts or 9 Tiny Dusts into a Dust |
| 1 | Dust into 9 Tiny Dusts |
| 1 | Dust Block into 9 Dusts |
| 1 | Splits larger wires into 1x Wires |
| 2 | Combines 2 wires |
| 2 | Dust into 4 Small Dusts |
| 2 | Unpacks lapotronic batteries, the Ultimate Battery, AE2 storage cells and crafting storage |
| 3 | 9 Dusts into a Dust Block |
| 4 | Combines 4 wires, or 4 pipes into a Quadruple Pipe, Prismarine |
| 8 | Combines 8 wires, Hay Bale |
| 9 | 9 pipes into a Nonuple Pipe, Prismarine Bricks, Nether Wart Block, Melon, Hay Bale into Wheat |
| 16 | Combines 16 wires |

## Wiremill

| Circuit | Output |
| --- | --- |
| 1 | 1x Wire |
| 2 | 2x Wire |
| 3 | Fine Wire |
| 4 | 4x Wire |
| 8 | 8x Wire |
| 16 | 16x Wire |

## Ore Washer

| Circuit | What it does |
| --- | --- |
| 1 | Full wash: 1,000 mB of Water per Crushed Ore, with byproducts |
| 2 | Fast wash: 100 mB of Water per Crushed Ore, no byproducts |
| 2 | Impure or Purified Dust into Dust |

## Pulverizer

| Circuit | What it does |
| --- | --- |
| 0 | Raw Ore into Crushed Ore, and Crushed Ore into Dust for ore factory materials |
| 1 | Raw Ore or Crushed Ore straight into the smelted result |

## Fluid Heater

| Circuit | Output |
| --- | --- |
| 1 | Steam, Water (from Ice), Acetone, Ethenone, Sterile Growth Medium |
| 6 | Sorbitan |

## Gas Collector

| Circuit | Output |
| --- | --- |
| 1 | Air |
| 2 | Nether Air |
| 3 | Ender Air |

## Air Scrubber

| Circuit | Output |
| --- | --- |
| 1 | Carbon Monoxide |

## Machines that do not use circuits

These machines have no circuit recipes:

- **Heating:** Electric Furnace, Electric Blaster, Electric Smoker, Arc Furnace, Alloy Smelter
- **Shaping:** Extruder, Fluid Solidifier, Forming Press, Lathe, Cutter, Compressor, Forge Hammer, Laser Engraver, Polarizer
- **Separating:** Macerator, Centrifuge, Thermal Centrifuge, Electrolyzer, Electromagnetic Separator, Sifter, Extractor
- **Fluids and chemistry:** Autoclave, Chemical Bath, Canner, Brewery, Fermenter
- **Other:** Circuit Assembler, ME Assembler, Scanner, Rock Crusher
