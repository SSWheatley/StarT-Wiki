---
title: Cryostate Quantum Chiller
author: SSWheatley
---

# Cryostate Quantum Chiller (CQC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Cryostate Quantum Chiller is the best **freezer**, with recipes that cool to absolute zero.

| | |
|---|---|
| **Get at** | <UEV>**UEV**</UEV> |
| **Runs** | Quantum Cooling, Vacuum Freezer |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works), Bulking, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 23 tall, 21 deep |
| **Upgrade from** | [Bulk Blast Chiller](../ZPM-and-UV/Bulk-Blast-Chiller.md) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Isovol Frame | 1 |
    | <UEV>**UEV**</UEV> Circuit | 12 |
    | <UHV>**UHV**</UHV> High Strength Panel | 32 |
    | Huge Neutronium Fluid Pipe | 8 |
    | <UHV>**UHV**</UHV> Field Generator | 32 |
    | <UHV>**UHV**</UHV> Electric Pump | 24 |
    | Isovol Rotor | 4 |
    | Calamatium Screw | 32 |
    | Liquid Helium | 1,000,000 mB |
    | Utopian Akreyrium | 60,000 mB |

    **Time:** 90 s | **Power:** 7,864,320 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan a Bulk Blast Chiller in a Research Station at 1,966,080 EU/t with 192 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Enriched Naquadah Firebox Casing | 216 |
    | Void Frame | 640 |
    | Reinforced Cryostone Casing | 776 |
    | Subzero Casing | 497 positions |
    | Enriched Naquadah Pipe Casing | 535 |
    | Supreme Engine Intake Casing | 59 |
    | Heat Vent | 20 |
    | Cleanroom Glass | 37 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 8 |
| Output Bus | up to 8 |
| Input Hatch | up to 8 |
| Output Hatch | up to 8 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
