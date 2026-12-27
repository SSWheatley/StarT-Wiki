---
title: Generators
author: SSWheatley
---

# Generators

GregTech generators burn fuel to make EU. Single blocks cover <LV>LV</LV> to <HV>HV</HV>; bigger power comes from multiblocks.

| Type | Single blocks | Multiblocks (with tiers) | Fuel |
|---|---|---|---|
| [Combustion](#combustion) | <LV>LV</LV> to <HV>HV</HV> | Large <EV>EV</EV>, Extreme <IV>IV</IV>, Modules <LuV>LuV</LuV> to <UEV>UEV</UEV> | Liquid fuels, rocket fuels |
| [Steam](#steam) | <LV>LV</LV> to <HV>HV</HV> | Large Steam Turbine <HV>HV</HV> | Steam |
| [Gas](#gas) | <LV>LV</LV> to <HV>HV</HV> | Large Gas Turbine <EV>EV</EV> | Gases |
| [Compound](#compound) | - | Compound Generator <LV>LV</LV> to <HV>HV</HV> | Combustion, steam or gas fuels |
| [Plasma](#plasma) | - | Large <IV>IV</IV>, Supreme <UHV>UHV</UHV>, Nyinsane <UIV>UIV</UIV> | Plasma |
| [Nuclear Reactor](#nuclear-reactor) | - | Nuclear Reactor <IV>IV</IV> | Fuel rods and water coolant |

You normally switch to multiblocks once you reach <EV>EV</EV>:

- There are no <EV>EV</EV> or higher single blocks.
- Multiblocks run many more recipes at once, so one machine makes much more power.
- Some can be boosted, and turbines gain power from better Rotor Holders.

Only the Nuclear Reactor takes a [Parallel Hatch](../Guides/GregTech/Parallelization.md). The other generators get their parallels on their own, up to their output limit.

## Combustion

Burns liquid fuel. The bigger engines use extra fluids to boost output.

| Machine | Tier | Base output (EU/t) | Max output (EU/t) | Needs | Boost |
|---|---|---|---|---|---|
| Single block | <LV>LV</LV> to <HV>HV</HV> | 32 / 128 / 512 (1A) | same | - | - |
| Large Combustion Engine | <EV>EV</EV> | 2,048 | 6,144 | Lubricant 1,000 mB/h | Oxygen 20 mB/s |
| Extreme Combustion Engine | <IV>IV</IV> | 8,192 | 32,768 | Lubricant 1,000 mB/h | Liquid Oxygen 80 mB/s |
| Unreal Combustion Module (UCM) | <LuV>LuV</LuV> | 32,768 | 163,840 | Lubricant 100 B/h | White Fuming Nitric Acid 80 mB/s |
| Supreme Combustion Module (SCM) | <ZPM>ZPM</ZPM> | 131,072 | 786,432 | Lubricant 200 B/h | Red Fuming Nitric Acid 120 mB/s |
| Supreme Rocket Module (SRM) | <UV>UV</UV> | 1,048,576 | 4,194,304 | Tungsten Disulfide 200 B/h | Dioxygen Difluoride 210 mB/s |
| Nyinsane Rocket Module (NRM) | <UEV>UEV</UEV> | 16,777,216 | 100,663,296 | Tungsten Disulfide 400 B/h | Ferrocenium Superoxide 240 mB/s |

- Large and Extreme engines: boosting needs a Dynamo Hatch one tier above the engine. The air intakes must be clear.
- Boosting burns twice the fuel.
- Modules connect to the **Modular Combustion Frame** (<LuV>LuV</LuV>, up to 8 modules), which outputs the power and can use Laser Hatches. Module outputs above are before the Frame's coolant bonus.

| Frame coolant (500 B/h per module) | Frame output |
|---|---|
| None | 90% |
| Distilled Water | 120% |
| De-Ionized Water | 140% |

The Frame needs at least 500 B of coolant stored to get the bonus.

Fuels include Diesel, Cetane Boosted Diesel, Gasoline, High Octane Gasoline and Biodiesel. Rocket Modules use RP-1, Rocket Fuel, Monomethylhydrazine and Sorbitol Hypergolic Fuel.

## Steam

Turns steam into EU. Boilers make the steam.

| Machine | Tier | Base output (EU/t) | Max output | Needs |
|---|---|---|---|---|
| Single block | <LV>LV</LV> to <HV>HV</HV> | 32 / 128 / 512 (1A) | same | Steam |
| Large Steam Turbine | <HV>HV</HV> | 1,024 | Depends on rotor and holder | Rotor, Rotor Holder (<HV>HV</HV>+), Steam |

See [Turbine rotors and holders](#turbine-rotors-and-holders). The pack also adds hotter steams, which give more EU per bucket. See the [Steam Turbine](Steam%20Turbine.md#steam-and-boilers) page.

Large Boilers make steam, not EU:

| Boiler | Controller circuit | Max steam (mB/t) | Makes |
|---|---|---|---|
| Large Bronze Boiler | <LV>LV</LV> | 800 | Steam |
| Large Steel Boiler | <HV>HV</HV> | 1,600 | Warm Steam |
| Large Titanium Boiler | <EV>EV</EV> | 3,200 | Hot Steam |
| Large Tungstensteel Boiler | <IV>IV</IV> | 6,400 | Extremely Hot Steam |

## Gas

Burns gases, and some light liquids.

| Machine | Tier | Base output (EU/t) | Max output | Needs |
|---|---|---|---|---|
| Single block | <LV>LV</LV> to <HV>HV</HV> | 32 / 128 / 512 (1A) | same | Gas fuel |
| Large Gas Turbine | <EV>EV</EV> | 4,096 | Depends on rotor and holder | Rotor, Rotor Holder (<EV>EV</EV>+), gas fuel |

Fuels include Methane, Benzene, LPG, Butadiene and Nitrobenzene.

### Turbine rotors and holders

Applies to all large turbines, including Plasma.

- The Rotor Holder must be at least the turbine's tier.
- Each holder tier above that gives 2x output and +10% efficiency (less fuel per EU).
- The rotor's own power and efficiency stats also apply.
- A turbine only reaches full output once the rotor is at full speed.

## Compound

One multiblock that runs combustion, gas or steam fuels. It gets longer to make more power: 1 to 8 slices, each with a Dynamo Hatch giving 2A.

| Machine | Tier | Output per slice (EU/t) | Max output, 8 slices (EU/t) | Boost |
|---|---|---|---|---|
| Basic Compound Generator | <LV>LV</LV> | 64 | 512 | - |
| Advanced Compound Generator | <MV>MV</MV> | 256 | 2,048 | - |
| Advanced Compound Generator II | <HV>HV</HV> | 1,024 | 8,192 | - |

Each one is crafted using the Combustion, Steam and Gas single blocks of the same tier.

## Plasma

Burns plasma from fusion and gives back the cooled material.

| Machine | Tier | Base output (EU/t) | Max boosted (EU/t) | Rotor Holder | Output |
|---|---|---|---|---|---|
| Large Plasma Turbine | <IV>IV</IV> | 16,384 | No boost | <IV>IV</IV>+ | Dynamo |
| Supreme Plasma Turbine (SPT) | <UHV>UHV</UHV> | 98,304 | 196,608 | <IV>IV</IV>+ | Laser |
| Nyinsane Plasma Turbine (NPT) | <UIV>UIV</UIV> | 196,608 | 589,824 | <IV>IV</IV>+ | Laser |

Outputs are with an <IV>IV</IV> Rotor Holder, before rotor stats. Better holders raise them.

| Turbine | No Tungsten Disulfide | With Tungsten Disulfide | Plus coolant |
|---|---|---|---|
| [SPT] | 90% | 125% (1,000 B/h) | 200% (Superstate Helium 3, 2,500 B/h) |
| [NPT] | 80% | 150% (2,500 B/h) | 300% (Oganesson Stabilized Bose-Einstein Condensate, 800 B/h) |

The coolant only works while Tungsten Disulfide is supplied.

Fuels: Helium, Oxygen, Nitrogen, Argon, Iron, Nickel, Tin, Americium and Magmatic plasma.

## Nuclear Reactor

Uses fuel rods and coolant. It makes power and leaves depleted rods, which can be centrifuged into new materials.

| Machine | Controller circuit | Output (EU/t) | Coolant | Parallel Hatch | Power out |
|---|---|---|---|---|---|
| Nuclear Reactor (NR) | <IV>IV</IV> | 4,096 to 4,194,304, set by the rod | Distilled or De-Ionized Water | Yes | Dynamo or laser |

A Parallel Hatch runs more rods at once for more power, using more rods and coolant.

<!-- Short names: hover shows the full name. When a machine gets its own page, change its link here. -->

[SPT]: #plasma "Supreme Plasma Turbine"
[NPT]: #plasma "Nyinsane Plasma Turbine"
