The modules in Zeus add most of the new features. Normally the modules are selected from the list and then dropped onto a unit (or location in the world) like any other Zeus feature. Typically most modules will affect the entire group of the unit selected (e.g. Remove NVG's), but some only affect single units (e.g. Surrender).

The modules list is broken up into seperate sections by category:
* [[Modules For AI Behaviours]]
* [[Modules For Arsenal]]
* [[Modules For Equipment]]
* [[Modules For Save/Load]]
* [[Modules For Teleport]]





# Save/Load

These modules make it possible to save zeus-placed structures to and from the clipboard for re-use later. Typically the saved text will be saved in a text file on the user's computer and pasted in later (or in a different mission).

## Copy Nearby

Copies all objects in a 500m radius to the clipboard in a format that is appropriate for pasting later. This can be pasted into a text file on the user's computer to make it possible to quickly create re-usable objects.

**Note**:
* Most state is lost when saving an object (e.g. damage, special variables, etc..).
* Only structures and objects (no AI units) are saved.

## Paste Relative

Pastes a set of objects that were previously saved using the 'Copy Nearby' command. The objects are then editable using normal Zeus tools.

## Save For Comp.

Copies all objects within a 500m radius to the clipboard in a format that is appropriate for creating compositions in a mod.

**Note**
* Typically this is primarily a debug feature used by the mod creator. If you want to submit a composition for inclusion in Ares in the future, you will have to use this to generate the code in the right format.

# Teleport

These modules allow Zeus to teleport player units around the map.

The following modules are pretty straightforward and teleport the indicated groups:
* Teleport All - Teleports all of the players to the location where the module is placed.
* Teleport Civilian - Teleports all civilian players to the location where the module is placed.
* Teleport CSAT - Teleports all CSAT players to the location where the module is placed
* Teleport Independent - Teleports all AAF/Independent players to the location where the module is placed
* Teleport NATO - Teleports all NATO to the location where the module is placed.
* Teleport Zeus - Teleports the Zeus unit to the location where the module is placed.

## Create Teleporter

Creates a teleporter on the indicated position.

Teleporters are special objects that can be used by players (using the action menu) to instantly warp back and forth. They are named 'Alpha', 'Bravo', 'Charlie', etc... in the order of their creation.

To use a teleporter a player simply has to walk up to it and choose the 'Teleport to <name>' where <name> is the name of teleporter they want to travel to.

## Teleport Single Player

Teleports the selected player to the nearest teleporter. Requires at least one teleporter to exist.