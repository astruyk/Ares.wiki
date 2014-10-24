These modules provide some helpful utility functions for advanced Zeus users.

# Start & Stop Group Auto-Cleanup Script

There is currently an issue with the game where, after spawning a large number of groups, a limit is hit and Zeus is no longer able to create more units. This module will spawn a script that runs in the background every 30 seconds or so to cleanup any empty groups that contain no more living units. It will NOT delete objects on the map, and does not expand the limit of active groups you can have at one time - but does make it so that if you delete some groups you will be able to spawn new units again.

If you encounter this issue, please go and vote on the bug in the BIS tracker here: http://feedback.arma3.com/view.php?id=21165 .

# Add/Remove Objects To Zeus

Sometimes mission makers forget to add objects in their missions to Zeus - meaning you can't control them or issue orders. These modules allow you to add objects that are not otherwise setup to be controllable to Zeus.

You may also want to remove certain items from Zeus to prevent cluttering up your UI.

Note: Use of this module may allow you to break mission triggers and waypoints (for exmaple, if you were to issue a move command to a unit that was also being affected by a mission script or custom waypoint). There might be a good reason that a unit is not added to Zeus, so use with caution.