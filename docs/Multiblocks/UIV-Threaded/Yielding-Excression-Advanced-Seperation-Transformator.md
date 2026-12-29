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
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/aerorelient_steel_frame.png){align=center width=25} Aerorelient Steel Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | ![](../../assets/textures/gtceu/icon/uiv_fermenter.png){align=center width=25} <UIV>**UIV**</UIV> Fermenter | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_brewery.png){align=center width=25} <UIV>**UIV**</UIV> Brewery | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_heater.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Heater | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_distillery.png){align=center width=25} <UIV>**UIV**</UIV> Distillery | 6 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_sensor.png){align=center width=25} <UIV>**UIV**</UIV> Sensor | 16 |
    | ![](../../assets/textures/pack/kubejs/uiv_microfluidic_flow_valve.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Fluidic Flow Valve | 24 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/aerorelient_steel_screw.png){align=center width=25} Aerorelient Steel Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Fermenter in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/quantumly_resistant_casing.png){align=center width=25} Quantumly Resistant Casing | 622 positions |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 231 |
    | ![](../../assets/textures/pack/gtceu/aerorelient_steel_frame.png){align=center width=25} Aerorelient Steel Frame | 136 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | <UIV>**UIV**</UIV> Rotor Holder | 1 |
    | ![](../../assets/textures/pack/start_core/advanced_fusion_coil.png){align=center width=25} Advanced Fusion Coil | 1 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 1 |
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
