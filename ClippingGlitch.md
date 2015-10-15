### Clipping Glitch

This glitch allows the player to phase through a solid surface, sometimes only in one direction.
The player might phase through a surface, back where normal collision detection applies, this is intended.

##### Implementation
This glitch can be implemented from the map editor by omitting some values of the
[Blocker] (https://github.com/penaz91/Glitch_Heaven/wiki/BlockerTrigger) trigger.

##### Examples

- **t** Allows the player to phase through the block horizontally, if they jump or fall they might clip back where the collision detection works normally.
- **lr** Allows the player to phase through the block vertically, horizontal movement can make the player clip "back-in-bounds"
