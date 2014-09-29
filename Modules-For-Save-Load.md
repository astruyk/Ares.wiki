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
