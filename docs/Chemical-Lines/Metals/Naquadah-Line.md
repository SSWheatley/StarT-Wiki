---
title: "Naquadah Line"
author: SSWheatley
---

# Naquadah Line
<small>**Guide by:** SSWheatley</small>

!!! quote ""

This line splits **Naquadah** into **Enriched Naquadah**, **Naquadria** and **Trinium**. You need it from <LuV>**LuV**</LuV>, and you never stop needing it, so automate it early.

## Getting Naquadah

Run a [Dimensional Destabiliser](../../Multiblocks/IV-and-LuV/Dimensional-Destabiliser.md):

| In | Out | Time | EU/t |
|---|---|---|---|
| 1 Nether Star Shard, 8,000 mB PCB Coolant | 20 Raw Naquadah, 9,600 mB Hot PCB Coolant | 60 s | 4,096 (<IV>**IV**</IV>) |

There is also an 80% chance of a Tiny Pile of Nether Star Dust.

## 1. Split it

Large Chemical Reactor, 30 s at <LuV>**LuV**</LuV>:

| In | Out |
|---|---|
| 6 Naquadah, 1,000 mB [Fluoroantimonic Acid](../Acids/Fluoroantimonic-Acid.md) | 2,000 mB Impure Enriched Naquadah Solution, 2,000 mB Impure Naquadria Solution, 4 Titanium Trifluoride |

## 2. Process each half

Both halves work the same way.

!!! abstract "Recipes"

    === "**Enriched Naquadah**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Centrifuge | 4,000 mB Impure Enriched Naquadah Solution | 3,000 mB Enriched Naquadah Solution, 3 Trinium Sulfide, 4 Antimony Trifluoride | 40 s | <IV>**IV**</IV> |
        | Mixer | 1,000 mB Enriched Naquadah Solution, 2,000 mB Sulfuric Acid | 3,000 mB Acidic Enriched Naquadah Solution | 5 s | <HV>**HV**</HV> |
        | Centrifuge | 3,000 mB Acidic Enriched Naquadah Solution | 6 Enriched Naquadah Sulfate, 2,000 mB Enriched Naquadah Waste, 500 mB Fluorine | 5 s | <HV>**HV**</HV> |
        | EBF, 7,000 K | 6 Enriched Naquadah Sulfate, 2,000 mB Hydrogen | **1 Hot Enriched Naquadah Ingot**, 1,000 mB Sulfuric Acid | 25 s | <IV>**IV**</IV> |

    === "**Naquadria**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | Centrifuge | 4,000 mB Impure Naquadria Solution | 3,000 mB Naquadria Solution, 2 Indium Phosphide, 1 Trinium Sulfide, 4 Antimony Trifluoride | 30 s | <IV>**IV**</IV> |
        | Mixer | 1,000 mB Naquadria Solution, 2,000 mB Sulfuric Acid | 3,000 mB Acidic Naquadria Solution | 5 s | <HV>**HV**</HV> |
        | Centrifuge | 3,000 mB Acidic Naquadria Solution | 6 Naquadria Sulfate, 2,000 mB Naquadria Waste, 500 mB Fluorine | 5 s | <HV>**HV**</HV> |
        | EBF, 9,000 K | 6 Naquadria Sulfate, 2,000 mB Hydrogen | **1 Hot Naquadria Ingot**, 1,000 mB Sulfuric Acid | 30 s | <ZPM>**ZPM**</ZPM> |

    === "**Trinium**"

        | Machine | In | Out | Time | Tier |
        |---|---|---|---|---|
        | EBF, 7,200 K | 2 Trinium Sulfide, 1 Zinc | **1 Hot Trinium Ingot**, 2 Zinc Sulfide | 37.5 s | <LuV>**LuV**</LuV> |

7,000 K needs **Naquadah** coils, and 9,000 K needs **Trinium** coils. See [Heating Coils](../../Guides/GregTech/Heating-Coils.md).

## 3. Use the waste

Distillation Tower, 15 s at <HV>**HV**</HV>:

| In | Out |
|---|---|
| 2,000 mB Enriched Naquadah Waste | 500 mB Sulfuric Acid, 250 mB Enriched Naquadah Solution, 100 mB Naquadria Solution, 50% chance of 1 Barium Sulfide |
| 2,000 mB Naquadria Waste | 500 mB Sulfuric Acid, 250 mB Naquadria Solution, 100 mB Enriched Naquadah Solution, 50% chance of 1 Gallium Sulfide |

!!! tip "Save the Antimony"
    The **Antimony Trifluoride** from the centrifuges goes straight back into Fluoroantimonic Acid. It pays for a lot of it.

## The one step version

The [Chemical Plant](../../Multiblocks/UHV-and-UEV/Chemical-Plant.md) does it all in one recipe from <UHV>**UHV**</UHV>. It takes 82.3 s at 61,440 EU/t (<ZPM>**ZPM**</ZPM>).

| In | Out |
|---|---|
| 12 Naquadah, 2,000 mB Fluoroantimonic Acid | 3 Enriched Naquadah, 3 Naquadria, 2 Trinium, 2 Antimony, 2 Indium Phosphide, 2 Titanium, 4,000 mB Hydrogen, 14,000 mB Fluorine |
