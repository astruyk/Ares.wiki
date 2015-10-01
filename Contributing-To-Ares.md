# Submitting Compositions
If you want to build some generic compositions for Ares here are the steps to follow:

* Load up the VR map.
 * The VR map is perfectly flat and that avoids issues with objects getting placed up in the air when they are actually spawned.
* Build your base, roadblock, checkpoint, etc..
* Drop the 'Generate Mission SQF' module from the 'Save/Load' category and copy the resulting text to the clipboard.
*  Create an issue here on GitHub with 'Composition: <your composition name>' in the title.
 * If you would like you can include a category: 'Composition: <my category>/<your composition name>'.
 * If you are submitting more than one composition at the same time that's OK. Just make sure to seperate the codeblocks appropriately.
 * Please use markdown code blocks (each line of SQF indented by 4 spaces) so that it's easier for me to copy/paste the code.
 * If you are not comfortable creating an issue on GitHub, paste your SQF into a new note on http://pastebin.com/ and put the generated link in the [Official Ares thread](http://forums.bistudio.com/showthread.php?185254-Ares-Modules-expanding-Zeus-functionality-Release-Thread).

That's it! I will do the remaining work to integrate the composition into the mod in the next release and update the issue to let you know when it has been done.

Some tips for making your compositions work well:
* Don't include any live enemies or waypoints. These will not be included in the final compositions. Empty vehicles or fixed weapons are OK.
* If you have side-specific units, consider making variations for your compositions for each side (e.g. 'NATO Roadblock', 'CSAT Roadblock', 'AAF Roadblock', etc...)
* Do not include any units or structures from mods in the compositions - at this time only vanilla non-modded objects will be included in the compositions. DLC content is fine.

# Developing Custom Modules

All new modules should be created through the use of 'Custom Modules'. The basic workflow is something like this:

1. Come up with an idea for a thing you want to Add to Ares.
2. Generate a custom module to do the work it in a test mission (see https://github.com/astruyk/Ares/wiki/Extras#defining-custom-modules)
3. Debug and test your module
4. When satisfied with the behaviour, copy the module into the ['Ares/src/addons/ares_zeusExtensions/scripts/...'](https://github.com/astruyk/Ares/tree/master/src/addons/ares_zeusExtensions/scripts) folder with an appropriate filename.
5. Modify [registerBuildInCustomModules.sqf](https://github.com/astruyk/Ares/blob/master/src/addons/ares_zeusExtensions/scripts/registerBuiltInCustomModules.sqf) to include your new custom module