---
title: Void Extraction
author: SSWheatley
---

# Void Extraction
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Void extraction gets you **ores** and **ore fluids** out of the void. Nothing gets mined, all you need is **Drilling Fluid** and power. You can start at <LV>**LV**</LV>.

There are two machines:

- **Void Extractor** (VET) at <LV>**LV**</LV>
- **Void Excavator** (VEC) at <LuV>**LuV**</LuV>

## Drilling Fluid

Make it in a **Mixer**. Distilled water is a bit faster.

!!! abstract "Drilling Fluid"

    === "**Water**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Mixer** | 1 Stone Dust, 20 mB Lubricant, 4,980 mB Water | 5,000 mB Drilling Fluid | 3.2 s | 16 |

    === "**Distilled Water**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Mixer** | 1 Stone Dust, 20 mB Lubricant, 4,980 mB Distilled Water | 5,000 mB Drilling Fluid | 2.4 s | 16 |

## Void Extractor

One run takes **5,000 mB Drilling Fluid**, 32 s, at <LV>**LV**</LV> (30 EU/t).

The ores are chance outputs. Each overclock tier above <LV>**LV**</LV> adds the bonus chance, up to 100%.

!!! abstract "Void Extraction"

    === "**Ores**"

        | Output | Chance | Bonus per tier |
        |---|---|---|
        | 2 Raw Coal | 40% | +10% |
        | 2 Raw Gold | 40% | +7.5% |
        | 1 Raw Sodalite | 30% | +10% |
        | 3 Raw Pentlandite | 30% | +5% |
        | 1 Raw Realgar | 60% | +12% |
        | 2 Raw Silver | 35% | +7.5% |

    === "**Fluids**"

        | Output | Amount | Chance |
        |---|---|---|
        | Rare Ore Residue | 400 mB | Every run |
        | Raw Ore Slurry | 600 mB | Every run |

Hatches:

- Only **one Energy Hatch**
- Up to **2 Output Buses** and **2 Output Hatches**. Use both of each so you have enough space.

!!! tip
    Keep the fluids, they give you more and rarer materials later. Until then, store or void them so the machine doesn't stop.

## Void Excavator

The **Void Excavator** runs the same recipe as the Void Extractor, but it also takes a **Parallel Hatch**, up to **2 Energy Hatches** and has **batch mode**. It fits up to **4 Output Buses** and **4 Output Hatches**.

It also has its own fluids-only recipe, **Aqueous Void Excavation**:

!!! abstract "Aqueous Void Excavation"

    === "**Fluids**"

        | Input | Output | Time | EU/t |
        |---|---|---|---|
        | 25,000 mB Drilling Fluid | 4,000 mB Rare Ore Residue, 6,000 mB Raw Ore Slurry | 16 s | <EV>**EV**</EV> (1,920) |

That is 10x the fluids for 5x the Drilling Fluid, so half the Drilling Fluid per mB.

## Processing the Fluids

```mermaid { data-search-exclude }
flowchart LR
    %%{init: { 'theme': 'neutral', 'themeVariables': { 'edgeLabelBackground': 'transparent', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'labelBkgBackground' : 'transparent' }}}%%

    A[Rare Ore Residue] --> B[Sludges]
    A --> C[Raw Ore Slurry]
    C --> D[Mixed Mineral Residue]
    C --> E[Molten Ore Mixture]
    D --> F[Sulfuric and Oxygenous Mineral Mixtures]
    E --> G[Molten Ores]
    G --> H[Raw Ores]
```

### Rare Ore Residue

Electrolyze the residue into four sludges, then centrifuge each one.

!!! abstract "Rare Ore Residue"

    === "**Residue**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Electrolyzer** | <LV>**LV**</LV> | 1,000 mB Rare Ore Residue | 1 each of Chromite, Rare Earth, Vanadium Magnetite and Cobaltite Sludge, 250 mB Raw Ore Slurry |

    === "**Sludges**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Centrifuge** | <MV>**MV**</MV> | 1 Chromite Sludge | 2 Chromite Dust, 1 Rare Metallic Residue |
        | **Centrifuge** | <MV>**MV**</MV> | 1 Rare Earth Sludge | 2 Rare Earth Dust, 1 Rare Metallic Residue |
        | **Centrifuge** | <MV>**MV**</MV> | 1 Vanadium Magnetite Sludge | 2 Vanadium Magnetite Dust, 1 Rare Metallic Residue |
        | **Centrifuge** | <MV>**MV**</MV> | 1 Cobaltite Sludge | 2 Cobaltite Dust, 1 Rare Metallic Residue |

    === "**Metallic Residue**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Electrolyzer** | <MV>**MV**</MV> | 1 Rare Metallic Residue | 2 Calcite Dust, 1 Silver Dust |

