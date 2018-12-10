# Requirements Document (Rev 0)

Prepared by: Team Nebula

David Hobson - 001412317

Zuodong Xie  - 001414623

Zhenjiang Yang  - 001431873

Connor Simpson - 001328612

Karnvir Bining - 001422852

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: 16-10-2018

## The Purpose of the Project

### Background

*The Aluben Mission* is a capstone project that is currently in development by Team Nebula. Team Nebula consists of five undergraduate students who are enrolled in the Software Engineering (Game Design) program at McMaster University. This project is mandatory for graduation in the program and is designed to give students the chance to apply their technical knowledge into a fully functional video game.

### Goals

The overall goal of this project is to enhance the skills of the student developers and demonstrate their software engineering expertise by creating a video game. Players of *The Aluben Mission* should find excitement and challenge when playing the game, while also improving their teamwork and communication skills through the co-operation experience. As the audience watches, they should feel enticed to play the game and carve out a story of their own.

## Stakeholders

### Dr. Jacques Carette, McMaster University
Professor for the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. Dr. Carette is the main administrator for the project course and final grades. Requirements specifically delivered by him must be accomodated. 

### Sasha Sorraine, McMaster University
Teaching Assistant for the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. While working under Dr. Carette, Sorraine will assist students during the course project and provide feedback by grading various milestones that are submitted by the student developers. 

### Team Nebula, McMaster University
The developers and creators of *The Aluben Mission*, this team consists of five people enrolled in the Software Engineering (Game Design) Capstone Project: SFWRENG 4GP6. The five members are Karnvir Bining, Connor Simpson, Zuodong Xie, Zhenjiang Yang, and David Hobson. These student developers will be creating all the content for the game, as well as presenting the game ideas to a panel of judges.

### Playtesters (General)
People with various video game skills and experience that will be selected to give the student developers feedback when playing the game. Participants will fill out various surveys in order to give metrics to the student developers.

### Playtesters (Target Demographic)
People that are familiar with console gaming and understand the controls that are associated with a top down shooter such as Enter the Gungeon. Most of these people will be around the age of 18 - 30 and have also played other co-op games such as Lovers in a Dangerous Spacetime, Overcooked, and Portal 2.

### Judges Panel
The judges will be the ones critiquing the final product at the end of the course. These judges come from various backgrounds in the gaming industry and will offer critical feedback from the perspective of the industry.


## Mandated Constraints

All constraints mentioned by Dr. Carette must be accommodated and demonstrated in the final product of the game.

### Solution Constraints

The game must be developed using the Unity game engine and the final product must be able to run on a computer.

### Implementation Environment of the Current System

The game must run on either a Windows, macOS, or Linux operating system to ensure accessibility to the game. The primary control input will be done using a PlayStation 4 Dualshock 4 Controller.

### Partner or Collaborative Applications

Any constraints that are imposed by the Unity game engine or Unity Team must be accomodated. For the development of The Aluben Mission, the Unity Personal Subscription tier will be used and all constraints under this subscription model must be met.

### Off-the-Shelf Software

There are no off-the-shelf solutions that must be used, other than the Unity game engine for development.

### Schedule Constraints

The game must be completed by the end of the McMaster 2019 Winter Term. Furthermore, there must be at least fifteen minutes of gameplay for it to be considered finished.

### Budget Constraints

There are no budget constraints for the project.

## Naming Conventions and Terminology

### Couch Co-op
A style of game where two players work together to complete a goal. Players will sit together and be looking at the screen thus the “couch” name is added.

### Non-Playable Character (NPC)
A video game character that is controlled by the game's artificial intelligence (AI) rather than by a gamer.

### Unity (Game Engine)
Unity is a cross-platform game engine developed by Unity Technologies. The version that is used is Unity 2018.2.11.

### Personal Computer (PC)
A personal computer (PC) is a multi-purpose computer whose size, capabilities, and price make it feasible for individual use.

### PlayStation 4 (PS4)
PlayStation 4 (PS4) is an eighth-generation home video game console developed by Sony Interactive Entertainment. 

### DualShock 4 (DS4)
A line of gamepads with vibration-feedback and analog controls developed by Sony Interactive Entertainment for the PlayStation family of systems.

### Hit Points/Health Points (HP)
A counter system used to determine the status of an in game character. When the counter reach zero, the player dies/faints.

### World Level
A level that is in a specific world. Each world will have a set of world levels, and the game will have a set of worlds.

### Loot/Items
Items in the game world that can be collected by the player. This may include Nebulite, Health Packs, Weapons, Ammo, etc...

### Nebulite
The main currency for the game, which can be exchanged for upgrades, weapons, and other various loot/items.

### Artifacts
An ancient relic that is needed for the Aluben race and is an item for overall progression in the game. An artifact is collected at the end of every world after completing the world challenge.

### Aluben(s)
An ancient and wise intelligent species that has been around for many millenium. The Aluben race is very powerful and is said to be long forgotten.

## Relevant Facts and Assumptions

### Relevant Facts

Unity has support for DualShock 4 controllers and Xbox One Controllers, these can be changed if needed.

### Assumptions

- Two player input will be achieved by having two controllers connected to the computer that the game is running on.
- The controllers used will be DualShock 4 controllers.
- The Aluben Mission will not be commercially released.
- Models and assets may not be original.
- There will be a minimum of 15 minutes of gameplay in the final product.

## The Scope of the Work

### Existing Inspirations
#### Enter the Gungeon
The overall mechanics of The Aluben Mission are heavily inspired from Enter the Gungeon. This includes the top down shooter style, where the player controls a character on the screen. Along with minor RPG mechanics that are added to the game. 

#### Overcooked
Allowing the players to divide themselves into to their own tasks to complete a common goal. Similar to Enter the Gungeon, Overcooked features a top down view and movement mechanics that will be similar to The Aluben Mission.

#### Portal 2
Players will move on their own and will need to work together in order to solve puzzles and complete challenges.

### Context of the Work
- The final product can be used in a portfolio for employment.
- The game can continued to be developed into a commercially viable product.
- The expectation is to develop a game that shows off the fundamental design philosophy that the student developers have learnt throughout their undergraduate career.

## The Scope of the Product

### Product Boundary
- The final version will be a single world with 3 levels and a final challenge. Another world may be added later if there is time to spare. 
- The product will not be commercially viable and therefore does not require it to be compatible with many systems.
- It will only include the main story mode, no extra game modes  

