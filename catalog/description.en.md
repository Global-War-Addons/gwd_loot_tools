Loot tools in the item menu (right click in the inventory and search windows).

- **At a corpse and a box:** "Take all such" (all items of this section), "Take all: <category>" and "Take all by the
  filter". The filter is the categories (weapons, armor, ammo, food, medical, artefacts, misc), "valuables" by a cost
  threshold, a weight limit (do not overload), skipping junk. The addon never searches living companions.
- **Auto pick-up** when a search opens, by the same filter - off by default.
- **Combine all multi-use items:** medkits, canned food and other items with several uses are merged by their remaining
  uses, the empty ones are removed.
- **Disassemble:** any weapon falls apart into weapon parts with a tool (screwdrivers and wrenches - pistols, SMGs,
  shotguns; fitter's kit - plus assault rifles and rifles; gunsmith's kit - everything, +1 part), outfits and helmets into
  armour materials with a knife. The addons and the cartridges go back to the inventory, the tool wears. Disassembling
  needs a second click (an option).
- **Parts at work:** they are picked as a repair part in the repair window of the base (+6%), repair kits are assembled
  from them ("Assemble"), they can be sold. Technicians sell the tools.
- **Junk** comes from gwd_inventory_sorting when it is installed, else from an own list in ltx.

After a transfer the search window is filled again on an engine with `CUIActorMenu:reload_lists`; on an older engine the
list is updated when the window is opened again. The addon replaces no game files and does not change the save.