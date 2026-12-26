---
title: Drilling Rigs
author: SSWheatley
---

# Drilling Rigs
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Drilling rigs pump **fluids** out of veins deep under the bedrock. They only need power, no **Drilling Fluid**. You can start at <MV>**MV**</MV>.

There is **no oil** to drill in this pack. The normal oil, gas, salt water and lava veins are removed, so you get your oil from **pyrolysis** instead. Veins only exist in the **Nether** and on **Abydos**.

## Drilling Rigs

A rig pumps from the vein under the chunk it stands in, once per second.

| Rig | Tier | Multiplier | Overclocked | EU/t | Overclocked EU/t | Vein wear |
|---|---|---|---|---|---|---|
| **Advanced Fluid Drilling Rig** | <MV>**MV**</MV> | 1x | 1.5x | 120 | 480 | 100% |
| **Advanced Fluid Drilling Rig II** | <HV>**HV**</HV> | 16x | 24x | 480 | 1,920 | 50% |
| **Advanced Fluid Drilling Rig III** | <EV>**EV**</EV> | 64x | 96x | 1,920 | 7,680 | 12.5% |
| **Elite Fluid Drilling Rig III** | <ZPM>**ZPM**</ZPM> | 256x | 384x | 122,880 | 491,520 | about 1.6% |

**Vein wear** is how fast a rig drains a vein compared to the first rig, per run. Better rigs are much kinder to your veins.

The tier is what the rig runs on. The better rigs need higher tier parts to build: <EV>**EV**</EV> for the Advanced II, <LuV>**LuV**</LuV> for the Advanced III and <UV>**UV**</UV> for the Elite III.

| Rig | Casing | Frame |
|---|---|---|
| **Advanced** | Solid Steel Machine Casing | Steel |
| **Advanced II** | Stable Titanium Machine Casing | Titanium |
| **Advanced III** | Robust Tungstensteel Machine Casing | Tungstensteel |
| **Elite III** | Reinforced Enriched Naquadah Machine Casing | Enriched Naquadah |

Hatches:

- **1 or 2 Energy Hatches**
- Only **one Output Hatch**, so keep it emptied

!!! warning "Use a big enough Output Hatch"
    The hatch needs room for a full second of fluid, or the rig stops. This matters most for Lava: an Advanced III can pump up to 1,536,000 mB/s, which needs a normal <UV>**UV**</UV> Output Hatch (2,048,000 mB).

!!! tip
    Power a rig **one tier higher** than its own to get **1.5x** the fluid. Going higher than that does nothing extra.

## Building a Rig

!!! abstract "Rig Recipes"

    === "**Advanced**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Assembler** | 1 MV Machine Hull, 4 Steel Frames, 4 MV circuits, 4 MV Electric Motors, 4 MV Electric Pumps, 4 Vanadium Steel Gears, circuit 2 | 20 s | <MV>**MV**</MV> (120) |

    === "**Advanced II**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Assembler** | 1 EV Machine Hull, 4 Titanium Frames, 4 EV circuits, 4 EV Electric Motors, 4 EV Electric Pumps, 4 Tungsten Carbide Gears, circuit 2 | 20 s | <EV>**EV**</EV> (1,920) |

    === "**Advanced III**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Assembler** | 1 LuV Machine Hull, 4 Tungstensteel Frames, 4 LuV circuits, 4 LuV Electric Motors, 4 LuV Electric Pumps, 4 Osmiridium Gears, circuit 2 | 20 s | <LuV>**LuV**</LuV> (30,720) |

    === "**Elite III**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Assembly Line** | 1 UV Machine Hull, 4 Enriched Naquadah Frames, 4 UV circuits, 4 UV Electric Motors, 4 UV Electric Pumps, 4 Naquadah Alloy Gears, 1,872 mB Soldering Alloy | 20 s | <UV>**UV**</UV> (245,760) |

The Elite rig also needs **Station research** of an Advanced Fluid Drilling Rig III.

