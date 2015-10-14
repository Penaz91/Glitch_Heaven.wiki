### Bouncy Spikes Glitch

This is a glitch that makes the kill floor act as bouncer floor.

##### How to implement it
While making the map, create an object area over a killing floor tile and insert the following property:
"bouncy" <t,b>
Where t=top and b=bottom
Also remember to insert a [Blocker] (https://github.com/penaz91/Glitch_Heaven/wiki/BlockerTrigger) trigger to avoid unexpected glitching,
like going through the bouncer if jumping from the other side of the floor.
