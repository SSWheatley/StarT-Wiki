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
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#vacuum-chemistry) |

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
    | ![](../../assets/textures/pack/gtceu/enriched_naquadah_frame.png){align=center width=25} Enriched Naquadah Frame | 8 |
    | Extreme Chemical Reactor | 1 |
    | ![](../../assets/textures/pack/kubejs/zpm_universal_circuit.png){align=center width=25} <ZPM>**ZPM**</ZPM> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/zpm_electric_pump.png){align=center width=25} <ZPM>**ZPM**</ZPM> Electric Pump | 4 |
    | ![](../../assets/textures/pack/gtceu/enriched_naquadah_quadruple_fluid_pipe.png){align=center width=25} Quadruple Enriched Naquadah Fluid Pipe | 4 |
    | ![](../../assets/textures/pack/gtceu/polycarbonate_huge_fluid_pipe.png){align=center width=25} Huge Polycarbonate Fluid Pipe | 4 |
    | ![](../../assets/textures/pack/gtceu/polycarbonate_large_fluid_pipe.png){align=center width=25} Large Polycarbonate Fluid Pipe | 4 |
    | ![](../../assets/textures/pack/gtceu/fluid_polycarbonate.png){align=center width=25} Polycarbonate | 1,152 mB |
    | ![](../../assets/textures/gtceu/fluids/indium_tin_lead_cadmium_soldering_alloy.png){align=center width=25} Indium-Tin-Lead-Cadmium Soldering Alloy | 2,304 mB |

    **Time:** 100 s | **Power:** 61,440 EU/t (<ZPM>**ZPM**</ZPM>)

    **Research:** scan a <ZPM>**ZPM**</ZPM> Gas Collector in a Research Station at 61,440 EU/t with 24 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/pallaridium_firebox_casing.png){align=center width=25} Pallaridium Firebox Casing | 26 |
    | ![](../../assets/textures/gtceu/icon/palladium_substation.png){align=center width=25} Secure Pallaridium Machine Casing | 117 positions |
    | ![](../../assets/textures/gtceu/icon/tungsten_carbide_frame.png){align=center width=25} Tungsten Carbide Frame | 28 |
    | ![](../../assets/textures/pack/kubejs/polycarbonate_casing.png){align=center width=25} Polycarbonate Casing | 76 |
    | ![](../../assets/textures/gtceu/icon/fusion_glass.png){align=center width=25} Fusion Glass | 5 |
    | ![](../../assets/textures/gtceu/icon/molybdenum_disilicide_coil_block.png){align=center width=25} Molybdenum Disilicide Coil Block | 6 |
    | ![](../../assets/textures/pack/kubejs/pallaridium_pipe_casing.png){align=center width=25} Pallaridium Pipe Casing | 7 |
    | Vacuum Pumps (all the same tier) | 1 |
    | ![](../../assets/textures/pack/kubejs/pallaridium_engine_intake_casing.png){align=center width=25} Unreal Engine Intake Casing | 5 |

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
