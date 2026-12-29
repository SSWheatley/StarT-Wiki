---
title: Gravitational Compression Chamber
author: SSWheatley
---

# Gravitational Compression Chamber (GCC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Presses things: **bender, compressor, hammer, press and packer** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Bender, Compressor, Forge Hammer, Forming Press, Packer |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 21 wide, 13 tall, 13 deep |
| **Upgrade from** | [Large Packaging Machine](../IV-Large-Parallel/Large-Packaging-Machine.md), [Large Material Press](../IV-Large-Parallel/Large-Material-Press.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/hvga_steel_frame.png){align=center width=25} Hyper Voidic Graviton Aborition Steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 48 |
    | ![](../../assets/textures/gtceu/icon/uiv_bender.png){align=center width=25} <UIV>**UIV**</UIV> Bender | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_compressor.png){align=center width=25} <UIV>**UIV**</UIV> Compressor | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_forge_hammer.png){align=center width=25} <UIV>**UIV**</UIV> Forge Hammer | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_forming_press.png){align=center width=25} <UIV>**UIV**</UIV> Forming Press | 4 |
    | ![](../../assets/textures/gtceu/icon/uiv_packer.png){align=center width=25} <UIV>**UIV**</UIV> Packer | 4 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 12 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_piston.png){align=center width=25} <UIV>**UIV**</UIV> Electric Piston | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_conveyor_module.png){align=center width=25} <UIV>**UIV**</UIV> Conveyor Module | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/hvga_steel_screw.png){align=center width=25} Hyper Voidic Graviton Aborition Steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_tungsten_disulfide.png){align=center width=25} Tungsten Disulfide | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Bender in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/gravitationally_strained_stabilization_casing.png){align=center width=25} Gravitationally Strained Stabilization Casing | 1,151 positions |
    | ![](../../assets/textures/pack/gtceu/abyssal_alloy_frame.png){align=center width=25} Abyssal Alloy Frame | 361 |
    | ![](../../assets/textures/pack/kubejs/nyanium_gearbox.png){align=center width=25} Nyanium Gearbox Casing | 96 |
    | Threading Controller | 1 |
    | Threading blocks (your choice, they set the threading stats) | 12 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
