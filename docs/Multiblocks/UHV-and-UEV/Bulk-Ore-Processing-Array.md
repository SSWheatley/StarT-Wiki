---
title: Bulk Ore Processing Array
author: SSWheatley
---

# Bulk Ore Processing Array (BOPA)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Bulk Ore Processing Array has **Boosting, Bulking and Parallel Hatches** together, for ore in the millions.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Bulk Ore Processing |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), Bulking, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 7 wide, 9 tall, 7 deep |
| **Upgrade from** | [Ore Processing Plant](../IV-and-LuV/Ore-Processing-Plant.md) |
| **Upgrade to** | [Material Annihilation Array](../UIV-Threaded/Material-Annihilation-Array.md) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | <UHV>**UHV**</UHV> Machine Hull | 1 |
    | <UHV>**UHV**</UHV> Circuit | 18 |
    | UEPIC Chip | 64 |
    | <UHV>**UHV**</UHV> Electric Motor | 8 |
    | <UHV>**UHV**</UHV> Super Magnetic Core | 12 |
    | <UHV>**UHV**</UHV> Micro-Fluidic Flow Valve | 8 |
    | Pure Netherite Gear | 6 |
    | Small Zircalloy 4 Gear | 4 |
    | Polyether Ether Ketone | 12,000 mB |
    | Utopian Akreyrium | 750 mB |

    **Time:** 150 s | **Power:** 3,932,160 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan an Ore Processing Plant in a Research Station at 983,040 EU/t with 144 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Reinforced Enriched Naquadah Machine Casing | 96 positions (at least 20 casings) |
    | Enriched Naquadah Firebox Casing | 16 |
    | Enriched Naquadah Gearbox Casing | 8 |
    | Enriched Naquadah Pipe Casing | 14 |
    | Noble Mixing Casing | 4 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | as many as you need |
| Output Bus | as many as you need |
| Input Hatch | as many as you need |
| Maintenance Hatch | exactly 1 |
| Muffler Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
