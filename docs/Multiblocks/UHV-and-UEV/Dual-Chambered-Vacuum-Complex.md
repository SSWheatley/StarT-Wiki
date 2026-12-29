---
title: Dual-Chambered Vacuum Complex
author: SSWheatley
---

# Dual-Chambered Vacuum Complex (DcVC)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Dual-Chambered Vacuum Complex is a boosted **Vacuum Chemical Reaction Chamber**.

| | |
|---|---|
| **Get at** | <UHV>**UHV**</UHV> |
| **Runs** | Vacuum Chemical Reaction Chamber |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc) |
| **Bonuses** | [Throughput Boosting](../Throughput-Boosted-Multiblocks.md#how-throughput-boosting-works) |
| **Size** | 15 wide, 8 tall, 10 deep |
| **Upgrade from** | [Vacuum Chemical Reaction Chamber](../ZPM-and-UV/Vacuum-Chemical-Reaction-Chamber.md) |
| **Upgrade to** | [Auroric Vacuum Isolation Reactor](../UIV-and-UXV/Auroric-Vacuum-Isolation-Reactor.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#vacuum-chemistry) |

## Good to know

- **Boosting:** with enough items for 4 recipes, it runs all 4 in 1.6x the time, for 0.95x the EU/t.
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
    | ![](../../assets/textures/gtceu/icon/red_steel_frame.png){align=center width=25} Red Steel Frame | 16 |
    | Vacuum Chemical Reaction Chamber | 4 |
    | ![](../../assets/textures/pack/kubejs/uev_universal_circuit.png){align=center width=25} <UEV>**UEV**</UEV> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/uhv_electric_pump.png){align=center width=25} <UHV>**UHV**</UHV> Electric Pump | 8 |
    | ![](../../assets/textures/gtceu/icon/uhv_fluid_regulator.png){align=center width=25} <UHV>**UHV**</UHV> Fluid Regulator | 2 |
    | ![](../../assets/textures/pack/gtceu/zapolgium_quadruple_fluid_pipe.png){align=center width=25} Quadruple Zapolgium Fluid Pipe | 16 |
    | ![](../../assets/textures/pack/gtceu/zapolgium_huge_fluid_pipe.png){align=center width=25} Huge Zapolgium Fluid Pipe | 4 |
    | ![](../../assets/textures/gtceu/fluids/indium_tin_lead_cadmium_soldering_alloy.png){align=center width=25} Indium-Tin-Lead-Cadmium Soldering Alloy | 4,608 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_polycarbonate.png){align=center width=25} Polycarbonate | 3,456 mB |

    **Time:** 200 s | **Power:** 983,040 EU/t (<UHV>**UHV**</UHV>)

    **Research:** scan a Vacuum Chemical Reaction Chamber in a Research Station at 983,040 EU/t with 96 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_machine_casing.png){align=center width=25} Reinforced Enriched Naquadah Machine Casing | 230 positions |
    | ![](../../assets/textures/gtceu/icon/naquadah_alloy_frame.png){align=center width=25} Naquadah Alloy Frame | 56 |
    | ![](../../assets/textures/pack/kubejs/polycarbonate_casing.png){align=center width=25} Polycarbonate Casing | 131 |
    | ![](../../assets/textures/gtceu/icon/molybdenum_disilicide_coil_block.png){align=center width=25} Molybdenum Disilicide Coil Block | 3 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_firebox_casing.png){align=center width=25} Enriched Naquadah Firebox Casing | 42 |
    | ![](../../assets/textures/pack/kubejs/reinforced_fusion_glass.png){align=center width=25} Reinforced Fusion Glass | 16 |
    | ![](../../assets/textures/pack/kubejs/enriched_naquadah_pipe_casing.png){align=center width=25} Enriched Naquadah Pipe Casing | 36 |
    | Vacuum Pumps (all the same tier) | 2 |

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
