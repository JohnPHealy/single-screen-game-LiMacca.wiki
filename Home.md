# **Game Tools - Single Screen Game Assignment**

Assests used in level design:
https://assetstore.unity.com/packages/2d/environments/nature-pixel-art-base-assets-free-151370

For my level I chose to emulate a simple 2D platformer. My level design is influenced by that of traditional or even older looking games. To keep the player from getting bored following a simple A to B, there are patrol enemies throughout the level itself. The goal of the level is simple to travel from the start of the level to the end with miniamal casualties.

Inital design ideas:
* I wanted my level to emulate that of an old mario level regarding its design.
* Bright colours with a simplistic and neat design
* Simple platforming with left to right sidescrolling
* Camera following player, alternative angles too
* Created sprites, later removed they didn't integrate well

Firstly I did out a quick sketch to create the general feel for the level, its overall shape as well as the colour palette. Once I was happy with the overall look of the level I set out to find assets on the Unity store that I felt would fit with the level's theme. Once I chose an asset pack I was able to take it into Unity and begin recreating the level for it's final look. Using cinemachine allowed me to add an additional camera angle which shows the player a zoomed out look of the level which I found to be extrememly useful as the camera by default is set to stick close to the player. Though the asset pack came with a tilemap for the sky, it didn't fit together well and I replaced it with a simple sky background I had made for another instance. Unity's system made building the level a simple and straightforward experience with minimal obstacles. 

The first thing I added to the game was basic player movement using the W,A,S,D or arrow keys. Initally the player movement was too rigid and wasn't able to get across the level well and some adjustments were made to fix these issues. The player has basic functionality moving left to right as well as jumping via the spacebar. I tried to implement shooting into the game as a way for the player to combat the enemy AIs but ran into several issues upon implementation. After trying several solutions I later removed that feature as it caused the game to glitch and it didn't work as intended.

Once the player was up and running the next big part was adding in enemies for the player to encounter. I created patrol AIs to move back and forth over some of the platforms to create obstacles for the player. The process for creating the patrol enemy went with little error and implementing them into the game went smoothly. Since the enemies are placed atop the small platforms they are designed to detect the edges in order to keep them from falling off the world.

Player death and respawn was next on the list. I ran into a few issues when setting up the respawn system for my player as the instantiate kept cloning the player everytime they respawned. To fix this I changed the way player death worked and instead of respawning upon death, the scene would instead reset. This worked as there were no objects such as saved collectibles contained in the scene which would affect its reset. 

A simple starting screen was also added to the game to allow players to choose from a 'play' and 'quit' options. 


![](https://media.discordapp.net/attachments/819594650247102464/822262991780446248/LVL.png)
