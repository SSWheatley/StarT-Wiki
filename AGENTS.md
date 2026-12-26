# AGENTS.md

Instructions for any AI agent working in this wiki.

This is a personal fork. The official wiki is being moved into the game itself, so do not open pull requests or issues on the upstream `StarT-Dev-Team/StarT-Wiki` repo.

## Main rule: look the numbers up

Take every piece of game data from the official modpack repo:

**<https://github.com/StarT-Dev-Team/Star-Technology>**

This covers recipes, amounts, EU/t, durations, voltage tiers, coil temperatures, multiblock structures, ore veins, drop chances, quest text, item names and config values.

- Look the value up before you write, change or confirm it, and before you answer a question about it.
- Do not use memory, other GregTech packs, default GregTech values or web search results. This pack changes many recipes.
- Do not treat existing wiki pages as proof. Some describe older versions.
- If you cannot find a value, say so and leave it out. Never estimate it.
- If the wiki and the repo disagree, the repo is right. Report the mismatch, giving both values.

## How to look something up

1. Get a current copy, outside this wiki's folder:

    ```console
    git clone --depth 1 https://github.com/StarT-Dev-Team/Star-Technology.git
    ```

    If you already have one, run `git pull` first. For a single file, use `https://raw.githubusercontent.com/StarT-Dev-Team/Star-Technology/main/<path>`.

2. Use the `main` branch, which holds the released pack. `develop` holds unreleased changes: use it only when asked, and label those values as unreleased. For an older version, use its tag, such as `theta-1`.

3. Search for the item's ID, not just its display name. PEEK, for example, is `gtceu:polyether_ether_ketone`.

    ```console
    grep -rn "polyether_ether_ketone" kubejs config
    ```

4. Read the whole recipe and any helper function or constant it uses.

5. Search `kubejs/server_scripts/` for `event.remove` and `replaceInput`/`replaceOutput` calls that affect it. `mass_removals.js` removes many recipes at once.

## Where data lives in the modpack repo

| Data | Path |
| --- | --- |
| Added recipes | `kubejs/server_scripts/additions/` |
| Changed recipes from other mods | `kubejs/server_scripts/modifications/` |
| Fusion, fission, farming, resource generation | `kubejs/server_scripts/systems/` |
| Bulk recipe removals | `kubejs/server_scripts/mass_removals.js` |
| Ore veins, fluid veins, tags | `kubejs/server_scripts/utils/` |
| Machines and multiblock structures | `kubejs/startup_scripts/machines/` |
| Materials and blast temperatures | `kubejs/startup_scripts/elements_materials/` |
| Items and blocks | `kubejs/startup_scripts/objects/` |
| Quests | `config/ftbquests/quests/chapters/` |
| Mod settings | `config/` |
| Exact mod versions | `config/crash_assistant/modlist.json` |

Ignore folders named `deprecated`. They hold old content.

## If it is not in the modpack repo

Some data is inside the mods. Check these next, in order:

1. [StarT-Core](https://github.com/StarT-Dev-Team/StarT-Core): the pack's own mod, with custom machine logic, gCrops, bacteria and solar cells.
2. [GTM-StarT-Fork](https://github.com/StarT-Dev-Team/GTM-StarT-Fork): the pack's GregTech. Base recipes are in `src/main/java/com/gregtechceu/gtceu/data/recipe/`. Do not use the original GregTech CEu Modern repo.
3. For any other mod, such as Thermal or Create, its own source at the version listed in `modlist.json`.

A base recipe counts only if the modpack repo does not remove or change it.

## Reading the numbers

- `duration` is in ticks. 20 ticks = 1 second.
- Fluid amounts are in mB. 1000 = 1 bucket.
- `VA` and `VHA` are not the same: `VHA` is half of `VA`. `EUtVA(LuV)` means `GTValues.VA[LuV]`.

| EU/t | ULV | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `VA` | 7 | 30 | 120 | 480 | 1920 | 7680 | 30720 | 122880 | 491520 | 1966080 |
| `VHA` | 3 | 15 | 60 | 240 | 960 | 3840 | 15360 | 61440 | 245760 | 983040 |

Higher tiers are in `GTValues.java` in GTM-StarT-Fork.

## Say where each number came from

In your reply, list the repo, file path and commit or tag for each value you added or changed. For calculated values, show the calculation. Do not put this list on the wiki page itself.

## Exception: contest pages

Pages in `docs/Multiblocks/Contest/` describe player ideas that may not be in the pack. Their numbers come from the author's submission, so do not "correct" them from the repo. See `REVIEW-NOTES.md`.

## Editing the wiki

- Follow the style guide in `docs/Contributing-to-This-Wiki.md`. Its rules about asking the devs for permission and opening pull requests do not apply to this fork.
- Add new pages to `nav` in `mkdocs.yml`.
- Preview with `mkdocs serve`.
- Pushing to `master` or `main` triggers the publish workflow, so do not push there unless asked.
