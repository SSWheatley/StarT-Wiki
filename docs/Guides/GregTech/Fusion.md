---
title: "Fusion"
author: SSWheatley
---

# Fusion
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Fusion Reactors join two fluids into a new one. You need them for **new metals** from <LuV>**LuV**</LuV> on, and for **plasma** to burn in [Plasma Turbines](<../../Energy-Generation/Plasma Turbine.md>).

## Three things a recipe needs

1. **A good enough reactor**, for the EU/t.
2. **Enough stored energy** to start. Each Energy Hatch adds to what the reactor can hold.
3. **Good enough reflectors** inside it.

If a recipe won't start, check the energy first. Most of the time you need **more Energy Hatches**.

## Reactors

| Reactor | Tier | Storage for each hatch | With 16 hatches |
|---|---|---|---|
| [MK I](../../Multiblocks/IV-and-LuV/Fusion-Reactor-MK-I.md) | <LuV>**LuV**</LuV> | 10M EU | 160M EU |
| [MK II](../../Multiblocks/ZPM-and-UV/Fusion-Reactor-MK-II.md) | <ZPM>**ZPM**</ZPM> | 20M EU | 320M EU |
| [MK III](../../Multiblocks/ZPM-and-UV/Fusion-Reactor-MK-III.md) | <UV>**UV**</UV> | 40M EU | 640M EU |
| [AUX I](../../Multiblocks/UHV-and-UEV/Auxiliary-Boosted-Fusion-Reactor-MK-I.md) | <UHV>**UHV**</UHV> | 80M EU | 1,280M EU |
| [MK IV](../../Multiblocks/UHV-and-UEV/Fusion-Reactor-MK-IV.md) | <UEV>**UEV**</UEV> | 160M EU | 2,560M EU |
| [AUX II](../../Multiblocks/UIV-and-UXV/Auxiliary-Boosted-Fusion-Reactor-MK-II.md) | <UIV>**UIV**</UIV> | 320M EU | 5,120M EU |

The two **AUX** reactors can run several recipes at once with **Absolute Parallel Hatches**.

## Reflectors

| Tier | Reflector casing | Where to make it |
|---|---|---|
| T1 | Basic Neutron Reflector Casing | Cleanroom |
| T2 | Advanced Neutron Reflector Casing | Cleanroom |
| T3 | Complex Neutron Reflector Casing | Cleanroom |
| T4 | Reinforced Neutron Reflector Casing | Sterile Cleanroom |
| T5 | Borealic Neutron Reflector Casing | Sterile Cleanroom |
| T6 | Draconic Neutron Reflector Casing | Sterile Cleanroom |
| T7 | Prismalic Neutron Reflector Casing | [Abyssal Isolation Chamber](../../Multiblocks/UIV-and-UXV/Abyssal-Isolation-Chamber.md) |

You make each casing from the one before it, so upgrading never wastes the old ones.

