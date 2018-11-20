# Validation and Verification

## Tests can be found on the "testing" branch

### Note: Player tests Must be tested against both Player 1 and Player 2

Requirement | Test | Location
|----|----|----|
1 | CheckStartGame | UI Tests
2 | CheckInitialState | Game Controller Tests
3 | CheckExitLevel | UI Tests
4 | CheckExitGame | UI Tests
5 | CheckReturnToTitle | UI Tests
6 | CheckExitGame | UI Tests
7 | CheckExitGame | UI Tests
8 | CheckPlayerMovement <br> CheckPlayerSpeed | Character Tests
9 | CheckProjectileOrigin <br> CheckProjectileDirection <br> CheckProjectileSpeed <br> CheckProjectileLifetime <br> CheckProjectileType <br> CheckProjectileSprite | Projectile Tests
10 | CheckProjectileCollisionWithWall <br> CheckProjectileCollisionWithEnemy <br> CheckProjectileCollisionWithNPC | Projectile Tests
11 | CheckProjectileOrigin | Projectile Tests
12 | CheckItemDisplayedInInventoryUI <br> CheckInventoryDisplayed | Inventory Tests
13 | CheckPlayerAlive <br> CheckPlayerDead | Player Tests
14 | CheckPlayerRespawns | Player Tests
15 | CheckEnemyAlive <br> CheckEnemyDies | Enemy Tests
16 | CheckEnemyDies <br> CheckEnemyDropItem | Enemy Tests
17 | CheckWeaponUpgraded <br> CheckUpgradeApplied <br> CheckRemoveNebulite <br> CheckItemPurchaseSuccess <br> CheckItemPurchaseFailure <br> CheckPlayerUpgradeHealth <br> CheckPlayerUpgradeArmour <br> CheckPlayerUpgradeSpeed | Weapon Tests <br> Shop Tests <br> Shop Tests <br> Shop Tests <br> Shop Tests <br> Player Tests <br> Player Tests <br> Player Tests
18 | CheckWeaponCollected <br> CheckWeaponUpgraded <br> CheckWeaponAddedToInventory <br> CheckRemoveNebulite <br> CheckItemPurchaseSuccess <br> CheckItemPurchaseFailure| Weapon Tests <br> Weapon Tests <br> Shop Tests <br> Shop Tests <br> Shop Tests <br> Shop Tests
19 | CheckExitMenu | UI Tests
20 | CheckSettingsChanged | Game Controller Tests
21 | CheckSettingsChange | Game Controller Tests
22 | CheckInteractionWithPlayer <br> CheckNPCEnd | NPC Tests
23 | CheckLevelNotComplete <br> CheckLevelComplete | Level Tests
24 | CheckAddNebulite | Nebulite Tests
25 | CheckAddNebulite <br> CheckRemoveNebulite <br> CheckNebuliteReset <br> CheckNebuliteUpdate | Nebulite Tests
26 | CheckCutscenePauseSelection <br> CheckPauseMenuSelection <br>  | Cutscene Tests <br> Game Controller Tests
27 | CheckUpdateMethodAfterPause <br> CheckCutscenePause | Game Controller Tests
28 | CheckWorldMapActive <br> CheckUnlockedLevels <br> CheckUnlockedWorldSelection <br> CheckLockedWorldSelection <br> CheckLockedLevelSelection <br> CheckWorldMapCorrection <br> CheckWorldmapUpdate | World Map Tests
29 | CheckPlayerPause <br> CheckPlayerMenuControl | UI Tests <br> Player Tests
30 | CheckExitLevel | UI Tests
31 | CheckPuzzleStart <br> CheckPuzzleInProgress <br> CheckPuzzleCompleted <br> CheckPuzzleInProgressState <br> CheckPuzzleFailed | Puzzle Tests
32 | CheckPlayerDodgeProjectile <br> CheckPlayerDodgeEnemy <br> CheckPlayerDodgeTrap | Player Tests
33 | CheckPlayerDamaged <br> CheckPlayerHealed <br> CheckEnemyCollisionWithPlayer | Player Tests <br> Player Tests <br> Enemy Tests
34 | CheckSavedGame <br> CheckSavedGameSelection | Game Controller Tests
35 | CheckGameState | Game Controller Tests
36 | CheckLoadGame <br> CheckLoadedConditions | Game Controller Tests
37 | CheckLoadGame <br> CheckLoadedConditions | Game Controller Tests
38 | CheckWorldMapCorrection <br> CheckWorldmapUpdate <br> CheckUnlockedLevels <br> CheckUnlockedWorldSelection | World Map Tests
39 | CheckUnlockedLevels <br> CheckUnlockedWorldSelection <br> CheckLockedWorldSelection <br> CheckLockedLevelSelection | World Map Tests
40 | CheckGameStatusUpdateOnMainMenu <br> CheckGameStatusUpdateOnPauseMenu | Game Controller Tests
41 | CheckGameStatusUpdateOnMainMenu <br> CheckGameStatusUpdateOnPauseMenu | Game Controller Tests
42 | CheckActionLogSelection <br> CheckActionLogUpdate | Player Controller Tests
43 | CheckCutsceneUnpauseSelection <br> CheckUnpauseMenuSelection | Cutscene Tests <br> Player Controller Tests
44 | CheckUpdateMethodAfterUnPause <br> CheckGameTimeAfterUnPause | Player Controller Tests
45 | CheckCutscenePauseSelection <br> CheckCutsceneUnpauseSelection <br> CheckCutsceneSkipSelection <br> CheckCutsceneResumeSelection <br> CheckCutscenePause <br> CheckCutsceneStop | Cutscene Tests <br> Cutscene Tests <br> Cutscene Tests <br> Cutscene Tests <br> Game Controller Tests <br> Game Controller Tests
46 | CheckCutscenePauseSelection <br> CheckCutsceneUnpauseSelection <br> CheckCutsceneSkipSelection <br> CheckCutsceneResumeSelection <br> CheckCutscenePause <br> CheckCutsceneStop | Cutscene Tests <br> Cutscene Tests <br> Cutscene Tests <br> Cutscene Tests <br> Game Controller Tests <br> Game Controller Tests
47 | CheckItemPurchaseSuccess <br> CheckItemPurchaseFailure <br> CheckItemRemovedOnPurchase <br> CheckNebuliteRemovedOnPurchase <br> CheckItemAddedToInventory <br> CheckWeaponAddedToInventory <br> CheckUpgradeApplied | Shop Tests


