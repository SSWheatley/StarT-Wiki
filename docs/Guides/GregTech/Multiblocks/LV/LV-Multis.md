---
title: LV Multiblocks
author: SSWheatley
---

# LV Multiblocks
<small>**Guide by:** SSWheatley</small>

!!! quote ""

These are the multiblocks you can build once you have an <LV>**LV**</LV> Energy Hatch. The first two need the fewest parts.

For the full list of multiblocks at every tier, see the [Machine List](../../../../Multiblocks/Machine-List.md).

| Machine | What it gives you | Energy Hatches |
|---|---|---|
| **Mechanical Sieve** | Ores, gems, redstone and more from gravel, sand and dust | 1 |
| **Electric Ore Factory** | Dusts and by-products from crushed ores | 1 to 2 |
| **Electric Blast Furnace** | Most of your ingots from now on | 1 to 2 |
| **Rock Filtrator** | Geodes, which cut into gems | 1 |
| **Void Extractor** | Raw ores and ore fluids out of the void | 1 |
| **Basic Compound Generator** | Up to 512 EU/t from fuel, gas or steam | None (Dynamo Hatches) |
| **Colossal Chests** | A very large chest (not a GregTech machine) | None |

## Mechanical Sieve

Sieves gravel, sand, dust and crushed blackstone with power, so you no longer have to sieve by hand. See [Sieving](../../../../Resources/Resource-Production-Machines-Lines/Sieving.md) for the recipes in pictures.

All recipes run at <LV>**LV**</LV> and take **40 s**. Put the **String Mesh** in an input bus. It is not used up.

| Input | Output |
|---|---|
| 64 Gravel | 16 each of Crushed Copper, Iron, Tin, Sphalerite and Magnetite Ore |
| 64 Sand | 16 each of Nether Quartz, Diamond, Lapis Lazuli, Amethyst Shard and Emerald |
| 64 Dust (Ex Nihilo) | 16 Redstone, 4 Ender Pearls, 16 Glowstone Dust, 4 Sulfur Dust |
| 64 Crushed Blackstone | 16 each of Crushed Galena and Stibnite Ore |

!!! note
    Mesh enchantments do **not** make it faster.

!!! abstract "Build it"

    === "**Controller**"

        Crafting table, shaped:

        - 2 ULV circuits
        - 1 Sieve (any Ex Nihilo sieve)
        - 1 LV Electric Piston
        - 2 Brass Plates
        - 2 LV Electric Motors
        - 1 LV Machine Hull

    === "**Blocks**"

        | Block | Where |
        |---|---|
        | **Treated Wood Reinforced Casing** | Most of the box (hatches can replace some) |
        | **Treated Wood Frame** | The corner posts and rims |
        | **Treated Wood Reinforced Mesh** | A 3x3 patch in the middle |

        The casing and mesh are crafted, or made in an Assembler:

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Assembler** | 4 Brass Screws, 2 Treated Wood Plates, 1 Treated Wood Frame, circuit 6 | 2 Treated Wood Reinforced Casings | 2.5 s | 16 |
        | **Assembler** | 5 String Meshes, 4 Treated Wood Rods, circuit 6 | 1 Treated Wood Reinforced Mesh | 2.5 s | 16 |

    === "**Hatches**"

        - Only **one Energy Hatch**
        - Up to **2 Input Buses** and **2 Output Buses**
        - No Maintenance Hatch

## Electric Ore Factory

Turns crushed ore into dust, with a chance of extra dust and by-products. It replaces the Primitive and Steam Ore Factories and handles higher tier ores.

It runs a recipe on one crushed ore at a time.

| Ores | Fluid per ore | Time | Dust you get |
|---|---|---|---|
| Iron, Magnetite, Copper, Tin, Sphalerite, Galena, Stibnite | 100 mB Water | 8 s | 1 dust, then chances at a second dust (75%), a by-product (45%) and another (32.5%) |
| Coal, Sodalite, Realgar, Pentlandite, Silver, Gold, most gems, Salt and others | 100 mB Distilled Water | 16 s | 1 dust, then chances at a second dust (50%), and three by-products (25%, 12.5%, 7.5%) |

