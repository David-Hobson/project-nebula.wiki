# Requirements Document (Rev \#)

Prepared by: Team Nebula

David Hobson - 001412317 \#

Zuodong Xie  - 001414623 \#

Zhenjiang Yang  - 001431873 \#

Connor Simpson - 001328612 \#

Karnvir Bining - 001422852 \#

**Instructor**: Dr. Jacques Carette

**Course**: Software Engineering 4GP6

**Date**: DD-MM-YYYY

## The Purpose of the Project

### Background

- Why are you making this game?

### Goals

- What do you want to get out of this? What do you want your audience to get out of this? etc.


## Stakeholders

- Players, Dev Team, Instructor, Judges, etc.
- What is their stake in this?


## Mandated Constraints

- Constraints that are imposed on you by external forces (ex. Dr. Carette)

### Solution Constraints

- Game engine, etc.

### Implementation Environment of the Current System

- OS, input, etc. constraints

### Partner or Collaborative Applications

- Constraints imposed by third party Applications you are using

### Off-the-Shelf Software

- Third party Software Applications you must use

### Schedule Constraints

### Budget Constraints


## Naming Conventions and Terminology
- Abbreviations and specific (game/dev-related) terminology


## Relevant Facts and Assumptions
- Ex. Assumptions about game genre, controller support on OS, etc.

### Relevant Facts

### Assumptions


## The Scope of the Work

### Existing Inspirations
- Games that inspired this one.

### Context of the Work
- Motivating factors to keep in mind during development 
- What is expected of you, this game, etc.?


## The Scope of the Product

### Product Boundary
- Project boundaries identify what should be included in the project as well as what should not be included. 

### Product Use Case (PUC) Table
| PUC | PUC Name | Actor(s) | Input/Output |
|:---:|----------|----------|--------------|
| | | | |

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

#### Audio

| Asset Type | Number Required | Rationale |
|------------|----------------:|-----------|
| Background music | 7 | We have 6 levels with unique look and feel, plus our menu/pause screen, therefore we require at least 6 distinct pieces of background audio for the levels and one for the menu. |

#### Visual (Models, Sprites, Menu icons, etc.)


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
|------------|-----:|---------------------|
High Concept Document(Rev 0) | 23-Sep |First revision of the overall game concept
Sales Pitch Demo | 02-Oct |Demo general idea of the game
Develop basic prototypes | 11-Oct |Develop controllable characters and shooting physics
Game Requirements (Rev 0) | 16-Oct | First revision of the general system requirements
Design and develop first puzzle | 23-Oct | First puzzle of the game
Develop basic prototypes of NPC and enemy | 28-Oct | Add NPC and enemy
Design art and audio style of the game | 08-Nov | Design Art and Audio would be used in the game
Design the story | 15-Nov | Design the story
Prepare audio and art stuff needed in the game | 22-Nov | Finish all art and audio needed in the game
Add audio and art stuff into the game | 25-Nov | add audio and art into prototype
Design and develop Second puzzle | 30-Nov | second puzzle
Design and develop third puzzle | 06-Dec | third puzzle
Add dialogue to characters | 13-Dec | Add dialogue to characters to match story
Modify environment | 18-Dec | Modify environment to match story
Demo (Rev 0) | TBD | First Demonstration of the game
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
