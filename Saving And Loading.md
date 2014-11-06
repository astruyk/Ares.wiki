These modules make it possible to save zeus-placed structures to and from the clipboard for re-use later. Typically the saved text will be saved in a text file on the user's computer and pasted in later (or in a different mission).

# Copy To Clipboard

Copies all objects in a 500m radius to the clipboard in a format that is appropriate for pasting later. This can be pasted into a text file on the user's computer to make it possible to quickly create re-usable objects.

The location where this module is dropped determines the anchor point when pasting into a new position.

**Note**:
* Most state is lost when saving an object (e.g. damage, special variables, etc..).
* Only structures and objects (no AI units) are saved.

# Paste At New Position

Pastes a set of objects that were previously saved into a new position on the map. The objects are then editable using normal Zeus tools.

This is most frequently used to place your own custom object sets in new places on the map.

Note: Objects will currently retain their exact positioning relative to eachother from when they were copied. It may be necessary to tweak the appearance of some objects based on their new position because of things like static objects or terrain.

# Paste At Original Position

Pastes a set of objects that were previously saved into their original positions on the map, regardless of where this module is dropped. The objects are then editable using normal Zeus tools.

This is most frequently used if you want to save and load a complicated base that is specifically tailored for a particular location on the map.

Note: Make sure there is nothing in their original positions before using this!

# Converting Saved Data To Composition Format

You can use the following script to convert saved layout info into a format that is compatible with Addon cfgGroups entries for adding compositions to a mod (you'll have to save it locally to use):

https://github.com/astruyk/Ares/blob/master/wiki/ConvertSavedClipboardDataToComposition.html
