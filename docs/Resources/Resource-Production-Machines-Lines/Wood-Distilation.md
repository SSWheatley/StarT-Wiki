---
title: Wood Distillation
author: SSWheatley
---

# Wood Distillation
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Wood distillation turns **logs** into **charcoal** and useful fluids like **Wood Tar**, **Wood Gas** and **Wood Vinegar**. You can start at <MV>**MV**</MV> with the **Pyrolyse Oven**. Then you split each fluid in a **Distillation Tower** (<HV>**HV**</HV> power) to get benzene, methanol, creosote and more.

```mermaid { data-search-exclude }
flowchart LR
    %%{init: { 'theme': 'neutral', 'themeVariables': { 'edgeLabelBackground': 'transparent', 'secondaryColor': 'transparent', 'tertiaryColor': 'transparent', 'labelBkgBackground' : 'transparent' }}}%%

    A["16 Logs"] --> B["Pyrolyse Oven"]
    B --> C["20 Charcoal"]
    B --> D["Wood Tar"]
    B --> E["Wood Gas"]
    B --> F["Wood Vinegar"]
    B --> G["Charcoal Byproducts"]
    G --> H["Distillation Tower"]
    D --> H
    E --> H
    F --> H
```

## Step 1: Pyrolysis

Every recipe takes **16 burnable logs** and gives **20 Charcoal**. The circuit picks the fluid you get.

Nitrogen halves the time but costs more power. Get it from the [Nitrogen](/StarT-Wiki/Resources/Resource-Production/Nitrogen/) page.

!!! abstract "Pyrolyse Oven"

    === "**No Nitrogen**"

        | Circuit | Fluid output | Time | EU/t |
        |---|---|---|---|
        | 1 | 4,000 mB Creosote | 32 s | 64 |
        | 9 | 1,500 mB Wood Tar | 32 s | 64 |
        | 5 | 1,500 mB Wood Gas | 32 s | 64 |
        | 7 | 3,000 mB Wood Vinegar | 32 s | 64 |

    === "**With 1,000 mB Nitrogen**"

        | Circuit | Fluid output | Time | EU/t |
        |---|---|---|---|
        | 2 | 4,000 mB Creosote | 16 s | 96 |
        | 4 | 4,000 mB Charcoal Byproducts | 16 s | 96 |
        | 10 | 1,500 mB Wood Tar | 16 s | 96 |
        | 6 | 1,500 mB Wood Gas | 16 s | 96 |
        | 8 | 3,000 mB Wood Vinegar | 16 s | 96 |

Charcoal Byproducts **only** come from the Nitrogen recipe.

Those times are at 100% speed. The coils change it:

| Coil | Speed |
|---|---|
| Cupronickel | 75% |
| Kanthal | 100% |
| Each tier above Kanthal | +50% |

All of these recipes are <MV>**MV**</MV> power (64 or 96 EU/t), so an <MV>**MV**</MV> energy hatch is enough.

### Building the Pyrolyse Oven

- Crafted from an <MV>**MV**</MV> Machine Hull, 3 <MV>**MV**</MV> circuits, 2 <MV>**MV**</MV> Electric Pistons, an <MV>**MV**</MV> Electric Pump and 2 Cupronickel Quadruple Wires.
- Casing: ULV Machine Casing (at least 6), and Heating Coils.
- Hatches: Input Bus, Output Bus, Input Hatch (for Nitrogen), Output Hatch, Energy Hatch, Muffler Hatch and Maintenance Hatch.

!!! tip
    From <LuV>**LuV**</LuV>, the **Thermal Decomposition Array** runs the same recipes with extra throughput. See [Throughput Boosted Multiblocks](/StarT-Wiki/Multiblocks/Throughput-Boosted-Multiblocks/#thermal-decomposition-array-tda).

## Step 2: Distillation

Put each fluid in a **Distillation Tower**. Every recipe takes **1,000 mB**, runs for **2 s** and uses **256 EU/t** (<HV>**HV**</HV> power).

The Distillation Tower is crafted from an <HV>**HV**</HV> Machine Hull, 4 <EV>**EV**</EV> circuits, 2 <HV>**HV**</HV> Electric Pumps and 2 Large Stainless Steel Fluid Pipes.

!!! abstract "Distillation Tower"

    === "**Charcoal Byproducts**"

        | Output |
        |---|
        | 250 mB Wood Tar |
        | 400 mB Wood Vinegar |
        | 250 mB Wood Gas |
        | 100 mB Dimethylbenzene |
        | 1 Charcoal Dust (25% chance, not a fluid) |

        Put the Wood Tar, Wood Vinegar and Wood Gas back in the tower to split them again.

    === "**Wood Tar**"

        | Output |
        |---|
        | 300 mB Creosote |
        | 75 mB Phenol |
        | 350 mB Benzene |
        | 75 mB Toluene |
        | 200 mB Dimethylbenzene |

    === "**Wood Vinegar**"

        | Output |
        |---|
        | 100 mB Acetic Acid |
        | 500 mB Water |
        | 10 mB Ethanol |
        | 300 mB Methanol |
        | 50 mB Acetone |
        | 10 mB Methyl Acetate |

    === "**Wood Gas**"

        | Output |
        |---|
        | 490 mB Carbon Dioxide |
        | 20 mB Ethylene |
        | 130 mB Methane |
        | 340 mB Carbon Monoxide |
        | 20 mB Hydrogen |

### Distillery

Each tower recipe also has a **Distillery** version. It gives only **one** of the outputs, and the circuit picks which one. Circuit 1 is the first fluid in the lists above, circuit 2 the second, and so on. It uses a quarter of the power (64 EU/t). The amounts can be scaled down, so check them in the recipe viewer.

!!! tip
    The **Large Fractionating Distillery** does the same recipes with parallel hatches. See [Air Distillation](/StarT-Wiki/Resources/Resource-Production-Machines-Lines/Air-Distilation/#later-upgrades).

## Oil From Wood

There is no oil to drill in this pack, so the **Pyrolyse Oven** makes it too. Use **circuit 3**. Each run gives **16,000 mB** of oil and 4 Ash Dust.

| Input | Output | Time | EU/t |
|---|---|---|---|
| 32 Wood Dust | Light Oil | 24 s | 96 |
| 32 Bio Chaff | Oil | 16 s | 96 |
| 32 Plant Balls | Raw Oil | 22.5 s | 96 |
| 32 burnable logs | Heavy Oil | 15 s | 384 (<HV>**HV**</HV>) |