### Raw Ore Slurry

!!! abstract "Raw Ore Slurry"

    === "**Slurry**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Centrifuge** | <MV>**MV**</MV> | 1,000 mB Raw Ore Slurry | 1 each of Crushed Lepidolite, Pyrochlore, Pyrolusite and Magnesite Ore, 750 mB Mixed Mineral Residue, 250 mB Molten Ore Mixture |

### Mineral Mixtures

!!! abstract "Mineral Mixtures"

    === "**Mixed Residue**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Electrolyzer** | <HV>**HV**</HV> | 1,000 mB Mixed Mineral Residue | 1 each of Crushed Beryllium and Zavaritskite Ore, 400 mB Sulfuric Mineral Mixture, 600 mB Oxygenous Mineral Mixture |

    === "**Sulfuric**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Centrifuge** | <HV>**HV**</HV> | 500 mB Sulfuric Mineral Mixture | 1 each of Crushed Barite, Chalcopyrite and Bornite Ore |

    === "**Oxygenous**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Centrifuge** | <HV>**HV**</HV> | 500 mB Oxygenous Mineral Mixture | 1 each of Crushed Tantalite, Pollucite and Cassiterite Ore |

### Molten Ore Mixture

Distill the mixture, then use an **Autoclave** to turn each molten ore into its raw ore.

!!! abstract "Molten Ore Mixture"

    === "**Distillation**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Distillation Tower** | <EV>**EV**</EV> | 10,000 mB Molten Ore Mixture | 1 Metal Mixture Dust, 1,500 mB Molten Bauxite, 1,250 mB Molten Pitchblende, 1,000 mB Molten Molybdenite, 1,000 mB Molten Ilmenite, 1,000 mB Molten Bastnasite, 2,000 mB Molten Tungstate, 2,250 mB Molten Sheldonite |

    === "**Autoclave**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Autoclave** | <HV>**HV**</HV> | 1 Stone Dust, 500 mB of a molten ore | 1 raw ore of that type |

    === "**Molten Destabiliser**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Molten Destabiliser** | <LuV>**LuV**</LuV> | 40,000 mB Molten Ore Mixture | 4 Metal Mixture Dust, 12 Raw Bauxite, 10 Raw Pitchblende, 8 Raw Molybdenite, 8 Raw Ilmenite, 8 Raw Bastnasite, 16 Raw Tungstate, 18 Raw Sheldonite, 40,000 mB Lava |

    === "**Extra Mixture**"

        | Machine | Tier | Input | Output |
        |---|---|---|---|
        | **Mixer** | <EV>**EV**</EV> | 32,000 mB Lava, 32 Stone Dust, 16 crushed ores (any) | 6,000 mB Molten Ore Mixture |
        | **Mixer** | <IV>**IV**</IV> | 48,000 mB Lava, 48 Stone Dust, 2 Metal Mixture Dust | 20,000 mB Molten Ore Mixture |

The **Molten Destabiliser** does the distilling and autoclaving in one step, so you can skip the Autoclaves. You can build it around <UV>**UV**</UV>.

## What You Can Get

This is where each ore or dust first shows up if you process the fluids as soon as you can.

- <LV>**LV**</LV>
    - Coal, Gold, Sodalite, Pentlandite, Realgar, Silver

- <MV>**MV**</MV>
    - Chromite, Rare Earth, Vanadium Magnetite, Cobaltite, Calcite
    - Lepidolite, Pyrochlore, Pyrolusite, Magnesite

- <HV>**HV**</HV>
    - Beryllium, Zavaritskite, Barite, Chalcopyrite, Bornite, Tantalite, Pollucite, Cassiterite

- <EV>**EV**</EV>
    - Bauxite, Pitchblende, Molybdenite, Ilmenite, Bastnasite, Tungstate, Sheldonite