A reflector **better than the recipe needs** makes it 2x faster for 2x the power, for every tier above. [Fusion overclocks](Overclock.md#fusion-overclock-foc) explains how that adds up.

## Recipes

Sorted by the first reactor that can run them. "To start" is the energy the reactor must hold.

!!! abstract "Fusion recipes"

    === "**MK I**"

        | Makes | From | Reflector | To start | EU/t | Time |
        |---|---|---|---|---|---|
        | **Helium Plasma**<br>1,000 mB | 1,000 mB Deuterium<br>1,000 mB Tritium | T1 | 40M EU | 4,096 | 7.2 s |
        | **Lutetium**<br>144 mB | 144 mB Lanthanum<br>144 mB Silicon | T1 | 80M EU | 7,680 | 7.2 s |
        | **Europium**<br>144 mB | 144 mB Neodymium<br>3,000 mB Hydrogen | T1 | 150M EU | 24,576 | 28.8 s |

    === "**MK II**"

        | Makes | From | Reflector | To start | EU/t | Time |
        |---|---|---|---|---|---|
        | **Radon**<br>1,000 mB | 144 mB Gold<br>100 mB Mercury | T1 | 200M EU | 30,720 | 28.8 s |
        | **Duranium**<br>144 mB | 144 mB Gallium<br>1,000 mB Radon | T2 | 170M EU | 16,384 | 28.8 s |
        | **Oxygen Plasma**<br>1,000 mB | 144 mB Carbon<br>1,000 mB Helium 3 | T2 | 180M EU | 4,096 | 12.8 s |
        | **Argon Plasma**<br>1,000 mB | 144 mB Carbon<br>144 mB Magnesium | T2 | 180M EU | 24,576 | 7.2 s |
        | **Darmstadtium**<br>144 mB | 288 mB Arsenic<br>144 mB Ruthenium | T2 | 200M EU | 30,720 | 28.8 s |
        | **Nitrogen Plasma**<br>1,000 mB | 144 mB Beryllium<br>3,000 mB Deuterium | T2 | 280M EU | 16,384 | 7.2 s |
        | **Tin Plasma**<br>144 mB | 144 mB Silver<br>1,500 mB Helium 3 | T2 | 280M EU | 24,576 | 7.2 s |
        | **Tritanium**<br>144 mB | 288 mB Titanium<br>144 mB Duranium | T3 | 200M EU | 30,720 | 21.6 s |
        | **Americium 245**<br>144 mB | 144 mB Lutetium<br>144 mB Chromium | T3 | 200M EU | 49,152 | 14.4 s |

    === "**MK III**"

        | Makes | From | Reflector | To start | EU/t | Time |
        |---|---|---|---|---|---|
        | **Iron Plasma**<br>144 mB | 144 mB Silicon<br>144 mB Magnesium | T3 | 360M EU | 7,680 | 10.8 s |
        | **Nickel Plasma**<br>144 mB | 144 mB Potassium<br>1,000 mB Fluorine | T3 | 480M EU | 30,720 | 7.2 s |
        | **Neutronium**<br>144 mB | 216 mB Americium 245<br>288 mB Naquadria | T3 | 600M EU | 117,964 | 72 s |

    === "**AUX I**"

        | Makes | From | Reflector | To start | EU/t | Time |
        |---|---|---|---|---|---|
        | **Americium 245 Plasma**<br>144 mB | 144 mB Plutonium 238<br>3,500 mB Hydrogen | T4 | 760M EU | 98,304 | 15.6 s |
        | **Magmatic Plasma**<br>144 mB | 500 mB Infernal Concentrate<br>288 mB Iron Plasma | T5 | 720M EU | 66,666 | 12.8 s |
        | **Oganesson Plasma**<br>1,500 mB | 144 mB Fermium 257<br>360 mB Selenium | T5 | 800M EU | 61,440 | 7.2 s |
        | **Aurourium**<br>144 mB | 396 mB Nether Star Concentrate<br>108 mB Seaborgium | T5 | 888M EU | 884,736 | 19.2 s |
        | **Borealic Concentrate**<br>144 mB | 135 mB Stellarium<br>9 mB Aurourium | T5 | 1,200M EU | 1,023,948 | 3.6 s |
        | **Paradox Plasma**<br>144 mB | 200 mB Chaos-Centric Void<br>200 mB Order-Centric Void | T6 | 900M EU | 294,912 | 16.2 s |
        | **Voidic Plasma**<br>144 mB | 432 mB Echo Fluid<br>144 mB Void | T6 | 1,040M EU | 344,064 | 19.2 s |
        | **Preon Plasma**<br>144 mB | 500 mB Utopian Akreyrium<br>50 mB Dragon Breath | T6 | 1,160M EU | 688,128 | 9.6 s |

## What to make first

1. **Europium** on MK I, for Crystal circuits. It needs **15 Energy Hatches**.
2. **Duranium** and **Darmstadtium** on MK II, with **T2** reflectors.
3. **Tritanium** and **Americium** on MK II, with **T3** reflectors.
4. **Neutronium** on MK III. It needs **15 Energy Hatches**.
