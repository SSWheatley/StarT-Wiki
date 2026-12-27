---
title: Abyssal Harvester
author: SSWheatley
---

# Abyssal Harvester (AH)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Abyssal Harvester pulls **abyssal fluids** out of the End.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Abyssal Harvesting |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 13 wide, 17 tall, 13 deep |

## Good to know

- **Saturation** goes up by 0.55% every 5 seconds, to at most 120%. Each recipe takes off 5%.
- What you get depends on the saturation.
- Within 5% of **22.5%, 52.5% or 82.5%** it runs 2 recipes at once for free.
- A Redstone Variadic Interface can read the saturation.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Draneko Casing | 1 |
    | <UEV>**UEV**</UEV> Field Generator | 12 |
    | <UEV>**UEV**</UEV> Emitter | 2 |
    | <UEV>**UEV**</UEV> Sensor | 2 |
    | <UEV>**UEV**</UEV> Electric Pump | 8 |
    | UEPIC Chip | 176 |
    | Void Foil | 128 |
    | Indium-Tin-Lead-Cadmium Soldering Alloy | 57,600 mB |
    | Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 21,600 mB |
    | Dragon Breath | 500 mB |

    **Time:** 120 s | **Power:** 31,457,280 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UEV>**UEV**</UEV> Gas Collector in a Research Station at 7,864,320 EU/t with 216 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Draneko Casing | 351 positions (at least 80 casings) |
    | Mythrolic Drill Casing | 110 |
    | Starium Drill Casing | 46 |
    | Draco-Breath Resilient Fusion Glass | 16 |
    | Supreme Engine Intake Casing | 10 |
    | Enriched Naquadah Pipe Casing | 15 |
    | Void Frame | 128 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Buses and hatches for its recipes | as many as you need |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |
| Redstone Variadic Interface | up to 4 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
