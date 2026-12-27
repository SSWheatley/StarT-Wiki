---
title: Industrial Barrel
author: SSWheatley
---

# Industrial Barrel
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The **Industrial Barrel** is the powered, automated version of the **Large Barrels**. It makes mud, clay, witch water, mushroom blocks, lava and pebbles in bulk. You can build it at <HV>**HV**</HV>.

There are three machines, each one a step up:

| Machine | You can get it at | Extra |
|---|---|---|
| **Industrial Barrel** | <HV>**HV**</HV> | The base machine |
| **Industrial Accumulation Vessel** (Super Barrel) | <LuV>**LuV**</LuV> | **Parallel Hatch**, and up to 2.5x faster |
| **Ultra Barrel** | <UHV>**UHV**</UHV> | Everything above plus **bulking** |

All three run the same two recipe types: **Industrial Barrel - Aqueous** and **Industrial Barrel - Magmatic**.

## Before the Industrial Barrel

The earlier barrels need no power. Each one has a bigger multiblock version.

| Barrel | What it does |
|---|---|
| **Wooden Barrel** | Soaking, composting and transforming fluids. Switch the machine mode in the tab on the left of the UI. |
| **Stone Barrel** | Makes cobblestone, obsidian and tempered glass from lava and water. Pick the right ghost circuit. |
| **Large Barrel** | Multiblock **Wooden Barrel**. Faster recipes, also makes concrete. |
| **Large Stone Barrel** | Multiblock **Stone Barrel**. Makes pebbles and lava. |

!!! abstract "Building the early barrels"

    === "**Wooden Barrel**"

        | Amount | Item |
        |---|---|
        | 4 | Stripped Log |
        | 2 | Wooden Slab |
        | 1 | Wooden Bucket (empty) |

    === "**Stone Barrel**"

        | Amount | Item |
        |---|---|
        | 4 | Stone |
        | 2 | Stone Slab |
        | 1 | Bucket (empty) |

    === "**Large Barrel**"

        | Amount | Item |
        |---|---|
        | 4 | Treated Wood Planks |
        | 2 | Treated Wood Rod |
        | 2 | Wrought Iron Plate |
        | 1 | **Wooden Barrel** |

        Structure: Treated Wood Planks and Pump Deck. Up to 2 each of Input Bus, Output Bus, Input Hatch and Output Hatch.

    === "**Large Stone Barrel**"

        | Amount | Item |
        |---|---|
        | 4 | Stone |
        | 2 | Treated Wood Rod |
        | 2 | Wrought Iron Plate |
        | 1 | **Stone Barrel** |

        Structure: Stone and Stone Bricks. Up to 2 each of Input Bus, Output Bus, Input Hatch and Output Hatch.

The quests say you can use buses and hatches on the Large Barrels, or just click the controller.

## Industrial Barrel

It does most of what both **Large Barrels** can, and gets faster with more power. You make it in a crafting table.

!!! abstract "Industrial Barrel"

    === "**Crafting**"

        | Amount | Item |
        |---|---|
        | 2 | Gold Single Cable |
        | 1 | Kanthal Spring |
        | 2 | HV Electric Pump |
        | 1 | HV Emitter |
        | 2 | HV circuits |
        | 1 | HV Machine Hull |

    === "**Structure**"

        | Part | Block |
        |---|---|
        | Casing | Clean Stainless Steel Casing |
        | Frame | Black Steel Frame |
        | Pipes | Steel Pipe Casing |
        | Windows | Laminated Glass |

    === "**Hatches**"

        - Up to **2 Energy Hatches**
        - Up to **2 Input Buses** and **2 Output Buses**
        - Up to **2 Input Hatches** and **2 Output Hatches**
        - Exactly **1 Maintenance Hatch**
        - No Parallel Hatch

It uses a **non-perfect overclock** (with subtick support) and has **batch mode**.

Most recipes only need <LV>**LV**</LV> power. The Nylium Spores and Wart Block recipes need <IV>**IV**</IV> or <LuV>**LuV**</LuV>.