### Product Use Case (PUC) Table
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|-----------|------------|-----------------|
1 | Start a New Game | Player1 | Key Input(IN), Initial Game Conditions(OUT)
2 | Exit In-Game World | Player1 or Player2 | Key Input(IN), Game Start Menu(OUT)
3 | Exit Game | Player1 or Player2 | Key Input(IN) | TEST TEST TEST KARNVIR
4 | Movement In-Game | Player1 and Player2 | 2D Velocity Vector(IN), 2D Position Vector(OUT)
5 | Firing weapons | Player1 and Player2 | Key Input(IN), 2D position vector(IN), 2D projectile object(OUT)
6 | Upgrading Weapons | Player1 | Key Input(IN), Success Boolean(OUT)
7 | Player Dies | Player1 & Player2 | Failure Message(OUT)
8 | Killing Enemy | Player1 or Player2 | Key input(IN), 3D position vector(IN), success Boolean(OUT)
9 | Displaying Game Settings | Player1 or Player2 | Key input(IN), current game settings(OUT)
10 | Interacting with NPCs | Player1 or Player2 | Key input(IN), NPC action(OUT)
11 | Moving between rooms in levels | Player1 and Player2 | 2D velocity vector(IN), 2D position vector(OUT)
12 | Completing level | Player1 and Player2  | Success message(OUT) World map(OUT)
13 | Collecting artifact | Player1 or Player2 | 2D position vector(IN), success message(OUT)
14 | Collecting nebulite | Player1 or Player2 | 2D position vector(IN), success Boolean(OUT), nebulite count Integer(OUT)
15 | Pausing | Player1 or Player2 | Key input(IN), Pause menu(OUT)
16 | Changing the Game Settings | Player1 or Player2 | Key input(IN), success Boolean(OUT), current game settings(OUT)
17 | Selecting level | Player1 | Key input(IN), level conditions(OUT)
18 | Exit In-level | Player1 and Player2 | Key input(IN), World Map Menu(OUT)
19 | Defeating boss | Player1 or Player2 | Success message(OUT), success Boolean(OUT)
20 | Solving puzzle | Player1 or Player2 | Success message(OUT), success Boolean(OUT)
21 | Dodging | Player1 and Player2 | Key input(IN), 2D position vector(OUT)
22 | Taking damage | Player1 or Player2 | 2D position vector(IN), success
23 | Healing HP | Player1 or Player2 | 2D position vector(IN), Success Boolean(OUT)
24 | Saving Game Data | Player1 or Player2 | Key input(IN), success Boolean(OUT)
25 | Equipping Weapon | Player1 and Player2 | Key input(IN), success message(OUT)
26 | Loading a Saved Game | Player1 | Key input(IN), saved game conditions(OUT)
27 | Using Map | Player1 or Player2 | Key input(IN), World map(OUT)
28 | Viewing Player Status | Player1 or Player2 | Key input(IN), Player status(OUT)
29 | Using Items | Player1 or Player2 | Key input(IN), success Boolean(OUT)
30 | Viewing Action Log | Player1 or Player2 | Key input(IN), action log(OUT)
31 | Unpausing the Game | Player1 or Player2 | Key input(IN)
32 | Controlling Cutscenes | Player1 or Player2 | Key input(IN)
33 | Viewing Inventory | Player1 or Player2 | Key input(IN), Player Inventory(OUT)


### Individual Product Use Cases
PUC NO. 1 | Event: Start a New Game
|-----|-----|
Trigger | Either player chooses the “New Game” option from the title screen.
Preconditions | Players are not currently in an active game session.
Procedure | 1. Load opening level <br> 2. Play the opening cutscene
Outcome | The Player(s) are now in the game world as the player character(s).

PUC NO. 2|Event: Exit In-Game World
|-----|-----|
Trigger	| Player that paused selects “Quit Game” from the pause menu.
Preconditions | The players have the pause menu open.
Procedure | 1.	Display message “All level progress will be lost, would you like to continue Y/N?” <br> 2.	Make player confirm this is their desired action <br> 3.	Return player(s) to the title screen
Outcome	| The player(s) are returned to the title screen.

PUC NO. 3 | Event: Exit Game
|-----|-----|
Trigger	| Either player selects “Exit Game” from the title menu. 
Preconditions |	Player(s) are on the title menu screen. 
Procedure |	1.	Display Message “Are you sure you want to quit application Y/N?” <br> 2. Make player confirm this is their desired action <br> 3.	Exit Application
Outcome	| The application closes.

PUC NO. 4 | Event: Movement In-Game
|-----|-----|
Trigger	| The players input a directional input.
Preconditions | Players are in the game world; Players are in control of their character 
Procedure | 1.	Get direction of movement <br> 2.	Increase speed in the direction the player wants to move <br> 3.	Move the player character until no direction is given
Outcome	| The player character is moved in the direction inputted until no further directions are given. 

PUC NO. 5 | Event: Firing Weapons
|-----|-----|
Trigger |	Players input weapon fire command.
Preconditions |	Players are in a world level in the game world; Players are in control of their character 
Procedure |	1.	Get direction of aim <br>2.	Fire projectile in direction of aim <br> 3.	Continuously fire until key input is released or ammo count hits zero
Outcome | Player(s) will fire continuously until command is released or ammo count is zero. 

PUC NO. 6 |	Event: Upgrading Weapons
|-----|-----|
Trigger |	Player that entered the menu selects a weapon upgrade to purchase from base menu.
Preconditions |	Players are in the game world at home base; Players are in control of their character.
Procedure |	1.	Check that players have enough nebulite to purchase upgrade <br> 2.	Upgrade selected weapon if condition 1 is met <br> 3.	Display “Need more nebulite to purchase this upgrade”
Outcome |	Selected upgrade is applied to weapon or “Need more nebulite to purchase this upgrade” is shown. 

PUC NO. 7	| Event: Player Dies
|-----|-----|
Trigger |	Either Player(s) health reaches zero.
Preconditions |	Players are in a world level in the game world; Players are in control of their character.
Procedure |	1.	Determine that player HP has hit zero <br> 2.	Set count of nebulite back to zero and progress to zero <br> 3.	Display menu to choose “try again” or “world map” <br> 4.	If “try again” is selected, then reset level to initial conditions and send players to beginning <br> 5.	If “world map” is selected, then send players to world map menu
Outcome |	Players have been sent to the start of the level or are now on the world map screen.

PUC NO. 8 |	Event: Killing Enemy
|-----|-----|
Trigger |	Enemies HP hits zero.
Preconditions |	Player is in the game world in a world level; Player is in control of their character.
Procedure |	1.	Determine if the enemy drops any loot <br> 2.	Remove enemy character from screen.
Outcome |	The enemy is defeated and removed from the screen, players gain the ability to pick up any loot the enemy drops. 

PUC NO. 9 |	Event: Display Game Settings
|-----|-----|
Trigger |	Player that paused selects options from the title screen or pause menu.
Preconditions |	Players are currently on the pause menu or on the title screen.
Procedure |	1.	Determine and display current game settings
Outcome | The current game settings are displayed the players.

PUC NO. 10 | Event: Interacting with NPCs
|-----|-----|
Trigger	| Player is in range of NPC to interact and hits the key input.
Preconditions |	Player is in the game world; Player has control of their character
Procedure |	1.	Determine if player is close enough to interact with the NPC <br> 2.	Initiate conversation block with player and NPC <br> 3.	Close conversation once dialogue is complete
Outcome | The player interacted with the NPC.

PUC NO. 11	| Event: Moving between rooms in levels
|-----|-----|
Trigger |	Player moves past room boundary into new room. 
Preconditions |	Players are in a world level in the game world; Players are in control of their characters.
Procedure | 1.	Check that the new room is available <br> 2.	If available, load new room and display room name <br> 3.	If unavailable display message “Area currently locked”
Outcome	| Player is in the new room or player is shown message “Area currently locked”.

PUC NO. 12 | Event: Completing Level
|-----|-----|
Trigger | Players complete level requirements.
Preconditions |	Players are in a world level in the game world; Players are in control of their characters.
Procedure |	1.	Check that level requirements have been met. <br> 2.	Determine medal level and all items retrieved (nebulite, artifacts) <br> 3.	Display message “Level Complete”, Medal Level, and add items to stored inventory <br> 4.	Load world map
Outcome | Player is shown the achieved medal level, all their in-level items are added to their stored inventory, and they are returned to the world map.

