---
title: Plasma Turbine
author: SSWheatley
---

# Plasma Turbine
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Plasma turbines burn the hot plasma from fusion and give back the cooled fluid. There are three: the **Large Plasma Turbine**, and the two boosted ones, the **Supreme Plasma Turbine** (SPT) and the **Nyinsane Plasma Turbine** (NPT).

The rotor and Rotor Holder maths is the same for every large turbine, so it lives on the [Gas Turbine](Gas%20Turbine.md#rotors-and-rotor-holders) page. For the short version of every generator, see [Generators](Generators.md#plasma).

| Machine | Built from | Base output | Rotor Holder | Power out |
|---|---|---|---|---|
| **Large Plasma Turbine** | <LuV>**LuV**</LuV> parts, runs at <IV>**IV**</IV> | 16,384 EU/t | <IV>**IV**</IV> or better | **Dynamo Hatch** |
| **Supreme Plasma Turbine** | <UHV>**UHV**</UHV> parts | 98,304 EU/t | <IV>**IV**</IV> or better | **Laser Source Hatch** |
| **Nyinsane Plasma Turbine** | <UIV>**UIV**</UIV> parts | 196,608 EU/t | <IV>**IV**</IV> or better | **Laser Source Hatch** |

All three run at <IV>**IV**</IV> as far as the rotor maths goes, whatever they are built from. The SPT and NPT are a Large Plasma Turbine with 6x and 12x the output, so a better holder than <IV>**IV**</IV> still multiplies them.

## Large Plasma Turbine

!!! abstract "Controller Recipe"

    === "**Large Plasma Turbine**"

        | Machine | Input |
        |---|---|
        | **Crafting table** | 1 <LuV>**LuV**</LuV> Machine Hull, 2 <LuV>**LuV**</LuV> circuits, 4 Tungstensteel Gears, 2 Large Tungstensteel Fluid Pipes |

The shape is 4 wide, 3 high and 3 deep. You need:

| Part | Count | Notes |
|---|---|---|
| **Tungstensteel Turbine Casing** | 24 | Always casings |
| **Tungstensteel Gearbox Casing** | 2 | Middle row |
| **Rotor Holder** | 1 | <IV>**IV**</IV> or better, at one end of the gearbox row |
| **Dynamo Hatch** | 1 | At the other end of the gearbox row |
| Casing or hatch | 7 | Your hatches go here, see below |

The **Rotor Holder** needs a clear 3x3 space in front of it.

Casings:

- **Tungstensteel Turbine Casing**: 6 Tungstensteel Plates and 1 Magnalium Turbine Casing in a crafting table, with a hammer and a wrench. You get 2. The Magnalium one is in the [Steam Turbine](Steam%20Turbine.md#building-a-steam-turbine) page.
- **Tungstensteel Gearbox Casing**: 4 Tungstensteel Plates, 2 Tungstensteel Gears and 1 Tungstensteel Frame in an **Assembler** (circuit 4, 2.5 s, 16 EU/t). You get 2.

| Hatch | How many | What it does |
|---|---|---|
| **Input Hatch** | 1 or more | Brings in the plasma |
| **Output Hatch** | 1 or more | Takes the cooled fluid |
| **Maintenance Hatch** | 1 | Needed to form |
| **Dynamo Hatch** | exactly 1 | Takes the power out |
| **Rotor Holder** | exactly 1 | Holds the rotor |

There is no Muffler Hatch. If the **Output Hatch** is full the turbine voids the fluid, so it does not stall.

## Plasma fuels

The pack replaces the normal plasma recipes with its own. Every recipe makes 2,048 EU/t, except Magmatic at 8,192 EU/t. The SPT and NPT use the same recipes.

**EU per bucket** is at 100% efficiency (recipe time x EU/t / amount). Multiply it by your total efficiency from the [rotor rules](Gas%20Turbine.md#the-rules).

| Plasma | Per run | Time | EU per bucket | Cooled fluid back |
|---|---|---|---|---|
| **Magmatic Plasma** | 1 mB | 37.4 s | 6,127,616,000 | Infernal Concentrate |
| **Americium 245 Plasma** | 1 mB | 49.2 s | 2,015,232,000 | Americium 245 |
| **Nickel Plasma** | 1 mB | 9 s | 368,640,000 | Nickel |
| **Iron Plasma** | 1 mB | 6.75 s | 276,480,000 | Iron |
| **Tin Plasma** | 1 mB | 4.2 s | 172,032,000 | Tin |
| **Argon Plasma** | 5 mB | 5.8 s | 47,513,600 | Argon |
| **Nitrogen Plasma** | 5 mB | 5.5 s | 45,056,000 | Nitrogen |
| **Oxygen Plasma** | 5 mB | 4.9 s | 40,140,800 | Oxygen |
| **Helium Plasma** | 5 mB | 1.35 s | 11,059,200 | Helium |

You get back the same amount that went in, as the plain fluid of that element.

## Worked example

!!! abstract "Examples"

    === "**Large Plasma Turbine**"

        A **Large Plasma Turbine** with an <IV>**IV**</IV> holder, a **Primordial Shadowyrm Rotor** (Power 12,800%, Efficiency 400%) and **Helium Plasma** (5 mB, 1.35 s, 2,048 EU/t).

        | Step | Maths | Result |
        |---|---|---|
        | Holder tiers above | IV - IV | 0 |
        | Max output | 16,384 x 12,800% | 2,097,152 EU/t |
        | Efficiency | 400% x 100% | 400% |
        | Parallels | 2,097,152 / 2,048 | 1,024 |
        | Run time | 1.35 s x 4 | 5.4 s |
        | Plasma use | 1,024 x 5 mB per 5.4 s | about 948 mB/s |
        | EU per bucket | 11,059,200 x 4 | 44,236,800 |
        | Full speed | 7,000 ticks | 350 s |

    === "**Supreme Plasma Turbine**"

        An **SPT** with an <IV>**IV**</IV> holder, a **Neutronium Rotor** (Power 400%, Efficiency 250%), **Helium Plasma** and Tungsten Disulfide boosting (x1.25).

        | Step | Maths | Result |
        |---|---|---|
        | Holder tiers above | IV - IV | 0 |
        | Max output | 98,304 x 400% | 393,216 EU/t |
        | Parallels | 393,216 / 2,048 | 192 |
        | Efficiency | 250% x 100% | 250% |
        | Run time | 1.35 s x 2.5 | 3.375 s |
        | Plasma use | 192 x 5 mB per 3.375 s | about 284 mB/s |
        | With boost | 393,216 x 1.25 | 491,520 EU/t |
        | EU per bucket | 11,059,200 x 2.5 x 1.25 | 34,560,000 |

The boost multiplies the power only. It does not change how much plasma you burn.

## Supreme and Nyinsane Plasma Turbines

Both are a boosted Large Plasma Turbine. You can start at <UHV>**UHV**</UHV> for the SPT and <UIV>**UIV**</UIV> for the NPT.

### Boosting

While it runs, the turbine checks its boosters every 3.6 s and takes what it needs from your hatches. The amounts below are per hour of running.

| Turbine | Parallels | No Tungsten Disulfide | With Tungsten Disulfide | Plus coolant |
|---|---|---|---|---|
| **SPT** | 6x a Large | 90% | 125% (1,000 B/h) | 200% (Superstate Helium 3, 2,500 B/h) |
| **NPT** | 12x a Large | 80% | 150% (2,500 B/h) | 300% (Oganesson Stabilized Bose-Einstein Condensate, 800 B/h) |

- The coolant only works while Tungsten Disulfide is supplied.
- Percentages are of the base output, so the SPT at 200% makes 196,608 EU/t with an <IV>**IV**</IV> holder and a 100% rotor.

!!! tip
    The questbook says the SPT is worth it if you use the coolant boost. If it has trouble forming, break the controller and place it again.

### Building the SPT and NPT

!!! abstract "Controller Recipes"

    === "**Supreme Plasma Turbine**"

        | Machine | Input | Fluid | Time | EU/t |
        |---|---|---|---|---|
        | **Assembly Line** | 1 <UHV>**UHV**</UHV> Machine Hull, 6 Dense Enriched Naquadah Plates, 4 Neutronium Gears, 6 Small Naquadah Alloy Gears, 8 Enriched Naquadah Huge Fluid Pipes, 6 <UHV>**UHV**</UHV> circuits, 64 Fine Ruthenium Trinium Americium Neutronate Wires, 64 UHPIC Chips | 4,320 mB Polyether Ether Ketone, 5,000 mB Naquadria, 2,500 mB Lubricant | 30 s | <UHV>**UHV**</UHV> (983,040) |

        Research: a Large Plasma Turbine in the Research Station (128 CWU/t).

    === "**Nyinsane Plasma Turbine**"

        | Machine | Input | Fluid | Time | EU/t |
        |---|---|---|---|---|
        | **Assembly Line** | 1 <UIV>**UIV**</UIV> Machine Hull, 6 Dense Nyanium Plates, 4 Chaotixic Alloy Gears, 6 Small Nyanium Gears, 8 Nyanium Huge Fluid Pipes, 6 <UIV>**UIV**</UIV> circuits, 64 Fine Rhenium Super-Composite Alloy Wires, 160 UEPIC Chips | 4,320 mB Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate, 5,000 mB Calamatium, 2,500 mB Tungsten Disulfide | 30 s | <UIV>**UIV**</UIV> (15,728,640) |

        Research: a Supreme Plasma Turbine in the Research Station (192 CWU/t). The UEPIC Chips come as stacks of 64, 64 and 32.

The two share a shape. You need:

| Part | Count | SPT | NPT |
|---|---|---|---|
| Machine casing | 40 | Reinforced Enriched Naquadah Machine Casing | Meowgnificent Nyanium Machine Casing |
| Frame | 28 | Void Frame | Draconyallium Frame |
| Engine intake | 16 | Supreme Engine Intake Casing | Nyinsane Engine Intake Casing |
| Heat escape | 8 | Enriched Naquadah Heat Escape Casing | Nyanium Heat Escape Casing |
| Gearbox | 4 | Enriched Naquadah Gearbox Casing | Nyanium Gearbox Casing |
| **Rotor Holder** | 1 | <IV>**IV**</IV> or better | <IV>**IV**</IV> or better |
| **Laser Source Hatch** | 1 | Takes the power out | Takes the power out |
| Casing or hatch | 7 | Your hatches go here | Your hatches go here |

The Rotor Holder sits at one end of the row of 4 gearboxes, and the **Laser Source Hatch** at the other. Keep a clear 3x3 space in front of the holder.

| Hatch | How many | What it does |
|---|---|---|
| **Input Hatch** | 1 or more | Brings in plasma, Tungsten Disulfide and coolant |
| **Output Hatch** | 1 or more | Takes the cooled fluid |
| **Maintenance Hatch** | exactly 1 | Needed to form |

## The Primordial Shadowyrm rotor

This rotor makes 128x the power at 400% efficiency. See the [rotor stats](Gas%20Turbine.md#rotor-stats) for how it compares. It is a **Turbine Rotor** made of **Primordial Shadowyrm**, and the pack replaces its normal recipe.

!!! abstract "Rotor Recipes"

    === "**Turbine Blade**"

        | Machine | Input | Fluid | Time | EU/t |
        |---|---|---|---|---|
        | **Assembler** | 5 Double Primordial Shadowyrm Plates, 8 Primordial Shadowyrm Foils, 2 Primordial Shadowyrm Screws | 720 mB Void | 2.5 s | <UEV>**UEV**</UEV> (3,932,160) |

    === "**Turbine Rotor**"

        | Machine | Input | Fluid | Time | EU/t |
        |---|---|---|---|---|
        | **Assembly Line** | 1 Void Frame, 1 <UIV>**UIV**</UIV> Transmission Assembly, 8 Primordial Shadowyrm Turbine Blades, 16 Fine Rhenium Super-Composite Alloy Wires | 15,000 mB Tungsten Disulfide, 1,080 mB Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 30 s | <UEV>**UEV**</UEV> (7,864,320) |

        Research: the Primordial Shadowyrm Rotor in the Research Station (192 CWU/t).

## What comes out

| Output | Where | Notes |
|---|---|---|
| **Power** | **Dynamo Hatch** (Large) or **Laser Source Hatch** (SPT, NPT) | The EU/t from the maths above |
| **Cooled fluid** | **Output Hatch** | Same amount as the plasma you put in |

## Checklist

1. Build the machine and its hatches, and clear the 3x3 space in front of the holder.
2. Put an <IV>**IV**</IV> (or better) **Rotor Holder** in and a rotor in the holder.
3. Feed plasma into the **Input Hatch**.
4. For the SPT or NPT, also feed Tungsten Disulfide, and then coolant.
5. Give it about 6 minutes to spin up to full speed with an <IV>**IV**</IV> holder.
