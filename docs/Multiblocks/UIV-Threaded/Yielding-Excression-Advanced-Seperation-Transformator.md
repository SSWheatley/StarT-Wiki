---
title: Yielding Excression Advanced Seperation Transformator
author: SSWheatley
---

# Yielding Excression Advanced Seperation Transformator (YEAST)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Runs **distilling, brewing, fermenting and fluid heating** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Distillation Tower, Distillery, Brewery, Fermenter, Fluid Heater |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 17 wide, 12 tall, 11 deep |
| **Upgrade from** | [Large Brewing Vat](../IV-Large-Parallel/Large-Brewing-Vat.md), [Large Fractionating Distillery](../IV-Large-Parallel/Large-Fractionating-Distillery.md) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Aerorelient Steel Frame | 1 |
    | <UXV>**UXV**</UXV> Circuit | 32 |
    | <UIV>**UIV**</UIV> Fermenter | 6 |
    | <UIV>**UIV**</UIV> Brewery | 6 |
    | <UIV>**UIV**</UIV> Fluid Heater | 6 |
    | <UIV>**UIV**</UIV> Distillery | 6 |
    | Prisma-Helical Nucleus | 8 |
    | <UIV>**UIV**</UIV> Fluid Regulator | 24 |
    | <UIV>**UIV**</UIV> Sensor | 16 |
    | <UIV>**UIV**</UIV> Micro-Fluidic Flow Valve | 24 |
    | <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | Aerorelient Steel Screw | 32 |
    | Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | Perfluoroelastomer Rubber | 285,964 mB |
    | Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Fermenter in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Quantumly Resistant Casing | 622 positions |
    | Nyanium Pipe Casing | 231 |
    | Aerorelient Steel Frame | 136 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | <UIV>**UIV**</UIV> Rotor Holder | 1 |
    | Advanced Fusion Coil | 1 |
    | Draco-Breath Resilient Fusion Glass | 1 |
    | Threading Controller | 1 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Output Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