PUC NO. 13	| Event: Collecting Artifacts
|-----|-----|
Trigger	| Player is in range to interact with artifact and hits key input.
Preconditions | Players are in the game world in the final world level; Players have control of their characters.
Procedure | 1.	Get player location and determine if player is in range of artifact <br> 2.	Add artifact to players in-level inventory, display message “Artifact retrieved”
Outcome | Players have artifact in inventory and success message is displayed.

PUC NO. 14	| Event: Collecting Loot and Nebulite
|-----|-----|
Trigger | Players move over nebulite or loot (HP packs, TBD).
Preconditions |	Players are in the game world; Players are in control of their characters.
Procedure |	1.	Get players position and confirm overlap with loot/nebulite <br> 2.	Increase count of nebulite in players’ in-level inventory <br> 3.	Alternatively increase players HP up to a max of 100%
Outcome |	Players have nebulite added to in-level inventory or player’s HP is increased up to maximum 100%.

PUC NO. 15	| Event: Pausing
|-----|-----|
Trigger | Player hits key input to pause game.
Preconditions |	Players are in game world; Players are in control of their character.
Procedure | 1.	Player hits key input <br> 2.	Game is state is frozen <br> 3.	Pause menu becomes available
Outcome | Players are now in the pause menu and level is frozen until they leave.

PUC NO. 16 | Event: Change Game Settings
|-----|-----|
Trigger	| Player that paused selects a game setting value and changes it.
Preconditions | Players are viewing the game settings menu. 
Procedure |	1.	Determine the new value of selected setting <br> 2.	Change setting to new value <br> 3.	Display new setting value
Outcome	| The value of the selected game setting has been changed and displayed to players. 

PUC NO. 17	| Event: Select Level 
|-----|-----|
Trigger | Player selects a level in the game world.
Preconditions |	Players are on the world map
Procedure |	1.	Determine which level is selected <br> 2.	Load selected level
Outcome | Players are now in the selected level.

PUC NO. 18 | Event: Exit In-level
|-----|-----|
Trigger	| Player selects “exit level” from pause menu.
Preconditions | Players are in a world level in the game world; A player has the pause menu open.
Procedure | 1.	Determine exit level is selected <br> 2.	Prompt player that paused to confirm that they would like to exit the level <br> 3.	Reset the level to initial conditions <br> 4.	Send player to world map
Outcome	| Players are now on the world map screen.

PUC NO. 19 | Event: Defeating Boss
|-----|-----|
Trigger | Boss’ HP hits zero.
Preconditions |	Players are in a world level in the game world; Players are in control of their character.
Procedure |	1.	Determine that the boss’ HP has hit zero <br> 2.	Display success message <br> 3.	Drop boss specific loot for the characters
Outcome	| The players are shown a success message and can now retrieve the boss specific loot.

PUC NO. 20 | Event: Solving Puzzle
|-----|-----|
Trigger	| Player completes puzzle.
Preconditions |	Players are in a world level in the game world; Players are in control of their characters
Procedure |	1.	Determine if puzzle conditions have been met <br> 2.	Unlock subsequent rooms or benefits <br> 3.	Audio and visual queue that puzzle is solved
Outcome |	Player is notified that puzzle is solved and subsequent rooms are opened and benefits received.

PUC NO. 21 | Event: Dodging
|-----|-----|
Trigger	| Player hits key input.
Preconditions | Players are in game world; Players are in control of their characters. 
Procedure |	1.	Player gains momentary invincibility frame <br> 2.	Dodge becomes unavailable for a set time
Outcome | Player completes dodge move and gains invincibility frame, dodge is but on cooldown for set time.

PUC NO. 22 | Event: Taking Damage
|-----|-----|
Trigger | Player is hit by enemy, boss or trap. 
Preconditions | Players are in game world; Players are in control of characters.
Procedure |	1.	Determine what damaged player (enemy collision, projectile or trap) <br> 2.	Subtract damage from player HP
Outcome | Player’s HP has been reduced based on what damage was taken.

PUC NO. 23	| Event: Healing HP
|-----|-----|
Trigger	| Player runs over health pack when HP is less than 100% or has weapon upgrade that heals upon damaging enemy and enemy is damaged.
Preconditions |	Players are in the game world; Players are in control of character, *have healing weapon upgrade
Procedure |	1.	Get player position and confirm contact with health pack <br> 2.	Check HP &lt; 100% <br> 3.	Increase HP by set amount <br> 4. *If weapon based healing, increase HP based on upgrade when weapon damages enemy
Outcome | Player HP is increased up to maximum 100%.

PUC NO. 24 | Event: Saving Game Data
|-----|-----|
Trigger | Player selects save option in menu.
Preconditions |	Players are in game world not in a world level; World menu is available.
Procedure |	1.	World menu is available <br> 2.	Save Game state
Outcome | The game state is saved. 

PUC NO. 25 | Event: Equipping Weapon
|-----|-----|
Trigger | Player chooses weapon from inventory to use.
Preconditions |	Players are in game world at home base; Weapons inventory menu is open.
Procedure |	1.	Determine selected weapon <br> 2.	Switch selected weapon with weapon in inventory
Outcome | Player has newly selected weapon equipped. 

PUC NO. 26	| Event: Loading a Saved Game
|-----|-----|
Trigger | Player selects load game option.
Preconditions |	Players are on title screen.
Procedure |	1.	Open previously saved files <br> 2.	Determine which file is selected and prompt player to confirm that they would like to load this file <br> 3.	Load selected game state
Outcome | The players are now in game world of the selected saved game.

PUC NO. 27	| Event: Using Map
|-----|-----|
Trigger | Player hits key input.
Preconditions |	Players are in a world level in the game world; Players are in control of their characters.
Procedure |	1.	Display world map <br> 2.	Keep world map open until player hits key input again
Outcome | The world map is open to view until player hits key input to close.

PUC NO. 28 | Event: Viewing Player Status
|-----|-----|
Trigger |	The player selects player status from the menu screen.
Preconditions |	Players are in the game world; Players are in control of their characters; the menu is open.
Procedure |	1.	Determine which player has selected status option <br> 2.	Display player health and weapon status
Outcome |	Player status is displayed. 

PUC NO. 29	| Event: Using Items
|-----|-----|
Trigger	| Either players uses key input to activate item in inventory. 
Preconditions | Players in a world level in the game world; Players are in control of their characters.
Procedure |1.	Determine which item is selected in the inventory <br> 2.	Activate item effect <br> 3.	Decrease item count by 1 from player’s inventory or remove item from inventory if item count = 0
Outcome | Item has been used by player and item count has been reduced by 1 or item has been removed from inventory if item count = 0.

PUC NO. 30	| Event: View Action Log
|-----|-----|
Trigger	| Either player hits key input for the action log. 
Preconditions | Players in the game world; Players are in control of their characters.
Procedure | 1.	Track missions throughout the game and their completion <br> 2.	Display missions that need to be completed <br> 3. Keep menu open until player decides to close it
Outcome | The players can see missions that need to be completed until they choose to close the action log.

