# Implementation Outline

## code for functions and scripts can be found on the "develop" branch

Requirement | Function | Location
|-----------|----------|---------|
1 | StartGame | UI |
2 | StartGame | UI |
3 | ReturnToTitle <br> ExitLevel | UI |
4 | ExitGame | UI |
5 | ReturnToTitle | UI |
6 | ExitGame | UI |
7 | ExitGame | UI |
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
22 | StartDialogue <br> EndDialogue | NPC |
23 | UpdateNebulite |
24 | AddNebulite | Nebulite |
25 | AddNebulite <br> UpdateNebulite <br> RemoveNebulite <br> ResetNebulite <br> LevelComplete| Nebulite <br> Nebulite <br> Nebulite <br> Nebulite <br> Level|
26 | Pause | Player1Controller & Player2Controller |
27 | Pause <br> PlayerPause | Player1Controller & Player2Controller <br> UI |
28 | mapActive <br> unlockedLevel | WorldMap |
29 | PlayerPause | UI |
30 | ExitLevel | UI |
31 | PuzzleCompleted | Puzzle |
32 | Dodge | Player1Controller & Player2Controller |
33 | Damage <br> Heal <br> GetHealth <br> GetMaxHealth | Player1Controller & Player2Controller |
34 | SaveGame | SaveLoad |
35 | SaveGame | SaveLoad |
36 | LoadGame | SaveLoad |
37 | LoadGame | SaveLoad |
38 | mapActive <br> unlockedLevel | WorldMap |
39 | worldMapUpdate | WorldMap |
40 | PlayerStatus | GameController |
41 | PlayerStatus | GameController |
42 | ActionLog | GameController |
43 | Pause <br> isPaused | Player1Controller & Player2Controller <br> GameController |
44 | Pause <br> isPaused | Player1Controller & Player2Controller <br> GameController |
45 | CutscenePauseSelection <br> CutsceneUnpauseSelection <br> CutsceneSkipSelection <br> CutsceneResumeSelection | Cutscene |
46 | CutscenePauseSelection <br> CutsceneUnpauseSelection <br> CutsceneSkipSelection <br> CutsceneResumeSelection | Cutscene |
47 | PurchaseItem <br> PurchaseWeapon | Shop |
48 | CalculateMovement <br> MovementAnimation | Player1Controller & Player2Controller |
49 | DirectionAnimation <br> MovementAnimation | Player1Controller & Player2Controller
50 | GetArmour <br> GetMaxArmour <br> Upgrade <br> DamageArmour <br> HealArmour | Player1Controller & Player2Controller |
51 | GetSpeed <br> Upgrade | Player1Controller & Player2Controller |
52 | EquipWeapon | Player1Controller <br> Player2Controller <br> Weapon |
53 | CalculateCameraPosition | CameraControl |
54 | PuzzleStart <br> PuzzleInProgress <br> PuzzleInProgressState | Puzzle |
55 | PuzzleFailed | Puzzle |
56 | PuzzleRewards | Puzzle |