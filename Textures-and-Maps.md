Welcome to the flare-game wiki!

*Editing current map with changes possible on gimp
*First working on changing plant brightness and colors such as grass and flowers. 
source flare-game/mods/fantasyCore/images/tilesets/
similar location for changing character textures

LootManager.cpp allows to change loot drop and chance for both items and in game gold. 
Avatar.cpp sets up the base starter character stats and abilities. 
EffectManager.cpp so far I understand allows to change the characters attack speed (line 645)

MapCollision.cpp deals with walls and blocks 
Currently workng on Map.cpp and its functionality

there are files that affect the tiles in /.../mods/fantasycore/tilesetdefs 
{tile = 16,852,344,64,32,32,16}
first number appears to be a unique tile ID
changing the image file at the top of  this file changes what tileset the game uses to render a map, however the tile IDs and their positions are still undefined on how to use.

to find game backgrounds/objects and collision definitions we go to /.../mods/alpha_demo/maps
There are image files here that possible need to change but there is no clue as to whether they affect the map as desired.


Tiled maps are made through 2D editor Tiled, I found possible sprites. Map settings are isometric, 64x64 and tile dimensions are 64x32. A video was taken for map customization. 

When loading up a new map in Tiled, we start with an Isometric Map, 64x64 map with 64x32 tile size. Top down viewpoint
