# Implementation Outline

## code for functions and scripts can be found on the "developing-david-2" branch

Requirement | Function | Location
|-----------|----------|---------|
1 | StartGame | UI |
2 | StartGame | UI |
3 | ReturnToTitle <br> ExitLevel | UI |
4 | ExitGame | UI |
5 | ReturnToTitle | UI |
6 | Quit | QuitOnClick |
7 | Quit | QuitOnClick |
8 | CalculateMovement | PlayerController |
9 | CalculateBulletMovement <br> Fire | P1BulletShot <br> P2BulletShot |
10 | OnTriggerEnter2D | Enemy <br> EnemyProjectile |
11 | Fire <br> EnemyShooting | P1BulletShot & P2BulletShot <br> Enemy |
12 | Display <br> ShowInUI | Inventory |
13 | Damage | PlayerController |
14 | Respawn | PlayerController |
15 | TakeDamagedAnimation <br> DropItem | Enemy |
16 | DropItem <br> AddItem <br> PickupItem | Enemy <br> Inventory <br> Item |
17 | Upgrade <br> UpgradeWeapon <br> PurchaseWeapon | PlayerController <br> Weapon <br> Shop |
18 | PurchaseWeapon <br> UpgradeWeapon| Shop <br> Weapon |
19 | ExitMenu | UI
20 | AccessSettings| UI
21 | DisplaySettings| UI
22 | StartDialogue <br> EndDialogue | DialogueManager |
23 | GetScene | LevelChange
24 | AddNebulite | Nebulite |
25 | AddNebulite <br> UpdateNebulite <br> RemoveNebulite <br> ResetNebulite <br> LevelComplete| Nebulite <br> Nebulite <br> Nebulite <br> Nebulite <br> Level|
26 | Pause | PlayerController |
27 | Pause <br> PlayerPause | PlayerController <br> UI |
28 | GetScene <br> Update | LevelChange <br> HomeWorldManager |
29 | PlayerPause | UI |
30 | ExitLevel | UI |
31 | CompletePuzzle | Grab |
32 | Dodge | PlayerController |
33 | Damage <br> Heal <br> GetHealth <br> GetMaxHealth <br> DisplayerPlayerHealth | PlayerController <br> HUDController |
34 | SaveGame | SaveLoad |
35 | SaveGame | SaveLoad |
36 | LoadGame | SaveLoad |
37 | LoadGame | SaveLoad |
38 | Update <br> GetScene | HomeWorldManager <br> LevelChanger |
39 | Update | HomeWorldManager |
40 | PlayerStatus | GameController |
41 | PlayerStatus | GameController |
42 | Pause <br> isPaused | PlayerController <br> GameController |
43 | Pause <br> isPaused | PlayerController <br> GameController |
44 | PurchaseItem & PurchaseWeapon | Shop |
45 | WeaponDirection | PlayerController |
46 | DirectionAnimation <br> MovementAnimation  | PlayerController |
47 | GetArmour <br> GetMaxArmour <br> Upgrade <br> DamageArmour <br> HealArmour | PlayerController |
48 | CalculateMovement <br> MovementAnimation | PlayerController  |
49 | EquipWeapon | PlayerController <br> Weapon
50 | CalculateMovement | PlayerController |
51 | CompletePuzzle | Grab |
52 | CompletePuzzle | Grab |
53 | CompletePuzzle | Grab |
54 | Minimap |  |

**Design Decisions:** <br>
The Aluben Mission was made with the idea that each level would have harder enemies as the player progressed and new abilities that the player would learn for each world's puzzle. This is what guided our final implementation. The enemies have been made very simple to add with a base "NewEnemy" script that is called in each enemies respective script with it's unique base values. This makes adding new enemies effortless and accessible as we design new levels. The "PlayerController" script has been the most intensive as it requires the base movement and firing abilities but also needs to have each new ability that is designed for the unique world puzzles. For this reason, we have designed scripts such as "Grab" and "BeamController" which handle the majority of the abilities functionality along with the respective puzzle logic. We then add in simpler functions like "GetIsHolding" and "ToggleEnergyLink" into the "PlayerController" script. This allows for modularity and less clutter code. Having this type of setup has allowed us to create a solid base that is easily scalable, which allows us to focus on being creative and coming up with innovative ideas instead of re-wiring code at every turn. 