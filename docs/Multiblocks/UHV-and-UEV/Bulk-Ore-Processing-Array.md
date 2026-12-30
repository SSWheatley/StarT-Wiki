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
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#ore-factory) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/uhv_machine_hull.png){align=center width=25} <UHV>**UHV**</UHV> Machine Hull | 1 |
    | ![](../../assets/textures/pack/kubejs/uhv_universal_circuit.png){align=center width=25} <UHV>**UHV**</UHV> Circuit | 18 |
    | ![](../../assets/textures/pack/kubejs/uepic_chip.png){align=center width=25} UEPIC Chip | 64 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_motor.png){align=center width=25} <UHV>**UHV**</UHV> Electric Motor | 8 |
    | ![](../../assets/textures/pack/kubejs/uhv_super_magnetic_core.png){align=center width=25} <UHV>**UHV**</UHV> Super Magnetic Core | 12 |
    | ![](../../assets/textures/pack/kubejs/uhv_microfluidic_flow_valve.png){align=center width=25} <UHV>**UHV**</UHV> Micro-Fluidic Flow Valve | 8 |
    | ![](../../assets/textures/gtceu/icon/pure_netherite_gear.png){align=center width=25} Pure Netherite Gear | 6 |
    | ![](../../assets/textures/gtceu/icon/small_zircalloy_4_gear.png){align=center width=25} Small Zircalloy 4 Gear | 4 |
    | ![](../../assets/textures/gtceu/fluids/polyether_ether_ketone.png){align=center width=25} Polyether Ether Ketone | 12,000 mB |
    | ![](../../assets/textures/gtceu/fluids/utopian_akreyrium.png){align=center width=25} Utopian Akreyrium | 750 mB |

    **Time:** 150 s | **Power:** 3,932,160 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan an Ore Processing Plant in a Research Station at 983,040 EU/t with 144 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_machine_casing.png){align=center width=25} Reinforced Enriched Naquadah Machine Casing | 96 positions (at least 20 casings) |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_firebox_casing.png){align=center width=25} Enriched Naquadah Firebox Casing | 16 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_gearbox.png){align=center width=25} Enriched Naquadah Gearbox Casing | 8 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 14 |
    | ![](../../assets/textures/pack/kubejs/noble_mixing_casing.png){align=center width=25} Noble Mixing Casing | 4 |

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
