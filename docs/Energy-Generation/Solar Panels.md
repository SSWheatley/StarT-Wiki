---
title: Solar Panels
author: SSWheatley
---

# Solar Panels
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Solar Panels and Arrays make power from the sun, but **the cells inside them wear out and break**. Keep spare cells in the machine and it swaps them in for you. The broken ones come out, and you **repair** them in a **Canner**.

There are five machines, from <EV>**EV**</EV> to <UHV>**UHV**</UHV>. The small ones are **Solar Panels**. The two big ones are **Solar Arrays**.

## Cells wear out

Each **Solar Cell** is a block you build into the machine. It makes power in daylight and **heats up** while it does. Heat is what kills it:

- A cell **breaks** if it gets hotter than its max temperature.
- A cell also **breaks** if its durability runs out. The hotter it is, the faster durability drops.
- A broken cell makes **no power**.
- At night, or with no view of the sky, the cell cools down by 0.1 K per cycle (not below 273 K).

A **cycle** is 6 seconds. Heat and durability only change once per cycle.

!!! abstract "Replace and repair"

    === "**1. Replace**"

        Put **spare cells** of the same type in the **Item Input Bus**. When a cell breaks, the machine uses one spare to make it work again, and puts a **broken cell** in the **Item Output Bus**.

        - The new cell starts at full durability and 300 K.
        - Keep room in the output bus for the broken cells.
        - You don't have to place or break any blocks.

    === "**2. Repair**"

        Repair the broken cells from the output bus in a **Canner**. You get a working cell back, plus a **Damaged Photovoltaic Cell**.

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Canner** | 1 broken Solar Cell, 1 Photovoltaic Cell (same tier), 288 mB Soldering Alloy | 1 Solar Cell, 1 Damaged Photovoltaic Cell | 15 s | Same as the [cell recipe](#crafting-cells) |

        - <UV>**UV**</UV> and <UHV>**UHV**</UHV> cells use 288 mB **Indium-Tin-Lead-Cadmium Soldering Alloy** instead.
        - Recycle the Damaged Photovoltaic Cell in a **Macerator**. See [Crafting cells](#crafting-cells).

## What each machine makes

Each cell makes a fixed amount of EU/t. The machine adds up all working cells that can see the sky, then applies its **multiplier**.

| Machine | Tier | Size (W x D x H) | Cell slots | Cell output (EU/t) | Multiplier | Max output (EU/t) |
|---|---|---|---|---|---|---|
| **Solar Panel** | <EV>**EV**</EV> | 3 x 3 x 3 | 9 | 512 (<HV>HV</HV>) | x1.0 | 4,608 |
| **Solar Panel** | <IV>**IV**</IV> | 5 x 3 x 3 | 15 | 2,048 (<EV>EV</EV>) | x1.05 | 32,256 |
| **Solar Panel** | <LuV>**LuV**</LuV> | 7 x 3 x 3 | 21 | 8,192 (<IV>IV</IV>) | x1.1 | 189,235 |
| **Solar Array** | <UV>**UV**</UV> | 11 x 11 x 5 | 64 | 131,072 (<ZPM>ZPM</ZPM>) | x1.2 (x1.325 cooled) | 10,066,329 (11,114,905 cooled) |
| **Solar Array** | <UHV>**UHV**</UHV> | 17 x 17 x 7 | 188 | 524,288 (<UV>UV</UV>) | x1.25 (x1.45 cooled) | 123,207,680 (142,920,908 cooled) |

- Each cell's tier is one below its name. The <EV>**EV**</EV> Solar Cell makes <HV>HV</HV> power.
- Max output is every slot filled with the matching cell, all working and in full daylight.
- There is a <ZPM>**ZPM**</ZPM> Solar Cell (32,768 EU/t) but no <ZPM>**ZPM**</ZPM> machine. Use it in the <UV>**UV**</UV> Array.
- Any cell fits any Panel or Array, so you can mix tiers. Every cell gets the machine's multiplier.

### Cells

| Cell | Durability | Max temp (K) | Heating modifier | Heat per cycle, in a Panel | Heat per cycle, in an Array | Array, cooled |
|---|---|---|---|---|---|---|
| <EV>**EV**</EV> | 2,048 | 350 | 1 | 0.2 K | 0.3 K | 0.18 K |
| <IV>**IV**</IV> | 3,072 | 370 | 0.95 | 0.19 K | 0.285 K | 0.171 K |
| <LuV>**LuV**</LuV> | 4,096 | 390 | 0.9 | 0.18 K | 0.27 K | 0.162 K |
| <ZPM>**ZPM**</ZPM> | 6,144 | 410 | 0.85 | 0.17 K | 0.255 K | 0.153 K |
| <UV>**UV**</UV> | 8,192 | 430 | 0.8 | 0.16 K | 0.24 K | 0.144 K |
| <UHV>**UHV**</UHV> | 12,288 | 450 | 0.75 | 0.15 K | 0.225 K | 0.135 K |

Heat per cycle = heating modifier x the machine's base heat. Base heat is 0.2 K in a Panel, 0.3 K in an uncooled Array and 0.18 K in a cooled Array.

## Heat and durability

Overheat % = (temperature - 273) / (max temperature - 273)

| Overheat | Durability lost per cycle |
|---|---|
| Under 70% | 1 |
| 70% to under 80% | 2 |
| 80% to under 90% | 4 |
| 90% and over | 8 |

Cells cool at night, but only by 0.1 K per cycle, so they still get hotter day after day until they break. In every machine here, a cell **breaks from heat** before its durability runs out.

This is roughly how long a new cell lasts with clear weather and normal 20 minute days, nights included:

| Machine, with its own cell | Not cooled | Cooled |
|---|---|---|
| <EV>**EV**</EV> Panel | 1 hour | - |
| <IV>**IV**</IV> Panel | 1.8 hours | - |
| <LuV>**LuV**</LuV> Panel | 2.5 hours | - |
| <UV>**UV**</UV> Array | 2.4 hours | 6 hours |
| <UHV>**UHV**</UHV> Array | 3 hours | 8.5 hours |

In non-stop daylight they last less than half as long. For example, an <EV>**EV**</EV> cell gains 0.2 K every 6 s, so going from 300 K to its 350 K limit takes 250 cycles, or **25 minutes**.

## Daylight, sky and dimension

- Power is only made **in daytime**. At night the machine makes nothing.
- A cell only counts if it can **see the sky**. A covered cell makes no power and just cools down.
- A few broken or covered cells only lose their own share. The rest keep working.
- Switching the machine off pauses everything. Cells don't cool down while it is off.

## Cooling (<UV>**UV**</UV> and <UHV>**UHV**</UHV> Arrays)

Feed an Array **De-ionized Water** through a **Fluid Input Hatch**. While it has water, the Array is **cooled**:

| Array | Water |
|---|---|
| <UV>**UV**</UV> | 1,000 buckets per hour |
| <UHV>**UHV**</UHV> | 2,500 buckets per hour |

While cooled:

- Cells heat up more slowly (see the table above).
- The output multiplier goes up: <UV>**UV**</UV> x1.2 to x1.325, <UHV>**UHV**</UHV> x1.25 to x1.45.
- The machine tells you with **Actively cooled** or **Not actively cooled** on its screen.

Panels (<EV>**EV**</EV> to <LuV>**LuV**</LuV>) can't be cooled.

## Building

On **Panels** the cells are a flat layer on top. On **Arrays** they form a big dish. Either way, keep the sky above them clear.

| Machine | Casing | Frame | Extra |
|---|---|---|---|
| **Solar Panel** (<EV>**EV**</EV> to <LuV>**LuV**</LuV>) | Solid Machine Casing | Steel Frame | - |
| **Solar Array** (<UV>**UV**</UV>) | Reinforced Enriched Naquadah Machine Casing | Naquadah Alloy Frame | 1 <UV>UV</UV> Lapotronic Capacitor in the middle |
| **Solar Array** (<UHV>**UHV**</UHV>) | Reinforced Enriched Naquadah Machine Casing | Naquadah Alloy Frame | 1 <UHV>UHV</UHV> Ultimate Capacitor in the middle |

!!! abstract "Hatches (casing spots)"

    | Hatch | <EV>EV</EV> to <LuV>LuV</LuV> Panels | <UV>UV</UV> and <UHV>UHV</UHV> Arrays |
    |---|---|---|
    | Item Input Bus (spare cells) | Up to 1 | Up to 1 |
    | Item Output Bus (broken cells) | Up to 1 | Up to 1 |
    | Fluid Input Hatch (De-ionized Water) | - | Up to 1 |
    | Power out | Exactly 1 **Dynamo Hatch** | Exactly 1 **Laser Source Hatch** |
    | Redstone Interface | Up to 2 | Up to 2 |

    - The **Redstone Interface** gives a signal for how hot the cells are and how many are broken.

!!! tip "Dynamo Hatch size"
    With matching cells, a full <EV>**EV**</EV> or <IV>**IV**</IV> Panel makes more than 2A, so use a **4A** Dynamo Hatch of the same tier. A full <LuV>**LuV**</LuV> Panel makes almost 6A, so use a **16A** one.

## Crafting cells

Make cells in an **Assembler**. Every cell tier uses the same recipe shape. One craft gives **2 cells**.

!!! abstract "Solar Cell"

    | Machine | Input | Output | Time | EU/t |
    |---|---|---|---|---|
    | **Assembler** | 2 Energy Core, 2 Photovoltaic Cell, 2 circuits (same tier), 1 Frame, 2 Double Cables, 144 mB Soldering Alloy | 2 Solar Cell | 30 s | 960 (<EV>EV</EV>), 3,840 (<IV>IV</IV>), 15,360 (<LuV>LuV</LuV>), 61,440 (<ZPM>ZPM</ZPM>), 245,760 (<UV>UV</UV>), 983,040 (<UHV>UHV</UHV>) |

    - <UV>**UV**</UV> and <UHV>**UHV**</UHV> use Indium-Tin-Lead-Cadmium Soldering Alloy.
    - The Canner repair recipe above uses the same EU/t.

| Cell | Frame | Double Cable | Plastic for Photovoltaic Cell |
|---|---|---|---|
| <EV>**EV**</EV> | Titanium | Aluminium | Polytetrafluoroethylene |
| <IV>**IV**</IV> | Tungstensteel | Platinum | Epoxy |
| <LuV>**LuV**</LuV> | Rhodium Plated Palladium | Niobium Titanium | Polyvinyl Butyral |
| <ZPM>**ZPM**</ZPM> | Naquadah Alloy | Vanadium Gallium | Polybenzimidazole |
| <UV>**UV**</UV> | Darmstadtium | Yttrium Barium Cuprate | Polyether Ether Ketone |
| <UHV>**UHV**</UHV> | Neutronium | Europium | Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate |

!!! abstract "Parts"

    === "**Photovoltaic Cell**"

        Named **Photovoltaic Cell I** to **VI**, in tier order from <EV>**EV**</EV> to <UHV>**UHV**</UHV>.

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Assembler** | 1 Double Plate (frame material), 4 capacitors, 2 resistors, 144 mB plastic | 1 Photovoltaic Cell | 20 s | 1,920 (<EV>EV</EV>), 7,680 (<IV>IV</IV>), 30,720 (<LuV>LuV</LuV>), 122,880 (<ZPM>ZPM</ZPM>), 491,520 (<UV>UV</UV>), 1,966,080 (<UHV>UHV</UHV>) |

        - <EV>**EV**</EV> and <IV>**IV**</IV> use SMD capacitors and resistors.
        - <LuV>**LuV**</LuV> and <ZPM>**ZPM**</ZPM> use Advanced SMD ones.
        - <UV>**UV**</UV> and <UHV>**UHV**</UHV> use Living SMD ones.

    === "**Energy Core**"

        The <EV>**EV**</EV> core is the **Basic Energy Core**. Higher cores are made from the one below it in a **Polarizer**.

        | Core | Made from | Machine | Time | EU/t |
        |---|---|---|---|---|
        | Basic (<EV>EV</EV>) | 3 Iron Foil, 2 SMD Diodes, 2 SMD Capacitors, 288 mB Glass (circuit 3) | **Assembler** | 20 s | 240 |
        | Regular (<IV>IV</IV>) | 1 Basic Energy Core | **Polarizer** | 15 s | 1,920 |
        | Intermediate (<LuV>LuV</LuV>) | 1 Regular Energy Core | **Polarizer** | 15 s | 7,680 |
        | Advanced (<ZPM>ZPM</ZPM>) | 1 Intermediate Energy Core | **Polarizer** | 15 s | 30,720 |
        | Elite (<UV>UV</UV>) | 1 Advanced Energy Core | **Polarizer** | 15 s | 122,880 |
        | Ultimate (<UHV>UHV</UHV>) | 1 Elite Energy Core | **Polarizer** | 15 s | 491,520 |

        - Later cores take a while, so start them early.
        - Advanced SMDs make 4 Basic cores per craft (960 EU/t). Living SMDs make 16 (3,840 EU/t).

    === "**Recycling**"

        | Machine | Input | Output | Time | EU/t |
        |---|---|---|---|---|
        | **Macerator** | 1 Damaged Photovoltaic Cell | 6 Small Dust of the frame material, 3 Small Dust of the plastic | 5 s | Same as the cell recipe |

## Crafting the machines

!!! abstract "Solar Panels (<EV>**EV**</EV> to <LuV>**LuV**</LuV>)"

    | Machine | Input | Output | Time | EU/t |
    |---|---|---|---|---|
    | **Assembler** | 1 Frame, 1 Battery, 16 Double Cables, 4 Emitters, 2 Sensors, 2 circuits, 4,000 mB Lubricant | 1 Solar Panel | 30 s | Same as the cell recipe |

    | Panel | Frame | Battery | Double Cable |
    |---|---|---|---|
    | <EV>**EV**</EV> | Titanium | Lapotron Crystal | Aluminium |
    | <IV>**IV**</IV> | Tungstensteel | Lapotronic Energy Orb | Platinum |
    | <LuV>**LuV**</LuV> | Rhodium Plated Palladium | Lapotronic Energy Orb Cluster | Niobium Titanium |

!!! abstract "Solar Arrays (<UV>**UV**</UV> and <UHV>**UHV**</UHV>)"

    Made in an **Assembly Line**. It needs research, from the <LuV>**LuV**</LuV> Solar Panel (<UV>**UV**</UV> Array) or the <UV>**UV**</UV> Solar Array (<UHV>**UHV**</UHV> Array). It is a station research: 128 CWU/t (<UV>UV</UV>) or 160 CWU/t (<UHV>UHV</UHV>).

    | Input | <UV>**UV**</UV> Array | <UHV>**UHV**</UHV> Array |
    |---|---|---|
    | Frame (x2) | Darmstadtium | Neutronium |
    | Battery | Energy Cluster | Ultimate Battery |
    | Circuits | 2 (UV) | 2 (UHV) |
    | Emitters and Sensors | 8 (UV) of each | 8 (UHV) of each |
    | Fine Wire (128 total) | Americium | Zirconium |
    | Double Cables | 24 Yttrium Barium Cuprate | 24 Europium |
    | Soldering Alloy | 2,880 mB Indium-Tin-Lead-Cadmium | 2,880 mB Indium-Tin-Lead-Cadmium |
    | Lubricant | 7,200 mB Lubricant | 7,200 mB Tungsten Disulfide |
    | De-ionized Water | 15,000 mB | 30,000 mB |

    - Time 30 s, EU/t: 245,760 (<UV>UV</UV>) or 983,040 (<UHV>UHV</UHV>).
