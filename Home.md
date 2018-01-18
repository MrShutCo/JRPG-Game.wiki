# Welcome to the JRPG-Game wiki!

## General Overview
Here I will describe in (hopefully) great detail about how the entire system works. The game is very similar to typical JRPG games like Final Fantasy 1-6, but of course built on newer tech. Currently there is support for map creation via a 3rd party software called Tiled. The import system had to be slightly tweaked of course to read in custom events, but map creation should be able to be fully implemented in Tiled. There is the groundwork for a menu system, as well as things such as room managers, stats and texture pools. The general idea was to make things like the RoomManager and TexturePool static and open to anything, and things can be switched in code via a mapping between a string containing the name and the asset. Perhaps a scripting system would work well, especially for debugging, the lack of need and cost to implement that is beyond the time and effort I can put into it now.

If you're interested in any of the above things, here is where all the links to the various folder will be made:

StateStack System:

Manager:

Tile System:

GUI Objects:
