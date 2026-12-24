---
title: PEDOT:PSS
author: SSWheatley
description: The plastic with the longest name.
---

# Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate (PEDOT:PSS)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

PEDOT:PSS is a late-game plastic. The line has recipes up to <UHV>**UHV**</UHV> power, and two steps need a **Sterile Cleanroom**. You use it for <UHV>**UHV**</UHV> solar parts, <UEV>**UEV**</UEV> and <UIV>**UIV**</UIV> component parts, and big batches of circuit boards.

## What you need

- **Advanced Synthesis Plant** (ASP) for the two **Ordered Chemistry** recipes. It is built from a <ZPM>**ZPM**</ZPM> hull and <UV>**UV**</UV> circuits. The **True Synthesis Array** also runs them.
- **Large Chemical Reactor**, **Fluid Heater**, **Mixer**, **Distillery** and **Chemical Bath**
- A **Cleanroom** for most steps, a **Sterile Cleanroom** for two of them (the Mixer and the PEDOT step)

## The line

```mermaid { data-search-exclude }
flowchart TD
    %%{init: { 'theme': 'neutral', 'themeVariables': { 'edgeLabelBackground': 'transparent', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'labelBkgBackground' : 'transparent' }}}%%

    SORB["Sorbitol"] --> HEAT["Fluid Heater"]
    HEAT -- Sorbitan --> ESTER["Large Chemical Reactor<br />Sorbitan Monoester"]
    ESTER -- Sorbitan Monoester --> POLY["Mixer<br />Polysorbate 20"]

    BUT["1,4-Butanediol"] --> THIO["Large Chemical Reactor<br />Thiophene"]
    THIO -- Thiophene Dust --> EDOT["Advanced Synthesis Plant<br />EDOT"]

    BC["Benzoyl Chloride"] --> BP["Large Chemical Reactor<br />Benzoyl Peroxide"]
    BP -- Benzoyl Peroxide Dust --> PSS["Advanced Synthesis Plant<br />PSS"]

    EDOT -- EDOT --> PEDOT["Large Chemical Reactor<br />PEDOT"]
    PEDOT -- PEDOT --> DOPE["Large Chemical Reactor<br />Doping"]
    PSS -- PSS --> DOPE
    DOPE -- Solution --> DIST["Distillery<br />Paste"]
    DIST -- Paste Dust --> BATH["Chemical Bath"]
    POLY -- Polysorbate 20 --> BATH
    BATH --> OUT["PEDOT:PSS"]
```

Every machine below needs a **Cleanroom** unless it says otherwise.

## Polysorbate 20

You need this for the last step. **Sorbitol** comes from the **Octanivorax Sorbitolens** bacteria. Electrolyse it and you get Octane, Sorbitol and Butane.

!!! abstract "Polysorbate 20"

    === "**Steps**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Fluid Heater** (circuit 6, no cleanroom) | 500 mB Sorbitol | 450 mB Sorbitan, 2,456 mB Steam | 6 s | 122,880 (<ZPM>**ZPM**</ZPM>) |
        | **Large Chemical Reactor** | 1,200 mB Sorbitan, 2,675 mB Seed Oil, 1,500 mB Sulfuric Acid | 1,000 mB Sorbitan Monoester, 1,500 mB Diluted Sulfuric Acid | 43.2 s | 245,760 (<UV>**UV**</UV>) |
        | **Mixer** (**Sterile Cleanroom**) | 100 mB Sorbitan Monoester, 2,000 mB Ethylene Glycol | 100 mB Polysorbate 20 | 10.75 s | 983,040 (<UHV>**UHV**</UHV>) |

## EDOT

EDOT is the **3,4-Ethylenedioxythiophene** fluid. It needs Thiophene, 1,2-Dibromoethane and Dimethylformamide.

!!! abstract "EDOT"

    === "**Parts**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Large Chemical Reactor** (no cleanroom) | 1,000 mB 1,4-Butanediol, 4,000 mB Phosphoric Acid, 2 Sulfur Dust | 9 Thiophene Dust, 1,000 mB Sulfuric Acid, 2,000 mB Pyrophosphoric Acid, 8,000 mB Hydrogen | 32.7 s | 491,520 (<UV>**UV**</UV>) |
        | **Chemical Reactor** or **Large Chemical Reactor** (no cleanroom) | 1,000 mB Ethylene, 2,000 mB Bromine, 250 mB Iron III Chloride (not used up) | 1,000 mB 1,2-Dibromoethane | 16.2 s | 960 (<EV>**EV**</EV>) |
        | **Chemical Reactor** or **Large Chemical Reactor** (no cleanroom) | 1,000 mB Dimethylamine, 1,000 mB Formic Acid | 1,000 mB Dimethylformamide, 1,000 mB Water | 28.35 s | 30,720 (<LuV>**LuV**</LuV>) |

    === "**EDOT**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Advanced Synthesis Plant** | Layer 1: 9 Thiophene Dust, 1,000 mB 1,2-Dibromoethane, 2,000 mB Dimethylformamide. Layer 2: 6 Potassium Carbonate Dust, 6 Sodium Hydroxide Dust, 1,000 mB Sulfuric Acid, 1,000 mB Carbon Monoxide | 2,000 mB EDOT, 1,000 mB Ethane, 4 Potassium Bromide Dust, 8 Sodium Nitrite Dust | 12.1 s | 61,440 (<ZPM>**ZPM**</ZPM>) |

Ordered Chemistry recipes have **layers**. The first layer goes in, then the second.

## PSS

