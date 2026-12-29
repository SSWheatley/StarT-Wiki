---
title: Hellfire Alloy Materializer
author: SSWheatley
---

# Hellfire Alloy Materializer (HAM)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Hellfire Alloy Materializer is an **Alloy Blast Smelter with Parallel Hatches**.

| | |
|---|---|
| **Get at** | <UEV>**UEV**</UEV> |
| **Runs** | Alloy Blast Smelter |
| **Overclock** | Regular, or perfect with hot enough coils |
| **Bonuses** | [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 17 wide, 24 tall, 17 deep |
| **Upgrade from** | [Chambered Alloy Transmuter](../Throughput-Boosted/Chambered-Alloy-Transmuter.md) |
| **Upgrade to** | [Limitless Overactive Alloy Fuser](../UIV-and-UXV/Limitless-Overactive-Alloy-Fuser.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#alloy-blast-smelter) |

## Good to know

- **Hotter coils save power.** Every 900 K over the recipe takes 5% off the energy, and every 1,800 K makes one overclock **perfect**.
- Each tier of power above <MV>**MV**</MV> adds 100 K.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/uhv_alloy_smelter.png){align=center width=25} <UHV>**UHV**</UHV> Alloy Smelter | 1 |
    | ![](../../assets/textures/pack/kubejs/uev_universal_circuit.png){align=center width=25} <UEV>**UEV**</UEV> Circuit | 12 |
    | ![](../../assets/textures/gtceu/icon/uhv_field_generator.png){align=center width=25} <UHV>**UHV**</UHV> Field Generator | 8 |
    | ![](../../assets/textures/pack/gtceu/dense_ancient_netherite_plate.png){align=center width=25} Dense Ancient-Netherite Plate | 6 |
    | ![](../../assets/textures/gtceu/icon/uhv_robot_arm.png){align=center width=25} <UHV>**UHV**</UHV> Robot Arm | 4 |
    | ![](../../assets/textures/gtceu/icon/uhv_fluid_regulator.png){align=center width=25} <UHV>**UHV**</UHV> Fluid Regulator | 12 |
    | ![](../../assets/textures/gtceu/icon/ruthenium_trinium_americium_neutronate_quadruple_wire.png){align=center width=25} 4x Ruthenium Trinium Americium Neutronate Wire | 12 |
    | ![](../../assets/textures/pack/gtceu/calamatium_rotor.png){align=center width=25} Calamatium Rotor | 4 |
    | ![](../../assets/textures/pack/gtceu/cerium_tritelluride_spring.png){align=center width=25} Cerium Tritelluride Spring | 4 |
    | ![](../../assets/textures/pack/gtceu/calamatium_screw.png){align=center width=25} Calamatium Screw | 8 |
    | ![](../../assets/textures/gtceu/fluids/indium_tin_lead_cadmium_soldering_alloy.png){align=center width=25} Indium-Tin-Lead-Cadmium Soldering Alloy | 13,824 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 10,368 mB |
    | ![](../../assets/textures/gtceu/fluids/utopian_akreyrium.png){align=center width=25} Utopian Akreyrium | 12,000 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 8,640 mB |

    **Time:** 90 s | **Power:** 3,932,160 EU/t (<UEV>**UEV**</UEV>)

    **Research:** scan a Chambered Alloy Transmuter in a Research Station at 983,040 EU/t with 160 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/reinforced_brimstone_casing.png){align=center width=25} Reinforced Brimstone Casing | 120 |
    | ![](../../assets/textures/pack/gtceu/enriched_estalt_frame.png){align=center width=25} Enriched Estalt Frame | 312 |
    | ![](../../assets/textures/pack/kubejs/extreme_temperature_smelting_casing.png){align=center width=25} Extreme Temperature Smelting Casing | 918 positions (at least 898 casings) |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_firebox_casing.png){align=center width=25} Enriched Naquadah Firebox Casing | 124 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 213 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_engine_intake_casing.png){align=center width=25} Supreme Engine Intake Casing | 129 |
    | ![](../../assets/textures/gtceu/icon/cupronickel_coil_block.png){align=center width=25} Heating Coils (any type, all the same) | 147 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_heat_escape_casing.png){align=center width=25} Enriched Naquadah Heat Escape Casing | 68 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_machine_casing.png){align=center width=25} Reinforced Enriched Naquadah Machine Casing | 48 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Buses and hatches for its recipes | as many as you need |
| Maintenance Hatch | exactly 1 |
| Muffler Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
