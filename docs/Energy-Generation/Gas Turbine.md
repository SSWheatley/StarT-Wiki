---
title: Gas Turbine
author: SSWheatley
---

# Gas Turbine
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The **Large Gas Turbine** burns gases and turns them into power. You can start at <EV>**EV**</EV>, and it makes 4,096 EU/t before the rotor and holder boost it.

This page also holds the **full rotor and Rotor Holder explanation**. The [Steam Turbine](Steam%20Turbine.md) and [Plasma Turbine](Plasma%20Turbine.md) pages link back here for it. For the short version of every generator, see [Generators](Generators.md#gas).

| Machine | Runs at | Base output | Rotor Holder | Fuel |
|---|---|---|---|---|
| **Large Gas Turbine** | <EV>**EV**</EV> | 4,096 EU/t | <EV>**EV**</EV> or better | Gases |

## Building a Gas Turbine

!!! abstract "Controller Recipe"

    === "**Large Gas Turbine**"

        | Machine | Input |
        |---|---|
        | **Crafting table** | 1 <EV>**EV**</EV> Machine Hull, 2 <EV>**EV**</EV> circuits, 4 Stainless Steel Gears, 2 Large Stainless Steel Fluid Pipes |

The shape is 4 wide, 3 high and 3 deep. You need:

| Part | Count | Notes |
|---|---|---|
| **Stainless Turbine Casing** | 24 | Always casings |
| **Stainless Steel Gearbox Casing** | 2 | Middle row |
| **Rotor Holder** | 1 | At one end of the gearbox row |
| **Dynamo Hatch** | 1 | At the other end of the gearbox row |
| Casing or hatch | 7 | Your hatches go here, see below |

The **Rotor Holder** needs a clear 3x3 space in front of it. If anything blocks it, the turbine will not run.

Casings:

- **Stainless Turbine Casing**: 6 Stainless Steel Plates and 1 Magnalium Turbine Casing in a crafting table, with a hammer and a wrench. You get 2.
- **Magnalium Turbine Casing**: 6 Magnalium Plates and 1 Blue Steel Frame in a crafting table, with a hammer and a wrench. You get 2.
- **Stainless Steel Gearbox Casing**: 4 Stainless Steel Plates, 2 Stainless Steel Gears and 1 Stainless Steel Frame in an **Assembler** (circuit 4, 2.5 s, 16 EU/t). You get 2.

### Hatches

| Hatch | How many | What it does |
|---|---|---|
| **Input Hatch** | 1 or more | Brings in the gas |
| **Muffler Hatch** | 1 | Needed to form. Collects ash, see [what comes out](#what-comes-out) |
| **Maintenance Hatch** | 1 | Needed to form |
| **Dynamo Hatch** | exactly 1 | Takes the power out |
| **Rotor Holder** | exactly 1 | Holds the rotor |

There is no output hatch, because a gas recipe makes no fluid.

The turbine voids any output it has no room for, so a full hatch does not stall it.

## Rotors and Rotor Holders

This applies to every large turbine: Steam, Gas and Plasma.

The power of a turbine comes from three things you can change:

- The **Rotor** (an item you put in the holder)
- The **Rotor Holder** (a hatch in the structure)
- How long the rotor has been spinning

### The rules

| What | Rule |
|---|---|
| **Holder tier** | Must be the same tier as the turbine, or higher. A lower holder gives no power at all |
| **Output** | Base output x 2 for every holder tier above the turbine, x the rotor's **Power** |
| **Efficiency** | Rotor **Efficiency** x (100% + 10% for every holder tier above). Never lower than 100% |
| **Fuel use** | Each run lasts longer by the efficiency, rounded down to a whole tick, so one bucket gives more EU |
| **Parallels** | Output is split into as many copies of the fuel recipe as needed, rounded up |
| **Spin-up** | Speed rises by 1 every tick, up to 2,000 + 1,000 x holder tier number. Output is x (speed / max speed) squared |
| **Spin-down** | When the turbine stops, speed falls by 3 every tick |
| **Wear** | The rotor loses 1 durability every second, plus 1 for every maintenance problem |

Rotor **Power** and **Efficiency** are shown as percentages on the rotor tooltip. A rotor with Power 130 gives 130% output.

!!! warning "Do not touch a spinning holder"
    If the rotor is moving, right-clicking the holder hurts you for the rotor's damage stat. You also cannot take the rotor out until it stops.

!!! tip
    Each holder tier up doubles the power and the fuel runs (parallels), but only gives +10% efficiency. That is **2x EU for about 1.8x the fuel**, so it is always worth it if you can feed it.

### Worked example

A **Large Gas Turbine** (<EV>**EV**</EV>) with an <EV>**EV**</EV> Rotor Holder, an **Aluminium Rotor** (Power 100%, Efficiency 140%), burning **Nitrobenzene** (1 mB, 2 s, 32 EU/t per run).

!!! abstract "Example"

    === "**EV holder**"

        | Step | Maths | Result |
        |---|---|---|
        | Holder tiers above | EV - EV | 0 |
        | Max output | 4,096 x 100% | 4,096 EU/t |
        | Efficiency | 140% x 100% | 140% |
        | Parallels | 4,096 / 32 | 128 |
        | Run time | 2 s x 1.4 | 2.8 s |
        | Fuel use | 128 mB per 2.8 s | about 45.7 mB/s |
        | EU per bucket | 4,096 x 56 ticks / 128 x 1,000 | 1,792,000 |
        | Full speed | 6,000 ticks | 300 s |

    === "**IV holder**"

        | Step | Maths | Result |
        |---|---|---|
        | Holder tiers above | IV - EV | 1 |
        | Max output | 4,096 x 2 x 100% | 8,192 EU/t |
        | Efficiency | 140% x 110% | 154% |
        | Parallels | 8,192 / 32 | 256 |
        | Run time | 2 s x 1.54 | 3.08 s |
        | Fuel use | 256 mB per 3.08 s | about 83.1 mB/s |
        | EU per bucket | 1,280,000 x 1.54 | 1,971,200 |
        | Full speed | 7,000 ticks | 350 s |

The jump from 45.7 to 83.1 mB/s is 1.8x the fuel for 2x the power.

While the rotor speeds up you get less power than the maximum, but the turbine still burns the full amount of fuel. At half speed you get a quarter of the power.

### Rotor stats

These are the stats the game lists for each rotor. The last column is what a **Large Gas Turbine** makes with an <EV>**EV**</EV> holder.

| Rotor | Power | Efficiency | Lasts | Output (EU/t) |
|---|---|---|---|---|
| **Aluminium** | 100% | 140% | 5.1 h | 4,096 |
| **Steel** | 130% | 105% | 12.7 h | 5,324 |
| **Titanium** | 130% | 115% | 26.7 h | 5,324 |
| **Tungstensteel** | 160% | 120% | 36.4 h | 6,553 |
| **HSS-S** | 250% | 180% | 40.4 h | 10,240 |

More rotors, higher up:

| Rotor | Power | Efficiency | Lasts |
|---|---|---|---|
| **Naquadah Alloy** | 190% | 120% | 57.1 h |
| **Neutronium** | 400% | 250% | 1,341 h |
| **Primordial Shadowyrm** | 12,800% | 400% | 235 h |
| **Raging Rimulatia** | 14,400% | 560% | 385 h |

**Lasts** is running time: 800 x (rotor durability to the power 0.65, rounded down) seconds, with no maintenance problems. Primordial Shadowyrm is the pack's own rotor, made in an Assembly Line (see [Plasma Turbine](Plasma%20Turbine.md#the-primordial-shadowyrm-rotor)).

### Making a rotor

A turbine rotor is two crafts away from plates:

!!! abstract "Rotor Recipes"

    === "**Turbine Blade**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Forming Press** | 5 Double Plates, 2 Screws (of the rotor's metal) | 1 s | <HV>**HV**</HV> (256) |

    === "**Turbine Rotor**"

        | Machine | Input | Time | EU/t |
        |---|---|---|---|
        | **Assembler** | 8 Turbine Blades, 1 Long Magnalium Rod | 10 s | <HV>**HV**</HV> (400) |

### Rotor Holders

Every holder holds one rotor. The **max speed** is 2,000 + 1,000 x the tier number.

| Holder | Max speed | To full speed |
|---|---|---|
| <HV>**HV**</HV> | 5,000 | 250 s |
| <EV>**EV**</EV> | 6,000 | 300 s |
| <IV>**IV**</IV> | 7,000 | 350 s |
| <LuV>**LuV**</LuV> | 8,000 | 400 s |
| <ZPM>**ZPM**</ZPM> | 9,000 | 450 s |

Higher up: <UV>**UV**</UV> 10,000 (500 s), <UHV>**UHV**</UHV> 11,000 (550 s), <UEV>**UEV**</UEV> 12,000 (600 s), <UIV>**UIV**</UIV> 13,000 (650 s).

The pack changes every holder recipe. All of them use circuit 3 in the **Assembler**, so program it.

!!! abstract "Rotor Holder Recipes"

    === "**HV to IV**"

        | Holder | Input | Fluid |
        |---|---|---|
        | <HV>**HV**</HV> | 1 <HV>**HV**</HV> Machine Hull, 4 Black Steel Gears, 4 Small Stainless Steel Gears | 144 mB Polyethylene |
        | <EV>**EV**</EV> | 1 <EV>**EV**</EV> Machine Hull, 4 Ultimet Gears, 4 Small Titanium Gears, 1 Titanium Ring | 288 mB Polyethylene |
        | <IV>**IV**</IV> | 1 <IV>**IV**</IV> Machine Hull, 4 HSS-G Gears, 1 <IV>**IV**</IV> Electric Motor, 4 Small Tungstensteel Gears, 1 Tungstensteel Ring | 144 mB Polytetrafluoroethylene |

        All three take 5 s in an **Assembler** at half the tier's power: <HV>**HV**</HV> 240 EU/t, <EV>**EV**</EV> 960 EU/t, <IV>**IV**</IV> 3,840 EU/t.

    === "**LuV to UV**"

        | Holder | Input | Fluid |
        |---|---|---|
        | <LuV>**LuV**</LuV> | 1 <LuV>**LuV**</LuV> Machine Hull, 4 HSS-S Gears, 1 <LuV>**LuV**</LuV> Electric Motor, 4 Small Rhodium Plated Palladium Gears, 6 HSS-S Rounds, 1 Rhodium Plated Palladium Ring | 288 mB Polytetrafluoroethylene |
        | <ZPM>**ZPM**</ZPM> | 1 <ZPM>**ZPM**</ZPM> Machine Hull, 4 Trinium Gears, 1 <ZPM>**ZPM**</ZPM> Electric Motor, 4 Small Osthendah Gears, 6 Osmiridium Rounds, 1 Osthendah Ring, 8 Fine Europium Wires | 144 mB Polybenzimidazole |
        | <UV>**UV**</UV> | 1 <UV>**UV**</UV> Machine Hull, 4 Tritan Steel Gears, 2 <UV>**UV**</UV> Electric Motors, 4 Small Darmstadtium Gears, 6 Tritan Steel Rounds, 1 Darmstadtium Ring, 1 <UV>**UV**</UV> circuit, 8 Fine Americium Wires | 288 mB Polybenzimidazole |

        All three take 5 s in an **Assembler** at half the tier's power: <LuV>**LuV**</LuV> 15,360 EU/t, <ZPM>**ZPM**</ZPM> 61,440 EU/t, <UV>**UV**</UV> 245,760 EU/t.

    === "**UHV to UIV**"

        These are made in an **Assembly Line** and each needs the holder one tier below as research (Research Station). They take 20 s, at <UHV>**UHV**</UHV> (1,966,080 EU/t), <UEV>**UEV**</UEV> (7,864,320 EU/t) and <UIV>**UIV**</UIV> (31,457,280 EU/t).

        | Holder | Main input | Fluid |
        |---|---|---|
        | <UHV>**UHV**</UHV> | 1 <UHV>**UHV**</UHV> Machine Hull, 4 Zalloy Gears, 2 <UHV>**UHV**</UHV> Electric Motors, 6 Small Neutronium Gears, 8 Zircalloy 4 Rounds, 1 Neutronium Ring, 2 <UHV>**UHV**</UHV> Transmission Assemblies, 1 <UHV>**UHV**</UHV> circuit, 12 Fine Zirconium Wires | 288 mB Polyether Ether Ketone, 5,000 mB Lubricant |
        | <UEV>**UEV**</UEV> | 1 <UEV>**UEV**</UEV> Machine Hull, 4 Starium Alloy Gears, 2 <UEV>**UEV**</UEV> Electric Motors, 6 Small Mythrolic Alloy Gears, 8 Magmada Alloy Rounds, 1 Mythrolic Alloy Ring, 2 <UEV>**UEV**</UEV> Transmission Assemblies, 1 <UEV>**UEV**</UEV> Precision Drive Mechanism, 1 <UEV>**UEV**</UEV> circuit, 12 Fine Adamantine Wires | 576 mB Polyether Ether Ketone, 5,000 mB Tungsten Disulfide |
        | <UIV>**UIV**</UIV> | 1 <UIV>**UIV**</UIV> Machine Hull, 4 Ohmderblux Alloy Gears, 2 <UIV>**UIV**</UIV> Electric Motors, 6 Small Chaotixic Alloy Gears, 8 Abyssal Alloy Rounds, 1 Chaotixic Alloy Ring, 2 <UIV>**UIV**</UIV> Transmission Assemblies, 1 <UIV>**UIV**</UIV> Precision Drive Mechanism, 1 <UIV>**UIV**</UIV> circuit, 1 <UIV>**UIV**</UIV> Field Generator, 16 Fine Xeproda Wires | 432 mB Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate, 10,000 mB Tungsten Disulfide |

## Fuel

Gas turbines burn a gas from their own recipe list. Nitrobenzene is the standard choice because it gives by far the most power per bucket,.

**EU per bucket** is at 100% efficiency (recipe time x EU/t / amount). Multiply by your total efficiency from the [rules](#the-rules).

!!! abstract "All gas fuels"

    === "**Best first**"

        | Fuel | Per run | Time | EU per bucket |
        |---|---|---|---|
        | **Nitrobenzene** | 1 mB | 2 s | 1,280,000 |
        | **Benzene** | 1 mB | 0.55 s | 352,000 |
        | **LPG** | 1 mB | 0.5 s | 320,000 |
        | **Butane** | 4 mB | 1.85 s | 296,000 |
        | **Phenol** | 1 mB | 0.45 s | 288,000 |
        | **Butene** | 1 mB | 0.4 s | 256,000 |
        | **Propane** | 4 mB | 1.45 s | 232,000 |
        | **Butadiene** | 16 mB | 5.1 s | 204,000 |
        | **Propene** | 1 mB | 0.3 s | 192,000 |
        | **Ethane** | 4 mB | 1.05 s | 168,000 |
        | **Refinery Gas** | 1 mB | 0.25 s | 160,000 |
        | **Ethylene** | 1 mB | 0.2 s | 128,000 |
        | **Methane** | 2 mB | 0.35 s | 112,000 |
        | **Coal Gas** | 1 mB | 0.15 s | 96,000 |
        | **Sulfuric Naphtha** | 4 mB | 0.25 s | 40,000 |
        | **Sulfuric Gas** | 32 mB | 1.25 s | 25,000 |
        | **Wood Gas** | 8 mB | 0.3 s | 24,000 |
        | **Natural Gas** | 8 mB | 0.25 s | 20,000 |

Every run is 32 EU/t before the rotor and holder. The pack removes the Natural Gas deposits, so these fuels come from your chemistry lines.

## What comes out

| Output | Where | Notes |
|---|---|---|
| **Power** | **Dynamo Hatch** | The EU/t from the maths above |
| **Tiny Pile of Ashes** | **Muffler Hatch** | A chance every run |
| Fluids | Nothing | Gas recipes have no fluid output |

The **Muffler Hatch** roll chance is 10% x the hatch's tier number (<HV>**HV**</HV> is 30%), and it needs a clear space in front. The hatch stores up to (tier number + 1) squared stacks.

## Checklist

1. Build the 24 casings, 2 gearboxes and the hatches.
2. Put a **Rotor Holder** at one end and a **Dynamo Hatch** at the other.
3. Clear the 3x3 space in front of the holder.
4. Put a rotor in the holder.
5. Feed gas in. It takes 5 minutes or more to reach full power.
