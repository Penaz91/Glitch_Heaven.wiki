### Bouncy Trigger

This trigger allows the game to recognise solid surfaces where the player bounces

##### Implementation
In the Trigger layer, add an object surface with the following property:
"bouncy" <t,b>

##### Possible Values
The values that can be assumed from the Blocker trigger are the following:
- **b** Bottom, bounces the player hitting the block from the bottom
- **t** Top, bounces the player hitting the block from the top

Or any combination of these.

##### Possible Values combinations:
- **bt** Bounces the player if the block is hit from top or bottom
