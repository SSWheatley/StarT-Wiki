---
title: Rock Filtration
author: SSWheatley
---

# Rock Filtration
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Rock filtration turns **gravel** and **sand** into **geodes**. This page covers the two machines and how to build them. For what the geodes give you, see [Geode Filtration](GeodeFiltration.md).

There are two machines:

- **Rock Filtrator** (RF) at <LV>**LV**</LV>
- **Rock Sifter** (RSf) at <LuV>**LuV**</LuV>

Both run the same **Rock Filtrator** recipes. The Sifter is the upgrade: it takes a **Parallel Hatch** and more power.

## Rock Filtrator

You make it in a crafting table. The structure also needs **Tempered Glass**, which you can make in a **Stone Barrel** from Glass and Lava.

!!! abstract "Rock Filtrator"

    === "**Crafting**"

        | Amount | Item |
        |---|---|
        | 4 | LV circuits |
        | 4 | LV Electric Motor |
        | 1 | Solid Steel Machine Casing |

    === "**Structure**"

        | Part | Block |
        |---|---|
        | Casing | Solid Machine Casing |
        | Frame | Steel Firebox Casing |
        | Coil | Cupronickel Coil Block |
        | Windows | Tempered Glass |
        | Centre | Treated Wood Reinforced Mesh |

    === "**Hatches**"

        - Exactly **1 Energy Hatch**
        - **1 Input Hatch**
        - **1 Input Bus**
        - Up to **3 Output Buses**
        - No Maintenance Hatch

!!! tip
    Use **two <LV>LV</LV> Output Buses** so there is enough room for the geodes.

## Rock Sifter

This is the faster, bigger version of the Rock Filtrator. You make it in a crafting table at <LuV>**LuV**</LuV>.

!!! abstract "Rock Sifter"

    === "**Crafting**"

        | Amount | Item |
        |---|---|
        | 4 | LuV circuits |
        | 4 | LuV Electric Motor |
        | 1 | Watertight Casing |

    === "**Structure**"

        | Part | Block |
        |---|---|
        | Casing | Watertight Casing |
        | Outer ring | Tungstensteel Firebox Casing |
        | Windows | Laminated Glass |
        | Coils | RTM Alloy Coil Block |
        | Engine | Extreme Engine Intake Casing |
        | Pipes | Tungstensteel Pipe Casing |
        | Gears | Tungstensteel Gearbox Casing |
        | Centre | Crushing Wheels |

    === "**Hatches**"

        The hatches go in the **Watertight Casing** spots.

        - Up to **2 Energy Hatches**
        - Up to **1 Parallel Hatch**
        - Up to **2 Input Hatches**
        - Exactly **1 Maintenance Hatch**
        - **1 Input Bus** and **1 Output Bus** in their own fixed spots

Modifiers: **Parallel Hatch**, **non-perfect overclock** and **batch mode**.

## Recipes

Every recipe takes **32 Gravel** or **32 Sand** and **1,000 mB Distilled Water**.

Gravel recipes run at <LV>**LV**</LV> (15 EU/t). Sand recipes run at <MV>**MV**</MV> (60 EU/t).

The ghost **circuit** picks the recipe. Circuit 0 gives every geode in one go. Circuits 1 to 3 give a smaller set, chances multiplied by **1.2** and **half the time**.

!!! abstract "Gravel Recipes"

    === "**Circuit 0**"

        Time 60 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Diamond Geode | 35% | +7.5% |
        | Emerald Geode | 35% | +7.5% |
        | Ruby Geode | 45% | +7.5% |
        | Realgar Geode | 40% | +7.5% |
        | Green Sapphire Geode | 50% | +5% |
        | Sapphire Geode | 50% | +5% |
        | Quartzite Geode | 35% | +5% |

    === "**Circuit 1**"

        Time 30 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Diamond Geode | 42% | +7.5% |
        | Emerald Geode | 42% | +7.5% |
        | Ruby Geode | 54% | +7.5% |

    === "**Circuit 2**"

        Time 30 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Green Sapphire Geode | 60% | +5% |
        | Sapphire Geode | 60% | +5% |

    === "**Circuit 3**"

        Time 30 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Quartzite Geode | 42% | +5% |
        | Realgar Geode | 48% | +7.5% |

!!! abstract "Sand Recipes"

    === "**Circuit 0**"

        Time 48 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Blue Topaz Geode | 35% | +7.5% |
        | Topaz Geode | 35% | +7.5% |
        | Apatite Geode | 45% | +10% |
        | Spessartine Geode | 35% | +5% |
        | Monazite Geode | 37.5% | +7.5% |
        | Certus Quartz Geode | 45% | +7.5% |

    === "**Circuit 1**"

        Time 24 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Apatite Geode | 54% | +10% |
        | Spessartine Geode | 42% | +5% |
        | Monazite Geode | 45% | +7.5% |

    === "**Circuit 2**"

        Time 24 s.

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | Blue Topaz Geode | 42% | +7.5% |
        | Topaz Geode | 42% | +7.5% |
        | Certus Quartz Geode | 54% | +7.5% |

The bonus is added for each overclock tier above the recipe tier, up to 100%.

## Opening Geodes

Each geode has two recipes. Both run at <LV>**LV**</LV> and take 10 s.

| Machine | Output | EU/t |
|---|---|---|
| **Cutter** | 1 raw ore of the gem, 1 Stone Dust | 30 |
| **Macerator** | 1 crushed ore, plus 50% another crushed ore, 25% another crushed ore, 25% impure dust | 15 |

The macerator chances go up by 2.5%, 1.25% and 0.5% per overclock tier.