PSS is **Polystyrene Sulfonate**. It needs Benzoyl Peroxide and Chlorosulfonic Acid. You can make Benzoyl Chloride in the [PEEK](/StarT-Wiki/Chemical-Lines/Plastics/PEEK/) line.

!!! abstract "PSS"

    === "**Parts**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Large Chemical Reactor** (no cleanroom) | 2,000 mB Benzoyl Chloride, 5 Calcium Hydroxide Dust | 28 Benzoyl Peroxide Dust, 1 Calcium Dust, 2,000 mB Hydrogen Chloride | 22.55 s | 122,880 (<ZPM>**ZPM**</ZPM>) |
        | **Chemical Reactor** or **Large Chemical Reactor** (no cleanroom) | 500 mB Hydrogen Chloride, 500 mB Sulfur Trioxide | 500 mB Chlorosulfonic Acid | 17.6 s | 1,920 (<EV>**EV**</EV>) |

    === "**PSS**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Advanced Synthesis Plant** | Layer 1: 14 Benzoyl Peroxide Dust, 500 mB Chlorosulfonic Acid. Layer 2: 7 Sodium Bisulfate Dust, 875 mB Styrene, 500 mB Water | 1,500 mB Polystyrene Sulfonate, 500 mB Hydrogen Chloride, 500 mB Ethenone, 6 Sodium Bicarbonate Dust | 6.95 s | 61,440 (<ZPM>**ZPM**</ZPM>) |

## Making PEDOT:PSS

Four steps. The first one needs a **Sterile Cleanroom**.

!!! abstract "PEDOT:PSS"

    === "**1. PEDOT**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Large Chemical Reactor** (**Sterile Cleanroom**) | 500 mB EDOT, 1,000 mB Ethanol, 1,500 mB Sulfur Trioxide, 6 Sugar, 1 Ferric Nitrate Dust (not used up) | 1,000 mB PEDOT, 1,500 mB Diluted Sulfuric Acid, 500 mB Ethylene Glycol, 1,000 mB Water | 6.3 s | 491,520 (<UV>**UV**</UV>) |

        Ferric Nitrate Dust comes from 3,000 mB Nitric Acid and 1 Iron Dust in a **Chemical Reactor** or **Large Chemical Reactor**. You get 10 dust and 3,000 mB Hydrogen. 14.45 s, 1,920 EU/t (<EV>**EV**</EV>), no cleanroom.

    === "**2. Doping**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Large Chemical Reactor** | 1,000 mB PEDOT, 375 mB Polystyrene Sulfonate, 2,000 mB Water | 1,000 mB PEDOT:PSS Solution | 15.8 s | 15,360 (<LuV>**LuV**</LuV>) |

    === "**3. Paste**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Distillery** | 1,000 mB PEDOT:PSS Solution | 1 PEDOT:PSS Paste Dust, 2,000 mB Distilled Water | 9 s | 3,840 (<IV>**IV**</IV>) |

    === "**4. Finish**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Chemical Bath** | 6 PEDOT:PSS Paste Dust, 480 mB Polysorbate 20 | 864 mB PEDOT:PSS | 4.1 s | 1,966,080 (<UHV>**UHV**</UHV>) |

One finish run needs a lot of fluid behind it:

!!! abstract "For 864 mB PEDOT:PSS"

    | You need | Which is |
    |---|---|
    | 6 Paste Dust | 6,000 mB Solution |
    | 6,000 mB Solution | 6,000 mB PEDOT, 2,250 mB Polystyrene Sulfonate, 12,000 mB Water |
    | 6,000 mB PEDOT | 3,000 mB EDOT, 6,000 mB Ethanol, 9,000 mB Sulfur Trioxide, 36 Sugar |
    | 480 mB Polysorbate 20 | 480 mB Sorbitan Monoester, 9,600 mB Ethylene Glycol |

The PEDOT step gives back 3,000 mB Ethylene Glycol over those six runs. Use it for the Mixer.

## Shortcut

The **Bacteria Synthesizer** makes it straight from bacteria. One run gives **864 mB PEDOT:PSS** in 5.85 s at 41,943,040 EU/t (<UXV>**UXV**</UXV>).

!!! abstract "Bacteria Synthesizer"

    | Input |
    |---|
    | 11,250 mB Bituminimonas Combustilis |
    | 9,750 mB Fermentibacter Solvis |
    | 7,500 mB Petrospirillum Solvans |
    | 4,250 mB Carbanogasibacter Volatilis |
    | 25 mB Bromine |
    | 1 Sulfur Dust, 6 Sugar |

## Uses of PEDOT:PSS

!!! abstract "Uses"

    === "**Components**"

        - <UEV>**UEV**</UEV> and <UIV>**UIV**</UIV> component parts use it as their plastic.
        - <UHV>**UHV**</UHV> photovoltaic cells take 144 mB each.

    === "**Circuit boards**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Chemical Reactor** | 1 PEDOT:PSS Plate, 4 Copper Foil, 250 mB Sulfuric Acid | 32 Plastic Circuit Boards | 25 s | 10 |

        PEEK only gives 16 boards from the same recipe.

    === "**Fibres**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Autoclave** | 32 Carbon Dust, 9 mB PEDOT:PSS | 128 Carbon Fibres | 1.85 s | 30,720 (<LuV>**LuV**</LuV>) |
        | **Autoclave** | 4 Naquadic Netherite Dust, 9 mB PEDOT:PSS | 1 Naquadic Netherite Fibre, +80% chance of a second | 7.4 s | 983,040 (<UHV>**UHV**</UHV>) |