PUC NO. 31 | Event: Unpausing the Game
|-----|-----|
Trigger	| The player selects the pause button.
Preconditions |	The players are in the game world; The pause menu is open.
Procedure |	1.	Resume real-time play <br> 2.	Disable un-pause option
Outcome |	The game resumes play.

PUC NO. 32	| Event: Controlling Cutscenes
|-----|-----|
Trigger | A player pauses during a cutscene.
Preconditions |	A cutscene is currently playing. 
Procedure |	1.	Display cutscene options <br> 2.	If the player skips scene, then end the cutscene, return control to player, and resume game where cutscene would have ended <br> 3.	If player selects to resume scene, then resume play
Outcome | The cutscene is paused and then either skipped or resumed.

PUC NO. 33	| Event: Viewing Inventory
|-----|-----|
Trigger | Either player opens the inventory.
Preconditions |	Players are in the game world; Players are in control of their character.
Procedure | 1.	Determine what items are in the inventory <br> 2. Display items in inventory with a short description and a count of the item
Outcome | Inventory is open and items with their counts and descriptions can be seen and selected.


## Functional Requirements

Primary focus for the Functional Requirements is for the 2 player co-op gameplay mode, and therefore this is the primary gameplay mode, there are no alternate gameplay modes currently.

ID: F-1 | Type: Functional
| ------ | ----- |
PUC: 1 |Originator: Karnvir Bining(October 15, 2018)
Description |	The Players must be able to start a new game.
Rationale |	If the players cannot start a new game, they cannot enter the game world. 
Fit Criterion |	A new game option is available on the title screen and a new game is started when it is selected. 
Satisfaction: 5	Dissatisfaction: 5 |	Priority: Very High
Conflict: N/A	| Supporting Material: N/A

ID: F-2 | Type: Functional
| ------ | ----- |
PUC: 1 |	Originator: Karnvir Bining(October 15, 2018)
Description| The system must know the initial game conditions.
Rationale|	The system must start the players from the beginning when a new game is selected.
Fit Criterion|	When new game is selected from the title menu, the system will determine the initial conditions; setting the default weapons, setting nebulite score to 0, setting game progress as 0. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-3 |	Type: Functional
| ------ | ----- |
PUC: 2|	Originator: Karnvir Bining(October 15, 2018)
Description|	The players must be able to exit the in-game world and enter the title screen.
Rationale|	Players should be able to quit their current session and start another or reload a previously saved game state.
Fit Criterion|	If the players are in the pause menu, the exit game option should be available. When selected, the players should be prompted to confirm their selection, upon confirmation of exit the players will be returned to the title screen. 
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-4	| Type: Functional
| ------ | ----- |
PUC: 2|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system must confirm that players would like to exit game session. 
Rationale|	The system should always check when a game session is being exited as to avoid loss of save data and current progress.
Fit Criterion|	The system will prompt players to confirm their decision whenever exit game is selected from the pause menu.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-5|	Type: Functional
| ------ | ----- |
PUC: 2|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system must return the game state to the title screen.
Rationale|	The game state should return to the idle title screen state when exit game is selected.
Fit Criterion|	When exit game is selected from the pause menu and confirmed by players, the system must return the game state to that of the title screen.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-6|	Type: Functional
| ------ | ----- |
PUC: 3|	Originator: Connor Simpson(October 15, 2018)
Description|	The players must be able to exit the application from title menu. 
Rationale|	Players must be able to quit the game at their leisure.
Fit Criterion|	The quit game option will be available on the title screen, allowing players to return to their desktop and closing the application.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-7	| Type: Functional
| ------ | ----- |
PUC: 3 | Originator: Connor Simpson(October 15, 2018)
Description|	The system must be able to shut down the game and return players to the desktop.
Rationale|	Players must be able to quit the game at their leisure.
Fit Criterion|	When the quit game button is selected from the title screen, it will close the application, cleaning up any memory and assets that it needs to and return the players to the desktop
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-8|	Type: Functional
| ------ | ----- |
PUC: 4|	Originator: Connor Simpson(October 15, 2018)
Description|	The players must be able to move their characters. 
Rationale|	If players cannot move their characters, then they cannot explore the game world and play the game.
Fit Criterion|	The players will be able to input a movement via controller and the in-game character will respond to the input. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-9|	Type: Functional
| ------ | ----- |
PUC: 5|	Originator: Connor Simpson(October 15, 2018)
Description|	The players must be able fire projectiles. 
Rationale|	Players need a way to damage enemies and bosses.
Fit Criterion|	Players will be able to hit a key input and fire a projectile in the direction they are aiming with a directional input. 
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-10|	Type: Functional
| ------ | ----- |
PUC: 5, 8, 10, 22|	Originator: Connor Simpson(October 15, 2018)
Description|	System must recognize projectile collision with enemies, NPCs or players.
Rationale|	The system needs to verify that a collision has happened and must apply damage as needed.
Fit Criterion|	The system will detect projectile collision with various objects; Enemies: apply damage based on requirement 9-11. Player: apply damage based on requirement 9-11. NPC: ignore collision apply no damage.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-11|	Type: Functional
| ------ | ----- |
PUC: 5|	Originator: Connor Simpson(October 15, 2018)
Description|	The system must track where projectiles originate.
Rationale|	The system must only apply damage when an enemy projectile collides with a player and vice versa.
Fit Criterion|	The system will track whether a projectile originated from a player or an enemy.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-12|	Type: Functional
| ------ | ----- |
PUC: 33|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system must display the player's inventory.
Rationale|	Players want to be able to see which items they have collected and can be used as they play the game.
Fit Criterion|	The system will display items that the player's have collected in the inventory with a short description and count of each item displayed as well. 
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A