Both run at <LV>**LV**</LV>. In the second row, the chances of the extra dust and by-products go up a little for each overclock tier. Ores such as Blue Topaz, Topaz, Spessartine, Monazite, Apatite, Lepidolite, Pyrochlore, Pyrolusite and Magnesite need <MV>**MV**</MV> power.

!!! tip
    Processing **Pentlandite** here is a good way to get **Cobalt Dust**.

!!! abstract "Build it"

    === "**Controller**"

        Crafting table, shaped:

        - 2 Bronze Gears
        - 1 LV circuit
        - 3 Steel Plates
        - 1 LV Machine Hull
        - 2 Tin Single Cables

    === "**Blocks**"

        | Block | Amount |
        |---|---|
        | **Steel Firebox Casing** | 12 |
        | **Steel Gearbox Casing** | 4 |
        | **Steel Pipe Casing** | 4 |
        | **Bronze Machine Casing** | 4 |
        | **Solid Machine Casing** | The rest (52 spots, hatches can go in them) |

    === "**Hatches**"

        - 1 or 2 Energy Hatches
        - Up to 2 each of Input Bus, Output Bus and Input Hatch
        - Exactly 1 Maintenance Hatch and 1 Muffler Hatch

## Electric Blast Furnace

A better furnace. You need it for most ingots from here on. Every recipe has a **minimum coil** and a **minimum voltage tier**, and it will not run if either is too low.

The first coil is the **Cupronickel Coil Block** (1,800 K). Better coils unlock hotter recipes.

| Rule | Effect |
|---|---|
| Every 900 K above the recipe temperature | x0.95 energy before overclocking |
| Every 1,800 K above the recipe temperature | One overclock becomes perfect |
| Every voltage tier above <MV>**MV**</MV> | +100 K |

!!! abstract "Build it"

    === "**Controller**"

        Crafting table, shaped:

        - 3 vanilla Blast Furnaces
        - 3 LV circuits
        - 1 Heat Proof Invar Machine Casing
        - 2 Tin Single Cables

    === "**Cupronickel Coil**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Assembler** | 8 Cupronickel Double Wires, 8 Bronze Foils, 144 mB Tin Alloy | 1 Cupronickel Coil Block | 10 s | 30 |

    === "**Blocks**"

        | Block | Amount |
        |---|---|
        | **Heat Proof Invar Machine Casing** | At least 9 (hatches can replace the rest) |
        | **Heating Coil** | 16 (a 3x3 ring with an air centre, 2 layers) |

    === "**Hatches**"

        - 1 or 2 Energy Hatches
        - Input and Output Buses and Hatches
        - 1 Maintenance Hatch
        - 1 Muffler Hatch on the fixed spot

## Rock Filtrator

Turns **Gravel** and **Distilled Water** into **geodes**, which you cut open for gems. With <MV>**MV**</MV> power it also takes **Sand** for more types.

How to build it, the recipes and the circuits are on [Rock Filtration](../../../../Resources/Resource-Production-Machines-Lines/Rock-Filtration.md).

## Void Extractor

Pulls ores and ore fluids out of the void. It needs **Drilling Fluid** and power, nothing is mined. The recipes, fluids and what to do with them are on [Void Extraction](../../../../Resources/Resource-Production-Machines-Lines/Void-Extraction.md).

One run takes **5,000 mB Drilling Fluid** for **32 s** at <LV>**LV**</LV>.

