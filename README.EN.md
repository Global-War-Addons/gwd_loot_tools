Русский: [README.md](README.md)

# gwd_loot_tools — "Loot Tools"

A GlobalWar addon: "take all such" / "take all by the filter" at a corpse and a box, an optional auto pick-up, "combine all
multi-use items", "disassemble" any weapon and armour into parts with tools of three tiers and "assemble" repair kits from
the parts. All of it is lines of the item menu (`addons.register_item_menu`), no window of its own. No files of the base
are replaced: the items and the trade come in DLTX patches. Idea: iTheon's Auto Looter, Combine All Items, Disassemble All
(ModDB), no code taken.

## How to use

Right click on an item:

| Where | Line | What it does |
|---|---|---|
| a corpse / box search, an item of the partner | "Take all such" | moves all items of this section |
| same | "Take all: <category>" | all items of the category of the chosen item |
| same | "Take all by the filter" | the items that pass the filter of the options |
| inventory, a multi-use item | "Combine all multi-use items" | merges the remaining uses of all sections, deletes the empty ones |
| inventory, a weapon / outfit / helmet | "Disassemble" → "Disassemble: confirm" | the item falls apart into parts (a tool or a knife is needed) |
| inventory, parts | "Assemble: <item> (have N of M)" | assembles a repair kit from parts |

- **The source is a corpse or a box only.** A living companion (an exchange) is not searched. After a move the window is
  filled again (`addons.inventory_reload`).
- **The filter** (the options tab "Loot tools", order 994): checks "Take: weapons / armor / ammo / food / medical /
  artefacts / misc" (weapons, ammo, medical by default), "Take: valuables" with the cost threshold "Valuable: from cost",
  "Do not overload" (expensive first; the limit is the weight allowed for walking), "Skip junk". "Take all such" and "Take
  all: ..." respect the weight limit but not junk and not the categories (the player chose explicitly); the list
  `[never_take]` is taken by no line.
- **Auto pick-up** (`autoloot_on_open`, off by default): 0.3 s after a search opens it takes what passes the filter; a
  message shows only when something was taken.
- **Disassembling** — `configs/gwd_loot_tools/disassemble.ltx`:
  - **Weapons** → "Weapon parts". A tool is needed in the inventory, the simplest one that fits is used:
    | Tool | Disassembles | Wear |
    |---|---|---|
    | Screwdrivers and wrenches | pistols, SMGs, shotguns | ~15 disassemblies |
    | Fitter's kit | + assault rifles and rifles | ~25 |
    | Gunsmith's kit | any weapon (sniper rifles, launchers, weapons from 40 000 RU), +1 part | ~40 |
    Parts: 1–2 / 2–3 / 3–5 by the tier of the weapon, times (0.4 + 0.6 × condition). The scope, the silencer, the grenade
    launcher and the cartridges of the magazine go back to the inventory. The wear of a tool is its condition; a worn out
    tool breaks.
  - **Outfits and helmets** → "Armour materials". A knife in the knife slot is needed (it loses 2% condition). 1–2 / 2–3 /
    3–5 by the cost of the suit, a helmet one less.
  - An own table `[recipes]` (item → parts) replaces the rules for its sections and needs no tool.
  - The confirmation is a second click on the line "Disassemble: confirm" within 10 s (an own two-step confirmation:
    `CallMessageBoxYesNo` of the inventory window does not report the answer to Lua). The work itself takes ~1.5 s with a
    sound. An item in a slot, a quest item and a used multi-use item are not disassembled.
- **What the parts are for.**
  - **The repair of the base.** The parts are added to `repair_parts_include` of the repair kits of the base (weapon parts
    to the gunsmith kits, repair kits, oils and solvents; armour materials to the outfit kits and glues). In the repair
    window a part is picked as a repair part: +6% to the repair, it is spent. When a kit is just dragged onto a weapon, the
    base gives the bonus of the parts in the backpack without spending them - as with the steel wool of the base.
  - **Craft** (`[craft]`): the line "Assemble: <item> (have N of M)" at every ingredient. 8 weapon parts → repair kit I;
    12 parts + steel wool → repair kit II; 8 armour materials → outfit repair kit.
  - **Trade**: technicians sell the tools and a few parts, the parts can be sold.
- **Junk.** With `gwd_inventory_sorting` installed (`load_after`, an optional dependency) its `is_junk` is used; else the list
  `[junk_sections]` in `configs/gwd_loot_tools/loot_categories.ltx`.

## Reduced mode (an older engine)

Everything works except refilling the window list after a move: it needs `CUIActorMenu:reload_lists`. Without it the search
window shows the old list until it is closed and opened again (the items are already in the inventory).

## Files

| File | What is in it |
|---|---|
| `gamedata/scripts/gwd_loot_tools_main.script` | entry: the options tab, the menu lines, the auto pick-up (`CreateTimeEvent`), `on_unload` |
| `gamedata/scripts/gwd_loot_tools_cats.script` | options, categories (cached by section), junk, the filter |
| `gamedata/scripts/gwd_loot_tools_loot.script` | the move (`transfer_item`), the weight, the messages |
| `gamedata/scripts/gwd_loot_tools_combine.script` | merging multi-use items |
| `gamedata/scripts/gwd_loot_tools_disassemble.script` | the disassembly: tools, parts, recipes, the confirmation |
| `gamedata/scripts/gwd_loot_tools_craft.script` | assembling repair kits from parts |
| `gamedata/configs/gwd_loot_tools/disassemble.ltx`, `loot_categories.ltx` | the rules of the disassembly and the craft; the lists of junk and "never take" |
| `gamedata/configs/mod_system_gwd_loot_tools.ltx` | DLTX: the tools, the parts, the parts in the repair kits of the base |
| `gamedata/configs/misc/trade/...` | DLTX: the tools and the parts in the trade (technicians) |
| `gamedata/textures/ui/ui_icon_equipment/items/gwd_*.dds` | icons (temporary, drawn by a script - to be replaced) |
| `gamedata/configs/text/{rus,eng}/st_gwd_loot_tools.xml` | strings |

## Save data

None: the addon stores nothing (the junk marks belong to `gwd_inventory_sorting`).

## Checks

`python GlobalWar/utils/eoc_suite/luacheck.py gamedata/scripts/*.script` - OK; XML - `xml.etree` parse. Not tried in the game.