ID: F-13|	Type: Functional
| ------ | ----- |
PUC: 7, 22|	Originator: Zuodong Xie(October 15, 2018)
Description|	The system must recognize when a player dies.
Rationale|	When a player's HP hits zero the system must recognize the player has died.
Fit Criterion|	The system will track each players HP and determine when it hits zero. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-14|	Type: Functional
| ------ | ----- |
PUC: 7|	Originator: Zuodong Xie(October 15, 2018)
Description|	The system must determine the respawn point of a player and their status.
Rationale|	After a  player's death they must respawn with their start of level status.
Fit Criterion|	The system will track whether a player has died, after either player has, they will respawn at the beginning of the level with their initial level conditions.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-15|	Type: Functional
| ------ | ----- |
PUC: 8|	Originator: Zuodong Xie(October 15, 2018)
Description|	The system must be able to recognize when an enemy has been defeated.
Rationale|	Enemies should be removed when they are defeated.
Fit Criterion|	Enemy HP is tracked and when enough damage is dealt, the respective enemy is de-spawned.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-16|	Type: Functional
| ------ | ----- |
PUC: 8, 19, 14|	Originator: Zuodong Xie(October 15, 2018)
Description|	The system must determine what items are dropped when an enemy is defeated.
Rationale|	Player's should randomly receive loot drops from enemies to add more meaning to defeating them, along with set loot from bosses. 
Fit Criterion|	The system will randomly drop loot items when enemies are defeated or will drop enemy specific loot when determined (Bosses).
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-17|	Type: Functional
| ------ | ----- |
PUC: 6, 14, 25|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	Players can upgrade their weapons using nebulite.
Rationale|	Players need to be able to spend their in-game currency (nebulite) and require stronger weapons to keep up with the game's difficulty curve.
Fit Criterion|	Players will be able to upgrade and equip their weapons at home base, using acquired nebulite as currency. 
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-18|	Type: Functional
| ------ | ----- |
PUC: 6, 14, 25|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	The system must recognize when a player has purchased and/or equipped a weapon upgrade.
Rationale|	Purchased weapons should stay unlocked and equipped weapons should be equipped until switched out by either player.
Fit Criterion|	The system will keep purchased weapons unlocked and will track the equipped weapon. 
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-19|	Type: Functional
| ------ | ----- |
PUC: 1, 2, 3, 6, 9, 10, 15, 16, 17, 18, 24, 25, 26, 27, 28, 30, 32, 33|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	Players need to be able to close menus.
Rationale|	All menus should be closed when a key input is hit. 
Fit Criterion|	Menus will close when the respective menu button is hit again. 
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-20|	Type: Functional
| ------ | ----- |
PUC: 9, 16|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	The players should be able to access game settings.
Rationale|	The players will want to change the game settings from time to time.
Fit Criterion|	The game settings menu will be available for players to view and change, accessed via the pause menu.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-21|	Type: Functional
| ------ | ----- |
PUC: 9, 16|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	The system must track and determine setting changes made by players.
Rationale|	The system must make the changes made to the settings by the players.
Fit Criterion|	The system will change settings according to what the players have input and then proceed to track and display the changes to the players.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-22|	Type: Functional
| ------ | ----- |
PUC: 10|	Originator: David Hobson(October 15, 2018)
Description|	Players will have the ability to interact with NPCs.
Rationale|	Player-NPC interactions will lead to better world building.
Fit Criterion|	NPCs will have set dialogue and interactions that players can discover. 
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-23|	Type: Functional
| ------ | ----- |
PUC: 12|	Originator: David Hobson(October 15, 2018)
Description|	The system must determine when a level has been completed. 
Rationale|	The players need to be able to exit the level with all attained items and progress. 
Fit Criterion|	The system will determine when a level has been completed and send players to the appropriate post-level state.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-24|	Type: Functional
| ------ | ----- |
PUC: 14|	Originator: David Hobson(October 15, 2018)
Description|	Players can collect nebulite as they proceed through levels.
Rationale|	Players need to be able to collect  the in-game currency and need an incentive to explore.
Fit Criterion|	Nebulite will spawn in level specific areas and as loot from enemies. This nebulite can be collected by either player.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-25|	Type: Functional
| ------ | ----- |
PUC: 14|	Originator: David Hobson(October 15, 2018)
Description|	The system must track the nebulite collected by the players as they progress through a level and how much nebulite they have collected total at home base.
Rationale|	Players need to know how much nebulite (Currency) they have accumulated as the game progresses to purchase upgrades.  When a player dies in level the nebulite that they have must be released back into the level. 
Fit Criterion|	The system will track an in-level count of nebulite that can be added to the total accumulated nebulite once the level has been completed. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-26|	Type: Functional
| ------ | ----- |
PUC: 15|	Originator: David Hobson(October 15, 2018)
Description|	Players can pause the game.
Rationale|	Players need to be able to pause the game at their leisure if they want to take a break.
Fit Criterion|	Either player can hit the pause button to pause the game. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-27|	Type: Functional
| ------ | ----- |
PUC: 15|	Originator: Zuodong Xie(October 15, 2018)
Description|	The system must pause all running tasks.
Rationale|	If the system cannot sleep all running tasks, then the game cannot be paused. 
Fit Criterion|	Upon pause all game activity is paused aside from the pause menu options, until the pause button is hit again. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-28|	Type: Functional
| ------ | ----- |
PUC: 17|	Originator: Karnvir Bining(October 15, 2018)
Description|	The players must be able to select levels from the world map.
Rationale|	If players cannot select a level, they cannot progress through the game and find the artifacts.
Fit Criterion|	Players will be able to select a level using a directional input from the world map menu.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-29|	Type: Functional
| ------ | ----- |
PUC: 1, 2, 3, 6, 9, 10, 15, 16, 17, 18, 24, 25, 26, 27, 28, 30, 32, 33|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system can determine which player opened the menu.
Rationale|	The system needs to be able to give control to the player that opened the menu. Special case being the title screen where both players have control.
Fit Criterion|	The system will determine which player has opened the menu and will give that player control over the menu options. The title screen being a special case where both players have control. 
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-30|	Type: Functional
| ------ | ----- |
PUC: 18|	Originator: Karnvir Bining(October 15, 2018)
Description|	The players should be able to exit the current level and return to the world map menu.
Rationale|	Players should be able to exit a level part way through and switch to another level if they so choose to. 
Fit Criterion|	The players will be able to select the exit level option from the pause menu. When selected the system will reset the level to initial conditions and the players will be sent to the world map menu.
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-31|	Type: Functional
| ------ | ----- |
PUC: 20|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system must determine when a puzzle is solved.
Rationale|	Level progression and completion cannot be achieved if the system does not recognize puzzle has been solved.
Fit Criterion|	System will determine whenever a puzzle is solved and provide subsequent rewards.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-32|	Type: Functional
| ------ | ----- |
PUC: 21|	Originator: Karnvir Bining(October 15, 2018)
Description|	Players can go invulnerable for a moment dodging enemy attacks and traps.
Rationale|	Players should have some flexibility to their battle mechanics and puzzle solving.
Fit Criterion|	Players will have a dodge button that allows them to go invulnerable to enemy attacks and traps momentarily.
Satisfaction: 3	Dissatisfaction: 4|	Priority: low
Conflict: N/A|	Supporting Material: N/A

ID: F-33|	Type: Functional
| ------ | ----- |
PUC: 22, 23|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system needs to track each player's HP and increase it or decrease based on the given circumstances.
Rationale|	System needs to properly apply health increases and decreases so that players are not cheated.
Fit Criterion|	The system will track and display player HP, along with any increases or decreases of HP based on enemy attacks and HP pack retrievals.
Satisfaction: 4	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-34|	Type: Functional
| ------ | ----- |
PUC: 24|	Originator: Karnvir Bining(October 15, 2018)
Description|	Players can save their game data.
Rationale|	Players must be able to save their game data and the current game state.  
Fit Criterion|	Either player can save the current game state via the pause menu.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-35|	Type: Functional
| ------ | ----- |
PUC: 24|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system must record game conditions
Rationale|	Players should be able to exit a level part way through and switch to another level if they so choose to. 
Fit Criterion|	The players will be able to select the exit level option from the pause menu. When selected the system will reset the level to initial conditions and the players will be sent to the world map menu.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-36|	Type: Functional
| ------ | ----- |
PUC: 26|	Originator: David Hobson(October 15, 2018)
Description|	Players should be able to load a previously saved state.
Rationale|	If players have previously saved data, they should be able to access and play that game.
Fit Criterion|	The load game option will be available to players on the start menu.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A


