---
title: Ascendant Engraving Matrix
author: SSWheatley
---

# Ascendant Engraving Matrix (AEM)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Runs **laser engraver and rune** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Laser Engraver, Runic Circuitry Assembly Station, Runic Inscriber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 17 wide, 17 tall, 17 deep |
| **Upgrade from** | [Large Engraving Laser](../IV-Large-Parallel/Large-Engraving-Laser.md), [Runic Circuitry Assembly Station](../ZPM-and-UV/Runic-Circuitry-Assembly-Station.md), [Runic Inscriber and Manifold Manipulator](../UHV-and-UEV/Runic-Inscriber-and-Manifold-Manipulator.md) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | Trikoductive Neutro-steel Frame | 1 |
    | <UXV>**UXV**</UXV> Circuit | 36 |
    | <UIV>**UIV**</UIV> Laser Engraver | 8 |
    | Runic Circuitry Assembly Station | 16 |
    | Runic Inscriber and Manifold Manipulator | 16 |
    | Prisma-Helical Nucleus | 9 |
    | <UIV>**UIV**</UIV> Emitter | 24 |
    | <UIV>**UIV**</UIV> Field Generator | 16 |
    | <UIV>**UIV**</UIV> Catalyst Core | 24 |
    | <UIV>**UIV**</UIV> Sensor | 4 |
    | <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | Trikoductive Neutro-steel Screw | 32 |
    | Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | Perfluoroelastomer Rubber | 285,964 mB |
    | Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Laser Engraver in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | Nyanium Heat Escape Casing | 21 |
    | Ionic Engraving Casing | 602 positions |
    | Draco-Breath Resilient Fusion Glass | 612 |
    | Draconic-Assembly Grating | 429 |
    | Nyinsane Engine Intake Casing | 20 |
    | Superconducting Coil Block | 60 |
    | Secure Pallaridium Machine Casing | 96 |
    | Expetidalloy D-17 Frame | 72 |
    | Reinforced Melodium Casing | 24 |
    | Advanced Fusion Coil | 36 |
    | Keelagraver Manipulator & Acuancentrator Capable Runicalium Casing | 1 |
    | Schrubblaser Beam Concentrator & Emitter Capable Prismalium Casing | 6 |
    | Threading Controller | 1 |
    | Threading blocks (your choice, they set the threading stats) | 9 |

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
