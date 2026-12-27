---
title: Steam Turbine
author: SSWheatley
---

# Steam Turbine
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The **Large Steam Turbine** turns steam into power. You can start at <HV>**HV**</HV>, and it makes 1,024 EU/t before the rotor and holder boost it. It gives back **Distilled Water**.

The rotor and Rotor Holder maths is the same for every large turbine, so it lives on the [Gas Turbine](Gas%20Turbine.md#rotors-and-rotor-holders) page. For the short version of every generator, see [Generators](Generators.md#steam).

| Machine | Runs at | Base output | Rotor Holder | Fuel |
|---|---|---|---|---|
| **Large Steam Turbine** | <HV>**HV**</HV> | 1,024 EU/t | <HV>**HV**</HV> or better | Steam |

## Building a Steam Turbine

!!! abstract "Controller Recipe"

    === "**Large Steam Turbine**"

        | Machine | Input |
        |---|---|
        | **Crafting table** | 1 <HV>**HV**</HV> Machine Hull, 2 <HV>**HV**</HV> circuits, 4 Steel Gears, 2 Large Steel Fluid Pipes |

The shape is 4 wide, 3 high and 3 deep. You need:

| Part | Count | Notes |
|---|---|---|
| **Magnalium Turbine Casing** | 24 | Always casings |
| **Steel Gearbox Casing** | 2 | Middle row |
| **Rotor Holder** | 1 | At one end of the gearbox row |
| **Dynamo Hatch** | 1 | At the other end of the gearbox row |
| Casing or hatch | 7 | Your hatches go here, see below |

The **Rotor Holder** needs a clear 3x3 space in front of it.

Casings:

- **Magnalium Turbine Casing**: 6 Magnalium Plates and 1 Blue Steel Frame in a crafting table, with a hammer and a wrench. You get 2.
- **Steel Gearbox Casing**: 4 Steel Plates, 2 Steel Gears and 1 Steel Frame in an **Assembler** (circuit 4, 2.5 s, 16 EU/t). You get 2.

### Hatches

| Hatch | How many | What it does |
|---|---|---|
| **Input Hatch** | 1 or more | Brings in the steam |
| **Output Hatch** | 1 or more | Takes the Distilled Water |
| **Maintenance Hatch** | 1 | Needed to form |
| **Dynamo Hatch** | exactly 1 | Takes the power out |
| **Rotor Holder** | exactly 1 | Holds the rotor |

There is no Muffler Hatch on this one. If the **Output Hatch** is full the turbine voids the water, so it does not stall.

## Rotor and holder

See the full explanation on the [Gas Turbine](Gas%20Turbine.md#rotors-and-rotor-holders) page. In short:

- The holder must be <HV>**HV**</HV> or better.
- Each holder tier above <HV>**HV**</HV> gives 2x output and +10% efficiency.
- The rotor's Power and Efficiency multiply on top.

Worked example for this turbine: <HV>**HV**</HV> holder, **Steel Rotor** (Power 130%, Efficiency 105%), plain Steam (640 mB, 0.5 s, 32 EU/t per run).

| Step | Maths | Result |
|---|---|---|
| Holder tiers above | HV - HV | 0 |
| Max output | 1,024 x 130% | 1,331 EU/t |
| Efficiency | 105% x 100% | 105% |
| Parallels | 1,331 / 32, rounded up | 42 |
| Run time | 10 ticks x 1.05, rounded down | 10 ticks |
| Steam use | 42 x 640 mB per 10 ticks | 2,688 mB/t |
| Water back | 42 x 4 mB per 10 ticks | 16.8 mB/t |

!!! tip "Small efficiency numbers do nothing on plain Steam"
    A Steam run is only 10 ticks long and the game rounds down. You need at least 110% total efficiency to gain a tick, so the Steel Rotor's 105% saves no steam.

## Steam and boilers

Plain steam burns in the turbine at **500 EU per bucket**. The pack adds three hotter steams that give more EU per bucket.

| Steam | Per run | Time | EU per bucket | Distilled Water back |
|---|---|---|---|---|
| **Steam** | 640 mB | 0.5 s | 500 | 4 mB |
| **Warm Steam** | 640 mB | 0.6 s | 600 | 3 mB |
| **Hot Steam** | 640 mB | 0.7 s | 700 | 2 mB |
| **Extremely Hot Steam** | 640 mB | 0.8 s | 800 | 1 mB |

**EU per bucket** is recipe time x EU/t / amount, at 100% efficiency.

### Large Boilers

A Large Boiler turns **Water** into steam: 1 mB of Water makes 160 mB of steam. The boiler's tier decides which steam it makes.

| Boiler | Controller circuit | Max steam (mB/t) | Steam it makes | Water use (mB/t) |
|---|---|---|---|---|
| **Large Bronze Boiler** | <LV>**LV**</LV> | 800 | Steam | 5 |
| **Large Steel Boiler** | <HV>**HV**</HV> | 1,600 | Warm Steam | 10 |
| **Large Titanium Boiler** | <EV>**EV**</EV> | 3,200 | Hot Steam | 20 |
| **Large Tungstensteel Boiler** | <IV>**IV**</IV> | 6,400 | Extremely Hot Steam | 40 |

- Steam per tick equals the boiler's heat, so a cold boiler makes less. It heats by 1 per tick (the Tungstensteel one by 2).
- Needs plain **Water**. Distilled Water cannot go back in.
- The throttle can be turned down from 100% to 25% in steps of 5%.

!!! warning "Keep the water coming"
    A Large Boiler that cannot find the water it needs explodes. Keep the Input Hatch fed.

One boiler at full heat feeds this much power, before rotor efficiency:

| Boiler | Steam | EU/t |
|---|---|---|
| **Bronze** | 800 mB/t of Steam | 400 |
| **Steel** | 1,600 mB/t of Warm Steam | 960 |
| **Titanium** | 3,200 mB/t of Hot Steam | 2,240 |
| **Tungstensteel** | 6,400 mB/t of Extremely Hot Steam | 5,120 |

### Making hotter steam another way

!!! abstract "Hotter Steam Recipes"

    === "**Fluid Heater**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Fluid Heater** | 500 mB Steam | 1,000 mB Warm Steam | 1 s | <LV>**LV**</LV> (30) |
        | **Fluid Heater** | 500 mB Warm Steam | 1,000 mB Hot Steam | 1 s | <LV>**LV**</LV> (30) |
        | **Fluid Heater** | 500 mB Hot Steam | 1,000 mB Extremely Hot Steam | 1 s | <LV>**LV**</LV> (30) |

    === "**Thermal Boiler**"

        Right-click a Thermal Dynamo with a Steam Pipe to turn it into a boiler.

        | Machine | Input | Output |
        |---|---|---|
        | **Thermal Boiler** | 100 mB Water | 400 mB Steam |
        | **Thermal Boiler** | 50 mB Steam | 100 mB Warm Steam |
        | **Thermal Boiler** | 50 mB Warm Steam | 100 mB Hot Steam |
        | **Thermal Boiler** | 50 mB Hot Steam | 100 mB Extremely Hot Steam |

The **Fluid Heater** costs 600 EU a run, so it only pays off with an efficient rotor:

| Heating | Extra EU at 100% efficiency | Efficiency to break even |
|---|---|---|
| Steam to Warm | 350 | About 171% |
| Warm to Hot | 400 | About 150% |
| Hot to Extremely Hot | 450 | About 133% |

## What comes out

| Output | Where | Notes |
|---|---|---|
| **Power** | **Dynamo Hatch** | The EU/t from the maths above |
| **Distilled Water** | **Output Hatch** | 4, 3, 2 or 1 mB per 640 mB of steam |

Distilled Water cannot refill a Large Boiler, so send it to other recipes.

## Checklist

1. Build the 24 casings, 2 gearboxes and the hatches.
2. Put an <HV>**HV**</HV> (or better) **Rotor Holder** at one end and a **Dynamo Hatch** at the other.
3. Clear the 3x3 space in front of the holder and put a rotor in.
4. Feed steam into the **Input Hatch**. The holder needs 250 s or more to reach full speed.