ID: F-37|	Type: Functional
| ------ | ----- |
PUC: 26|	Originator: David Hobson(October 15, 2018)
Description|	The system will be able to pull saved state data and load it into the game world.
Rationale|	When a saved game is selected, the players expect the game world to reflect the saved conditions.
Fit Criterion|	When a saved game is selected, the system will determine the status, weapon upgrades, unlocked levels, retrieved artifacts, total nebulite count, and returns player to the save point.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-38|	Type: Functional
| ------ | ----- |
PUC: 27|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	Players can traverse the worlds using the world map menu.
Rationale|	Players need a way of navigating through and selecting worlds/levels to visit. 
Fit Criterion|	The world map will be available for players to view and select unlocked worlds and levels. 
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-39|	Type: Functional
| ------ | ----- |
PUC: 27|	Originator: Zhenjiang Yang(October 15, 2018)
Description|	The system will track unlocked worlds and levels on the world map.
Rationale|	Players expect to see all unlocked worlds and levels when they open the world map menu.
Fit Criterion|	The system will update the world map based on the player's progression through the game worlds and levels.
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-40|	Type: Functional
| ------ | ----- |
PUC: 28|	Originator: Connor Simpson(October 15, 2018)
Description|	Players can view their status.
Rationale|	Players will want to see their current character status throughout the game.
Fit Criterion|	Players will be able to access their current status from the pause menu.
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-41|	Type: Functional
| ------ | ----- |
PUC:  28|	Originator: Connor Simpson(October 15, 2018)
Description|	The system will track each player's status.
Rationale|	Players expect to see up to date stats when their status is selected from the pause menu.
Fit Criterion|	The system will track and store the players' status throughout the playthrough of the game in real-time.
Satisfaction: 3	Dissatisfaction: 5|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-42|	Type: Functional
| ------ | ----- |
PUC:  30|	Originator: Zuodong Xie(October 15, 2018)
Description|	Players can view the action log.
Rationale|	Players can view the action log if they need a reminder of what to do. 
Fit Criterion|	The system will track major and minor missions that need to be completed and will display them to players when selected.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-43|	Type: Functional
| ------ | ----- |
PUC:  31|	Originator: Karnvir Bining(October 15, 2018)
Description|	The game un-pauses after it has been paused.
Rationale|	Players need a way to continue the game after a pause.
Fit Criterion|	Players can hit the pause button to un-pause the game.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-44|	Type: Functional
| ------ | ----- |
PUC:  31|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system un-pauses the game and resumes all tasks.
Rationale|	If the system can't resume all the tasks, then the game cannot continue.
Fit Criterion|	When a player un-pauses the system resumes all tasks that were previously paused.
Satisfaction: 5	Dissatisfaction: 5|	Priority: Very High
Conflict: N/A|	Supporting Material: N/A

ID: F-45|	Type: Functional
| ------ | ----- |
PUC:  32|	Originator: Karnvir Bining(October 15, 2018)
Description|	Players can pause during a cutscene and choose to skip or resume it.
Rationale|	Players should have the ability to pause during a cutscene if they need a break. Alternatively, they should also be allowed to skip the cutscene entirely 
Fit Criterion|	Players can choose to pause a cut scene. Once paused they can skip the cutscene or resume the cutscene. 
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-46|	Type: Functional
| ------ | ----- |
PUC:  32|	Originator: Karnvir Bining(October 15, 2018)
Description|	The system allows for pausing, skipping or resuming of a cutscene.
Rationale|	The system needs to respond to the players choice to pause, skip or resume a cutscene.
Fit Criterion|	The system pauses all running tasks when the player inputs a pause on a cutscene. The system can also un-pause the cutscene and resume tasks if the player selects resume. Finally, the system will end the playback and load the post cutscene game state if skip scene is selected.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-47|	Type: Functional
| ------ | ----- |
PUC:  6, 10, 33|	Originator: Connor Simpson(November 15, 2018)
Description|	Players can access a shop to purchase new weapons and upgrades for Nebulite.
Rationale|	Players need some place that allows them to improve their characters. 
Fit Criterion|	Players will be able to upgrade and purchase new weapons at the shop, using acquired nebulite as currency.
Satisfaction: 4	Dissatisfaction: 4|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-48|	Type: Functional
| ------ | ----- |
PUC:  |	Originator: David Hobson(Dec 9, 2018)
Description|	Weapon position must be tracked and animated.
Rationale|	Players need feedback to determine the direction they are shooting. 
Fit Criterion|	Players will use the right stick to aim their weapon.
Satisfaction: 2	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-49|	Type: Functional
| ------ | ----- |
PUC: |	Originator: David Hobson(Dec 9, 2018)
Description|	Player movement and direction must be animated
Rationale|	Players need feedback to determine they are moving in a certain direction. 
Fit Criterion|	Players will use the left stick to animate the player movement
Satisfaction: 3	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-50|	Type: Functional
| ------ | ----- |
PUC: |	Originator: David Hobson(Dec 9, 2018)
Description|	The system needs to track each player's Armour and increase it or decrease based on the given circumstances.
Rationale|	System needs to properly apply armour increases and decreases so that players are not cheated.
Fit Criterion|	The system will track and display player armour, along with any increases or decreases of armour based on enemy attacks and restore armour retrievals.
Satisfaction: 3	Dissatisfaction: 3|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-51|	Type: Functional
| ------ | ----- |
PUC: |	Originator: David Hobson(Dec 9, 2018)
Description|	The system needs to track each player's Speed and increase it or decrease based on the given circumstances.
Rationale|	System needs to properly apply speed increases and decreases so that players are not cheated.
Fit Criterion|	The system will track and display player speed, along with any increases or decreases of armour based on enemy attacks, traps, or specific interactions
Satisfaction: 3	Dissatisfaction: 3|	Priority: Low
Conflict: N/A|	Supporting Material: N/A

ID: F-52|	Type: Functional
| ------ | ----- |
PUC: |	Originator: David Hobson(Dec 9, 2018)
Description|	Player must be able to equip a weapon.
Rationale|	Different weapons need to be equipped so the player can use them.
Fit Criterion|	The system will track which gun is equipped and display the current gun along with its ammo count.
Satisfaction: 3	Dissatisfaction: 3|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-53|	Type: Functional
| ------ | ----- |
PUC: |	Originator: David Hobson(Dec 9, 2018)
Description|	System must track the players position and provide feedback to where the players are located.
Rationale|	Players need to know what state they are in when playing in a level.
Fit Criterion|	The system will track the midpoint between both players during regular gameplay.
Satisfaction: 5	Dissatisfaction: 5|	Priority: High
Conflict: N/A|	Supporting Material: N/A

ID: F-54|	Type: Functional
| ------ | ----- |
PUC: |	Originator: Karnvir Bining(Dec 9, 2018)
Description|	System must track when a puzzle is in progress.
Rationale|	System must know when players are within a puzzle.
Fit Criterion|	The system will track when a puzzle is started and progressing.
Satisfaction: 3	Dissatisfaction: 3|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-55|	Type: Functional
| ------ | ----- |
PUC: |	Originator: Karnvir Bining(Dec 9, 2018)
Description|	System must track if a puzzle is failed.
Rationale|	Game must act accordingly when a puzzle has failed. 
Fit Criterion|	The system will track if a puzzles conditions have failed throughout the puzzle. 
Satisfaction: 4	Dissatisfaction: 4|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

ID: F-56|	Type: Functional
| ------ | ----- |
PUC: |	Originator: Karnvir Bining(Dec 9, 2018)
Description|	Players need to be rewarded when a puzzle is completed.
Rationale|	Equipment or or new paths need to be given to players when they complete a puzzle.
Fit Criterion|	The system will reward players when the puzzle requirements have been met.
Satisfaction: 3	Dissatisfaction: 4|	Priority: Medium
Conflict: N/A|	Supporting Material: N/A

