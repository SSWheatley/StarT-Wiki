---
title: "Heating Coils"
author: SSWheatley
---

# Heating Coils
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Coils set how **hot** a machine gets. Hotter coils unlock more ingots, and make old recipes cheaper and faster.

## All coils

| Coil | Heat | Made at | Multi Smelter parallels |
|---|---|---|---|
| Cupronickel | 1,800 K | <LV>**LV**</LV> | 32 |
| Kanthal | 2,700 K | <MV>**MV**</MV> | 64 |
| Nichrome | 3,600 K | <HV>**HV**</HV> | 64 |
| RTM Alloy | 4,500 K | <EV>**EV**</EV> | 128 |
| HSS-G | 5,400 K | <IV>**IV**</IV> | 128 |
| Naquadah | 7,200 K | <LuV>**LuV**</LuV> | 256 |
| Trinium | 9,001 K | <ZPM>**ZPM**</ZPM> | 256 |
| Tritanium | 10,800 K | <UV>**UV**</UV> | 512 |
| Zalloy | 13,499 K | <UHV>**UHV**</UHV> | 768 |
| Magmada Alloy | 16,199 K | <UEV>**UEV**</UEV> | 1,024 |
| Abyssal Alloy | 18,888 K | <UIV>**UIV**</UIV> | 1,280 |

"Made at" is the power of the Assembler recipe.

## What they do

| Machine | What better coils give you |
|---|---|
| [Electric Blast Furnace](../../Multiblocks/LV-to-EV/Electric-Blast-Furnace.md) | Hotter recipes, less power, perfect overclocks |
| [Alloy Blast Smelter](../../Multiblocks/IV-and-LuV/Alloy-Blast-Smelter.md) | The same as the EBF |
| [Pyrolyse Oven](../../Multiblocks/LV-to-EV/Pyrolyse-Oven.md) | Speed |
| [Cracker](../../Multiblocks/LV-to-EV/Cracker.md) | Less power |
| [Multi Smelter](../../Multiblocks/LV-to-EV/Multi-Smelter.md) | More items at once |
| [Large Chemical Reactor](../../Multiblocks/LV-to-EV/Large-Chemical-Reactor.md) (LCR) | Speed and less power |

## EBF heat bonuses

- Every **900 K** above what the recipe needs takes **5%** off the power.
- Every **1,800 K** above turns one overclock into a [perfect overclock](Overclock.md#perfect-overclock-poc).
- Each tier of power above <MV>**MV**</MV> adds **100 K**.

!!! example
    A recipe needs 1,800 K. With **Nichrome** coils (3,600 K) you are 1,800 K over, so you get 10% off the power and **1 perfect overclock**.

## LCR coil bonuses

The LCR uses **1 coil**, and any type works. Each step up adds **25% speed** and takes **5%** off the power.

| Coil | Speed | Power |
|---|---|---|
| Cupronickel | 75% | 100% |
| Kanthal | 100% | 95% |
| Nichrome | 125% | 90% |
| RTM Alloy | 150% | 85% |
| HSS-G | 175% | 80% |
| Naquadah | 200% | 75% |
| Trinium | 225% | 70% |
| Tritanium | 250% | 65% |
| Zalloy | 275% | 60% |
| Magmada Alloy | 300% | 55% |
| Abyssal Alloy | 325% | 50% |

The heat of the coil does not matter here, only which coil it is. The LCR does **not** get perfect overclocks from better coils.

The Extreme Chemical Reactor, [Chemical Plant](../../Multiblocks/UHV-and-UEV/Chemical-Plant.md), [Incomprehensible Chemical Reactor](../../Multiblocks/UIV-and-UXV/Incomprehensible-Chemical-Reactor.md) and [Atomic Materialization Plant](../../Multiblocks/UIV-and-UXV/Atomic-Materialization-Plant.md) get the same bonuses.

## Which ones to make

1. **Kanthal** as soon as you can, for <HV>**HV**</HV> materials.
2. **Nichrome** gives your first perfect overclocks, on Aluminium and Stainless Steel.
3. **Naquadah** is only a short stop. Make enough to get **Trinium**, then move every EBF to it.

All the coils in one machine must be the **same type**.
