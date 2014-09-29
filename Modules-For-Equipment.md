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