---
title: Parallelization
author: SSWheatley
---

# Parallelization

Running several copies of a recipe at once is called running in **parallel**. This page covers how Parallel Hatches work, and when a Parallel Hatch machine becomes better than a [Perfect Overclock](../../Multiblocks/Perfect-Overclock-Multiblocks.md) or [Throughput Boosted](../../Multiblocks/Throughput-Boosted-Multiblocks.md) one.

## Parallel Hatches

Each parallel uses the full EU/t of the recipe, so 4 parallels need 4x the power. The number you get is the smaller of:

- the size of the hatch
- how many copies of the recipe your Energy Hatch can power

Any power left over is used for overclocking. Going up 4x in parallels costs one overclock. A regular overclock only doubles speed, so you end up **2x faster** for the same power.

| Hatch | Parallels |
|---|---|
| <IV>IV</IV> | 8 |
| <LuV>LuV</LuV> | 16 |
| <ZPM>ZPM</ZPM> | 64 |
| <UV>UV</UV> | 256 |
| <UHV>UHV</UHV> | 1,024 |
| <UEV>UEV</UEV> | 2,048 |
| <UIV>UIV</UIV> | 4,096 |

!!! warning "Two hatches do not add up"
    Two 16A Energy Hatches do not give more overclocks or parallels than one. They only give a larger buffer and let the machine run recipes one tier higher.

## Perfect Overclock cubes

The tables show speed compared with one recipe and no overclocks, for a recipe that uses a full amp of its tier. The cube has its 2A hatch. The parallel machine has a 16A hatch and the Parallel Hatch of the same tier.

=== "IV"

    | Recipe tier | Cube, 2A <IV>IV</IV> | Parallel, 16A <IV>IV</IV> |
    |---|---|---|
    | <LV>LV</LV> | **256** | 128 |
    | <MV>MV</MV> | 64 | 64 |
    | <HV>HV</HV> | 16 | **32** |
    | <EV>EV</EV> | 4 | **16** |
    | <IV>IV</IV> | 1 | **8** |

=== "LuV"

    | Recipe tier | Cube, 2A <LuV>LuV</LuV> | Parallel, 16A <LuV>LuV</LuV> |
    |---|---|---|
    | <LV>LV</LV> | **1,024** | 512 |
    | <MV>MV</MV> | 256 | 256 |
    | <HV>HV</HV> | 64 | **128** |
    | <EV>EV</EV> | 16 | **64** |
    | <IV>IV</IV> | 4 | **32** |
    | <LuV>LuV</LuV> | 1 | **16** |

=== "ZPM"

    | Recipe tier | Cube, 2A <ZPM>ZPM</ZPM> | Parallel, 16A <ZPM>ZPM</ZPM> |
    |---|---|---|
    | <LV>LV</LV> | **4,096** | 2,048 |
    | <MV>MV</MV> | 1,024 | 1,024 |
    | <HV>HV</HV> | 256 | **512** |
    | <EV>EV</EV> | 64 | **256** |
    | <IV>IV</IV> | 16 | **128** |
    | <LuV>LuV</LuV> | 4 | **64** |
    | <ZPM>ZPM</ZPM> | 1 | **16** |

**In short:**

- <HV>HV</HV> recipes and above: switch to the parallel machine at <IV>IV</IV>, once it has a 16A hatch.
- <MV>MV</MV> recipes: a tie.
- <LV>LV</LV> recipes: keep the cube for long recipes. Cubes stop at 1 tick per recipe, so short recipes hit that limit and the parallel machine wins.

With only a 2A hatch, the parallel machine at best ties with the cube on these recipes. Cubes also use less energy per item, so they stay useful if you are short on power.

## Throughput Boosted machines

Boosting gives a flat 2.5x and takes any Energy Hatch, so this compares both machines with the **same** hatch. "Spare overclocks" is how many tiers the hatch is above the recipe, with 16A counting as two tiers higher.

| Spare overclocks | Boosted | <IV>IV</IV> Parallel Hatch | <LuV>LuV</LuV> Parallel Hatch |
|---|---|---|---|
| 0 | **2.5** | 1 | 1 |
| 1 | **5** | 4 | 4 |
| 2 | 10 | 8 | **16** |
| 3 | 20 | 16 | **32** |
| 4 | 40 | 32 | **64** |

**In short:** an <IV>IV</IV> Parallel Hatch does not catch up on these recipes. Switch at the <LuV>LuV</LuV> Parallel Hatch, once you have at least two spare overclocks.

## Exceptions

- **Low amp recipes** fit more parallels for the same power, which favours the parallel machine.
- **Heating coil recipes** can get perfect overclocks when the coil is far hotter than needed. Parallels add nothing over a perfect overclock, so boosted machines stay ahead for longer.
- **Small batches** below 4 recipes get no Throughput Boosting.