### Core Mechanics
The following functional requirements relate to core mechanics of The Aluben Mission; 
F-1 to F-11,
F-13 to F-15,
F-19,
F-23 to F-28,
F-31,
F-33,
F-35, 
F-38,
F-43 to F-53

### Menu and other Systems
The following functional requirements are focussed on menus and other systems within The Aluben Mission;
F-1 to F-7,
F-18 to F-21,
F-25 - F-30,
F-34 - F-46

## Look and Feel Requirements
### Appearance Requirements

ID: 9-1 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: N/A | Originator: David Hobson
Description | The game should follow industry standards for top down shooter games.
Rationale | The game must feel easy to play. It shouldn't feek unfamilar to those familar with the genre. 
Fit Criterion | The game will include a title screen, top down camera, and projectile dodging. 
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A

### Style Requirements
ID: 9-2 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC:9,28 | Originator: Zuodong Xie
Description | The UI must be simple and intuitive.
Rationale | The players should be able to understand the interface without further learning.
Fit Criterion | The players should be able to notice all information needed for battle just with a glance.
Satisfaction: 3 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A

ID: 9-3 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: 13,14 | Originator: Zhenjiang Yang
Description | The game should be set in a sci-fi space envrionment.
Rationale | The game world is set in a sci-fi space future. 
Fit Criterion | There are celestial objects, futurstic technology and alien creatures.
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A


### Requisite Assets 
#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
Background Music | 5+ | We will have at least 3 levels, plus main menu and boss theme.
Shooting Sound | 3 | Guns should have a sound when they fire with different guns having a different sound.
Character Hit sound | 4 | 1 for players, 3 for enemies so there is a variety of effects.
Walking sound | 3 | Sound when the players walks on different surfaces (rock, metal, grass).
Teleporting sound | 1 | Sound for player using the teleporter.
Enemies dying | 5 | Boss, player and 3 enemies.

#### Visual (Models, Sprites, Menu icons, etc.)

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
Character Models | 6+ | 2 for the players, 4+ of enemy models for enemy variety, aliens, robots, etc.
Menus | 6 | Main Menu, Pause Menu, Upgrade Menu, Pause Menu, Settings Menu, Level Select Menu.
Object Sprites | 8 | Nebulite, Teleporter, 3 + Artifact, 3+ Weapons.

## Usability and Humanity Requirements

### Ease of Use Requirements

