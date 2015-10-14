### Blocker Trigger

This trigger allows the game to recognise solid surfaces

##### Implementation
In the Trigger layer, add an object surface with the following property:
"blocker" <t,b,l,r>

##### Possible Values
The values that can be assumed from the Blocker trigger are the following:
- **b** Bottom, blocks player from passing through the block from the bottom
- **t** Top, blocks player from passing through the block from the top
- **r** Right, blocks player from passing through the block from the right side
- **l** Left, blocks player from passing through the block from the left side

Or any combination of these.

##### Possible Values combinations:
- **btlr** Blocks from any side
- **lr** The block can be phased through, from top and bottom, but blocks the player from the sides
