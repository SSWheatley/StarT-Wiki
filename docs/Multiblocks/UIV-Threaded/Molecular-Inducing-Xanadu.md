---
title: Molecular Inducing Xanadu
author: SSWheatley
---

# Molecular Inducing Xanadu (MIX)
<small>**Guide by:** SSWheatley</small>

!!! quote ""

Mixes things: **mixer, autoclave and washing** recipes in one machine.

| | |
|---|---|
| **Get at** | <UIV>**UIV**</UIV> |
| **Runs** | Autoclave, Mixer, Ore Washer, Chemical Bath |
| **Overclock** | [Regular](../../Guides/GregTech/Overclock.md#regular-overclock-oc), with subtick parallels |
| **Bonuses** | Bulking, Threading, [Parallel Hatch](../../Guides/GregTech/Parallelization.md#parallel-hatches) |
| **Size** | 15 wide, 14 tall, 15 deep |
| **Upgrade from** | [Large Chemical Bath](../IV-Large-Parallel/Large-Chemical-Bath.md), [Large Mixing Vessel](../IV-Large-Parallel/Large-Mixing-Vessel.md), [Large Crystallization Chamber](../IV-Large-Parallel/Large-Crystallization-Chamber.md) |
| **Compare** | [When to Upgrade](../When-to-Upgrade.md#basic-machines) |

## Good to know

- **Bulking:** pick 4, 8, 16, 32 or 64 recipes at once in the controller. Each batch takes a little less time than running them one by one.
- Put **Thread Helixes** in the threading slots to get points, then spend the points in the **Threading Controller**.
- See [how threading works](index.md#how-threading-works) for what the points do.

## Building it

!!! abstract "Controller recipe (Assembly Line)"

    | Item | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/gtceu/melastrium_mox_frame.png){align=center width=25} Melastrium MOX Frame | 1 |
    | ![](../../assets/textures/pack/kubejs/uxv_universal_circuit.png){align=center width=25} <UXV>**UXV**</UXV> Circuit | 32 |
    | ![](../../assets/textures/gtceu/icon/uiv_mixer.png){align=center width=25} <UIV>**UIV**</UIV> Mixer | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_autoclave.png){align=center width=25} <UIV>**UIV**</UIV> Autoclave | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_ore_washer.png){align=center width=25} <UIV>**UIV**</UIV> Ore Washer | 6 |
    | ![](../../assets/textures/gtceu/icon/uiv_chemical_bath.png){align=center width=25} <UIV>**UIV**</UIV> Chemical Bath | 6 |
    | ![](../../assets/textures/pack/kubejs/prisma_helical_nucleus.png){align=center width=25} Prisma-Helical Nucleus | 8 |
    | ![](../../assets/textures/gtceu/icon/uiv_electric_motor.png){align=center width=25} <UIV>**UIV**</UIV> Electric Motor | 24 |
    | ![](../../assets/textures/pack/kubejs/uiv_transmission_assembly.png){align=center width=25} <UIV>**UIV**</UIV> Transmission Assembly | 24 |
    | ![](../../assets/textures/gtceu/icon/uiv_fluid_regulator.png){align=center width=25} <UIV>**UIV**</UIV> Fluid Regulator | 4 |
    | ![](../../assets/textures/pack/kubejs/uiv_micropower_router.png){align=center width=25} <UIV>**UIV**</UIV> Micro-Power Router | 24 |
    | ![](../../assets/textures/pack/gtceu/melastrium_mox_screw.png){align=center width=25} Melastrium MOX Screw | 32 |
    | ![](../../assets/textures/pack/gtceu/fluid_poly_34_ethylenedioxythiophene_polystyrene_sulfonate.png){align=center width=25} Poly(3,4-Ethylenedioxythiophene):Polystyrene Sulfonate | 345,168 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_perfluoroelastomer_rubber.png){align=center width=25} Perfluoroelastomer Rubber | 285,964 mB |
    | ![](../../assets/textures/pack/gtceu/fluid_naquadated_soldering_alloy.png){align=center width=25} Naquadated Soldering Alloy | 221,184 mB |

    **Time:** 900 s | **Power:** 15,728,640 EU/t (<UIV>**UIV**</UIV>)

    **Research:** scan a <UIV>**UIV**</UIV> Mixer in a Research Station at 3,932,160 EU/t with 240 CWU/t.

??? abstract "Material list"

    | Block | Amount |
    | --- | --- |
    | ![](../../assets/textures/pack/kubejs/atomic_convergence_casing.png){align=center width=25} Atomic Convergence Casing | 779 positions |
    | ![](../../assets/textures/pack/gtceu/melastrium_mox_frame.png){align=center width=25} Melastrium MOX Frame | 188 |
    | ![](../../assets/textures/pack/start_core/auxiliary_boosted_fusion_casing_mk2.png){align=center width=25} Auxiliary Boosted Fusion Casing MK II | 200 |
    | ![](../../assets/textures/pack/kubejs/nyanium_engine_intake_casing.png){align=center width=25} Nyinsane Engine Intake Casing | 120 |
    | Threading blocks (your choice, they set the threading stats) | 8 |
    | ![](../../assets/textures/pack/kubejs/nyanium_pipe_casing.png){align=center width=25} Nyanium Pipe Casing | 32 |
    | ![](../../assets/textures/pack/kubejs/draco_resilient_fusion_glass.png){align=center width=25} Draco-Breath Resilient Fusion Glass | 56 |
    | ![](../../assets/textures/pack/kubejs/nyanium_gearbox.png){align=center width=25} Nyanium Gearbox Casing | 29 |
    | Threading Controller | 1 |

**Hatches and buses**

| Part | How many |
| --- | --- |
| Energy Hatch | 1 or 2 |
| Input Bus | up to 20 |
| Output Bus | up to 20 |
| Input Hatch | up to 20 |
| Output Hatch | up to 20 |
| Maintenance Hatch | exactly 1 |
| Parallel Hatch | up to 1 |

Hatches and buses take up casing positions, so you need fewer casings than the list says.
