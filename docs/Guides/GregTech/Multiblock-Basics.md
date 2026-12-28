---
title: "Multiblock Basics"
author: SSWheatley
---

# Multiblock Basics
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The things nobody tells you about multiblocks, in one place.

## Building one

1. Look up the **uses** of the controller in EMI. It shows every block, layer by layer.
2. Place the blocks, then swap some casings for hatches and buses.
3. If it won't form, you have probably swapped **too many casings**. Every machine has a minimum.

**Sharing walls:** two machines can share a side, including coils and hatches. It saves a lot of blocks. The tooltip says if a block can't be shared.

## Settings worth knowing

| Setting | What it does |
|---|---|
| **Circuit** (bottom left) | Picks the recipe. Match the number shown in EMI |
| **Machine mode** (left side) | Switches between recipe types. Take the items out and put them back in after changing |
| **Distinct buses** | Each Input Bus works on its own, so moulds and casts don't mix |
| **Locked Output Hatch** | Only accepts one fluid. Handy on a Distillation Tower |

## Energy Hatches

| Hatches | What you get |
|---|---|
| Two normal hatches | Recipes and speed of the **next tier** |
| One 4A hatch | Speed of the next tier, but **not** its recipes |
| One 16A hatch | Speed of two tiers up, but **not** their recipes |

Some machines only take **one** hatch, such as the Circuit Assembler and the [Throughput Boosted](../../Multiblocks/Throughput-Boosted-Multiblocks.md) ones.

[Overclocking](Overclock.md) has the full explanation.

## Maintenance

- A normal **Maintenance Hatch** breaks down now and then, and you fix it with tools.
- An **Auto Maintenance Hatch** never needs fixing. It is also better for lag.
- A **Configurable Maintenance Hatch** can run a bit faster, but breaks more.
- A **Cleaning Maintenance Hatch** lets you run cleanroom recipes without a cleanroom.

## Bonuses

| Bonus | In short |
|---|---|
| [Perfect overclock](Overclock.md#perfect-overclock-poc) | Each extra tier is 4x faster, not 2x |
| [Parallels](Parallelization.md) | Runs many copies of a recipe at once |
| [Throughput Boosting](../../Multiblocks/Throughput-Boosted-Multiblocks.md) | 4 recipes at once in 1.6x the time, for 5% less EU/t |
| Bulking | 16 recipes at once in 13x the time |
| [Threading](../../Multiblocks/UIV-Threaded/index.md) | Runs different recipes at the same time |

**Skip whole chemical lines:** Large Chemical Reactor recipes on **Circuit 24** usually go straight from the basic chemicals to the end product. Most acids and Epoxy have one.

## Layered machines

Some late machines need items **one step at a time**.

1. Put in only the items for the step it is on. The controller shows which one.
2. Extra items can clog it.
3. To automate it, put a **Layered Step Detector** cover on the controller. It gives a redstone signal for each step.
