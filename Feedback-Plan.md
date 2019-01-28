# Feedback Plan

### Other Document Modifications: None

# Response to Issues

Why: why was that feedback given?  
What: What is the real problem behind it (bug in function or issue with design choice)  
Priority: What is the Priority for fixing (Low, High, etc.)  
Strategy: How will it be addressed (Fix bug in code, redesign, etc.)  

| Issue # | Name | Why | What | Priority | Strategy|
|:-------:|------|-----|------|----------|---------|
| 7 | [Suggestion: Add Sound Controls](https://github.com/David-Hobson/project-nebula/issues/7) | Game's volume was too loud | User had no ability to decrease the volume for the game | Low | Options for user's to customize is part of the design yet to be implemented |
| 8 | [Suggestion: Better labelling for remapping controls](https://github.com/David-Hobson/project-nebula/issues/8) | User did not know what the controls did | Game has no instructions on how to play | Low | Some kind of instruction manual and/or screen that teaches the player |
| 9 | [Bug: No way to exit game?](https://github.com/David-Hobson/project-nebula/issues/9) | User was unable to quit | Game has no ability to close it in the middle of play | High | The ability to exit out of a level is an important part of the design that isn't implemented yet |
| 10 | [Bug: Can't give secondary mapping to movement controls](https://github.com/David-Hobson/project-nebula/issues/10) | User attempting to remap controls was inconsistent | Control remapping is bugged | Medium | Bug will be fixed |
| 11 | [Bug: Character movement bugged](https://github.com/David-Hobson/project-nebula/issues/11) | | | | |
| 12 | [Bug: Able to leave the map](https://github.com/David-Hobson/project-nebula/issues/12) | | | | |
| 13 | [Bug: Camera not focused on controlled character.](https://github.com/David-Hobson/project-nebula/issues/13) | | | | |
| 14 | [Suggestion: Controls not fully explained](https://github.com/David-Hobson/project-nebula/issues/14) | | | | |
| 15 | [Suggestion: Unable to shoot sideways](https://github.com/David-Hobson/project-nebula/issues/15) | | | | |
| 16 | [Bug: The enemy are only attacking the character I am controlling](https://github.com/David-Hobson/project-nebula/issues/16) |The Enemy only attacks Player 1 |It’s a bug in enemy script. The enemy only choose player 1 as their target. |high | Fix bug in code|
| 17 | [Suggestion: Text made clearer in game](https://github.com/David-Hobson/project-nebula/issues/17) | | | | |
| 18 | [Suggestion: Make game testable with one user](https://github.com/David-Hobson/project-nebula/issues/18) | | | | |
| 19 | [[Damian] SUGGESTION 1: Remap Analog Movement to Character Aiming](https://github.com/David-Hobson/project-nebula/issues/19) | | | | |
| 20 | [[Damian] ISSUE 2: Player can exploit Slimes to push them Out of Bounds](https://github.com/David-Hobson/project-nebula/issues/20) | | | | |
| 21 | [[Damian] ISSUE 3: Enemies cannot do Continuous Damage on Player.](https://github.com/David-Hobson/project-nebula/issues/21) |there is no continuous collision check between two objects |mistake of Default collision function between two objects in unity |medium | build another function to improve the collision check.|
| 22 | [[Damian] SUGGESTION 4: Add Indicator on UI for Amount of Collected Keys](https://github.com/David-Hobson/project-nebula/issues/22) | | | | |
| 23 | [[Damian] ISSUE 5: Despawn Keys from Map after being Collected](https://github.com/David-Hobson/project-nebula/issues/23) | | | | |
| 24 | [[Damian] SUGGESTION 6: Add Split-Screen when Players Move Far Apart](https://github.com/David-Hobson/project-nebula/issues/24) | | | | |
| 25 | [[Damian] ISSUE 7: Boss Room can be Exploited for a Quick Victory](https://github.com/David-Hobson/project-nebula/issues/25) |The Players can beat boss before the boss found them | Data problem in code. The boss does not attack the players if he is far from the players|High |Collect more data and reprogram the distance between the players and the boss |
| 26 | [[Damian] ISSUE 8: Boss will not Target nor Attack Player 2](https://github.com/David-Hobson/project-nebula/issues/26) |the Enemy does not attack player2 |It’s a bug in enemy script. The enemy only choose player 1 as their target. | High| Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)]Fix bug in code|
| 27 | [[Damian] SUGGESTION 9: Blue Highlight on "Start" Button is Confusing](https://github.com/David-Hobson/project-nebula/issues/27) | | | | |
| 28 | [[Damian] SUGGESTION 10: Increase Crystal's Travel Speed](https://github.com/David-Hobson/project-nebula/issues/28) | User feels the collectables should be faster than the player | Current design has pickups travel same speed as player | Low | Will increase the speed of collectable pickup |
| 29 | [ISSUE: Multiple menu options highlighted](https://github.com/David-Hobson/project-nebula/issues/29) | | | | |
| 30 | [ISSUE: Controls option is permanently highlighted](https://github.com/David-Hobson/project-nebula/issues/30) | | | | |
| 31 | [ISSUE: Cannot rotate gun to face left](https://github.com/David-Hobson/project-nebula/issues/31) | | | | |
| 32 | [ISSUE: Gun direction does not follow joystick direction](https://github.com/David-Hobson/project-nebula/issues/32) | | | | |
| 33 | [SUGGESTION: Feedback sound when players collect crystals](https://github.com/David-Hobson/project-nebula/issues/33) | Collecting Nebulite does nothing | Game gives no feedback for collectables | High | Current design has plans for sound and on screen display for Nebulite |
| 34 | [SUGGESTION: Add explanation of what the crystals are for](https://github.com/David-Hobson/project-nebula/issues/34) | Collecting Nebulite has no purpose | Nebulite usage has not been implemented | High | Shop and uses for Nebulite are planned and high priority |
| 35 | [SUGGESTION: Add counter for amount of crystals players have](https://github.com/David-Hobson/project-nebula/issues/35) | User doesn't know how much Nebulite they have | Game doesn't display their nebulite | High | Current design has plans for Nebulite to be shown in level and in shop |
| 36 | [SUGGESTION: Make switches initially red, which turn green after players activate it](https://github.com/David-Hobson/project-nebula/issues/36) | | | | |
| 37 | [SUGGESTION: Keep gun direction to last set direction](https://github.com/David-Hobson/project-nebula/issues/37) | | | | |
| 38 | [ISSUE: Instruction text overlap each other](https://github.com/David-Hobson/project-nebula/issues/38) | | | | |
| 39 | [ISSUE 1: top sprite overlaps bottom sprite incorrectly](https://github.com/David-Hobson/project-nebula/issues/39) | | | | |
| 40 | [ISSUE 2: can walk on right pit](https://github.com/David-Hobson/project-nebula/issues/40) | | | | |
| 41 | [ISSUE 3: bulb hitbox too tall](https://github.com/David-Hobson/project-nebula/issues/41) | | | | |
| 42 | [ISSUE 4: Dead player respawns when entering boss room](https://github.com/David-Hobson/project-nebula/issues/42) | | | | |
| 43 | [ISSUE 5: Shots clipping/not clipping walls - inconsistent](https://github.com/David-Hobson/project-nebula/issues/43) | | | | |
| 44 | [ISSUE 6: Player can clip bullets through boss room walls](https://github.com/David-Hobson/project-nebula/issues/44) | | | | |
| 45 | [ISSUE 7: boss HP bar covers centre screen](https://github.com/David-Hobson/project-nebula/issues/45) | | | | |
| 46 | [ISSUE 8: Boss breaks when player 1 dies](https://github.com/David-Hobson/project-nebula/issues/46) |The Boss become unresponsive when player 1 dies | It’s a bug in boss script. The boss only choose player 1 as their target.|High|Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16) Fix bug in code |
| 47 | [SUGGESTION 9: Floors and walls are difficult to differentiate](https://github.com/David-Hobson/project-nebula/issues/47) | | | | |
| 48 | [SUGGESTION 10: A/V Feedback on switches](https://github.com/David-Hobson/project-nebula/issues/48) | | | | |
| 49 | [Issue: Game will start even if no controllers are connected/only 1 player.](https://github.com/David-Hobson/project-nebula/issues/49) | | | | |
| 50 | [Issue: No pause menu or way to exit the game.](https://github.com/David-Hobson/project-nebula/issues/50) | User couldn't find the pause key or exit the game | Game currently hasn't implemented the ability to pause and exit the game | High | As said with [Issue #9](https://github.com/David-Hobson/project-nebula/issues/9) the ability to exit is planned |
| 51 | [Suggestion: Add color/icon representative of each player to their HP bar / player info.](https://github.com/David-Hobson/project-nebula/issues/51) | | | | |
| 52 | [Issue: No way to mute or disable game audio.](https://github.com/David-Hobson/project-nebula/issues/52) | | | | |
| 53 | [Issue: Main menu options are highlighted after selection and don't return to un-selected state.](https://github.com/David-Hobson/project-nebula/issues/53) | | | | |
| 54 | [Suggestion: Add animation or -X HP counter above head for when player gets attacked so they know they got hit.](https://github.com/David-Hobson/project-nebula/issues/54) | | | | |
| 55 | [Suggestion: Add a knockback animation for when an enemy hits the player instead of just pushing them.](https://github.com/David-Hobson/project-nebula/issues/55) | | | | |
| 56 | [Suggestion: Add a way to heal.](https://github.com/David-Hobson/project-nebula/issues/56) | User was unable to recover health | The ability to heal has not been implemented | Medium | Having some method of healing is planned to be added |
| 57 | [Suggestion: Don't spawn boss until player's enter the room and seal the dungeon wall behind them.](https://github.com/David-Hobson/project-nebula/issues/57) |the player can kill the boss from the hallway before entering the room |Different Design choice |Medium |It’s a good suggestion. We will change our design |
| 58 | [Issue: Boss clips through wall and is un-killable.](https://github.com/David-Hobson/project-nebula/issues/58) |The boss stops moving |It’s a Bug in function |High |Fix bug in code |
| 59 | [<Issues> The gun can’t stay with the body's direction consistently.](https://github.com/David-Hobson/project-nebula/issues/59) | | | | |
| 60 | [<Issues> The map constraints bug on right side of level 1 map.](https://github.com/David-Hobson/project-nebula/issues/60) | | | | |
| 61 | [<Suggestion>The game can provide more objectives tips for the players.](https://github.com/David-Hobson/project-nebula/issues/61) | | | | |
| 62 | [<Suggestion>Level 1 should include more enemy AI.](https://github.com/David-Hobson/project-nebula/issues/62) |The enemy only walks toward the players right now | there are a lot of works for AI, we need more time to build good enemy AI| high| build more enemy AI function in code|
| 63 | [<Suggestion>The game should include more interactive keys.](https://github.com/David-Hobson/project-nebula/issues/63) | | | | |
| 64 | [<Issues>The minion enemy can’t constant deal damage to the players.](https://github.com/David-Hobson/project-nebula/issues/64) |there is no continuous collision check between two objects |mistake of Default collision function between two objects in unity | medium| Same as [Issue #21](https://github.com/David-Hobson/project-nebula/issues/21)] build another function to improve the collision check.|
| 65 | [<Suggestion>The game should include a mouse clicked pause menu.](https://github.com/David-Hobson/project-nebula/issues/65) | User couldn't figure out how to pause | Game currently doesn't provide any instruction on controls | Low | Providing instructions on controls and how to play is planned but not a priority |
| 66 | [<Suggestion>The game should allow controls by keyboard.](https://github.com/David-Hobson/project-nebula/issues/66) | User wants to play using a keyboard | Game's controls are buggy and not fully implemented on conroller | None | Keyboard use is not going to be implemented as it is meant to be played with a controller. Developing additional control layout for a platform we aren't designing for is not happening. The game's controls are rough right now and will be improved so it feels better on controller. |
| 67 | [<Suggestion>The game should change the font and size of the tips.](https://github.com/David-Hobson/project-nebula/issues/67) | | | | |
| 68 | [<Suggestion>The game should add animation of player holding gun in different direction.](https://github.com/David-Hobson/project-nebula/issues/68) | | | | |
| 69 | [Issue: Right analog stick mismapped on Xbox controller](https://github.com/David-Hobson/project-nebula/issues/69) | | | | |
| 70 | [Suggestion: Pause game when unfocused](https://github.com/David-Hobson/project-nebula/issues/70) | Game did not pause when player tabbed out | Game does not pause when out of focus | Low | No current plan for feature is part of the design but it will be considered |
| 71 | [Issue: After Player 1 dies, projectile firing monsters miss their shots](https://github.com/David-Hobson/project-nebula/issues/71) |Monsters miss their shots after player 1 dies |It’s a bug in enemy script. The enemy only choose player 1 as their target. |High | Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 72 | [Suggestion: Implement a checkpoint/respawn system](https://github.com/David-Hobson/project-nebula/issues/72) | | | | |
| 73 | [Issue: Second Xbox controller not detected](https://github.com/David-Hobson/project-nebula/issues/73) | User's second controller didn't work | User's computer didn't register second controller | None | Issue is not caused by the game |
| 74 | [Issue: Monsters not damaging Player 2 when targeting Player 1](https://github.com/David-Hobson/project-nebula/issues/74) |Monsters do not damage player2 |It’s a bug in enemy script. The enemy only choose player 1 as their target. | High| Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 75 | [Issue: Monsters and Crystals not targeting Red player](https://github.com/David-Hobson/project-nebula/issues/75) |Monsters and crystals do not target player2 |It’s a bug in function. The enemy and dropped item only choose player 1 as their target. | High|Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code |
| 76 | [Bug 1: the mac build is broken](https://github.com/David-Hobson/project-nebula/issues/76) | | | | |
| 77 | [Suggestion: Hide mouse cursor during gameplay](https://github.com/David-Hobson/project-nebula/issues/77) | User had to move mouse cursor out of the screen | Mouse cursor blocks screen even though mouse isn't used | Low | Idea will be considered and implemented if able |
| 78 | [Suggestion 1: move with direction keys in main menu panel](https://github.com/David-Hobson/project-nebula/issues/78) | | | | |
| 79 | [Issue: Player can walk on top of tube things in left area](https://github.com/David-Hobson/project-nebula/issues/79) | | | | |
| 80 | [Issue: Boss bullets are stuck midair after Blue Player dies](https://github.com/David-Hobson/project-nebula/issues/80) |Boss bullets stop moving |It’s a bug in enemy script. The enemy and enemy’s bullets only choose player 1 as their target. | High| Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 81 | [Bug 2: sometimes 2P gets pushed if he is at the edge of the camera](https://github.com/David-Hobson/project-nebula/issues/81) | | | | |
| 82 | [[Bug] enemy does not attack player 2](https://github.com/David-Hobson/project-nebula/issues/82) |The enemy does not attack player 2 |It’s a bug in enemy script. The enemy only choose player 1 as their target. |High | Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 83 | [[Suggestion] Add health bar on the player and enemies](https://github.com/David-Hobson/project-nebula/issues/83) |current health bar is not clear |We have health bar for the players right now. But it is not easy to see it. |High |Improve the health bar to make it more clear  |
| 84 | [[Bug] When player 1 died, the enemies are still attacking player 1](https://github.com/David-Hobson/project-nebula/issues/84) | the Enemy only attacks Player 1’s character|It’s a bug in enemy script. The enemy only choose player 1 as their target. |High |Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code |
| 85 | [[Suggestion] players can revive each other](https://github.com/David-Hobson/project-nebula/issues/85) | | | | |
| 86 | [[Suggestion] Add a arrow on top of the character to show which player is controlling it](https://github.com/David-Hobson/project-nebula/issues/86) | | | | |
| 87 | [[Bug] enemy can push me out of screen when controlling just 1 character](https://github.com/David-Hobson/project-nebula/issues/87) | Enemy can push the character out of screen|It’s a bug about hit box between boss and the player’s character |High |Fix hitbox  |
| 88 | [[Suggestion] add a mini map](https://github.com/David-Hobson/project-nebula/issues/88) | | | | |
| 89 | [[Suggestion] Add anti-stuck feature](https://github.com/David-Hobson/project-nebula/issues/89) | User got stuck | Game has many bugs allowed users to get stuck and no method of correcting it | High | Idea may be considered but unlikely to be implemented. Focus will be instead to make it so such a feature is not needed in the first place. Prventing stuck conditions is a high priority though |
| 90 | [Issue: Player shooting sound effect "crackling"](https://github.com/David-Hobson/project-nebula/issues/90) | | | | |
| 91 | [SUGGESTION 1: Make the game playable with keyboard and mouse](https://github.com/David-Hobson/project-nebula/issues/91) | User wants to play using a keyboard | Game's controls are buggy and not fully implemented on conroller | None | Same as [Issue #66](https://github.com/David-Hobson/project-nebula/issues/66)] no plans for keyboard exists |
| 92 | [ISSUE: Aiming is inconsistent (right aims upwards, etc.)](https://github.com/David-Hobson/project-nebula/issues/92) | | | | |
| 93 | [ISSUE: Cannot aim left](https://github.com/David-Hobson/project-nebula/issues/93) | | | | |
| 94 | [ISSUE 2: Can push players by moving camera](https://github.com/David-Hobson/project-nebula/issues/94) | | | | |
| 95 | [SUGGESTION 3: Rebindable Keys](https://github.com/David-Hobson/project-nebula/issues/95) | Controls felt awkward | Current controls are buggy and inconsistent | High | Fixing up the controls is very important to us. Customization options are also planned |
| 96 | [SUGGESTION: Support different controllers](https://github.com/David-Hobson/project-nebula/issues/96) | | | | |
| 97 | [SUGGESTION 4: Limit shooting speed](https://github.com/David-Hobson/project-nebula/issues/97) | | | | |
| 98 | [SUGGESTION: Prevent shooting through walls](https://github.com/David-Hobson/project-nebula/issues/98) | | | | |
| 99 | [SUGGESTION: Add feedback (sound or haptic) when getting hurt/hit](https://github.com/David-Hobson/project-nebula/issues/99) | | | | |
| 100 | [SUGGESTION 5: Some sort of screen when you win](https://github.com/David-Hobson/project-nebula/issues/100) | User is immediately taken to main menu after beating the level | Game hasn't implemented end of level screen and more | High | Level select map and score screen have no yet been implemented but are planned |
| 101 | [SUGGESTION 6: Make walls clearer](https://github.com/David-Hobson/project-nebula/issues/101) | | | | |
| 102 | [SUGGESTION: Short invulnerability period after getting hit](https://github.com/David-Hobson/project-nebula/issues/102) | | | | |
| 103 | [SUGGESTION 7: Some sort of way to tell how much damage an enemy can do.](https://github.com/David-Hobson/project-nebula/issues/103) |No way to know damages from enemy | The players cannot predict damage from enemy|Low |We will not tell the player how much damage an enemy can do. But we will put the damage information in the design of enemy. For example, more powerful enemy may have bigger size. |
| 104 | [ISSUE 8: Floating eyeball continually missing](https://github.com/David-Hobson/project-nebula/issues/104) |The enemy’s bullets continually missing |It’s a problem about hitbox of bullets. The hitbox of bullets is bigger than its sprites. So, it seems the bullets disappear. Actually, the bullets already collide with characters. |High |Fix hitbox of bullets. |
| 105 | [SUGGESTION: Visual indication for switches that are on](https://github.com/David-Hobson/project-nebula/issues/105) | | | | |
| 106 | [ISSUE: The eyeball has an inconsistent hitbox](https://github.com/David-Hobson/project-nebula/issues/106) | Touching enemy’s feet does not damage the players|Problem about enemy’s hitbox. We add box collider to the enemy, but the enemy is not a rectangular.  |High | We will add different collider to the enemy. |
| 107 | [ISSUE: Text overlaps](https://github.com/David-Hobson/project-nebula/issues/107) | | | | |
| 108 | [ISSUE 9: Shooting wrong way (and standing in wall)](https://github.com/David-Hobson/project-nebula/issues/108) | | | | |
| 109 | [ISSUE 10: Eyeball lasers just stop](https://github.com/David-Hobson/project-nebula/issues/109) | The enemy’s bullets stop moving after traveling a short distance|This is our original design. The enemy shoots their bullets to the player’s current location. If the player is near to the enemy, the bullets will also travel a short distance. |Low |Traveling a short distance is weird for bullets. We will redesign the bullets.  |
| 110 | [Issue 1 (Confusion): Instructions to aim behind the player's original direction is unclear.](https://github.com/David-Hobson/project-nebula/issues/110) | | | | |
| 111 | [ISSUE: Boss can be chased off the map](https://github.com/David-Hobson/project-nebula/issues/111) | Boss can be cased off the map| Incorrect collision check between boss and wall| High| Fix collision check|
| 112 | [Issue 2 (Bug): Invisible Crystal pickup?](https://github.com/David-Hobson/project-nebula/issues/112) | Pickup effect bugged out | Nebulite pickup is not fully implemented, temporary implementation is buggy | Medium | The pickup effect will be changing so this will get fixed as part of that |
| 113 | [Issue 3(Bug): Inconsistent pickup feed back](https://github.com/David-Hobson/project-nebula/issues/113) | Pickup effect is buggy | Nebulite pickup is not fully implemented, temporary implementation is buggy | Medium | The pickup effect will be changing so this will get fixed as part of that |
| 114 | [Issue 4(Bug): Pickup Gravity does not work consistently when both players are alive.](https://github.com/David-Hobson/project-nebula/issues/114) | Pickup effect only targets player 1 | Nebulite pickup is not fully implemented, temporary implementation is buggy | Medium | The pickup effect will be changing so this will get fixed as part of that |
| 115 | [Issue 5(Suggestion): Boss AI/Attack Pattern Only Targeting player one.](https://github.com/David-Hobson/project-nebula/issues/115) |the Enemy only attacks Player 1’s character |It’s a bug in enemy script. The enemy only choose player 1 as their target. | High| Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 116 | [Issue 6(Bug/Suggestion): Shooting Dead Angles](https://github.com/David-Hobson/project-nebula/issues/116) |There are some areas that cant be shot at. |It’s a bug in function. The player should be able to shoot bullets everywhere. In our testing, ps4 controller works fine, but other controllers can only shoot to certain areas. | High|Fix bug in code and make sure most of the controllers work well. |
| 117 | [Issue 7(Bug): Damage at least from close ranged mobs are only applied on character movement or re-entry of collision.](https://github.com/David-Hobson/project-nebula/issues/117) |there is no continuous collision check between two objects | mistake of Default collision function between two objects in unity|medium |Same as [Issue #21](https://github.com/David-Hobson/project-nebula/issues/21)] build another function to improve the collision check. |
| 118 | [ISSUE: Standalone Build Does Not Run On Mac](https://github.com/David-Hobson/project-nebula/issues/118) | | | | |
| 119 | [Issue 8(Suggestion): Enlarge in-game text from the in-game objects to make for easier readability.](https://github.com/David-Hobson/project-nebula/issues/119) | | | | |
| 120 | [Issue 9 (Bug): Boss room music can be stopped by exiting boss room.](https://github.com/David-Hobson/project-nebula/issues/120) | Boss music immediately switches when entering or leaving boss room | Music trigger not properly implemented | Low | The way music is triggered will be changed so it flows better |
| 121 | [Issue 10(Bug): No collision with Boss](https://github.com/David-Hobson/project-nebula/issues/121) |No collider for boss | It’s a bug in code. We did not add collider for the boss. | high|Fix bug in code |
| 122 | [Suggestion: Different opponents should deal different damage](https://github.com/David-Hobson/project-nebula/issues/122) | Different opponents should deal different damage|This is our original design, but we have not implemented it yet. | Low|Implement it as soon as possible. |
| 123 | [Bug Report: When player one dies from boss, boss freezes and player 2 can only deal one damage per hit. The boss' health goes negative and doesn't unfreeze/die](https://github.com/David-Hobson/project-nebula/issues/123) |the Enemy does not attack player2 after player 1 dies. | It’s a bug in enemy script. The enemy only choose player 1 as their target.|High |Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code |
| 124 | [Suggestion: Main menu on Xbox controller select is B button, should be A](https://github.com/David-Hobson/project-nebula/issues/124) | | | | |
| 125 | [Suggestion: No audio feedback of opponent projectile or when an opponent gets hit/dies](https://github.com/David-Hobson/project-nebula/issues/125) |no audio feedback  |This is our original design, but we have not implemented it yet. | Low|Implement it as soon as possible. |
| 126 | [Bug Report: No collision detection on space window/liquid tank on the right side of map](https://github.com/David-Hobson/project-nebula/issues/126) | | | | |
| 127 | [Suggestion: Space windows can be misleading as it looks to similar to the out of bounds space. Hard to tell I'm supposed to walk through them](https://github.com/David-Hobson/project-nebula/issues/127) | | | | |
| 128 | [Bug Report: Player 2 left the map at the brick wall when going for the most bottom left switch when you first encounter enemies. Happened on multiple occurrences.](https://github.com/David-Hobson/project-nebula/issues/128) | | | | |
| 129 | [ISSUE: Player got clipped through wall by enemy and was able to roam around map outside borders](https://github.com/David-Hobson/project-nebula/issues/129) | | | | |
| 130 | [Bug Report: Player was able to kill two dragon monsters at the same time when they were beside each other](https://github.com/David-Hobson/project-nebula/issues/130) |One bullet can collide with multiple targets | In our original design, one bullet is not just dealing single damage. If the bullet collides with several monsters, the bullets will deal multiple damage. |Low |We may not change out design |
| 131 | [SUGGESTION: Liquid vat like asset looks like it should be on one tile but blocks two tiles](https://github.com/David-Hobson/project-nebula/issues/131) | | | | |
| 132 | [ISSUE: Character looks one way but is firing the other](https://github.com/David-Hobson/project-nebula/issues/132) | | | | |
| 133 | [Bug Report: Players are able to shoot through walls/barriers while the opponents projectiles can not travel through the barriers at the bottom of the map.](https://github.com/David-Hobson/project-nebula/issues/133) | | | | |
| 134 | [ISSUE: Some of the liquid vats in the western rooms have no hitbox](https://github.com/David-Hobson/project-nebula/issues/134) | The collision for one of the sprites isn't there | Collision for the tile not set properly | Medium | Hitbox will be added or different tile will be used |
| 135 | [Suggestion: Barriers at bottom of the map that block the switches in a certain direction do no look like barriers.](https://github.com/David-Hobson/project-nebula/issues/135) | | | | |
| 136 | [ISSUE: Boss only targets player 1 and player 2 takes no damage when walking through boss while its tracking player 1](https://github.com/David-Hobson/project-nebula/issues/136) |the Enemy only attacks Player 1’s character | It’s a bug in enemy script. The enemy only choose player 1 as their target.|High | Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code|
| 137 | [SUGGESTION: Buttons shouldnt say yes the second time you walk over them so you know you already triggered it](https://github.com/David-Hobson/project-nebula/issues/137) | | | | |
| 138 | [SUGGESTION: Red based liquid vats?](https://github.com/David-Hobson/project-nebula/issues/138) | | | | |
| 139 | [SUGGESTION: "each switch has its own rhythm" whaaaaaaaaa?](https://github.com/David-Hobson/project-nebula/issues/139) | | | | |
| 140 | [ISSUE: Characters walk in place when controller stick is lightly released and then not touched](https://github.com/David-Hobson/project-nebula/issues/140) | | | | |
| 141 | [Bug Report: Boss turned red prematurely when player 1 died](https://github.com/David-Hobson/project-nebula/issues/141) |the boss turned red  |It’s a bug in enemy script. The enemy only choose player 1 as their target. | High|Same as [Issue #16](https://github.com/David-Hobson/project-nebula/issues/16)] Fix bug in code |
| 142 | [Suggestion: Allow only mouse OR controller on start screen](https://github.com/David-Hobson/project-nebula/issues/142) | Multiple menu items highlighted at the same time | The mouse is enabled to highlight menu items | Low | Menus will be changed so the mouse can't interact with the menu |
| 143 | [Bug: Start screen Gamepad controls unresponsive if you game goes out of focus.](https://github.com/David-Hobson/project-nebula/issues/143) | | | | |
| 144 | [Bug: Title screen: After selecting controls, and going back out, controls stay highlighted](https://github.com/David-Hobson/project-nebula/issues/144) | | | | |
| 145 | [Bug: cannot aim left](https://github.com/David-Hobson/project-nebula/issues/145) | | | | |
| 146 | [Bug: Direction of gun always defaults back to facing right](https://github.com/David-Hobson/project-nebula/issues/146) | | | | |
| 147 | [Suggestion: Gun default orientation should by aligned with character direction](https://github.com/David-Hobson/project-nebula/issues/147) | | | | |
| 148 | [Bug: Aiming up and down seems to only work depending on what previous direction it was aimed towards is](https://github.com/David-Hobson/project-nebula/issues/148) | | | | |
| 149 | [Suggestion: Add support for d-pad for controller for movement](https://github.com/David-Hobson/project-nebula/issues/149) | | | | |
| 150 | [Suggestion: remap X to circle, and vice versa. (A and B on xbox).](https://github.com/David-Hobson/project-nebula/issues/150) | | | | |
| 151 | [Suggestion: Position popup text from environment readable objects not easily readable.](https://github.com/David-Hobson/project-nebula/issues/151) | | | | |
| 152 | [Bug: enemies can "push" you through a wall](https://github.com/David-Hobson/project-nebula/issues/152) | | | | |
| 153 | [Bugs: obstacles have bigger rigid body then visuals](https://github.com/David-Hobson/project-nebula/issues/153) | | | | |
| 154 | [Suggestions: Colors look very "dry"](https://github.com/David-Hobson/project-nebula/issues/154) | | | | |
| 155 | [Suggestion 1: Bind mouse to game window.](https://github.com/David-Hobson/project-nebula/issues/155) | User lost focus with game window | User's controller affects the mouse causing it to leave the game window | None | Game is not being developed with mouse and keyboard in mind. This only affects users where their controllers affect the mouse and have multiple displays. |
| 156 | [Suggestions: Players can freely push and move other players](https://github.com/David-Hobson/project-nebula/issues/156) | | | | |
| 157 | [Issue 2: Aliasing on wall tiles](https://github.com/David-Hobson/project-nebula/issues/157) | | | | |
| 158 | [Suggestion 3: Give users way to rebind buttons](https://github.com/David-Hobson/project-nebula/issues/158) | User wants to rebind shoot button | Rebindability is currently limited | Low | Ability to customize settings is planned, will add this to design |
| 159 | [Issue 4: Some floor tiles are missing but player can still walk over them](https://github.com/David-Hobson/project-nebula/issues/159) | | | | |
| 160 | [Suggestion 5: Fade ending of looped music.](https://github.com/David-Hobson/project-nebula/issues/160) | Music breaks user immersion | Music implementation is basic and not great | Medium | Different ways of using the music to make it less jarring will be explored |
| 161 | [Suggestion 6: Give the player a "Switches Remaining Count" when attempting to use the door.](https://github.com/David-Hobson/project-nebula/issues/161) | | | | |
| 162 | [Issue 7: Enemies can shoot through walls](https://github.com/David-Hobson/project-nebula/issues/162) |Enemies can shoot through walls | Collision problem between the bullets and the walls|High |Fix collider in code |
| 163 | [Suggestion 8: Add more coop puzzles](https://github.com/David-Hobson/project-nebula/issues/163) | | | | |
| 164 | [Issue 8: Boss freezes and stops moving when player is slightly out of range](https://github.com/David-Hobson/project-nebula/issues/164) |Boss freeze and stops moving when player is slightly out of range |Data problem in code. The boss does not attack the players if he is far from the players |High |Same as [Issue #25](https://github.com/David-Hobson/project-nebula/issues/25)]  Collect more data and reprogram the distance between the players and the boss|
| 165 | [Suggestion 9: Add feedback when player hp is restored.](https://github.com/David-Hobson/project-nebula/issues/165) | | | | |
| 166 | [Issue #10: Boss room music does not loop when finished.](https://github.com/David-Hobson/project-nebula/issues/166) | Music in the boss room ends leaving user in silence | Boss room music poorly implemented | Medium | Music implementation will be changing and this will be fixed as part of that |

# Issue Analysis
Summarize the issues in a paragraph then group them in table to show. 

Category: A name to classify the issues (key rebind, Mouse & Keyboard, etc.)  
Issue #: The issue numbers grouped together  
Analysis: Why they are grouped, What is being done, etc.  

| Category | Issue # | Analysis |
|----------|---------|----------|
|The Enemy only targets Player 1| 16,26,46,71,<br>74,75,80,82,<br>84,115,123,<br>136,141|These issues are all about the enemy only targets player 1. In enemy and boss script, the boss and enemy only target player 1 as their target. So, the enemy will not attack player 2. If the player 1 dies, the boss has no target to attack. In this case, the boss will freeze. It is a bug in code. We will fix this soon. In our design, all the enemy will randomly choose a player as a target except there are some puzzles that the enemy may choose special character as target.|
| Nebuite | 28,33,34,35,<br>112,113,114 | These issues are about the limited implementation of Nebulite right now. The GUI element to track pickup didnt make it into the version and the current pickup system is buggy and incomplete. We will be changing the pickup system to make it more accurate, consistent and slightly faster. We will also be adding functionality to it so players have a reason to collect it. |
| Controls (Mouse and keyboard requests) | 65,66,91,<br>142,155 | The ability to play the game with mouse and keyboard will not be implemented. The game is intended to be played with a controller and if people want an alternate method then that means we haven't got the controls right and need to revise them. Improving the controls and fixing the bugs with the controller input is a priority, adding keyboard and mouse support is not. |
| User customization | 7,8,10,95,158 | The ability for users to change the controls and other aspects of the game has been frequently requested. We do plan to improve upon the options users have including sound and better control customization. We are also going to improve the control scheme so players won't need to change the controls since it will be more intuitive. |
| Music | 120,160,166 | Current music implementation is rough and full of issues. A better system for playing music that is less buggy and doesnt break immersion will be added.
|Continuous collision |21,64,117|These issues are about continuous collision. In unity, the collision function will be called only once if two objects are kept being together after first collision. In this case, the players will not be damaged multiple times after the first collision if the players do not move. We will add a function to empower all the enemies to avoid this problem. The players will be pushed back for a certain distance if they collide with the enemies. |
|The boss freeze when player is slightly out of range|25,164|These issues are about the distance between the player and the enemy. In our current design, if the players are far from the enemies, they will not be targeted by the enemies. This is a puzzle game. We want our players to spend most of the time to solve puzzles instead of beat enemies. That is the reason we design this mechanism. We may keep this design except the boss level. We will make the boss to fight the players all the time until the boss is dead.|
|Collider|104,106,111,<br>121,162|these issues are all about weird collision about bullets and enemies. The reason is most of the sprites are not single pattern. In this case, it is hard to apply one single collider into these sprites. We will add more types of colliders into one sprite. The composite of different colliders is better for these sprites.|
# Revised Project Schedule
### Strategy
Write what our strategy moving forward is then come up with a schedule with deadlines and what we need for each deadline.  

Task: Fancy title  
Date: Date for completion. The deadline for the task.  
Components: Things complete as part of the task. (Levels, Mechanics, Feature, Document, etc.)  

| Task | Date | Components |
|------|------|------------|
