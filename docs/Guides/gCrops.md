---
title: "gCrops"
author: SSWheatley
---

# gCrops
<small>**Guide by:** SSWheatley</small>

!!! quote ""

gCrops are plants that grow **ores, dusts, gems and fluids**. You don't level up stats. You give the plant the right **traits**, and the traits decide what it makes.

## How to start

1. Build a [Void Mesh](../Multiblocks/LV-to-EV/Void-Mesh.md) at <MV>**MV**</MV>. It collects **Mystical Essence**.
2. Turn the essence into **Mystical Air**.
3. Use Mystical Air on any normal seed to get a **random gCrop**.
4. **Mutate** it for new traits.
5. **Breed** crops together until one has exactly the traits you want.
6. **Harvest** it.

!!! warning "Malformed crops"
    If the resource traits don't match anything in the tables below, the crop is **malformed**. You can still breed it, but not harvest it.

## The four kinds of trait

| Kind | What it changes |
|---|---|
| **Resource** | What the crop makes |
| **Production** | How much, how fast, and how much it eats |
| **Auxiliary** | When it grows |
| **Climate** | An optional bonus, with the right Climate Hatch |

## Mutating

Use a **gCrop Mutator**. It takes 20 s, and each tier needs its own dust and fluid.

| Trait tier | Dust | Fluid (1,000 mB) | Power |
|---|---|---|---|
| 1 | Ender Pearl | - | <LV>**LV**</LV> |
| 2 | Thorium 230 | Arsenic | <MV>**MV**</MV> |
| 3 | Caesium | Fluorine | <HV>**HV**</HV> |
| 4 | Tantalum | Radon | <EV>**EV**</EV> |
| 5 | Uranium 235 | Indium Gallium Phosphide | <IV>**IV**</IV> |
| 6 | Purified Naquadah | Naquadria | <LuV>**LuV**</LuV> |
| 7 | Fermium 257 | Echo Fluid | <UV>**UV**</UV> |
| 8 | Polonium | Oganesson Stabilized Bose-Einstein Condensate | <UEV>**UEV**</UEV> |

What you put in decides which traits can change:

| You put in | What changes |
|---|---|
| Dust, fluid and 1,000 mB Mystical Air | **Everything** |
| Dust and fluid | Production and auxiliary |
| Dust only | Production |
| Fluid only | Auxiliary |

Tier 1 has no fluid, so use the dust and Mystical Air.

A mutation gives traits of **that tier and the one below it**. It also rolls those two tiers again, so save a copy of a good crop first.

## Breeding

Two crops, **8 Sugar** and **2,000 mB Biomass** make a new crop in 10 s at <MV>**MV**</MV>.

- Each trait of the parents has a chance to be passed on.
- Each parent only has a **10%** chance to be used up.
- You can breed a crop with nothing else, to copy it.

## Harvesting

A crop gives **1 to 4 fruits**, and takes 8 s for each tier. It only grows **in the day** unless a trait changes that.

| Crop tier | Fertiliser | Fluid |
|---|---|---|
| 0 | - | 100 mB Water |
| 1 | 1 Bone Meal | 400 mB Water |
| 2 | 4 Bone Meal | 100 mB Biomass |
| 3 | 1 Fertilizer | 400 mB Biomass |
| 4 | 4 Fertilizer | 100 mB NPK Solution |
| 5 | 1 Phosphate Dust | 100 mB Nutrient-Rich Fertilizer Solution |
| 6 | 4 Phosphate Dust | 100 mB Biostimulating Mixture |
| 7 | 1 Strontium Dust | 400 mB Biostimulating Mixture |
| 8 | 4 Strontium Dust | 1,600 mB Biostimulating Mixture |

Tier 0 crops are never used up. Higher ones have a **7.5% chance for each tier** to be used up, so keep spares.

## Production and auxiliary traits

=== "**Good**"

    | Trait | Tier | Effect |
    |---|---|---|
    | Quickened | 1 | 0.9x time |
    | Speedy | 2 | 0.9x time |
    | Fast | 3 | 0.9x time |
    | Enormous | 4 | 60% chance of up to 2 more fruits |
    | Branching | 5 | Several chances of more fruits |
    | Proliferating | 5 | At least 4 more fruits, but 2x food and 1.15x time |
    | Empowered | 6 | Runs one voltage tier lower |
    | Sprawling | 7 | 8x fruits, but 10x food and 1.6x time |
    | Autotroph | 7 | 4x fruits, but 3x food and 5x time |

=== "**Bad**"

    | Trait | Tier | Effect |
    |---|---|---|
    | Thirsty | 1 | 1.2x fluid |
    | Slow | 2 | 1.2x time |
    | Stunted | 3 | 1.2x time |
    | Gluttonous | 3 | 1.2x food and fluid |
    | Shriveled | 4 | Fewer fruits |

