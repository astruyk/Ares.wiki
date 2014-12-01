There are some extra scripts provided to help with some advanced tasks when using Zeus. 

# Creating Custom Mission Objects

Ares provides some functionality for mission makers to add custom commands to Ares to allow Zeus units to perform special tasks by defining a name and a block of code to be executed. The block of code can be anything, and since it is part of the mission file itself it can be used to interact with objects that Ares might not normally know about.

For example, you might:
* Spawn vehicles with custom map-specific skins
* Trigger special events in the mission
* Spawn special mission-specific units or groups
* ... etc.

In order to define custom mission objects, a helper script has been provided: `Ares_CreateCustomMissionObject.sqf`

As an example, you might place the following in the 'init.sqf' of your mission to allow Ares to spawn blue and pink arrow objects that normally cannot be spawned through Zeus:
```
[
	["Blue Arrow", { "Sign_Arrow_Large_Blue_F" createVehicle (_this select 0) }],
	["Pink Arrow", { "Sign_Arrow_Large_Pink_F" createVehicle (_this select 0) }]
] execVM "Ares_CreateCustomMissionObject.sqf";
```

The options "Blue Arrow" and "Pink Arrow" will now show up in the "Spawn Custom Mission Object" dialog when that module is dropped in the map.

The blocks of code that are executed can be anything, but should return an object or array of objects to be added to Zeus control after completion. Use an empty array (`[]`) if no objects need to be added.

A more practical example would be to use the modules to spawn custom-skinned helicopters where the skins are included in the mission file - giving Zeus the ability to spawn the custom objects on-the-fly:
```
// In init.sqf - define custom map objects for Ares to spawn.
[
    [
        "CH-146 Griffon Helicopter (Empty)",
        {
            _vehicle = "I_Heli_light_03_F" createVehicle (_this select 0);
            [[_vehicle, ["customSkins\CH146_0.paa"]], "JTF2_SetupCustomChopper", true, true] call BIS_fnc_MP;
            _vehicle;
        }
    ],
    [
        "CH-148 Cyclone Helicopter (Empty)",
        {
            _vehicle = "I_Heli_Transport_02_F" createVehicle (_this select 0);
            [[_vehicle, ["customSkins\CH148_0.paa", "customSkins\CH148_1.paa", "customSkins\CH148_2.paa"]], "JTF2_SetupCustomChopper", true, true] call BIS_fnc_MP;
            _vehicle;
        }
    ]
] execVM "Ares_CreateCustomMissionObject.sqf";
```

See the `Ares_CreateCustomMissionObject.sqf` file for further details.

# Defining custom reinforcement pools

Two example scripts are provided to illustrate how to define custom unit pools that will be added to Ares. As of 1.1.0 the only way to do this is by modifying the `Ares_Reinforcement_Mission_Unit_Pools` variable. The values here will be combined with the existing core unit pools and will be available (if the required mod is loaded) through the drop-down menu as normal.

Two examples are provided in the ['extras'](https://github.com/astruyk/Ares/tree/master/bin/%40Ares/extras) folder in the mod download that each add two new unit pools for specific mods:
* CFB_Skins
* RHS

To define your own unit pools a minimal definition of a new unit pool that defines single custom vehicle and a single unit would be something like this:
```
// Prevent stomping on any other existing mission definitions
if (isNil "Ares_Reinforcement_Mission_Unit_Pools") then
{
	Ares_Reinforcement_Mission_Unit_Pools = [];
};

Ares_Reinforcement_Mission_Unit_Pools pushBack
	[
		"My Custom Units", // Name of the faction
		west, // The side of the faction
		"My_Mod_CfgPatches_Classname", // The name of the root class for the addon that defines these units (must exist or the side will not show up). Use "" to always show.
		["MyLightTruck"], // Scouts and unarmed light vehicles
		[], // Armed light vehicles
		[], // Dedicated troop trucks
		[], // Armed + Armored Troop Transports
		[], // Unarmed helicopters
		[], // Armed helicopters
		[], // Unarmed boats
		[], // Armed boats
		[
			// Squad setups to load into vehicles. Note - these may get truncated to fit into empty spaces or small vehicles.
			["My_Custom_Soldier_Classname"]
		]
	];
```

This could technically be done any time during the mission, but must be executed locally on the machine running Ares. The example files are intended to be run from the init.sqf like this:
```
[] execVM "Ares_AddCfbReinforcementPools.sqf";
[] execVM "Ares_AddRhsReinforcementPools.sqf";
```
See the [[Reinforcements]] section for details on reinforcements.

## Using the example reinforcement pools

If you just want to use the example reinforcement pools as-is all you need to do is:
* Copy the `Ares_AddRhsReinforcementPools.sqf` file (or the file for whichever unit pools you want to add) into the root of your mission directory. This is the same directory that the `mission.sqm` file is located.
* Open your `init.sqf` file for the mission (if none exists you can just create a new text file with that name) and add the following:
```
[] execVM "Ares_AddRhsReinforcementPools.sqf";
```
That's it! When you run Ares (with the necessary mod enabled of course) you should have the new units available.

# Converting copied object positions to Composition class formats

~~A javascript function is provided in the `ConvertSavedClipboardDataToComposition.html` file in the 'extras' folder.~~ Currently only found in the source tree in the [scripts](https://github.com/astruyk/Ares/blob/master/scripts/ConvertSavedClipboardDataToComposition.html) folder.

Opening this file in your browser will present you with two text boxes. The data generated when using the Save/Load "Copy To Clipboard" module can be pasted in the upper box. When the button is pressed the same object configuration is generated in a format that is appropriate for use in a CfgGroups classes to define custom compositions.

This makes it easy to use Ares to generate compositions for other mods or for submission as new compositions to include in Ares itself.

Note: It is important to use the same version as was used to generate the clipboard data - otherwise changes to the clipboard data format may break the conversion tool.