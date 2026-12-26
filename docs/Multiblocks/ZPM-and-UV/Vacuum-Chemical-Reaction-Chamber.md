---
title: Vacuum Chemical Reaction Chamber
author: SSWheatley
---

# Vacuum Chemical Reaction Chamber (VCRC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Vacuum Chemical Reaction Chamber runs **chemical reactions under vacuum**.

| | |
|---|---|
| **Get at** | <ZPM>**ZPM**</ZPM> |
| **Runs** | Vacuum Chemical Reaction Chamber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Size** | 10 wide, 5 tall, 9 deep |
| **Upgrade to** | [Dual-Chambered Vacuum Complex](../UHV-and-UEV/Dual-Chambered-Vacuum-Complex.md) |

## Good to know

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
    | Enriched Naquadah Frame | 8 |
    | Extreme Chemical Reactor | 1 |
    | <ZPM>**ZPM**</ZPM> Circuit | 4 |
    | <ZPM>**ZPM**</ZPM> Electric Pump | 4 |
    | Quadruple Enriched Naquadah Fluid Pipe | 4 |
    | Huge Polycarbonate Fluid Pipe | 4 |
    | Large Polycarbonate Fluid Pipe | 4 |
    | Polycarbonate | 1,152 mB |
    | Indium-Tin-Lead-Cadmium Soldering Alloy | 2,304 mB |

    **Time:** 100 s | **Power:** 61,440 EU/t (<ZPM>**ZPM**</ZPM>)

    **Research:** scan a <ZPM>**ZPM**</ZPM> Gas Collector in a Research Station at 61,440 EU/t with 24 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Pallaridium Firebox Casing | 26 |
    | Secure Pallaridium Machine Casing | 117 positions |
    | Tungsten Carbide Frame | 28 |
    | Polycarbonate Casing | 76 |
    | Fusion Glass | 5 |
    | Molybdenum Disilicide Coil Block | 6 |
    | Pallaridium Pipe Casing | 7 |
    | Vacuum Pumps (all the same tier) | 1 |
    | Unreal Engine Intake Casing | 5 |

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
