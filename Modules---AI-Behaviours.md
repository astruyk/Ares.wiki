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