## Industrial Accumulation Vessel

This is the **Super Barrel**. You make it in an **Assembly Line** at <LuV>**LuV**</LuV>. You need **Scanner research** of an **Industrial Barrel** first.

!!! abstract "Industrial Accumulation Vessel"

    === "**Assembly Line**"

        | Input | Amount |
        |---|---|
        | Rhodium Plated Palladium Frame | 8 |
        | Double Niobium Titanium Plate | 4 |
        | Stainless Steel Plate | 16 |
        | Niobium Titanium Huge Fluid Pipe | 4 |
        | Niobium Titanium Large Fluid Pipe | 6 |
        | LuV Fluid Regulator | 4 |
        | HSS-G Spring | 4 |
        | LuV circuits | 4 |
        | Niobium Titanium Double Cable | 8 |
        | Soldering Alloy | 1,152 mB |

        Time 20 s at <LuV>**LuV**</LuV> (15,360 EU/t).

    === "**Structure**"

        | Part | Block |
        |---|---|
        | Casing | Secure Pallaridium Machine Casing |
        | Frame | Rhodium Plated Palladium Frame |
        | Inner casing | Clean Stainless Steel Casing |
        | Pipes | Pallaridium Pipe Casing |
        | Engine | Unreal Engine Intake Casing |
        | Windows | Fusion Glass |

    === "**Hatches**"

        - Exactly **1 Energy Hatch**
        - Up to **1 Parallel Hatch**
        - Up to **2 Input Buses** and **2 Output Buses**
        - Up to **2 Input Hatches** and **2 Output Hatches**
        - Exactly **1 Maintenance Hatch**

Modifiers: **Parallel Hatch**, **non-perfect overclock**, **throughput boosting** and **batch mode**.

**Throughput boosting** happens by itself when the machine has enough inputs for 4 runs:

| Change | Value |
|---|---|
| Items and fluids in and out | 4x |
| Time | 1.6x |
| EU/t | 0.95x |

That is **2.5x faster** overall. If it cannot fill 4 runs, the recipe runs normally.

## Ultra Barrel

You make it in an **Assembly Line** at <UHV>**UHV**</UHV>. You need **Station research** of an **Industrial Accumulation Vessel** first (64 CWU/t).

!!! abstract "Ultra Barrel"

    === "**Assembly Line**"

        | Input | Amount |
        |---|---|
        | UV Robot Arm | 8 |
        | UV Electric Pump | 16 |
        | UHV circuits | 4 |
        | UV circuits | 16 |
        | Tritanium Gear | 16 |
        | Enriched Naquadah Trinium Europium Duranide Single Wire | 64 |
        | Polyether Ether Ketone | 2,304 mB |
        | Soldering Alloy | 1,152 mB |
        | Lubricant | 576 mB |

        Time 100 s at <UHV>**UHV**</UHV> (983,040 EU/t).

    === "**Structure**"

        | Part | Block |
        |---|---|
        | Casing | Reinforced Enriched Naquadah Machine Casing |
        | Trim | Enriched Naquadah Firebox Casing |
        | Inner pipes | Enriched Naquadah Pipe Casing |
        | Filters | Sterilizing Filter Casing |
        | Glass | Reinforced Fusion Glass |
        | Hatch walls | Polycarbonate Casing (at least 10) |

    === "**Hatches**"

        The hatches go in the **Polycarbonate Casing** spots.

        - Up to **2 Energy Hatches**
        - Up to **1 Parallel Hatch**
        - Any number of **Input Buses**, **Output Buses**, **Input Hatches** and **Output Hatches**
        - Exactly **1 Maintenance Hatch**

Modifiers: **Parallel Hatch**, **non-perfect overclock**, **throughput boosting**, **bulking** and **batch mode**. Throughput boosting works as on the vessel above.

### Bulking

Bulking runs a recipe many times at once. You pick the setting on the controller with the **[<<]** and **[>>]** buttons.

