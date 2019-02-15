**How does the camera system work? Is it perspective or orthogonal? Are there multiple cameras? Does the camera follow the player? How does it do that (algorithm)? Can the player control the camera? If so, how?**

Currently there is only one camera that is following both players in an orthographic manner. When there are two players in the game, the camera will follow the midpoint between each player. As the players move around, the camera position is updated accordingly based off of the new midpoint that is derived by the players positions. If there is only one player in the scene, the camera will then only follow that one player. The camera also has a boundary to ensure that both players are able to stay on the screen at all times. 

There is a possible future implementation of making the camera go split screen once the players move far enough apart. However, we want to ensure that the game still feels like a co-op experience and having a split screen implementation may make players feel separated. 


***

**When dealing with player movement state which keys will be mapped to which movement direction. Are you using Unity’s standard assets for movement controls? Are the controls configurable? How fast will the player move? Is there a lead-time before movement begins? Does movement ramp-up or does the player start at maximum speed? Can the player move in the air? etc.**

The movement of each player is mapped to the left analog stick of the DualShock 4 controller. The controls for movement are not configurable since the controller default for most games is the left analog stick. The directional pad buttons may be used for other purposes and the right analog stick is used for aiming the weapon.

The speed of movement is based off of the magnitude of the analog stick from the center position. That means that if the player only slightly moves the analog stick the character in the game will move slower than if it were moved to its maximum magnitude position. This is very important since there may be a lot of enemies or projectiles on screen and therefore precise movement is key. Having the player accelerate may prevent the movements from being accurate.

The player cannot move in the air since the game is a top-down perspective and there are no jumping mechanics.

***

**How do players interact with other players/NPCs/objects/enemies? How far away should they be? Do they need to press a specific button or is it automatic once within a given range? What are the specific types of interactions possible and how do they work?**

The two players on the screen cannot interact with each other unless they are in very specific scenarios based off of the objective for a challenge. These players can run through each other and there is no interaction between their projectiles. NPCs can be interacted with by pressing the “X” button on the controller by either player. This type of interaction may vary depending on the NPC and may bring up menus or dialogue. The distance for players to interact with NPCs is very close to the point where the player must be colliding with the NPC. The player will know that this interaction is possible since the NPC will be highlighted. For enemies, the player can interact with them in multiple ways. If an enemy collides with the player, the player will take damage. This is the same for any enemy projectiles. The player is also able to shoot the enemy with their various weapons. If a player projectile collides with an enemy, the enemy will take damage. Various interact-able objects that are in the game will work in a similar way as NPCs. This would include things like notes, computer screens, or challenge oriented objects. Other decorative objects littered throughout the game environment and walls/windows will just have a collision box to prevent the user from moving outside the bounds of the game.  

***

**Can the player see the whole map from the beginning or is it obscured? How do they reveal more of it? How do they look at it? Does the game pause while they look at it? What is shown on the map?**

There is no map currently in the game, this may be implemented in the future to help players navigate the world around them. The planned design behind the map is as follows. Initially parts of the map will be obscured and as the player moves from room to room, the map will reveal the room that they are in. The players will be able to pause the game and take a look at the map that they have currently revealed. This map will show boundaries as well as entrance ways to the various rooms throughout the game. Other objects such as NPCs, and enemies will not be revealed on the map.

**For saving/loading the game, where does it save? Can it be customized? How does loading work? Are there limited save slots? Does the game autosave? Are there checkpoints and how do they work?**

The saving/loading system may be implemented into the game if there is time to develop it. However, there are checkpoints throughout the game to track the player’s progress. These checkpoints are used to for returning players if they either lose all of their health or if they fail to complete a challenge. Checkpoints will vary throughout the level and the player must make it past certain parts in order to meet the checkpoint. 

***

**What does “pausing” the game do? What will the player see when it’s paused? What do your menus look like? Will the game continue playing in the background (ex. GoldenEye 64 watch system), or will it freeze?**

Pausing the game will totally stop everything that’s going on in the game. Pausing can be done by any player at any time. The player will see a menu that will have various options such as “Resume Game”, “View Map”, “View Arsenal”, and “Exit Level.” Resume game will un-pause the game and allow the players to continue playing. View map will allow player to view the current map that is revealed. View arsenal will show the weapons and upgrades that each player has. Exit level will return the players to the world select screen.

***

**When changing game settings, will the changes apply immediately, or will they require the game to be restarted? Are the changes persistent? How? What settings can be changed?**

There is a plan to add simple settings for the players and design is planned as followed. The game settings will apply immediately but can only be changed within the overworld/world select screen. These changes will be persistent for a next play through. The settings that will be changed are key bindings and volume. Since this has not been implemented yet and is being planned, the execution of how this works will still need to be discussed.

***

**Can the player soft-lock the game and be forced to restart? How? Can you guarantee this won’t happen? How?**

The game will soft-lock if any of the players manage to make their way out of bounds of the playing area. This can be done by tricking the collision detection for the enemies to push you through walls. This can be prevented by thickening the boundaries collision box and also force the player back into bounds if they manage to leave it. Although this is not guaranteed to not always happen, it will hopefully lessen the chance that it will.

***

**What do your menus look like? What options are available to the player? How many menus are there? Is there a level-select screen?**

There are multiple menus throughout the game such as the main menu, pause menu, and select world menu. Some of these menus have yet to be implemented such as the full pause menu and select world menu. The main menu has been finished and has the options “Start”, “Controls”, and “Quit.” The pause menu will look very similar to this as well as dialogue menus that may come up.

The basic concept of the main menu:

