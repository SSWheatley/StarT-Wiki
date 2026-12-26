---
title: Subatomic Particle Lattice Isolation Terminal
author: SSWheatley
---

# Subatomic Particle Lattice Isolation Terminal (SPLIT)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Shapes things: **cutter, lathe, wiremill and extruder** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Cutter, Lathe, Wiremill, Extruder |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 7 tall, 11 deep |
| **Upgrade from** | [Large Cutting Saw](../IV-Large-Parallel/Large-Cutting-Saw.md), [Large Extrusion Machine](../IV-Large-Parallel/Large-Extrusion-Machine.md), [Large Wire Factory](../IV-Large-Parallel/Large-Wire-Factory.md) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Ultispestalloy C/MSH Frame | 1 |
    | <UXV>**UXV**</UXV> Circuit | 48 |
    | <UIV>**UIV**</UIV> Extruder | 6 |
    | <UIV>**UIV**</UIV> Lathe | 6 |
    | <UIV>**UIV**</UIV> Cutter | 6 |
    | <UIV>**UIV**</UIV> Wiremill | 6 |
    | Prisma-Helical Nucleus | 12 |
    | <UIV>**UIV**</UIV> Electric Piston | 24 |
    | <UIV>**UIV**</UIV> Robot Arm | 16 |
    | <UIV>**UIV**</UIV> High Strength Panel | 24 |
    | <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | Ultispestalloy C/MSH Screw | 32 |
    | Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | Tungsten Disulfide | 285,964 mB |
    | Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Cutter in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Inoculated Nuclei Seperation Casing | 1,034 positions |
    | Threading blocks (your choice, they set the threading stats) | 12 |
    | Draconic-Assembly Grating | 38 |
    | Threading Controller | 1 |
    | Nyanium Pipe Casing | 77 |
    | Draco-Breath Resilient Fusion Glass | 36 |
    | Nuclei Seperators | 36 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