| Setting | Items and fluids | Time |
|---|---|---|
| 4:3.25 (default) | 4x | 3.25x |
| 8:6.5 | 8x | 6.5x |
| 16:13 | 16x | 13x |
| 32:26 | 32x | 26x |
| 64:52 | 64x | 52x |

Every setting is about **1.23x faster** than running one at a time. Bigger settings just do more per run.

It only bulks when the machine has enough inputs. **Forced bulking** is a switch on the controller. When it is on and there are not enough inputs, the recipe stops with "Not enough inputs to force bulk!". When it is off, the machine just runs the normal recipe.

## Recipes

All three barrels share these. EU/t is what the recipe asks for before overclocking.

### Aqueous

!!! abstract "Industrial Barrel - Aqueous"

    === "**Soaking**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 1 Dirt, 250 mB Water | 1 Mud | 0.25 s | 15 |
        | 1 Dust, 250 mB Water | 1 Clay | 0.25 s | 15 |
        | 1 Sand, 250 mB Witch Water | 1 Soul Sand | 0.25 s | 15 |
        | 1 Red Mushroom Block, 250 mB Witch Water | 1 Slime Block | 0.5 s | 15 |
        | 1 Brown Mushroom Block, 250 mB Witch Water | 1 Red Mushroom Block | 0.5 s | 15 |
        | 1 Mycelium Spores, 250 mB Witch Water, Brown Mushroom (not used up) | 1 Brown Mushroom Block | 0.5 s | 15 |

        "Dust" is the Ex Nihilo block you sieve, not a GregTech dust.

    === "**Fluids**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 1,000 mB Water, Mycelium Spores (not used up) | 1,000 mB Witch Water | 4 s | 15 |
        | 1,000 mB Water, Sand (not used up) | 1,000 mB Sea Water | 4 s | 15 |

    === "**Spores**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 4 Dirt, 750 mB Witch Water, Red Mushroom (not used up) | Mycelium Spores, 85% chance | 15 s | 15 |
        | 1 Bone Meal, 1 Mycelium Spores, 500 mB Water | 1 Mycelium Growth | 30 s | 15 |
        | Slime Mushroom Spores (not used up), 100 mB Witch Water | Slime Mushroom Spores, 95% chance | 1 s | 15 |

    === "**Nether**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 1 Mycelium Spores, 1 Netherrack Dust, 500 mB Nether Air | 1 Crimson Nylium Spores | 10 s | <IV>**IV**</IV> (3,840) |
        | 1 Crimson Nylium Spores, 1 Warped Dust, 500 mB Ender Air | 1 Warped Nylium Spores | 10 s | <IV>**IV**</IV> (3,840) |
        | 1 Crimson Nylium Spores, 500 mB Fermented Biomass | 1 Nether Wart Block | 8 s | <IV>**IV**</IV> (3,840) |
        | 1 Warped Nylium Spores, 500 mB Fermented Biomass | 1 Warped Wart Block | 8 s | <LuV>**LuV**</LuV> (15,360) |

### Magmatic

!!! abstract "Industrial Barrel - Magmatic"

    === "**Lava**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 1 Cobblestone (any) | 10,000 mB Lava | 80 s | 15 |

    === "**Pebbles**"

        Nothing is used up. You need 1 pebble of the type, 1 mB Lava and 1 mB of the second fluid in the machine. You get **64 pebbles** in 3.2 s at 15 EU/t.

        | Pebble | Second fluid |
        |---|---|
        | Stone, Andesite, Diorite, Granite | Water |
        | Dripstone, Deepslate, Calcite, Tuff | Water |
        | Blackstone, Basalt | Witch Water |

        The Large Stone Barrel makes one pebble per recipe at a 60% chance, in 0.05 s.

!!! note "What the Industrial Barrel does not do"
    It has no concrete recipe and no obsidian recipe. Use the **Large Barrel** for concrete and the **Large Stone Barrel** or **Stone Barrel** for obsidian.

The **Mycelium Growth** recipe differs between the two. The **Large Barrel** takes 250 mB Witch Water, the Industrial Barrel takes 500 mB plain Water.
