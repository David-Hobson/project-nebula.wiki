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
8 | CalculateMovement | Player1Controller <br> Player2Controller |
9 | CalculateBulletMovement <br> Fire | P1BulletShot <br> P2BulletShot |
10 | OnTriggerEnter2D | Enemy <br> EnemyProjectile |
11 | Fire <br> EnemyShooting | P1BulletShot & P2BulletShot <br> Enemy |
12 | Display <br> ShowInUI | Inventory |
13 | Damage | Player1Controller & Player2Controller |
14 | Respawn | Player1Controller & Player2Controller |
15 | TakeDamagedAnimation <br> DropItem | Enemy |
16 | DropItem <br> AddItem <br> PickupItem | Enemy <br> Inventory <br> Item |
17 | Upgrade <br> UpgradeWeapon <br> PurchaseWeapon | Player1Controller & Player2Controller <br> Weapon <br> Shop |
18 | PurchaseWeapon <br> UpgradeWeapon| Shop <br> Weapon |
19 | ExitMenu | UI
20 | AccessSettings| UI
21 | DisplaySettings| UI
22 | StartDialogue <br> EndDialogue | DialogueManager |
23 | GetScene | LevelChange
24 | AddNebulite | Nebulite |
25 | AddNebulite <br> UpdateNebulite <br> RemoveNebulite <br> ResetNebulite <br> LevelComplete| Nebulite <br> Nebulite <br> Nebulite <br> Nebulite <br> Level|
26 | Pause | Player1Controller & Player2Controller |
27 | Pause <br> PlayerPause | Player1Controller & Player2Controller <br> UI |
28 | GetScene <br> Update | LevelChange <br> HomeWorldManager |
29 | PlayerPause | UI |
30 | ExitLevel | UI |
31 | CompletePuzzle | Grab |
32 | Dodge | Player1Controller & Player2Controller |
33 | Damage <br> Heal <br> GetHealth <br> GetMaxHealth <br> DisplayerPlayerHealth | Player1Controller & Player2Controller <br> HUDController |
34 | SaveGame | SaveLoad |
35 | SaveGame | SaveLoad |
36 | LoadGame | SaveLoad |
37 | LoadGame | SaveLoad |
38 | Update <br> GetScene | HomeWorldManager <br> LevelChanger |
39 | Update | HomeWorldManager |
40 | PlayerStatus | GameController |
41 | PlayerStatus | GameController |
42 | Pause <br> isPaused | Player1Controller & Player2Controller <br> GameController |
43 | Pause <br> isPaused | Player1Controller & Player2Controller <br> GameController |
44 | PurchaseItem & PurchaseWeapon | Shop |
45 | WeaponDirection | PlayerController |
46 | DirectionAnimation <br> MovementAnimation  | PlayerController |
47 | GetArmour <br> GetMaxArmour <br> Upgrade <br> DamageArmour <br> HealArmour | PlayerController |
48 | CalculateMovement <br> MovementAnimation | Player1Controller & Player2Controller |
49 | EquipWeapon | PlayerController <br> Weapon
50 | CalculateMovement | PlayerController |
51 | CompletePuzzle | Grab |
52 | CompletePuzzle | Grab |
53 | CompletePuzzle | Grab |
54 | minimap |  |