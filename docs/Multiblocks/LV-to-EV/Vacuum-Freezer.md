---
title: Vacuum Freezer
author: SSWheatley
---

# Vacuum Freezer
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The Vacuum Freezer cools **hot ingots** and other hot things much faster than a Chemical Bath.

| | |
|---|---|
| **Get at** | <EV>**EV**</EV> |
| **Runs** | Vacuum Freezer |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Size** | 3 wide, 3 tall, 3 deep |
| **Upgrade to** | [Arctic Chilling Unit](../Throughput-Boosted/Arctic-Chilling-Unit.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#vacuum-freezer) |

## When to upgrade

Each row is compared with one Vacuum Freezer on the **same Energy Hatch**.

| Machine | Parallel Hatch | Speed | Energy per item | Blocks |
| --- | --- | --- | --- | --- |
| Vacuum Freezer | - | 1x | 100% | 26 |
| [Arctic Chilling Unit](../Throughput-Boosted/Arctic-Chilling-Unit.md) | - | **2.5x** | 38% | 91 |
| [Bulk Blast Chiller](../ZPM-and-UV/Bulk-Blast-Chiller.md) | <LuV>LuV</LuV> | **4x** | 25% | 307 |
| [Bulk Blast Chiller](../ZPM-and-UV/Bulk-Blast-Chiller.md) | <ZPM>ZPM</ZPM> | **8x** | 12.5% | 307 |
| [Bulk Blast Chiller](../ZPM-and-UV/Bulk-Blast-Chiller.md) | <UV>UV</UV> | **16x** | 6.25% | 307 |
| [Cryostate Quantum Chiller](../UHV-and-UEV/Cryostate-Quantum-Chiller.md) | <UV>UV</UV> | **about 49x** | about 2% | 2,781 |

Blocks include the controller, hatches and buses.

- **Arctic Chilling Unit:** build one once you would need **3 Vacuum Freezers**.
- **Bulk Blast Chiller:** wait until you have a <ZPM>ZPM</ZPM> or <UV>UV</UV> Parallel Hatch. With <UV>UV</UV>, one replaces 16 Vacuum Freezers or 7 Arctic Chilling Units.
- **Cryostate Quantum Chiller:** about 3x a Bulk Blast Chiller for 9x the blocks. Build it to save power or for its own recipes.

!!! note "What you need for these speeds"
    - The Arctic Chilling Unit and Cryostate Quantum Chiller need full inputs. The Arctic Chilling Unit needs enough for **4 recipes** at once. The Cryostate Quantum Chiller needs enough for **4,096**, because Boosting and Bulking both count after the <UV>UV</UV> Parallel Hatch.
    - The <LuV>LuV</LuV>, <ZPM>ZPM</ZPM> and <UV>UV</UV> Parallel Hatches need an Energy Hatch **2, 3 and 4 tiers** above the recipe. A 16A hatch counts as two tiers higher.
    - With 0 or 1 spare tiers, the Arctic Chilling Unit is faster than the Bulk Blast Chiller.

See [Parallelization](../../Guides/GregTech/Parallelization.md) for how these bonuses work.

## Building it

!!! abstract "Controller recipe (Crafting table)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/hv_electric_pump.png){align=center width=25} <HV>**HV**</HV> Electric Pump | 3 |
    | ![](../../assets/textures/pack/kubejs/ev_universal_circuit.png){align=center width=25} <EV>**EV**</EV> Circuit | 3 |
    | ![](../../assets/textures/gtceu/icon/frostproof_machine_casing.png){align=center width=25} Frost Proof Aluminium Machine Casing | 1 |
    | ![](../../assets/textures/gtceu/icon/gold_single_cable.png){align=center width=25} 1x Gold Cable | 2 |

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/gtceu/icon/frostproof_machine_casing.png){align=center width=25} Frost Proof Aluminium Machine Casing | 25 positions (at least 14 casings) |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Buses and hatches for its recipes | as many as you need |
| Maintenance Hatch | exactly 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
