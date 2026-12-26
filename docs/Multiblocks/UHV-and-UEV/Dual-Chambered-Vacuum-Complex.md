---
title: Dual-Chambered Vacuum Complex
author: SSWheatley
---

# Dual-Chambered Vacuum Complex (DcVC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Dual-Chambered Vacuum Complex is a boosted **Vacuum Chemical Reaction Chamber**.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Vacuum Chemical Reaction Chamber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) |
| **Size** | 15 wide, 8 tall, 10 deep |
| **Upgrade from** | [Vacuum Chemical Reaction Chamber](../ZPM-and-UV/Vacuum-Chemical-Reaction-Chamber.md) |
| **Upgrade to** | [Auroric Vacuum Isolation Reactor](../UIV-and-UXV/Auroric-Vacuum-Isolation-Reactor.md) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Vacuum matters.** Recipes need no vacuum (0 to 80%), partial (80 to 100%) or full (100%).
- The vacuum drops by half when a recipe finishes, then climbs again.
- Your **Vacuum Pump** sets how fast it climbs, and how high it can go. Use the same tier for every pump.

| Vacuum Pump | Most vacuum | Speed |
| --- | --- | --- |
| <ZPM>**ZPM**</ZPM> | 80% | 5 |
| <UV>**UV**</UV> | 85% | 10 |
| <UHV>**UHV**</UHV> | 90% | 15 |
| <UEV>**UEV**</UEV> | 95% | 20 |
| <UIV>**UIV**</UIV> | 100% | 25 |

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Red Steel Frame | 16 |
    | Vacuum Chemical Reaction Chamber | 4 |
    | <UEV>**UEV**</UEV> Circuit | 4 |
    | <UHV>**UHV**</UHV> Electric Pump | 8 |
    | <UHV>**UHV**</UHV> Fluid Regulator | 2 |
    | Quadruple Zapolgium Fluid Pipe | 16 |
    | Huge Zapolgium Fluid Pipe | 4 |
    | Indium-Tin-Lead-Cadmium Soldering Alloy | 4,608 mB |
    | Polycarbonate | 3,456 mB |

    **Time:** 200 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan a Vacuum Chemical Reaction Chamber in a Research Station at 983,040 EU/t with 96 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Reinforced Enriched Naquadah Machine Casing | 230 positions |
    | Naquadah Alloy Frame | 56 |
    | Polycarbonate Casing | 131 |
    | Molybdenum Disilicide Coil Block | 3 |
    | Enriched Naquadah Firebox Casing | 42 |
    | Reinforced Fusion Glass | 16 |
    | Enriched Naquadah Pipe Casing | 36 |
    | Vacuum Pumps (all the same tier) | 2 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 2 |
| Output Bus | up to 2 |
| Input Hatch | up to 8 |
| Output Hatch | up to 2 |
| Maintenance Hatch | exactly 1 |
| Redstone Variadic Interface | up to 4 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
