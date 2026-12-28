---
title: Network Switch
author: SSWheatley
---

# Network Switch
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Network Switch joins the **computation** of several arrays together, and shares it between machines.

| | |
|---|---|
| **Get at** | <ZPM>**ZPM**</ZPM> |
| **Runs** | Computation |
| **Size** | 3 wide, 3 tall, 3 deep |
| **Upgrade to** | [Network Hub](Network-Hub.md) |

## Good to know

- A Research Station only has one computation hatch, so you need this for research that takes more than one array.
- Each array needs a **Bridge Component**.
- Uses 7,680 EU/t for each computation hatch.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/computer_casing.png){align=center width=25} Computer Casing | 1 |
    | ![](../../assets/textures/gtceu/icon/zpm_emitter.png){align=center width=25} <ZPM>**ZPM**</ZPM> Emitter | 4 |
    | ![](../../assets/textures/gtceu/icon/zpm_sensor.png){align=center width=25} <ZPM>**ZPM**</ZPM> Sensor | 4 |
    | ![](../../assets/textures/pack/kubejs/uv_universal_circuit.png){align=center width=25} <UV>**UV**</UV> Circuit | 4 |
    | ![](../../assets/textures/gtceu/icon/enriched_naquadah_trinium_europium_duranide_double_wire.png){align=center width=25} 2x Enriched Naquadah Trinium Europium Duranide Wire | 32 |
    | ![](../../assets/textures/gtceu/icon/tritanium_foil.png){align=center width=25} Tritanium Foil | 128 |
    | ![](../../assets/textures/gtceu/icon/normal_optical_pipe.png){align=center width=25} Optical Fiber Cable | 8 |
    | ![](../../assets/textures/gtceu/fluids/soldering_alloy.png){align=center width=25} Soldering Alloy | 576 mB |
    | ![](../../assets/textures/gtceu/fluids/polybenzimidazole.png){align=center width=25} Polybenzimidazole | 576 mB |

    **Time:** 60 s | **Power:** 100,000 EU/t (<ZPM>**ZPM**</ZPM>)

    **Research:** scan an Optical Fiber Cable in a Research Station at 122,880 EU/t with 32 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/advanced_computer_casing.png){align=center width=25} Advanced Computer Casing | 1 |
    | ![](../../assets/textures/gtceu/icon/computer_casing.png){align=center width=25} Computer Casing | 25 positions (at least 7 casings) |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Maintenance Hatch | exactly 1 |
| Computation Data Transmission Hatch | 1 or more |
| Computation Data Reception Hatch | 1 or more |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
