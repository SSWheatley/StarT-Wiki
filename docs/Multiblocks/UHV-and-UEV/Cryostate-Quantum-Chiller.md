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
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#vacuum-freezer) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/isovol_frame.png){align=center width=25} Isovol Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uev_universal_circuit.png){align=center width=25} <UEV>**UEV**</UEV> Circuit | 12 |
    | ![](../../assets/textures/pack/kubejs/uhv_high_strength_panel.png){align=center width=25} <UHV>**UHV**</UHV> High Strength Panel | 32 |
    | ![](../../assets/textures/gtceu/icon/neutronium_huge_fluid_pipe.png){align=center width=25} Huge Neutronium Fluid Pipe | 8 |
    | ![](../../assets/textures/gtceu/icon/uhv_field_generator.png){align=center width=25} <UHV>**UHV**</UHV> Field Generator | 32 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_pump.png){align=center width=25} <UHV>**UHV**</UHV> Electric Pump | 24 |
    | ![](../../assets/textures/pack/gtceu/isovol_rotor.png){align=center width=25} Isovol Rotor | 4 |
    | ![](../../assets/textures/pack/gtceu/calamatium_screw.png){align=center width=25} Calamatium Screw | 32 |
    | ![](../../assets/textures/gtceu/fluids/liquid_helium.png){align=center width=25} Liquid Helium | 1,000,000 mB |
    | ![](../../assets/textures/gtceu/fluids/utopian_akreyrium.png){align=center width=25} Utopian Akreyrium | 60,000 mB |

    **Time:** 90 s | **Power:** 7,864,320 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan a Bulk Blast Chiller in a Research Station at 1,966,080 EU/t with 192 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_firebox_casing.png){align=center width=25} Enriched Naquadah Firebox Casing | 216 |
    | ![](../../assets/textures/pack/gtceu/void_frame.png){align=center width=25} Void Frame | 640 |
    | ![](../../assets/textures/pack/kubejs/reinforced_cryostone_casing.png){align=center width=25} Reinforced Cryostone Casing | 776 |
    | ![](../../assets/textures/pack/kubejs/subzero_casing.png){align=center width=25} Subzero Casing | 497 positions |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 535 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_engine_intake_casing.png){align=center width=25} Supreme Engine Intake Casing | 59 |
    | ![](../../assets/textures/gtceu/icon/heat_vent.png){align=center width=25} Heat Vent | 20 |
    | ![](../../assets/textures/gtceu/icon/cleanroom_glass.png){align=center width=25} Cleanroom Glass | 37 |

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
