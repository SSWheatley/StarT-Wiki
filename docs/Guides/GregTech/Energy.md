---
title: "Electricity"
author: SSWheatley
---

# Electricity
<small>**Guide by:** SSWheatley</small>

!!! quote ""

GregTech machines run on **EU**. Power has a **voltage** (how strong) and **amps** (how much of it).

**The one rule to remember:** never give a machine a higher voltage than its tier, or it **explodes**. More amps are always safe.

## Voltage Tiers and Amps

### Voltage

| Tier | Voltage |
|---|---|
| <ULV>**ULV**</ULV> | 8 |
| <LV>**LV**</LV> | 32 |
| <MV>**MV**</MV> | 128 |
| <HV>**HV**</HV> | 512 |
| <EV>**EV**</EV> | 2,048 |
| <IV>**IV**</IV> | 8,192 |
| <LuV>**LuV**</LuV> | 32,768 |
| <ZPM>**ZPM**</ZPM> | 131,072 |
| <UV>**UV**</UV> | 524,288 |
| <UHV>**UHV**</UHV> | 2,097,152 |
| <UEV>**UEV**</UEV> | 8,388,608 |
| <UIV>**UIV**</UIV> | 33,554,432 |
| <UXV>**UXV**</UXV> | 134,217,728 |

Each tier is **4x** the one before it.

### Amps

Amps are how many packets of that voltage can move at once. EU/t is **voltage x amps**.

- 1 amp of <MV>**MV**</MV> is the same power as 4 amps of <LV>**LV**</LV>.
- Machines only take the amps they need.
- A **cable** burns if you push more amps or volts through it than it can carry.

## Cables

| Tier | Cable | Amps (1x) | Loss per block |
|---|---|---|---|
| <LV>**LV**</LV> | Tin | 1 | 1 EU per amp |
| <MV>**MV**</MV> | Copper | 1 | 2 EU per amp |
| <HV>**HV**</HV> | Gold | 3 | 2 EU per amp |
| <EV>**EV**</EV> | Aluminium | 1 | 1 EU per amp |
| <IV>**IV**</IV> | Platinum | 2 | 1 EU per amp |
| <LuV>**LuV**</LuV> | Niobium-Titanium | 4 | 2 EU per amp |
| <ZPM>**ZPM**</ZPM> | Vanadium-Gallium | 4 | 2 EU per amp |
| <UV>**UV**</UV> | Yttrium Barium Cuprate | 4 | 4 EU per amp |
| <UHV>**UHV**</UHV> | Europium | 2 | 32 EU per amp |

- A thicker cable carries more: a **4x** cable carries 4 times the amps of a 1x.
- **Bare wire** loses 2 to 3 times as much as covered cable.

### Cable loss

Loss is taken off the **voltage** for every block. <LV>**LV**</LV> through 10 blocks of Tin Cable arrives as 22 instead of 32, so keep cables short.

### Superconductors

These have **no loss at all**, and carry far more amps. Use them whenever you can.

| Tier | Superconductor | Amps (1x wire) |
|---|---|---|
| <LV>**LV**</LV> | Soul Infused | 4 |
| <MV>**MV**</MV> | Signalum | 16 |
| <HV>**HV**</HV> | Lumium | 16 |
| <EV>**EV**</EV> | Enderium | 32 |
| <IV>**IV**</IV> | Shellite | 64 |
| <LuV>**LuV**</LuV> | Twinite | 64 |
| <ZPM>**ZPM**</ZPM> | Dragonsteel | 96 |
| <UV>**UV**</UV> | Prismalium | 48 |
| <UV>**UV**</UV> | Melodium | 128 |
| <UHV>**UHV**</UHV> | Stellarium | 192 |
| <UEV>**UEV**</UEV> | Ancient Runicalium | 256 |

<UEV>**UEV**</UEV> can also use **Enriched Pallarovium Alloy**, and <UIV>**UIV**</UIV> uses **Rhenium Super-Composite Alloy**.

GregTech has its own superconductors too. They are much harder to make, so most people skip them for wiring.

## EU and FE

Most other mods use **FE** (also called RF). **4 FE = 1 EU**.

Machines won't take FE directly. You need a **Converter** of the right tier to turn FE into EU.

[Transporting energy](../Transportation-Methods/Energy.md) covers the best ways to move FE around.

## Transformers

### Power Transformer

Turns **1 amp** of a tier into **4 amps** of the tier below, or the other way round. High amp versions do the same with more amps.

### Active Transformer

The [Active Transformer](../../Multiblocks/IV-and-LuV/Active-Transformer.md) changes any tier into any other, and turns power into **lasers**. Lasers carry huge amounts of power in a straight line.

## Storing power

| Storage | Good to know |
|---|---|
| Redstone Flux Cell | Early FE storage. Boost it with Upgrade Kits |
| Battery Buffer | Each battery adds 2 amps in and 1 amp out |
| Flux Storage | Wireless FE storage, from <EV>**EV**</EV> |
| [Power Substation](../../Multiblocks/IV-and-LuV/Power-Substation.md) | The big one. Upgrade it by adding better capacitors |

## Wireless power

- **Flux Networks** for FE, from <EV>**EV**</EV>.
- **Dream-links** for EU, from <UV>**UV**</UV>. Start with a [Dream Link Node](../../Multiblocks/UHV-and-UEV/Dream-Link-Node.md).

## Explosions

- Too much voltage blows up a machine.
- Explosions **don't break blocks** around the machine in this pack.
- Rain, fire and lava nearby **don't** make machines explode.
- Boilers still explode if they run dry and you then add water.
