---
title: Combustion Engine
author: SSWheatley
---

# Combustion Engine
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Combustion engines burn **liquid fuel** to make EU. You can start at <LV>**LV**</LV> with a single block, move to the **Large Combustion Engine** at <EV>**EV**</EV>, and go all the way to <UEV>**UEV**</UEV> with the **Modular Combustion Frame**.

The overview table (output, lubricant, boost fluid) is on the [Generators page](Generators.md#combustion). This page adds recipes, hatches, fuels and how fast they burn.

## The machines

| Machine | Runs at | Built from | Burns |
|---|---|---|---|
| **Combustion Generator** | <LV>**LV**</LV>, <MV>**MV**</MV>, <HV>**HV**</HV> | Same tier hull | Combustion fuels |
| **Large Combustion Engine** | <EV>**EV**</EV> | <EV>**EV**</EV> parts, <IV>**IV**</IV> circuit | Combustion fuels |
| **Extreme Combustion Engine** | <IV>**IV**</IV> | <IV>**IV**</IV> parts, <LuV>**LuV**</LuV> circuit | Combustion fuels |
| **Unreal Combustion Module** (UCM) | <LuV>**LuV**</LuV> | <LuV>**LuV**</LuV> parts | Combustion fuels |
| **Supreme Combustion Module** (SCM) | <ZPM>**ZPM**</ZPM> | <ZPM>**ZPM**</ZPM> parts | Combustion fuels |
| **Supreme Rocket Module** (SRM) | <UV>**UV**</UV> | <UV>**UV**</UV> hull, <ZPM>**ZPM**</ZPM> Rotor Holders | Rocket fuels |
| **Nyinsane Rocket Module** (NRM) | <UEV>**UEV**</UEV> | <UEV>**UEV**</UEV> hull, <UHV>**UHV**</UHV> Rotor Holders | Rocket fuels |
| **Modular Combustion Frame** | - | <LuV>**LuV**</LuV> hull | Nothing. It collects the modules' power |

The modules do not work alone. They must be linked to a Frame (see [Modules and the Frame](#modules-and-the-frame)).

## Fuels

Each fuel gives a fixed amount of EU per mB in the single blocks and engines, before boosting. Higher is better.

!!! abstract "Fuel values"

    === "**Combustion fuels**"

        Used by the single blocks, both engines, the UCM and the SCM. Best first.

        | Fuel | Per run | Time | EU per mB | EU per bucket | Large Engine mB/s |
        |---|---|---|---|---|---|
        | High Octane Gasoline | 1 mB | 5 s | 3,200 | 3,200,000 | 12.8 |
        | Gasoline | 1 mB | 2.5 s | 1,600 | 1,600,000 | 25.6 |
        | Cetane Boosted Diesel | 2 mB | 2.25 s | 720 | 720,000 | 56.9 |
        | Diesel | 1 mB | 0.75 s | 480 | 480,000 | 85.3 |
        | Light Fuel | 1 mB | 0.5 s | 320 | 320,000 | 128 |
        | Toluene | 1 mB | 0.5 s | 320 | 320,000 | 128 |
        | Biodiesel | 1 mB | 0.4 s | 256 | 256,000 | 160 |
        | Naphtha | 4 mB | 1.5 s | 240 | 240,000 | 170.7 |
        | Ethanol | 1 mB | 0.3 s | 192 | 192,000 | 213.3 |
        | Octane | 2 mB | 0.25 s | 80 | 80,000 | 512 |
        | Methanol | 4 mB | 0.4 s | 64 | 64,000 | 640 |
        | Sulfuric Light Fuel | 4 mB | 0.25 s | 40 | 40,000 | 1,024 |
        | Raw Oil | 64 mB | 0.75 s | 7.5 | 7,500 | 5,461.3 |
        | Light Oil | 32 mB | 0.25 s | 5 | 5,000 | 8,192 |

    === "**Rocket fuels**"

        Used only by the SRM and the NRM. They are a separate recipe list, so these fuels do not work in the other engines.

        | Fuel | Per run | Time | EU per mB | EU per bucket |
        |---|---|---|---|---|
        | Sorbitol Hypergolic Fuel | 1 mB | 32 s | 20,480 | 20,480,000 |
        | Monomethylhydrazine | 1 mB | 20 s | 12,800 | 12,800,000 |
        | RP-1 | 1 mB | 12 s | 7,680 | 7,680,000 |
        | Rocket Fuel | 1 mB | 8 s | 5,120 | 5,120,000 |

- **Naphtha** is weaker here than in base GregTech.
- **Rocket Fuel** only burns in a Rocket Module in this pack.
- Only **GregTech Biodiesel** works. The Crude Biodiesel from Create is not refined enough.

### How fast fuel burns

An engine burns enough fuel to hit its output:

**mB per second = output (EU/t) x 20 / EU per mB**

Example with **Diesel** (480 EU per mB), no boost:

| Machine | Output (EU/t) | Diesel (mB/s) |
|---|---|---|
| Single block <LV>**LV**</LV> | 32 | 1.3 |
| Single block <MV>**MV**</MV> | 128 | 5.3 |
| Single block <HV>**HV**</HV> | 512 | 21.3 |
| Large Combustion Engine | 2,048 | 85.3 |
| Extreme Combustion Engine | 8,192 | 341.3 |
| UCM | 32,768 | 1,365.3 |
| SCM | 131,072 | 5,461.3 |

Boosting **doubles** the fuel use for the extra output (see below).

## Large and Extreme Combustion Engines

<EV>**EV**</EV> and <IV>**IV**</IV> multiblocks. They are the same shape, with different parts.

| | Large Combustion Engine | Extreme Combustion Engine |
|---|---|---|
| Output | 2,048 EU/t | 8,192 EU/t |
| Boosted output | 6,144 EU/t | 32,768 EU/t |
| Casing | Stable Titanium Machine Casing | Robust Tungstensteel Machine Casing |
| Gearbox | Titanium Gearbox Casing | Tungstensteel Gearbox Casing |
| Intake | Engine Intake Casing | Extreme Engine Intake Casing |
| Boost fluid | Oxygen, 20 mB/s | Liquid Oxygen, 80 mB/s |

!!! abstract "Engine Recipes"

    === "**Large Combustion Engine**"

        | Method | Input |
        |---|---|
        | **Crafting table** | 1 EV Machine Hull, 2 EV Electric Pistons, 2 EV Electric Motors, 1 IV circuit, 1 Aluminium Single Cable, 2 Titanium Gears |

    === "**Extreme Combustion Engine**"

        | Method | Input |
        |---|---|
        | **Crafting table** | 1 IV Machine Hull, 2 IV Electric Pistons, 2 IV Electric Motors, 1 LuV circuit, 1 HSS-G Single Cable, 2 Tungstensteel Gears |

Blocks: at least 19 casings, 2 gearboxes and 8 intake casings.

Hatches:

- **1 Dynamo Hatch**, at the same tier as the engine or higher
- **Input Hatches** for the fuel, lubricant and boost fluid
- **1 Muffler Hatch** and **1 Maintenance Hatch**
- No Parallel Hatch. The engine parallels itself up to its output.

!!! abstract "Boosting"

    The boost turns on by itself when the fluid is in an Input Hatch.

    - You need a **Dynamo Hatch one tier above** the engine: <IV>**IV**</IV> for the Large, <LuV>**LuV**</LuV> for the Extreme.
    - Output goes up **3x** (Large) or **4x** (Extreme), for **2x** the fuel.
    - Both engines use **1,000 mB of Lubricant per hour**. With none, the engine stops.
    - Keep the front of the controller clear, or the intakes are blocked and it will not run.

## Modules and the Frame

The four modules make power but cannot output it themselves. They send it into the **Modular Combustion Frame**, which holds up to **8** of them and has the output hatches.

| Module | Output (EU/t) | Boosted (EU/t) | Lubricant | Boost fluid |
|---|---|---|---|---|
| **UCM** <LuV>**LuV**</LuV> | 32,768 | 163,840 | Lubricant, 100 B/h | White Fuming Nitric Acid, 80 mB/s |
| **SCM** <ZPM>**ZPM**</ZPM> | 131,072 | 786,432 | Lubricant, 200 B/h | Red Fuming Nitric Acid, 120 mB/s |
| **SRM** <UV>**UV**</UV> | 1,048,576 | 4,194,304 | Tungsten Disulfide, 200 B/h | Dioxygen Difluoride, 210 mB/s |
| **NRM** <UEV>**UEV**</UEV> | 16,777,216 | 100,663,296 | Tungsten Disulfide, 400 B/h | Ferrocenium Superoxide, 240 mB/s |

Boosting costs **2x** fuel. A module only boosts while it has lubricant.

### Building the Frame

!!! abstract "Frame Recipe"

    | Machine | Input | Time | EU/t |
    |---|---|---|---|
    | **Assembly Line** | 1 LuV Machine Hull, 2 LuV circuits, 1 Lapotronic Energy Orb Cluster, 4 LuV Emitters, 4 LuV Sensors, 4 LuV Fluid Regulators, 8 Niobium Titanium Quadruple Cables, 32 Fine Palladium Wires, 4,608 mB Lubricant, 1,152 mB Polybenzimidazole | 30 s | <LuV>**LuV**</LuV> (15,360) |

    Research: an **Iridium Frame**, scanned in a Scanner at 3,840 EU/t.

The Frame is a big build: 27 wide, 25 long and 11 high. Main blocks:

| Block | Used for |
|---|---|
| Secure Pallaridium Machine Casing | Outer shell, and where the hatches go |
| High Temperature Smelting Casing | Main bulk |
| Pipe, Firebox and Gearbox casings (Pallaridium) | Inner machinery |
| Clean Stainless Steel Casing, Red Steel Casing | Inner machinery |
| Black Steel Frame | Frames |
| Unreal Engine Intake Casing | Intakes |
| <LuV>LuV</LuV> Rotor Holder | Inner machinery |

Hatches on the Frame:

- **8 Modular Conduit Node** hatches (one for each module)
- **Up to 4 Input Hatches** for the coolant
- Up to **1 Dynamo Hatch** and **1 Laser Source Hatch**
- **3 Muffler Hatches**. There is no Maintenance Hatch.

Frame output is the sum of its modules times the coolant bonus (below).

### Building a module

All four are made in the **Assembly Line**. After the UCM, each one needs **Station research** of the module before it. All take 30 s.

!!! abstract "Module Recipes"

    === "**UCM**"

        | Machine | Input | EU/t |
        |---|---|---|
        | **Assembly Line** | 1 LuV Machine Hull, 6 LuV circuits, 2 Dense Rhodium-Plated Palladium Plates, 4 HSS-S Gears, 4 Small Ruridit Gears, 4 LuV Electric Motors, 4 LuV Electric Pistons, 8 Niobium Titanium Single Cables, 4,608 mB Lubricant, 1,152 mB Polybenzimidazole | <LuV>**LuV**</LuV> (15,360) |

        Research: an Iridium Frame, scanned in a Scanner (3,840 EU/t).

    === "**SCM**"

        | Machine | Input | EU/t |
        |---|---|---|
        | **Assembly Line** | 1 ZPM Machine Hull, 6 ZPM circuits, 2 Dense Naquadah Alloy Plates, 4 Osthendah Gears, 4 Small Osmiridium Gears, 4 ZPM Electric Motors, 4 ZPM Electric Pistons, 8 Vanadium Gallium Single Cables, 4,608 mB Lubricant, 1,152 mB Polybenzimidazole | <ZPM>**ZPM**</ZPM> (61,440) |

        Research: a UCM, 24 CWU/t.

    === "**SRM**"

        | Machine | Input | EU/t |
        |---|---|---|
        | **Assembly Line** | 1 UV Machine Hull, 8 UV circuits, 4 Dense Darmstadtium Plates, 6 Tritan Steel Gears, 6 Small Pure Netherite Gears, 6 UV Electric Motors, 6 UV Electric Pistons, 8 Yttrium Barium Cuprate Double Cables, 6 UV Fluid Regulators, 32 Fine Americium Wires, 9,216 mB Lubricant, 2,304 mB Polyether Ether Ketone | <UV>**UV**</UV> (245,760) |

        Research: an SCM, 64 CWU/t.

    === "**NRM**"

        | Machine | Input | EU/t |
        |---|---|---|
        | **Assembly Line** | 1 UEV Machine Hull, 8 UEV circuits, 4 Dense Mythrolic Alloy Plates, 6 Starium Alloy Gears, 6 Small Magmada Alloy Gears, 6 UEV Electric Motors, 6 UEV Electric Pistons, 8 Cerium Tritelluride Double Cables, 6 UEV Fluid Regulators, 32 Fine Adamantine Wires, 9,216 mB Tungsten Disulfide, 2,304 mB Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | <UEV>**UEV**</UEV> (3,932,160) |

        Research: an SRM, 160 CWU/t.

### Module structure

All modules are 3 wide, 3 high and 5 long, with the controller on one end.

| | UCM | SCM | SRM | NRM |
|---|---|---|---|---|
| Casing | Pallaridium Turbine Casing | Enriched Naquadah Turbine Casing | Enriched Naquadah Turbine Casing | Nyanium Turbine Casing |
| Gearbox (3) | Pallaridium Gearbox Casing | Enriched Naquadah Gearbox Casing | Enriched Naquadah Gearbox Casing | Nyanium Gearbox Casing |
| Intake casing | Unreal (8) | Supreme (8) | Supreme (16) | Nyinsane (16) |
| Rotor Holders (2) | <LuV>**LuV**</LuV> | <ZPM>**ZPM**</ZPM> | <ZPM>**ZPM**</ZPM> | <UHV>**UHV**</UHV> |

Hatches on every module:

- **1 Modular Conduit Terminal**, at the end. This is the module's power output.
- **Input Hatches**: 2 spots on the UCM and SCM, 3 on the SRM and NRM. Fuel, lubricant and boost fluid all come in here.
- **1 Maintenance Hatch**
- **Muffler Hatch**: 1 on the UCM and SCM, 2 on the SRM and NRM

Boosted output is 5, 6, 8 and 12 amps of the module's own voltage (UCM, SCM, SRM, NRM), so pick a Terminal with enough amps to carry it.

### Linking a module

1. Place the module so its **Terminal** faces straight into a **Node** on the Frame.
2. Open the Terminal screen. It shows if the link is on and which multiblock it joins.
3. Check the Frame screen for **Linked Modules**.

The Frame only counts powered Conduit Nodes for power. Use a **Modular Conduit Node** on the Frame and a **Modular Conduit Terminal** on the module. Each is made in an Assembler (circuit 2): a Node from an Energy Input Hatch and a Sensor, a Terminal from an Energy Output Hatch and an Emitter, plus 2 Single Cables. Tiers go from <EV>**EV**</EV> up, and come in 2, 4, 16 or 64 amps.

### Coolant

The Frame boosts or cuts all module power, depending on the water in its Input Hatches.

| Coolant | Frame output |
|---|---|
| None | 90% |
| Distilled Water | 120% |
| De-Ionized Water | 140% |

- It uses **500 B per hour for each linked module**.
- The Frame needs **500 B of the water stored** in its hatches before it counts. If both waters are there, De-Ionized is used.
- With no coolant you still make power, but 10% less.

## Single blocks

The <LV>**LV**</LV> to <HV>**HV**</HV> Combustion Generators make 1 amp: 32, 128 and 512 EU/t. They are all crafted the same way.

!!! abstract "Combustion Generator Recipes"

    | Tier | Input (Crafting table) |
    |---|---|
    | <LV>**LV**</LV> | 1 LV Machine Hull, 2 LV Electric Pistons, 2 LV Electric Motors, 1 LV circuit, 1 Tin Single Cable, 2 Steel Gears |
    | <MV>**MV**</MV> | 1 MV Machine Hull, 2 MV Electric Pistons, 2 MV Electric Motors, 1 MV circuit, 1 Copper Single Cable, 2 Aluminium Gears |
    | <HV>**HV**</HV> | 1 HV Machine Hull, 2 HV Electric Pistons, 2 HV Electric Motors, 1 HV circuit, 1 Gold Single Cable, 2 Stainless Steel Gears |