=== "**Auxiliary**"

    | Trait | Tier | Effect |
    |---|---|---|
    | Nocturnal | 2 | Grows at night instead of in the day |
    | Diurnal | 4 | Grows all the time |
    | Early | 4 | Gives flowers instead of fruits, 0.7x time |

## Climates

These only work in the [Enlarged gCrop Harvesting Plant](../Multiblocks/IV-and-LuV/Enlarged-gCrop-Harvesting-Plant.md), with a **Climate Hatch** that matches the crop.

| Climate | Good | Bad |
|---|---|---|
| Frosty | 0.8x fertiliser | 1.2x time |
| Scorching | One voltage tier lower | Only grows at night |
| Tropical | More fruits | 1.2x fertiliser |
| Desertic | 0.8x fluid | Fewer fruits |
| Damp | 0.8x time | 1.2x fluid |

## What each crop makes

The crop needs **exactly** these resource traits. Other kinds of trait don't matter.

!!! abstract "Crops by tier"

    === "**Tier 0**"

        | Makes | Traits |
        |---|---|
        | Black Dye | Charred |
        | Blue Dye | Charred, Vibrant |
        | Brown Dye | Charred, Tough |
        | Cyan Dye | Charred, Vibrant, Tough, Fluorescent |
        | Gray Dye | Charred, Fluorescent |
        | Green Dye | Charred, Tough, Fluorescent |
        | Light Blue Dye | Vibrant |
        | Light Gray Dye | Fluorescent |
        | Lime Dye | Tough, Fluorescent |
        | Magenta Dye | Vibrant, Tough, Fluorescent |
        | Orange Dye | Vibrant, Tough |
        | Pink Dye | Vibrant, Fluorescent |
        | Purple Dye | Charred, Vibrant, Fluorescent |
        | Red Dye | Charred, Vibrant, Tough |
        | White Dye | No traits |
        | Yellow Dye | Tough |

    === "**Tier 1**"

        | Makes | Traits |
        |---|---|
        | Amethyst | Charred, Vibrant, Fluorescent, Crystalline |
        | Copper | Vibrant, Tough, Metallic |
        | Diamond | Vibrant, Crystalline |
        | Emerald | Tough, Fluorescent, Crystalline |
        | Ender Pearl | Charred, Fluorescent, Crystalline |
        | Glowstone | Dusty |
        | Iron | Fluorescent, Metallic |
        | Lapis | Charred, Vibrant, Crystalline |
        | Lead | Charred, Metallic |
        | Nether Quartz | Crystalline |
        | Redstone | Charred, Vibrant, Tough, Dusty |
        | Sulfur | Vibrant, Tough, Dusty |
        | Tin | Metallic |
        | Zinc | Vibrant, Metallic |

    === "**Tier 2**"

        | Makes | Traits |
        |---|---|
        | Coal | Charred, Crystalline, Coarse |
        | Gold | Tough, Metallic, Shiny |
        | Pentlandite | Vibrant, Tough, Metallic, Coarse |
        | Realgar | Charred, Vibrant, Tough, Crystalline, Coarse |
        | Ruby | Charred, Vibrant, Tough, Crystalline, Shiny |
        | Sapphire | Vibrant, Crystalline, Shiny |
        | Silver | Fluorescent, Metallic, Shiny |
        | Sodalite | Charred, Vibrant, Metallic, Coarse |

    === "**Tier 3**"

        | Makes | Traits |
        |---|---|
        | Apatite | Vibrant, Crystalline, Illuminating |
        | Certus Quartz | Charred, Vibrant, Tough, Fluorescent, Crystalline, Shiny, Illuminating |
        | Chromite | Tough, Fluorescent, Metallic, Shiny, Mineralic |
        | Cobaltite | Charred, Vibrant, Metallic, Shiny, Mineralic |
        | Lepidolite | Charred, Vibrant, Tough, Metallic, Coarse, Mineralic |
        | Magnesite | Metallic, Coarse, Mineralic |
        | Monazite | Charred, Tough, Fluorescent, Crystalline, Illuminating |
        | Pyrochlore | Vibrant, Metallic, Coarse, Mineralic |
        | Pyrolusite | Charred, Fluorescent, Metallic, Coarse, Mineralic |
        | Rare Earth | Vibrant, Fluorescent, Dusty, Shiny, Illuminating, Mineralic |
        | Spessartine | Vibrant, Tough, Crystalline, Illuminating |
        | Topaz | Vibrant, Tough, Crystalline, Shiny, Illuminating |
        | Vanadium Magnetite | Charred, Metallic, Shiny, Mineralic |

    === "**Tier 4**"

        | Makes | Traits |
        |---|---|
        | Barite | Tough, Metallic, Coarse, Mineralic, Sulfuric |
        | Beryllium | Vibrant, Metallic, Coarse, Mineralic, Aetheric |
        | Bornite | Vibrant, Metallic, Shiny, Mineralic, Sulfuric |
        | Cassiterite | Tough, Metallic, Coarse, Mineralic, Aetheric |
        | Chalcopyrite | Fluorescent, Metallic, Coarse, Mineralic, Sulfuric |
        | Ender Air | Fluorescent, Crystalline, Illuminating, Aetheric |
        | Nether Air | Charred, Crystalline, Illuminating, Sulfuric |
        | Pollucite | Fluorescent, Metallic, Shiny, Mineralic, Aetheric |
        | Tantalite | Charred, Metallic, Shiny, Mineralic, Aetheric |
        | Zavaritskite | Charred, Metallic, Shiny, Mineralic, Sulfuric |

    === "**Tier 5**"

        | Makes | Traits |
        |---|---|
        | Basalz | Tough, Dusty, Shiny, Illuminating, Aetheric, Energetic |
        | Bastnasite | Charred, Metallic, Coarse, Mineralic, Aetheric, Adaptive |
        | Bauxite | Vibrant, Tough, Metallic, Coarse, Mineralic, Sulfuric, Adaptive |
        | Blaze | Charred, Dusty, Shiny, Illuminating, Aetheric, Energetic |
        | Blitz | Fluorescent, Dusty, Shiny, Illuminating, Aetheric, Energetic |
        | Blizz | Vibrant, Dusty, Shiny, Illuminating, Aetheric, Energetic |
        | Ilmenite | Charred, Tough, Metallic, Coarse, Mineralic, Sulfuric, Energetic |
        | Molybdenite | Vibrant, Fluorescent, Dusty, Shiny, Mineralic, Sulfuric, Adaptive |
        | Pitchblende | Charred, Vibrant, Dusty, Coarse, Mineralic, Sulfuric, Energetic |
        | Sheldonite | Tough, Metallic, Shiny, Mineralic, Sulfuric, Adaptive |
        | Tungstate | Vibrant, Tough, Fluorescent, Metallic, Coarse, Mineralic, Aetheric, Adaptive |

    === "**Tier 6**"

        | Makes | Traits |
        |---|---|
        | Debris | Charred, Tough, Metallic, Coarse, Mineralic, Sulfuric, Adaptive, Apothic |
        | Naquadah | Charred, Tough, Metallic, Crystalline, Shiny, Mineralic, Sulfuric, Energetic, Apothic |

    === "**Tier 7**"

        | Makes | Traits |
        |---|---|
        | Celestine | Vibrant, Fluorescent, Dusty, Coarse, Mineralic, Aetheric, Adaptive, Siliceous |
        | Crookesite | Tough, Fluorescent, Dusty, Shiny, Mineralic, Sulfuric, Adaptive, Siliceous |
        | Einsteinium 253 | Tough, Dusty, Shiny, Illuminating, Sulfuric, Energetic, Decaying |
        | Fermium 257 | Vibrant, Dusty, Shiny, Illuminating, Aetheric, Adaptive, Decaying |
        | Kitkaite | Fluorescent, Dusty, Coarse, Mineralic, Aetheric, Adaptive, Siliceous |
        | Lautarite | Charred, Vibrant, Dusty, Coarse, Illuminating, Aetheric, Energetic, Apothic, Siliceous |
        | Neptunium 237 | Charred, Vibrant, Dusty, Shiny, Illuminating, Sulfuric, Adaptive, Apothic, Decaying |
        | Plutonium 241 | Charred, Vibrant, Tough, Dusty, Shiny, Illuminating, Sulfuric, Energetic, Apothic, Decaying |
        | Titanite | Metallic, Shiny, Mineralic, Aetheric, Energetic, Siliceous |
        | Xenotime | Vibrant, Tough, Crystalline, Shiny, Illuminating, Sulfuric, Energetic, Apothic, Siliceous |
        | Zapolite | Charred, Vibrant, Fluorescent, Metallic, Coarse, Mineralic, Sulfuric, Adaptive, Apothic, Siliceous |

    === "**Tier 8**"

        | Makes | Traits |
        |---|---|
        | Adamantine | Charred, Fluorescent, Metallic, Shiny, Illuminating, Sulfuric, Energetic, Siliceous, Infernal |
        | Ancient-Netherite | Charred, Tough, Metallic, Coarse, Mineralic, Sulfuric, Adaptive, Apothic, Siliceous, Infernal |
        | Atomic Nether Sludge | Charred, Vibrant, Tough, Dusty, Coarse, Mineralic, Sulfuric, Energetic, Apothic, Decaying, Infernal |
        | Calamatium | Charred, Metallic, Shiny, Illuminating, Aetheric, Adaptive, Apothic, Decaying, Infernal |
        | Estalt | Charred, Vibrant, Tough, Metallic, Shiny, Mineralic, Sulfuric, Energetic, Siliceous, Infernal |
        | Isovol | Charred, Vibrant, Metallic, Shiny, Illuminating, Aetheric, Adaptive, Decaying, Infernal |
        | Mythril | Charred, Tough, Metallic, Shiny, Illuminating, Sulfuric, Adaptive, Apothic, Siliceous, Infernal |