![](https://github.com/David-Hobson/project-nebula/blob/master/Art_Assets/Menu/main-menu.png)

***

**How does a player ”die”/fail a level? Is it from health=0, falling off screen, getting stuck, etc? What happens when they do? How do they continue?**

A player dies when their health equals zero. In order for the level to be “failed” both players must have their health reach zero. Once both players are dead, they will be brought back to the previous checkpoint and the enemies/objectives they have cleared after that will be reset. Other challenges may be time based or have lethal obstacles that could also kill the player. This is challenge specific and may not always be the case for all challenges.

***

**How does a player beat a boss, level, etc.? Be specific for each type of boss, level, etc.**

Objectives for each level may vary widely. Some levels may just have enemies, others will have challenges, and final levels will always have bosses. For levels with just enemies, the player must simply make it to the exit, these levels are mostly used to get a player oriented with the mechanics of the game or level. For levels with challenges, these may be puzzles and have their own puzzle mechanics associated with them. For example, one of our levels needs players to collect a number of keys and enter a secret passcode to finish the level. Boss levels will have a very strong enemy that the players must defeat, once they boss has reached zero health, the boss is defeated, the players will be able to continue pass to exit the level. The boss levels will end off with an ancient artifact that the player must collect for the final level to be considered finished.

***

**For powerups, can they stack? How many powerups can a player use simultaneously? What categories of powerups do you have (ex. damage boosting, healing)? What powerups belong to each category? How does each powerup work (list them all and describe them)? How does a player pick up a powerup (do they need to be within a certain range? Do they need to press a button)?**

Upgrades can be bought in the overworld stage to level up the players health, armour, and speed. These upgrades do stack, however the price of each of these upgrades will increase every time they are bought.  Once the upgrade has been purchased, the player will have the upgrade permanently throughout the game. Furthermore, these upgrades are player specific, therefore if player one buys the upgrade, only player one will have the upgrade. 

In addition to upgrades, the players will be able to buy various weapons. These weapons are still in development, but most of the time will change their damage, shooting speed, reload time, or how many projectiles are being shot. These weapons are also player specific, and once the player has the weapon, they will keep it forever until they obtain a new weapon. Once they obtain a new weapon, that will become their main weapon while the previous weapon will be stored. Stored weapons can only be retrieved from the overworld menu screen and not during levels. Certain weapons may work in certain scenarios such as specific boss fights. 

Powerups and weapons will be essential for trying to get past tougher enemies and bosses. The players will need to co-operate to ensure that they get the upgrades they require. Going back to previous levels to complete additional objectives will help the players become stronger in order to finish the game.

***

**What do your levels look like? What are the puzzles/obstacles/enemies in each? What is the goal of each level? Are they all the same or different? How does the story progress between levels? For each puzzle, how is a player expected to solve it? Are there multiple solutions?**

There are four types of level environments called worlds. Each of these worlds will have a similar style but vary in the gameplay or challenges that are present in them. These four worlds include a spaceship, a spirit forest, a cave systems/moon barren planet, and a desert also filled with caves. The puzzles present in each world will use the mechanics that are present in that world. The spaceship world has the player find a secret code to continue on for the passcode retrieval to only get harder. Most worlds will follow the same structure with an enemy level, a puzzle/challenge level, and a boss level. Once all three levels present in the world are completed, the world has been completed.

For the puzzles and challenges, the basic ones usually have only one way to solve it, but as these puzzles get harder the players may find other ways to complete the objectives. The players should be able to solve the puzzle based on the mechanics that are presented to them. More complicated puzzles may include specific instructions on what the challenge expects the players to do. The players will know a puzzle/challenge has been solved by indicating to the player through audible prompts. These prompts will always be the same for every challenge level to ensure that the players know they have completed a challenge.

The story progression fits loosely into the worlds that the players travel to. Each world contains an ancient artifact that the main race of aliens (the Alubens) require in order to send our Nebunauts home. These artifacts vary in shape, colour, and size and the player may get hints throughout the level of where they are and what the artifact means to that world. Most of the world building and story can be ignored by players who are more interested in the gameplay. But those who want to enjoy the full experience of the game will be able to discover small things throughout the game to help discover more about the Alubens and the many alien creatures.

Below is a picture of what the first level will look like which is an alien spaceship. This world was available in the first demo and testable version of the game. The other worlds below are not present as of yet since they have not been fully developed. This world would contain aliens that are of higher intelligence and robots that assist these aliens.

Below is a picture of what the first level will look like which is an alien spaceship. This world was available in the first demo and testable version of the game. The other worlds below are not present as of yet since they have not been fully developed. This world would contain aliens that are of higher intelligence and robots that assist these aliens.

![](https://github.com/David-Hobson/project-nebula/blob/master/Art_Assets/Worlds/Spaceship%20World.png)

This is the spirit woods world. The enemies that are populated in this world are more organic and spiritual. This could include deadly plants and even ghosts.

![](https://github.com/David-Hobson/project-nebula/blob/master/Art_Assets/Worlds/Spirit%20Woods%20World.png)

The moon-like/cave world is much more desolate in nature with not much activity, making the players feel very alone. This world is more maze-like to make the player feel lost. Enemies such as bats will be in the caves, but the world will have more difficult obstacles as opposed to live enemies.

![](https://github.com/David-Hobson/project-nebula/blob/master/Art_Assets/Worlds/Moon%20World.png)
![](https://github.com/David-Hobson/project-nebula/blob/master/Art_Assets/Worlds/Cave%20World.png)

The plans for the desert world have yet to be fully complete, as even the worlds above are not totally finished. The desert will have more bird like creatures and cacti obstacles that can harm the player.