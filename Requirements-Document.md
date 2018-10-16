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
- Requirements relating to feel, style, and theme. Should include ID, related PUC,
Originator, Description, Rationale, Fit Criterion, and Priority.

### Appearance Requirements

### Style Requirements
- "Feel" / Theme related requirements

### Requisite Assets 
- List all required assets with rationale

#### Audio Requirements

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 7 | We have 6 levels with unique look and feel, plus our menu/pause screen, therefore we require at least 6 distinct pieces of background audio for the levels and one for the menu. |

#### Visual Requirements(Models, Sprites, Menu icons, etc.)
| ID: | Type: Non-Functional|
|-----|---------------------|
|PUC:1,9,18|Originator: Zuodong Xie|


## Usability and Humanity Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Ease of Use Requirements

### Personalization Requirements
- Ex. Changing video/audio settings, character customization, etc.

### Learning Requirements

### Understandability and Politeness Requirements

### Accessibility Requirements


## Performance Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Speed and Latency Requirements

### Precision or Accuracy Requirements

### Reliability and Availability Requirements

### Robustness or Fault Tolerance Requirements

### Capacity Requirements

### Scalability and Extensibility Requirements

### Longevity Requirements


## Operational and Environmental Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Release Requirements
Ex. Hardware, audio levels, lighting levels, etc.

### Expected Physical Environment


## Maintainability and Support Requirements

### Maintenance Requirements

### Supportability Requirements

### Adaptability Requirements


## Security Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Cultural Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

## Legal Requirements
- As with the other requirements, include ID, related PUC, Originator, 
Description, Rationale, Fit Criterion, and Priority.

### Compliance Requirements
- Do you need your product to comply with any licensing requirements or other
imposed requirements?

### Standards Requirements
- Do you need your product to comply with existing standards (or standards
constrained by an external party)?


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