ID: 11-1 | Type: Non-functional (Usability and Humanity
|-----|-----|
PUC: 4,5,21 | Originator: Zhenjiang Yang
Description | The players should be able to control the game easily.
Rationale | The game should be easy and responsive to play.
Fit Criterion | The players should be able to easily grasp the controls of the game after a short tutorial.
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A

### Personalization Requirements
ID: 11-2 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 9 | Originator: David Hobson
Description | The players can change audio settings.
Rationale | The players should be able to switch to the most comfortable audio settings.
Fit Criterion | The players can change the volume of the game from the menu.
Satisfaction: 3 Dissatisfaction: 3 | Priority: Low
Conflicts: N/A | Supporting Material: N/A

ID: 11-3 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: N/A | Originator: Connor Simpson
Description | The players can change input devices.
Rationale | Different players have different preferences for controllers.
Fit Criterion | The players can choose X-Box, DualShock 4 or PS4 controller to play the game.
Satisfaction: 3 Dissatisfaction: 2 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

ID: 11-4 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: N/A | Originator: Karnvir Bining
Description | The players should be able to customize their controls.
Rationale | Different players have different preference for keybindings. 
Fit Criterion | The players can customize their controls.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Low
Conflicts: N/A | Supporting Material: N/A


ID: 11-5 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 17 | Originator: Karnvir Bining
Description | The players should be able to change the difficulty of the game. 
Rationale | The players can enjoy the game according to their skill and ability.
Fit Criterion | The players can change the difficulty at the start of each level.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Low
Conflicts: N/A | Supporting Material: N/A

### Learning Requirements

ID: 11-6 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 1-33 | Originator: David Hobson
Description | The game should be attractive to gamers of all skill levels.
Rationale | In order to satisfy the most customers, the game should be fun for players of all skills.
Fit Criterion | Inexperienced players will be able to understand the game after a short tutorial.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

### Understandability and Politeness Requirements

ID: 11-7 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: N/A | Originator Connor Simpson
Description | The game will use English as the main language.
Rationale | The user should be able to understand everything in the game with only an understanding of English.
Fit Criterion | Player should be able to read and understand the game with a knowledge of the English language.
Satisfaction: 4 Dissatisfaction: 4 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

ID: 11-8 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: N/A | Originator Connor Simpson
Description | The game will use easily understood symbols and icons.
Rationale | The user should be able to understand what a symbol means without outside references
Fit Criterion | Player should be able to play the game without outside tools for information. 
Satisfaction: 2 Dissatisfaction: 3 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

### Accessibility Requirements
The game has no accessibility requirements.

## Performance Requirements
### Speed and Latency Requirements

ID: 12-1 | Type: Non-functional (Performance)
|-----|-----|
PUC: 8 | Originator: Karnvir Bining
Description | Defeated enemies should disapear after three (3) seconds.
Rationale | Defeated characters should be removed to free up system resources and highlight enemies still alive.
Fit Criterion | When a character dies it is removed from the level.
Satisfaction: 4 Dissatisfaction: 4 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

ID: 12-2 | Type: Non-functional (Performance)
|-----|-----|
PUC: 4,5 | Originator: Zhenjiang Yang
Description | The game must calculate player input in real time.
Rationale | The game is not turn based RPG, it is necessary to calculate everything in real time.
Fit Criterion | The players should not feel delay between input and visual feedback from the game.
Satisfaction: 5 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

### Precision or Accuracy Requirements

ID: 12-3 | Type: Non-functional (Performance)
|-----|-----|
PUC: 5 | Originator: Zhenjiang Yang
Description | Shooting is accurate and percise.
Rationale | The gun's projectiles should go where the player expects and intends while playing.
Fit Criterion | The players should not feel a disconnect between where they were aiming and where the shots went.
Satisfaction: 5 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

### Reliability and Availability Requirements

ID: 12-4 | Type: Non-functional (Performance)
|-----|-----|
PUC: N/A | Originator: David Hobson
Description | The game must be completely playable.
Rationale | The players will have a complete gameplay experience and the game should not crash during playing the game.
Fit Criterion | The players will not experience unnecessary pauses or crashes during the game.
Satisfaction: 5 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

### Robustness or Fault Tolerance Requirements

ID: 12-5 | Type: Non-functional (Performance)
|-----|-----|
PUC: N/A | Originator Connor Simpson
Description | The game must not crash even if the players presses the wrong key.
Rationale | The players might accidently press the wrong key during the game. The wrong key might lead to an incorrect action but the game must not crash.
Fit Criterion | The game will respond to every players’ input without critical error.
Satisfaction: 5 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

### Capacity Requirements

This product does not have any capacity requirements.

### Scalability and Extensibility Requirements

This product does not include any scalability and extensibility requirements.

### Longevity Requirements

ID: 12-6 | Type: Non-functional (Performance)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game must have at least 15 minutes of gameplay
Rationale | The initial version of the game must be able to be played for a minimum of fifteen minutes.
Fit Criterion | The players will be able to explore each level, solve the puzzles and fight a boss.
Satisfaction: 3 Dissatisfaction: 5 | Priority: Very High 
Conflicts: N/A | Supporting Material: *The Aluben Mission* High Concept Document

## Operational and Environmental Requirements
### Release Requirements

ID: 13-1 | Type: Non-Functional (Operational and Environmental)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game will be released to demonstrate the game to the stakeholders
Rationale | The goal of the game is to present a fifteen-minute demonstration to the professor and teaching assistant.
Fit Criterion | The game will feature a minimum of fifteen minutes of gameplay time.
Satisfaction: 5 Dissatisfaction: 5 | Priority: Very High 
Conflicts: N/A | Supporting Material: *The Aluben Mission* High Concept Document

### Expected Physical Environment

ID: 13-2 | Type: Non-functional (Operational and Environmental)
|-----|-----|
PUC: N/A | Originator: Zhenjiang Yang
Description: | The game should be able to run on Windows and Mac OS computer.
Rationale | The game must be able to be ran and tested by others.
Fit Criterion | Players should be able to run this game after installing the game.
Satisfaction: 5 Dissatisfaction: 5 | Priority Very High
Conflicts: N/A | Supporting Material: *The Aluben Mission* High Concept Document


## Maintainability and Support Requirements

### Maintenance Requirements
The game does not have any maintenance requirements. After the graded presentation, there will be no further updates to the game.

### Supportability Requirements
The game does not contain any supportability requirements. 

### Adaptability Requirements
The game does not have any adaptability requirements as it only needs to work on the computers it is developed on. 

## Security Requirements
The game has no security requirements.

## Cultural Requirements

ID: 16-1 | Type: Non-Functional (Cultural)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall not deliver any offense to any religious or ethnic group.
Rationale | Insulting any religious or ethnic group causes conflicts and limits the potential user base.
Fit Criterion | The game will not deliver any offense to any religious or ethnic group.
Satisfaction: 3 Dissatisfaction: 5 | Priority: High
Conflicts: N/A | Supporting Material: N/A

ID: 16-2 | Type: Non-Functional (Cultural)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall follow industry-standard game conventions, including relevant cultural standards for a game being developed and used in Canada.
Rationale | Games that do not follow industry-standard game conventions are not as successful as those that do.
Fit Criterion | The game will follow industry-standard game conventions and cultural standards for a game being developed and used in Canada.
Satisfaction: 3 Dissatisfaction: 4 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A


## Legal Requirements
### Compliance Requirements
| ID: 17-1 | Type: Non-Functional (Legal) |
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall adhere to all terms and conditions set out by Unity.
Rationale | Unity license terms and agreements must be followed.
Fit Criterion | Unity license terms and agreements will be followed.
Satisfaction: 3 Dissatisfaction: 5 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

| ID: 17-2 | Type: Non-Functional (Legal) |
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall adhere to all terms and conditions set out by the course and McMaster University’s Academic Integrity regulations.
Rationale | McMaster University’s Academic Integrity regulations must be followed.
Fit Criterion | McMaster University’s Academic Integrity regulations will be followed.
Satisfaction: 3 Dissatisfaction: 5 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

| ID: 17-3 | Type: Non-Functional (Legal) |
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall adhere to all terms and conditions of the license for borrowed assets.
Rationale | Public assets can have various requirements to use them in projects.
Fit Criterion | The product will follow all the terms such as disclosure and referencing.
Satisfaction: 3 Dissatisfaction: 5 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

### Standards Requirements

ID: 17-4 | Type: Non-Functional (Legal)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall adhere to standards set by the professor.
Rationale | The professor has expected standards of the developed game.
Fit Criterion | The game will follow standards set by the professor and the teaching assistant.
Satisfaction: 3 Dissatisfaction: 5 | Priority: High
Conflicts: N/A | Supporting Material: N/A

## Project Schedule

Tasks | Date Required | components
|------------|------|---------------------|
High Concept Document(Rev 0) | 23-Sep |First revision of the overall game concept
Sales Pitch Demo | 02-Oct |Demo general idea of the game
Develop basic prototypes | 11-Oct |Develop controllable characters and shooting physics
Game Requirements (Rev 0) | 16-Oct | First revision of the general system requirements
Develop basic prototypes of NPC and enemy | 20-Oct | Add NPC and enemy
Demo (Rev 0) | 23-Oct | First Demonstration of the game
Design and develop first puzzle | 28-Oct | First puzzle of the game
Design art and audio style of the game | 08-Nov | Design Art and Audio would be used in the game
Design the story | 15-Nov | Design the story
Prepare audio and art stuff needed in the game | 22-Nov | Finish all art and audio needed in the game
Add audio and art stuff into the game  | 25-Nov | add audio and art into prototype
Design and develop Second puzzle | 30-Nov | second puzzle
Add dialogue to characters | 13-Dec | Add dialogue to characters to match story
Design and develop third puzzle | 15-Jan | third puzzle
Modify environment | 29-Jan | Modify environment to match story
Design and develop forth puzzle | 9-Feb | Forth puzzle
Modify story | 24-Feb | Modify story if necessary
Test | 5-Mar | Test the whole game to find bugs
Fix bugs and test | 24-Mar | Keep testing the game
Implementation (Rev 0) | TBD | First revision of the game implementation
validation and verification (Rev 0) | TBD | First revision of a verification and validation plan
Concept and all Requirements (Rev 1) | TBD | Final revision of the high concept document and requirements
Implementation (Rev 1) | TBD | Final revision of the game implementation
validation and verification (Rev 1) | TBD | Final revision of a verification and validation plan
Demo (Rev 1) | TBD | Final Demonstration of the game



## Risks

* Imbalance of puzzle design. We may not have enough time to balance two players’ experience during designing puzzles.
* Focus on graphics and art style will not be primary, therefore some art may be displeasing to the eye.
* Inappropriate audio for the game, it is possible that we cannot find appropriate audio because of copyright or licensing requirements.



## Costs

**Time** - Project is planned to take 6 months to build. We need to finish a number of PUCs, amount of code, amount of drawing pictures and models, debug and test during the 6 months. April 2018 is the deadline of the game. <br>
**Money** - Money is not necessary in this game. We are using a free game engine - Unity, free asset modelling tool - 3dsMax to build our game. We may need to buy audio and art stuff if it is necessary.



## User Documentation and Training

### User Documentation Requirements
The project will provide a document outlining the operating system, Unity Development Kit  Version and the default controls mapped on the controller. 

### Training Requirements
The game will not require training to use as the game will utilize the same devices as other games.

## Waiting Room
The game will only require ten minutes of meaningful gameplay for demonstration resulting in some of the components not being completed. 

Known components that might not be fully developed include:

* Personalization of controller button layout (11-3)
* Player Inventory (F-12)
* Enemy loot (F-16)
* Dodging button (F-32)
* Audio and video setting customization (11-4)
* Action Log (F-42)

Known components that might not be developed at all include:

* Adjustable difficulty scaling (11-5)
* Cutscene Control (F-45, F-46)
* Interaction with non plot related objects
* Game assets past Level 4
* Story assets past Level 4
* Story components not connected to main plot ie. side quests or secrets
* Saving and loading the game (F-34, F-36, F-37)

## Ideas for Solutions
* Rooms can be created as tiles and reused.
