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

### Playtesters
People with various video game skills and experience that will be selected to give the student developers feedback when playing the game. Participants will fill out various surveys in order to give metrics to the student developers.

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

## Relevant Facts and Assumptions
- Ex. Assumptions about game genre, controller support on OS, etc.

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
- Project boundaries identify what should be included in the project as well as what should not be included. 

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
18 | Choosing character | Player1 and Player2 | Key input(IN), 
19 | Defeating boss | Player1 or Player2 | Success message(OUT), success Boolean(OUT)
20 | Solving puzzle | Player1 or Player2 | Success message(OUT), success Boolean(OUT)
21 | Dodging | Player1 and Player2 | Key input(IN), 2D position vector(OUT)
22 | Taking damage | Player1 or Player2 | 2D position vector(IN), success
23 | Healing HP | Player1 or Player2 | 2D position vector(IN), Success Boolean(OUT)
24 | Saving Game Data | Player1 or Player2 | Key input(IN), success Boolean(OUT)
25 | Adding Player 2 | Player2 | Key input(IN), success message(OUT)
26 | Equipping Weapon | Player1 and Player2 | Key input(IN), success message(OUT)
27 | Loading a Saved Game | Player1 | Key input(IN), saved game conditions(OUT)
28 | Using Map | Player1 or Player2 | Key input(IN), World map(OUT)
29 | Viewing Player Status | Player1 or Player2 | Key input(IN), Player status(OUT)
30 | Using Items | Player1 or Player2 | Key input(IN), success Boolean(OUT)
31 | Viewing Action Log | Player1 or Player2 | Key input(IN), action log(OUT)
32 | Unpausing the Game | Player1 or Player2 | Key input(IN)
33 | Controlling Cutscenes | Player1 or Player2 | Key input(IN)


### Individual Product Use Cases
- Give each use case number, name, trigger condition, preconditions, procedure, and outcome.


## Functional Requirements
- Each requirement should have an ID, related PUC, Originator (who came up with it?), 
Description, Rationale, Fit Criterion, and Priority.

### Core Mechanics
- Functional reqs related to the core mechanics of your game

#### Primary Gameplay Mode
- FRs related to the main game mode
- Don't forget game progression/win conditions/etc (link to high-concept if possible)

#### Alternate Game Modes
- FRs related to alternate game modes if applicable

### Menus and other Systems
- FRs related to other system interactions (ex. "Clicking the play button on the menu starts the game")


## Look and Feel Requirements
### Appearance Requirements

ID: 9-1 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: N/A | Originator: David Hobson
Description | The game should follow industry standard for puzzle games
Rationale | The player must feel easy to play and access the game
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A


ID: 9-2 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: 18, 25 | Originator: Connor Simpson
Description | All characters are cartoon style
Rationale | Cartoon style is accepted by all ages
Fit Criterion | Both character or NPC should be cartoon style.
Satisfaction: 1 Dissatisfaction: 1 | Priority: Very Low
Conflicts: N/A | Supporting Material: N/A


ID: 9-3 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: 11,28,30 | Originator: Karnvir Bining
Description | The environment of the whole game is space
Rationale | The story of the game happens in space.
Fit Criterion | All players shall notice special scenery that only existed in space, for example black hole.
Satisfaction: 4 Dissatisfaction: 3 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

### Style Requirements
ID: 9-4 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC:9,28,29 | Originator: Zuodong Xie
Description | The UI must be simple and intuitive
Rationale | The player should be able to understand the interface without further learning
Fit Criterion | The players should be able to notice all information needed for battle just with a glance
Satisfaction: 3 Dissatisfaction: 3 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A


ID: 9-5 | Type: Non-functional (Look and Feel)
|-----|-----|
PUC: 13,14 | Originator: Zhenjiang Yang
Description | The game should have an adventure feel
Rationale | The game world is set in space. Space is full of mystery. 
Fit Criterion | The player can choose different road to trigger different story.
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A


### Requisite Assets 
#### Audio

