---
title: "Bacteria"
author: SSWheatley
---

# Bacteria
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Bacteria turn water, sugar and Biomass into **hydrocarbons**, such as Ethanol, Benzene and Ethylene. You can start once you reach **Abydos**.

## The steps

1. **Find** a Dormant Bacteria Colony. Abydos temple loot rooms have a 15% chance of one.
2. **Wake** it in a [Bacterial Runic Mutator](../Multiblocks/ZPM-and-UV/Bacterial-Runic-Mutator.md). You get a random type with random stats.
3. **Change** its type in the same machine until you have the one you want.
4. **Breed** it in a [Bacterial Breeding Vat](../Multiblocks/ZPM-and-UV/Bacterial-Breeding-Vat.md) for better stats and more copies.
5. **Harvest** it in a [Bacterial Hydrocarbon Harvester](../Multiblocks/ZPM-and-UV/Bacterial-Hydrocarbon-Harvester.md).

## Types

| Colony | Can make | Super output |
|---|---|---|
| **Fermentibacter Solvatis** | Ethanol, Acetic Acid, Methanol | Fermentibacter Solvis |
| **Xylopseudomonas Creosotica** | Creosote, Naphthalene, Phenol | Xylopseudomonas Creosotica |
| **Petrospirillum Solvans** | Benzene, Ethane, Acetone | Petrospirillum Solvans |
| **Octanivorax Sorbitolens** | Octane, Sorbitol, Butane | Octanivorax Sorbitolens |
| **Bituminimonas Combustilis** | Toluene, Butadiene, Propene | Bituminimonas Combustilis |
| **Carbanogasibacter Volatilis** | Methane, Butene, Ethylene | Carbanogasibacter Volatilis |

Every colony makes all three of its fluids. Its **affinities** decide which one you get most of.

## Stats

Each stat goes from 1 to 5.

| Stat | You want it | Why |
|---|---|---|
| **Production** | High | More of every output |
| **Metabolism** | Low | Uses less Biomass and Sugar |
| **Mutability** | High while breeding | Bigger changes to the other stats |

## Harvesting

One colony takes **8 s** at 65,536 EU/t (<ZPM>**ZPM**</ZPM>), with 1,000 mB Distilled Water.

=== "**You get**"

    | Output | For each point of Production | At 5 |
    |---|---|---|
    | Primary | 1,500 mB | 7,500 mB |
    | Super | 1,000 mB | 5,000 mB |
    | Secondary | 750 mB | 3,750 mB |
    | Bacteria | 500 mB | 2,500 mB |
    | Tertiary | 250 mB | 1,250 mB |

=== "**It uses**"

    | Metabolism | Biomass | Sugar |
    |---|---|---|
    | 1 | 200 mB | 2 |
    | 2 | 400 mB | 4 |
    | 3 | 800 mB | 8 |
    | 4 | 1,600 mB | 16 |
    | 5 | 3,200 mB | 32 |

## Breeding

One colony makes **16 exact copies** and **16 with changed stats**. Stats move by up to 2 points each time.

| Input | Time | EU/t |
|---|---|---|
| 1 colony, 8,000 mB Water, 2,000 mB Biostimulating Mixture | 90 s | 131,072 (<ZPM>**ZPM**</ZPM>) |

Keep the best one, breed it again, and repeat.

## Waking and changing

All of these run at 524,288 EU/t (<UV>**UV**</UV>).

| What it does | Fluids | Nether Star | Time |
|---|---|---|---|
| **Wake** a dormant colony | 32,000 mB Distilled Water, 8,000 mB Naquadria | Uses 1 | 60 s |
| **New stats and affinities**, same type | 8,000 mB Distilled Water, 400 mB Enriched Naquadah | 10% chance to use 1 | 20 s |
| **New everything**, random type | 8,000 mB Distilled Water, Naquadria | 10% chance to use 1 | 32 s |

!!! tip
    Get the **type** first, then the **affinities**, and breed for **stats** last. Changing the type or affinities rolls new stats.
