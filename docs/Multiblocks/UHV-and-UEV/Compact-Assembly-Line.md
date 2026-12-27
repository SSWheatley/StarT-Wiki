---
title: Compact Assembly Line
author: SSWheatley
---

# Compact Assembly Line (CAL)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Compact Assembly Line is a boosted **Assembly Line**.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Assembly Line |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) |
| **Size** | 3 tall, 5 deep, 5 to 17 wide |
| **Upgrade from** | [Assembly Line](../IV-and-LuV/Assembly-Line.md) |

## Good to know

- Takes Input Buses bigger than <ULV>**ULV**</ULV>. Items must still go in **in order**.
- If a stocking bus has to hold more than 64 of one item, rename some of the items so they count as different ones.
- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Assembly Line | 4 |
    | <UHV>**UHV**</UHV> Circuit | 8 |
    | <UV>**UV**</UV> Robot Arm | 8 |
    | <UHV>**UHV**</UHV> Electric Pump | 2 |
    | Fine Trinaquadalloy Wire | 32 |
    | Pure Netherite Screw | 16 |
    | UHPIC Chip | 96 |
    | Indium-Tin-Lead-Cadmium Soldering Alloy | 14,688 mB |
    | Tungsten Disulfide | 9,504 mB |
    | Naquadria | 1,152 mB |

    **Time:** 75 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan an Assembly Line in a Research Station at 245,760 EU/t with 128 CWU/t.

??? abstract "Material list"

    | Block | At the smallest size | Each extra slice |
    | --- | --- | --- |
    | Superdense Machine Casing | 37 positions | 4 |
    | Fusion Glass | 6 | 2 |
    | Superdense Assembly Machine Casing | 5 | 1 |
    | Superdense Assembly Control Casing | 6 | 2 |
    | Superconducting Coil Block | 3 | 1 |
    | Input Bus | 4 | 1 |
    | Output Bus | 1 | - |
    | Assembly Line Grating | 12 | 4 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | exactly 1 |
| Input Bus | exactly 4 |
| Output Bus | exactly 1 |
| Input Hatch | up to 4 |
| Optical Data Reception Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