ID: 10-1 | Type: Non-Functiona
|-----|-----|
PUC: 1,8 | Originator: Zuodong Xie
Asset Type: Background Music | Number Required: 2
Description | The game must have audios playing in the background, one for the menu, and one for the battles.
Rationale | The players want to feel the intensity of the game and the progress they are making in the game.
Fit Criterion | When players browsing the menu, and exploring the maze.
Satisfaction: 4 Dissatisfaction: 3 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

ID: 10-2 | Type: Non-Functional
|-----|-----|
PUC: 5 | Originator: Zuodong Xie
Asset Type: Shooting Bullet Sound | Number Required: 1
Description | The bullets must have a sound with it
Rationale | The players want to know if they are shooting bullets or not.
Fit Criterion | When players fire their weapon.
Satisfaction: 4 Dissatisfaction: 3 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

#### Visual (Models, Sprites, Menu icons, etc.)

ID: 10-3 | Type: Non-Functional
|-----|-----|
PUC: 1,9,18 | Originator: Zuodong Xie
Description | The game must be built by models.
Rationale | The players want to know the environment of the game they are playing, they need to have a visualization of what the game looks like. 
Fit Criterion | When players play the game
Satisfaction: 4 Dissatisfaction: 3 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

ID: 10-4 | Type: Non-Functional
|-----|-----|
PUC: 9,28 | Originator: Zuodong Xie
Description | The game must have menus
Rationale | The players need to know where to start the game, where to pause, where to upgrade their items.
Fit Criterion | When players start the game
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A

ID: 10-5 | Type: Non-Functional
|-----|-----|
PUC: 18,25 | Originator: Zuodong Xie
Description | The game must have characters (sprites).
Rationale | The players want to know what their characters look like.
Fit Criterion | Players can see their character while playing the game.
Satisfaction: 4 Dissatisfaction: 3 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A
## Usability and Humanity Requirements

### Ease of Use Requirements

