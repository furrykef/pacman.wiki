## Deliberate choices
The original game had a bug when calculating target squares for Pinky and Inky. I chose not to imitate this bug.

The "global dot counter" described in the Dossier works differently in our version: the global dot counter is disabled as soon as Clyde leaves the ghost house for any reason. It was a little easier to program this way, it prevents the bug or design flaw where it's possible to leave ghosts stuck in the ghost house, and the vast majority of players would never notice the difference.

The random number generator used is completely different from the arcade version's.

## Other
In our version, the ghosts will move to their "home X" as soon as they are centered in the ghost house, then respawn as soon as they reach their home X. This is not quite what the arcade version does. Unfortunately, I don't what it is the arcade version does, nor did I particularly care to invest the time to find out.