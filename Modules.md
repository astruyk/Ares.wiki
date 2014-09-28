The modules in Zeus add most of the new features. Normally the modules are selected from the list and then dropped onto a unit (or location in the world) like any other Zeus feature. Typically most modules will affect the entire group of the unit selected (e.g. Remove NVG's), but some only affect single units (e.g. Surrender).

A description of each feature and how it is to be used is shown below.

# AI Behaviours

These modules cause AI units to perform some actions that normally would require micromanaging units or having a particular script built into the map. They can be used to perform common tasks quickly and consistently without requiring a lot of Zeus oversight.

## Garrison Building
* Applies To: AI Units
* Affects: Group

All of the units in the group will instantly be teleported into the nearest building. They will be placed in doors, windows and on roofs looking outward.

**Note**:
* The units will *NOT* listen to normal move commands until the 'Un-Garrison' module has been placed on them (they will still fire on enemy units as normal).

## Search Building
* Applies To: AI Units
* Affects: Group

All of the units in the group will move towards the nearest building and begin to search through all of the positions in it. They will move individually (not as a group or with stacking). If the group is large enough, the group leader will wait outside for the group to complete the search. Once the search is complete the units will return to the leader's position outside the building.

## Surrender Unit
* Applies To: AI Units
* Affects: Single Unit

The selected unit will leave his group, join the civilian side, shoulder his weapon and surrender by placing his hands behind his head. If a player gets close enough they will see an action to 'Secure' the unit. A secured unit will have his weapon removed and will sit on the ground.

**Note**:
* Units that are surrendered but not secured will not be controllable by Zeus (i.e. you can only look around but cannot move the unit).
* Zeus can manually secure the unit by dropping the 'Surrender' module on him a second time. This will make a unit controllable again.

## Un-Garrison
* Applies To: AI Units
* Affects: Group

All of the units in the group will leave their garrisoned positions and walk to a point outside the building they were garrisoning. Until they complete this action they may not respond to normal waypoints.

# Arsenal

This section allows you to add or modify arsenal layouts for containers as well as providing some pre-configured arsenal objects. You can also paste Arsenal loadouts from one container to another (or from a container to a vehicle or other object).

**TODO** - Expand this section.

# Equipment

These modules affect the equipment of an already spawned unit or group.

## Disable Thermals
* Applies To: Vehicles
* Affects: Single Unit

Disables the Thermal Imaging optics on the vehicle that the module is placed on.

## Enable Thermals
* Applies To: Vehicles
* Affects: Single Unit

Disables the Thermal Imaging optics on the vehicle that the module is placed on.

## Force Lights Auto
* Applies To: AI Units
* Affects: Group

Returns the group of units to their default flashlight state (i.e. only turning them on when in 'Combat' mode).

## Force Lights On
* Applies To: AI Units
* Affects: Group

Forces a group of units to turn on their flashlights even when they are not in 'Combat' mode.

**Note:**
* Does not work on vehicles
* If applied to units with laser pointers they will turn them on _if they are in combat_.

## Force Lights Off
* Applies To: AI Units
* Affects: Group

Forces a group of units to turn off their flashlights even when they are in 'Combat' mode.

**Note:**
* Does not work on vehicles

## Remove NVG's
* Applies To: AI Units
* Affects: Group

Removes the units NVG's and their laser pointers (if they have them) and replaces them with flashlights.

**Note**:
* By default units will only turn on their flashlights when in the 'Combat' stance. You can use the 'Force Lights' modules to override this behaviour.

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