ID: 11-1 | Type: Non-functional (Usability and Humanity
|-----|-----|
PUC: 4,5,21 | Originator: Zhenjiang Yang
Description | The players should be able to control the game easily.
Rationale | The game should be easy and responsive to play.
Fit Criterion | The players should be able to easily control the game after a short tutorial.
Satisfaction: 4 Dissatisfaction: 3 | Priority: High
Conflicts: N/A | Supporting Material: N/A

### Personalization Requirements
ID: 11-2 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 9 | Originator: David Hobson
Description | The players can change audio settings.
Rationale | The players should be able to switch to most comfortable audio settings.
Fit Criterion | The players can change the volume of audio during gaming.
Satisfaction: 3 Dissatisfaction: 3 | Priority: Medium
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
Description | The players should be able to customize controls.
Rationale | Different players have different preference for keybindings. 
Fit Criterion | The players can customize their controls.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Low
Conflicts: N/A | Supporting Material: N/A


ID: 11-5 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 17 | Originator: Karnvir Bining
Description | The players should be able to change the difficulty of the game. 
Rationale | The players can enjoy the game easily if they do not want too much challenges.
Fit Criterion | The players can change the difficulty at the start of each level.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

### Learning Requirements

ID: 11-6 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: 1-33 | Originator: David Hobson
Description | The game should be attractive to gamers of all skill levels.
Rationale | In order to satisfy the most customers, the game should be fun enough for all players.
Fit Criterion | Inexperienced gamers will be able to familiar with the game after a short tutorial.
Satisfaction: 2 Dissatisfaction: 1 | Priority: Medium
Conflicts: N/A | Supporting Material: N/A

### Understandability and Politeness Requirements

ID: 11-7 | Type: Non-functional (Usability and Humanity)
|-----|-----|
PUC: N/A | Originator Connor Simpson
Description | The game will use English as the main language.
Rationale | The user should be able to understand everything in the game with only an understanding of English.
Fit Criterion | Player should be able to read and understand the game without training.
Satisfaction: 4 Dissatisfaction: 4 | Priority: High 
Conflicts: N/A | Supporting Material: N/A

### Accessibility Requirements
The game has no accessibility requirements.

## Performance Requirements
### Speed and Latency Requirements

ID: 12-1 | Type: Non-functional (Performance)
|-----|-----|
PUC: 8 | Originator: Karnvir Bining
Description | Defeated enemies should disapear after three (3) seconds.
Rationale | Defeated characters should be removed to free up system resources and highlight threats still alive.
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
Description | The game must be completely playable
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
Fit Criterion | The game will respond to every players’ input.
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
Description | The game must have at least 10 minutes of gameplay
Rationale | The initial version of the game must be able to be played for a minimum of ten minutes.
Fit Criterion | The player will be able to explore the whole map, solve the puzzle and fight the boss.
Satisfaction: 3 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: *The Aluben Mission* High Concept Document



## Operational and Environmental Requirements
### Release Requirements

ID: 13-1 | Type: Non-Functional (Operational and Environmental)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game will be released to demonstrate the game to the stakeholders
Rationale | The goal of the game is to present a ten-minute demonstration to the professor and teaching assistant.
Fit Criterion | The game will feature a minimum of ten minutes of gameplay time.
Satisfaction: 5 Dissatisfaction: 5 | Priority: High 
Conflicts: N/A | Supporting Material: *The Aluben Mission* High Concept Document


### Expected Physical Environment

ID: 13-2 | Type: Non-functional (Operational and Environmental)
|-----|-----|
PUC: N/A | Originator: Zhenjiang Yang
Description: | The game should be able to run on Windows and Mac OS computer
Rationale | The game must be able to be ran and tested by others
Fit Criterion | Players should be able to run this game after installing the game.
Satisfaction: 5 Dissatisfaction: 5 | Priority High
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
Description | The game shall not deliver any offense to any religious or ethnic group
Rationale | Insulting any religious or ethnic group causes conflicts and limits the potential user base.
Fit Criterion | The game will not deliver any offense to any religious or ethnic group
Satisfaction: 2 Dissatisfaction: 5 | Priority: High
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
Description | The game shall adhere to all terms and conditions of the Creative Commons license.
Rationale | The product must follow Creative Commons terms.
Fit Criterion | The product will follow Creative Commons terms.
Satisfaction: 3 Dissatisfaction: 5 | Priority: Very High
Conflicts: N/A | Supporting Material: N/A

### Standards Requirements

ID: 17-4 | Type: Non-Functional (Legal)
|-----|-----|
PUC: N/A | Originator: Zuodong Xie
Description | The game shall adhere to standards set by the professor.
Rationale | The professor has expected standards of the developed game.
Fit Criterion | The game will follow standards set by the professor and the teaching assistant.
Satisfaction: 3 Dissatisfaction: 3 | Priority: High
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
* Low quality or loss of art stuff. All the team members are not good at art.
* Inappropriate audio for the game. It is possible that we cannot find appropriate audio because of copyright.



## Costs

Time - Project is planned to take 6 months to build. We need to finish a number of PUCs, amount of code, amount of drawing pictures and models, debug and test during the 6 months. April 2018 is the deadline of the game.
Money - Money is not necessary in this game. We are using a free game engine - Unity, free asset modelling tool - 3dsMax to build our game. We may need to buy audio and art stuff if it is necessary.



## User Documentation and Training

### User Documentation Requirements
The project will provide a document outlining the operating system, Unity Development Kit  Version and the default controls mapped on the controller. 

### Training Requirements
The game will not require training to use as the game will utilize the same devices as other games.

## Waiting Room
The game will only require ten minutes of meaningful gameplay for demonstration resulting in some of the components not being completed. 

Known components that might not be fully developed include:
* Power up pickups ()
* Matching quality of art assets ()
* Personalization of controller button layout ()
* Customizable individual player mission loadout ()
* Bonus Challenges ()
* Audio and video setting customization ()

Known components that might not be developed at all include:
* Adjustable difficulty scaling ()
* Interaction with non plot related objects ()
* Respawn the player upon death ()
* Game assets past Level X 
* Story assets past Level X 
* Story components not connected to main plot ie. side quests or secrets
* Saving and loading the game ()
* Different camera modes ()

## Ideas for Solutions
* Rooms can be created as tiles and reused.
* 3dsMax can be used to create the NPCs.
