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

See the `Ares_CreateCustomMissionObject.sqf` file for further details. 

# Using CAF_AG units with Zeus

A script is provided in the 'extras' folder that can be used to automatically add some custom mission objects that will spawn some units from the CAF_AG (CAF Agressors) mod. These are provided as an example of how you might customize your mission to include objects and automate tasks that aren't normally part of Ares.

In order to use the script, simply place it and the `Ares_CreateCustomMissionObject.sqf` files in the root directory of your mission and add the following line to the init.sqf file:
```
[] execVM "Ares_Add_CAF_AG_Units.sqf";
```

Note: This doesn't add full Zeus support for CAF_AG units, it simply allows you to spawn and delete them. They can be issued orders and have the Ares functions applied to them as normal, but you will likely still be unable to move them around using Zeus.

# Converting copied object positions to Composition class formats

~~A javascript function is provided in the `ConvertSavedClipboardDataToComposition.html` file in the 'extras' folder.~~ Currently only found in the source tree in the [scripts](https://github.com/astruyk/Ares/blob/master/scripts/ConvertSavedClipboardDataToComposition.html) folder.

Opening this file in your browser will present you with two text boxes. The data generated when using the Save/Load "Copy To Clipboard" module can be pasted in the upper box. When the button is pressed the same object configuration is generated in a format that is appropriate for use in a CfgGroups classes to define custom compositions.

This makes it easy to use Ares to generate compositions for other mods or for submission as new compositions to include in Ares itself.

Note: It is important to use the same version as was used to generate the clipboard data - otherwise changes to the clipboard data format may break the conversion tool.