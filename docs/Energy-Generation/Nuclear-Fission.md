---
title: "Nuclear Fission"
author: SSWheatley
---

# Nuclear Fission
<small>**Guide by:** SSWheatley</small>

!!! quote ""

The [Nuclear Reactor](../Multiblocks/IV-and-LuV/Nuclear-Reactor.md) burns **fuel rods** for a lot of power, and the used rods give you **new isotopes**. You can build it at <IV>**IV**</IV>.

It doesn't melt down. If the coolant runs out, it just stops.

## How it works

1. Put the fuel in an empty cell with a **Canner**. Mixed fuels need a **Mixer** first.
2. Put the rod in the reactor, with its **coolant**.
3. Take the **depleted rod** out and spin it in a **Centrifuge**.
4. You get the cell back, and new isotopes for the next rod.

**Start with THR.** It only needs Thorium 230, and the used rod gives you Uranium 235 for the next one, **HEU**.

## Power

| Rod | Fuel tier | EU/t | Time | EU per rod |
|---|---|---|---|---|
| **THR** | 1 | 4,096 | 29.4 s | 2.4M |
| **LEU-238** | 1 | 4,506 | 30.5 s | 2.8M |
| **HEU** | 2 | 19,661 | 19.8 s | 7.8M |
| **PLU** | 2 | 9,830 | 25.7 s | 5.0M |
| **MOX-239** | 2 | 32,768 | 7.7 s | 5.0M |
| **AMR** | 3 | 14,746 | 43.6 s | 12.8M |
| **NEP** | 3 | 9,830 | 112.0 s | 22.0M |
| **CRM** | 4 | 65,536 | 21.0 s | 27.5M |
| **MOX-241** | 4 | 196,608 | 5.4 s | 21.1M |
| **TPU** | 4 | 163,840 | 6.2 s | 20.2M |
| **MOX-238** | 4 | 262,144 | 3.9 s | 20.2M |
| **CAF** | 5 | 78,643 | 30.3 s | 47.7M |
| **ETU** | 5 | 786,432 | 2.1 s | 33.0M |
| **LEU-233** | 5 | 72,090 | 30.5 s | 44.0M |
| **NQE** | 6 | 4,194,304 | 0.2 s | 14.7M |

- A **Parallel Hatch** multiplies the power, the rods and the coolant.
- Your **Dynamo Hatch** or Laser Source Hatch must be big enough for the EU/t.

## Coolant and cells

| Fuel tier | Coolant for each rod | Cell |
|---|---|---|
| 1 | 5,000 mB Distilled Water | Aluminium |
| 2 | 7,500 mB Distilled Water | Stainless Steel |
| 3 | 12,500 mB Distilled Water | Titanium |
| 4 | 20,000 mB Distilled Water | Titanium |
| 5 | 5,000 mB Deionized Water | Enriched Naquadah |
| 6 | 10,000 mB Deionized Water | Neutronium |

## Fuel and what you get back

Each rod takes **4 dust**, and gives 4 back.

| Rod | Fuel | From the used rod |
|---|---|---|
| **THR** | 4 Thorium 230 | 4 Uranium 235 |
| **LEU-238** | 4 Uranium 238 | 2 Plutonium 244, 2 Neptunium 237 |
| **HEU** | 4 Uranium 235 | 3 Plutonium 241, 1 Lead |
| **PLU** | 4 Plutonium 244 | 2 Plutonium 239, 1 Plutonium 241, 1 Americium 241 |
| **MOX-239** | 2 Uranium 238, 2 Plutonium 239 | 2 Americium 241, 1 Plutonium 241, 1 Lead |
| **AMR** | 4 Americium 241 | 2 Curium 244, 1 Plutonium 238, 1 Neptunium 237 |
| **NEP** | 4 Neptunium 237 | 2 Plutonium 238, 1 Plutonium 239, 1 Lead |
| **CRM** | 4 Curium 244 | 2 Californium 252, 2 Plutonium 239 |
| **MOX-241** | 2 Uranium 238, 2 Plutonium 241 | 3 Plutonium 239, 1 Americium 241 |
| **TPU** | 2 Thorium 230, 2 Plutonium 239 | 3 Uranium 233, 1 Americium 241 |
| **MOX-238** | 3 Plutonium 238, 1 Californium 252 | 3 Curium 244, 1 Plutonium 239 |
| **CAF** | 4 Californium 252 | 2 Fermium 257, 2 Plutonium 241 |
| **ETU** | 2 Curium 244, 1 Californium 252, 1 Americium 241 | 2 Plutonium 238, 2 Einsteinium 253 |
| **LEU-233** | 4 Uranium 233 | 2 Plutonium 239, 1 Californium 252, 1 Lead |
| **NQE** | 2 Purified Naquadah, 2 Einsteinium 253 | 2 Echo Shard, 1 Naquadria, 1 Lead |

!!! warning
    Some rods can be **eaten**. They make you very fast, but you will most likely die in a few seconds.
