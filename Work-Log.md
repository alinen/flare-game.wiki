-----------------
6/4 Tues
More work on 64x64 map and researching networking for multiplayer implementation
------------------
6/3, Mon
Designed one full custom map, and started implementing second 64x64 map for capture the flag.
------------------
5/31, Fri
Downloading Tiled software and playing around till I figured how to make isometric maps for the game
------------------
5/29, Wed
 Left early for move out, started researching possible capture the flag implementation.
------------------
5/28, Tue
I continued to play with the objects of the map, starting to remove them little by little, eventually learning how to have a completely empty map with no objects or obstacles in its path. I made a note to take notice of the map width and height for future implementation of a capture the flag game. 
------------------
5/27, Mon
We were able to find the text file that contained the numbers for the file maps, I went in and color coated the files and eventually learned that the maps are broken up into three layers: background, objects and collisions. I removed all possible collisions and was able to move freely throughout the map without an obstacles. One error however is that if you do not have the proper amount of digits in the file it will not load, I had realized I deleted some collision values and the game broke. I also removed the teleportation to other maps to be consistent.
------------------
5/23, Thu
Since I was able to find the source files for the map assets I continued to look in the fantasy mod for any clues as to where I can change the map layouts. I did find a file along with the source code to be able to change the death penalty of losing 50% of your gold down to just 10% of gold (I thought 50 was ridiculous). I was able to find that MapCollision.cpp was responsible for creating walls and blocks, and that the following files were somehow related in the rendering of the custom maps: Map.cpp, AstarContainer.cpp, AstarNode.cpp, Settings.cpp, ModManager.cpp. I was not able to customize a map as of yet, but I did find a file in the fantasycore mod that had a list of tile IDs along with another set of  6 numbers that signal the type of texture that is in that map and where it is located. While also playing the game I found a useful building block for a chatbot screen when I saw that there were stories told on the bottom left side of the screen when prompted by an item in the game.
-----------------
5/22, Wed
Continued looking through flare engine source files. Changed loot chance in LootManager.cpp file to drop more items when an enemy is killed in game. Goal was to be able to change player stats to give a large amount of HP.
I ended up being able to change the character attack speed through EffectManager.cpp (line 645). The player starter stats were also found and I was able to change a starting characters attributes to have 1000 for each respective ability instead of 1. This was found in Avatar.cpp. I was also able to change the colors of the  map assets, such as the grass, the character armor to any custom color desired through the Flare engine fantasy mod file. (flare-game/mods/fantasycor/images/tilesets/tileset_grassland.png)
----------------
5/21, Tue
Began working on Flare Engine game, lots of setup. Talked about game goals with Aline, and understanding how to run the game. I also started looking through the source  files where I had attempted to find something that I could customize in game. At some point I worked my way into changing the loot drop amount of gold to be x100 and x1000 to test. A lot more was trying to understand the LootManager.cpp file that I was currently in.

----------------
5/20, Mon
Worked on Unity tutorials and figured out how to write scripts in C#, as well as creating custom terrains 
and a user interface. 