## Finding a Vein

Use an **Advanced Prospector** (<HV>**HV**</HV>) or **Super Prospector** (<LuV>**LuV**</LuV>) to scan the chunks around you for fluids. A formed rig also shows its fluid and rate on its screen.

- A vein covers **8x8 chunks** and holds **one fluid**.
- Each chunk gets its own random **base yield** between the min and max, in mB per second.
- The rig's multiplier is applied on top.
- The yield slowly drops as the chunk is drained, but never below the **depleted** yield.

For example, a **Lava** vein has a base yield of 16,000 to 24,000 mB/s. With an **Advanced Fluid Drilling Rig III** (64x), a fresh chunk gives **1,024,000 to 1,536,000 mB/s**. Fully drained, it still gives **768,000 mB/s**.

## Veins

Chance is how likely a vein in that dimension is to be this fluid. Yields are before the rig's multiplier.

!!! abstract "Veins"

    === "**Nether**"

        | Fluid | Chance | Base yield (mB/s) | Depleted (mB/s) |
        |---|---|---|---|
        | Lava | 50% | 16,000 to 24,000 | 12,000 |
        | Debris-Rich Nether Magma | 25% | 240 to 720 | 180 |
        | Highly Unstable Nether Magma | 15% | 960 to 1,280 | 720 |
        | Crude Infernal Concentrate | 10% | 360 to 640 | 320 |

    === "**Abydos**"

        | Fluid | Chance | Base yield (mB/s) | Depleted (mB/s) |
        |---|---|---|---|
        | Abydos-Refractory Dense Magma | 28% | 400 to 540 | 380 |
        | Abydos-Naquadite Dense Magma | 28% | 400 to 540 | 380 |
        | Abydos-Reactivity Dense Magma | 25% | 400 to 540 | 380 |
        | Gritty Akreyrium | 19% | 360 to 640 | 320 |

## What the Fluids Are For

This is only the first step for each fluid. The tier is what that recipe needs.

!!! abstract "Fluid Uses"

    === "**Nether**"

        | Fluid | Machine | Tier | Makes |
        |---|---|---|---|
        | Lava | Anything that uses lava | Any | Lava needs no extra processing |
        | Debris-Rich Nether Magma | **Centrifuge** | <UEV>**UEV**</UEV> | Lava, Debris and Ancient Debris |
        | Highly Unstable Nether Magma | **Cyclonic Sifter** | <UEV>**UEV**</UEV> | Mystical Nether Magma and Deactivated Nether Dust |
        | Crude Infernal Concentrate | **Cyclonic Sifter** | <UHV>**UHV**</UHV> | Infernal Concentrate for the **Hellforge** |

    === "**Abydos**"

        | Fluid | Machine | Tier | Makes |
        |---|---|---|---|
        | Any Abydos dense magma (25,000 mB) | **Cyclonic Sifter** | <ZPM>**ZPM**</ZPM> | 16,000 mB of its Dense Residue and 1 Abydos Magma Slag |
        | Any Abydos dense magma (300,000 mB) | **Molten Destabiliser** | <UV>**UV**</UV> | Raw ores and Lava |
        | Gritty Akreyrium | **Cyclonic Sifter** | <UHV>**UHV**</UHV> | Crystalline, Amorphous and Lepton-Sparse Akreyrium |

For the dense magmas, the **Cyclonic Sifter** route gets you more ores. Put 60,000 mB of the residue in the **Molten Destabiliser** (<UV>**UV**</UV>) to turn it into raw ores and Molten Ore Mixture. Going straight into the Destabiliser is simpler but gives fewer ores.

The **Cyclonic Sifter** also needs a mesh, which has a small chance to be used up each run: **Netherite Reinforced Mesh** for the Abydos fluids and **Ancient-Netherite Reinforced Mesh** for the Nether ones.

**Gritty Akreyrium** is also used to build the **Cyclonic Sifter** and **Molten Destabiliser**.
