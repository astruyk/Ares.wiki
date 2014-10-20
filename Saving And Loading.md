These modules make it possible to save zeus-placed structures to and from the clipboard for re-use later. Typically the saved text will be saved in a text file on the user's computer and pasted in later (or in a different mission).

## Copy To Clipboard

Copies all objects in a 500m radius to the clipboard in a format that is appropriate for pasting later. This can be pasted into a text file on the user's computer to make it possible to quickly create re-usable objects.

The location where this module is dropped determines the anchor point when pasting into a new position.

**Note**:
* Most state is lost when saving an object (e.g. damage, special variables, etc..).
* Only structures and objects (no AI units) are saved.

## Paste At New Position

Pastes a set of objects that were previously saved into a new position on the map. The objects are then editable using normal Zeus tools.

## Paste At Original Position

Pastes a set of objects that were previously saved into their original positions on the map, regardless of where this module is dropped. The objects are then editable using normal Zeus tools.

Note: Make sure there is nothing in their original positions before using this!

## Add All Objects To Zeus

Goes through the objects on the map and gives Zeus control of everything it can.

Use with caution if you're doing things in pre-generated maps!

# Converting Saved Data To Composition Format

You can use the following script to convert saved layout info into a format that is compatible with Addon cfgGroups entries for adding compositions to a mod (you'll have to save it locally to use):

https://github.com/astruyk/Ares/blob/master/wiki/ConvertSavedClipboardDataToComposition.html