!!! abstract "Build it"

    === "**Controller**"

        Crafting table, shaped:

        - 1 Soul Infused Hex Wire
        - 1 LV Electric Pump
        - 2 LV Electric Pistons
        - 1 High Pressure Steam Miner
        - 1 LV circuit
        - 1 LV Robot Arm
        - 1 LV Conveyor Module

    === "**Blocks**"

        | Block | Amount |
        |---|---|
        | **Solid Machine Casing** | 8 spots, a flat 3x3 layer with the controller in it |
        | **Steel Frame** | 11 |
        | **Steel Gearbox Casing** | 2 |

    === "**Hatches**"

        - Only **one Energy Hatch**
        - **1 Input Hatch** for Drilling Fluid
        - **2 Output Buses** and **2 Output Hatches**, so the fluids do not stop it

## Basic Compound Generator

One generator that burns combustion fuels, gas or steam. It makes **64 EU/t per slice** and can be **1 to 8 slices** long, so **512 EU/t** at most. See [Generators](../../../../Energy-Generation/Generators.md#compound) for the bigger versions.

!!! abstract "Build it"

    === "**Controller**"

        Crafting table, shaped:

        - 1 each of the LV combustion, steam and gas generators
        - 2 Tin Rotors
        - 3 Tin Single Cables
        - 1 Steam Machine Casing

    === "**Blocks**"

        | Part | Block |
        |---|---|
        | Casing | Steam Machine Casing |
        | Frame | Steel Frame, 4 per slice |
        | Centre | Bronze Pipe Casing, 1 per slice |

    === "**Hatches**"

        - Exactly **1 <LV>LV</LV> Dynamo Hatch per slice**
        - Up to **2 Input Hatches** and **2 Output Hatches**, on the ends
        - **1 Muffler Hatch**

## Colossal Chests

A very big chest that you build from blocks. This is a mod, not a GregTech machine, so it needs no power or hatches. The pack limits it to **5x5x5**.

You build it from **Chest Walls**, a **Colossal Chest** block and **Interfaces** (crafted with a Hopper). Better metals give more slots.

| Tier | Plate in the recipes | Screw | Slots |
|---|---|---|---|
| Wood | Planks (Logs for the first wall) | Iron Screw | x1 |
| Copper | Copper Plate | Wrought Iron Screw | x1.666 |
| Iron | Iron Plate | Steel Screw | x2 |
| Silver | Silver Plate | Steel Screw | x2.666 |
| Gold | Electrum Plate | Steel Screw | x3 |
| Diamond | Aluminium Plate | Steel Screw | x4 |
| Obsidian | Obsidian Plate | Steel Screw | x4 |

!!! abstract "Recipes"

    === "**Chest Wall**"

        8 of the plate above around 1 wall of the tier before it (Wood: 8 Planks around 1 Log). Shaped, crafting table.

    === "**Colossal Chest**"

        4 screws of that tier in the corners, 4 plates, and 1 wall of that tier. Shaped, crafting table.

    === "**Interface**"

        1 Hopper above 1 wall of that tier.

### Blocks for a full-size chest

The biggest chest is 5x5x5. It is hollow, so leave the 3x3x3 space inside empty. Every tier needs the same **98 blocks**, all of the same tier:

| Tier | Colossal Chest | Chest Walls | Total blocks | Slots |
|---|---|---|---|---|
| Wood | 1 | 97 | 98 | 3,375 |
| Copper | 1 | 97 | 98 | 5,625 |
| Iron | 1 | 97 | 98 | 6,750 |
| Silver | 1 | 97 | 98 | 9,000 |
| Gold | 1 | 97 | 98 | 10,125 |
| Diamond | 1 | 97 | 98 | 13,500 |
| Obsidian | 1 | 97 | 98 | 13,500 |

Each **Interface** you add replaces 1 Chest Wall. For example, with 2 Interfaces you need 95 Chest Walls.

!!! tip "Build the tier you want straight away"
    The **Upgrade Tool** swaps a built chest to a higher tier, but you must carry all 98 blocks of the new tier. It gives the old blocks back.

!!! tip "Lots of one item?"
    Use a **Super Chest I** instead. It is a single block that holds **4,000,000** of one item. Craft it with 4 LV circuits, 4 Steel Plates and 1 Steel Crate.
