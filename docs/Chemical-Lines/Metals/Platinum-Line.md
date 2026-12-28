---
title: "Platinum Line"
author: SSWheatley
---

# Platinum Line
<small>**Guide by:** SSWheatley</small>

!!! quote ""

One ore gives you **six metals**: Platinum, Palladium, Rhodium, Ruthenium, Iridium and Osmium. You need this line from <EV>**EV**</EV>, first for **Ruthenium**.

```mermaid { data-search-exclude }
flowchart LR
    A[Purified ore] --> B[Platinum Group Sludge]
    B --> C[Raw Platinum] --> P[Platinum]
    B --> D[Raw Palladium] --> Q[Palladium]
    B --> E[Inert Metal Mixture] --> R[Ruthenium and Rhodium]
    B --> F[Rarest Metal Mixture] --> S[Iridium and Osmium]
```

## 1. Make the sludge

Chemical Reactor, 2.5 s at <LV>**LV**</LV>, with **100 mB** [Nitric Acid](../Acids/Nitric-Acid.md) for each ore.

| Purified ore | Sludge | Also makes |
|---|---|---|
| **Sheldonite** | **4** | 1,000 mB Sulfuric Nickel Solution |
| Pentlandite | 2 | 1,000 mB Sulfuric Nickel Solution |
| Chalcopyrite, Chalcocite, Bornite or Tetrahedrite | 2 | 1,000 mB Sulfuric Copper Solution |

Pentlandite is the easy one to start with, as the [Void Extractor](../../Resources/Resource-Production-Machines-Lines/Void-Extraction.md) gives it at <LV>**LV**</LV>.

## 2. Split the sludge

| Machine | In | Out | Time | Tier |
|---|---|---|---|---|
| Mixer | 1,000 mB Nitric Acid, 2,000 mB [Hydrochloric Acid](../Acids/Hydrochloric-Acid.md) | 3,000 mB **Aqua Regia** | 1.5 s | <LV>**LV**</LV> |
| Centrifuge | 6 Platinum Group Sludge, 1,200 mB Aqua Regia | 3 Raw Platinum Powder, 3 Raw Palladium Powder, 2 Inert Metal Mixture, 1 Rarest Metal Mixture, 2 Platinum Sludge Residue | 25 s | <HV>**HV**</HV> |

## 3. Get the metals

!!! abstract "Recipes"

    === "**Platinum**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Electrolyzer | 3 Raw Platinum Powder | **1 Platinum**, 800 mB Chlorine | 5 s | <MV>**MV**</MV> |

    === "**Palladium**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Chemical Reactor | 5 Raw Palladium Powder, 1,000 mB Hydrochloric Acid | **1 Palladium**, 2 Ammonium Chloride | 10 s | <MV>**MV**</MV> |

    === "**Ruthenium and Rhodium**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Chemical Reactor | 6 Inert Metal Mixture, 1,500 mB Sulfuric Acid | 5 Ruthenium Tetroxide, 500 mB Rhodium Sulfate, 3,000 mB Hydrogen | 22.5 s | <EV>**EV**</EV> |
        | Chemical Reactor | 5 Ruthenium Tetroxide, 2 Carbon | **1 Ruthenium**, 2,000 mB Carbon Dioxide | 10 s | <MV>**MV**</MV> |
        | Electrolyzer | 1,000 mB Rhodium Sulfate | **2 Rhodium**, 3,000 mB Sulfur Trioxide, 3,000 mB Oxygen | 5 s | <MV>**MV**</MV> |

    === "**Iridium and Osmium**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Large Chemical Reactor | 7 Rarest Metal Mixture, 4,000 mB Hydrochloric Acid | 5 Iridium Metal Residue, 2,000 mB Acidic Osmium Solution, 3,000 mB Hydrogen | 20 s | <IV>**IV**</IV> |
        | Centrifuge | 5 Iridium Metal Residue | 4 Iridium Chloride, 1 Platinum Sludge Residue | 10 s | <MV>**MV**</MV> |
        | Chemical Reactor | 4 Iridium Chloride, 3,000 mB Hydrogen | **1 Iridium**, 3,000 mB Hydrochloric Acid | 5 s | <LV>**LV**</LV> |
        | Distillation Tower | 2,000 mB Acidic Osmium Solution | 5 Osmium Tetroxide, 1,000 mB Hydrochloric Acid, 1,000 mB Water | 20 s | <MV>**MV**</MV> |
        | Chemical Reactor | 5 Osmium Tetroxide, 8,000 mB Hydrogen | **1 Osmium**, 4,000 mB Water | 10 s | <LV>**LV**</LV> |

## The one step version

The [Chemical Plant](../../Multiblocks/UHV-and-UEV/Chemical-Plant.md) does the whole line in one recipe from <UHV>**UHV**</UHV>. It takes 24.3 s at 61,440 EU/t (<ZPM>**ZPM**</ZPM>).

| In | Out |
|---|---|
| 120 Platinum Group Sludge, 20,000 mB Aqua Regia | 20 Platinum, 12 Palladium, 7 Ruthenium, 7 Rhodium, 3 Osmium, 3 Iridium |
| 30 Purified Sheldonite Ore, 24,000 mB Aqua Regia | The same |

You also get back 8,000 mB Nitric Acid and 16,000 mB Hydrochloric Acid, so most of the acid can be used again.

!!! tip
    Send the leftover **Hydrochloric Acid**, **Hydrogen** and **Chlorine** back to the start. It saves a lot of acid.
