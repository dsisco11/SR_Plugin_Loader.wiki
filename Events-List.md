Here you can find a list of all the events offered by the library and information about the arguments they give and the value types they can return.  
  
All of these events are defined in the `static class SiscosHooks.HOOK_ID`.  
  
  
### VacPak_Think  
Called at the beginning of the VakPak's update function.  
**Class**: `WeaponVacuum`  
***
  
### VacPak_Can_Capture  
Called to check if an entity can be sucked up by the VacPak.  
**Class**: `Vacuumable` (the entity being checked)  
**Returns**: `bool can_suck_up`  
***
  
### VacPak_Capture  
Called to perform capture logic on an entity, an entity is 'captured' when sucked into the VacPak and enters the inventory.  
**Class**: `Vacuumable` (the entity being checked)  
***
  
### VacPak_Consume  
Called right _before_ the VacPak has consumed an item, you can prevent it from consuming the item by doing:  `var o = obj.GetComponent<Vacuumable>();`  
`if(o.isCaptive() && o.IsTornadoed()) o.release();`  

**Class**: `WeaponVacuum` (the VacPak itself)  
**Args**: `GameObject obj, ref int slimesInPack, ref List<LiquidSource> cLiquid`
***
  
### Pre_Entity_Spawn  
Called _BEFORE_ the entity spawner starts looping to spawn `num` entitys.  
**Class**: `DirectedActorSpawner`  
**Args**: `int num, Randoms rand`  
***
  
### Spawned_Entity / Destroyed_Entity  
Called _AFTER_ any Identifiable type entity spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### Spawned_Slime / Destroyed_Slime  
Called _AFTER_ any Slime entity spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### Spawned_Animal / Destroyed_Animal  
Called _AFTER_ any Animal entity spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### Spawned_Food / Destroyed_Food  
Called _AFTER_ any Food item spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### Spawned_Land_Plot / Destroyed_Land_Plot  
Called _AFTER_ any LandPlot spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### Spawned_Garden_Patch / Destroyed_Garden_Patch  
Called _AFTER_ any Garden resource patch spawns in the world / is destroyed.  
**Sender**: `GameObject entity`  
**Args**: `Identifiable.Id id`  
***
  
### EntitySpawner_Init  
You can change the default spawn ratios here. Look at `((DirectedActorSpawner)sender).cell` which is an instance of the `CellDirector` class.  
**Class**: `DirectedActorSpawner`  
***
  
### Pre_Economy_Init / Post_Economy_Init  
Called _before_ / _after_ the economy has initialized. Modify the senders `baseValueMap` var to change item base values.  
**Class**: `EconomyDirector`  
***
  
### Economy_Updated  
Called whenever the economy updates it's prices. Modify the senders `baseValueMap` var to change economy item base values.  
**Class**: `EconomyDirector`  
***

### Spawn_Player_Upgrades_UI  
**Obsolete**: To add upgrades see: <a href="https://github.com/dsisco11/SR_Plugin_Loader/wiki/Custom-Upgrades">Custom Upgrades</a>  
**POST HOOK**  
Called after the player upgrade UI has instantiated all of the vanilla upgrade items.  
The return value is a gameobject which is THE upgrade market UI.  
**Class**: `PersonalUpgradeUI`  
**Returns**: `GameObject upgrades_Kiosk_UI`  
***  

### Spawn_Plot_Upgrades_UI  
**Obsolete**: To add upgrades see: <a href="https://github.com/dsisco11/SR_Plugin_Loader/wiki/Custom-Upgrades">Custom Upgrades</a>  
**POST HOOK**  
Called after a plots upgrade UI has instantiated all of the vanilla upgrade items.  
The return value is a gameobject which is the plot's upgrade terminal.   
**Class**: `%kind%UI`  
**Args**: `LandPlot.Id kind`  
**Returns**: `GameObject upgrade_terminal`  
***  
  
### Player_ApplyUpgrade  
**Obsolete**: see <a href="https://github.com/dsisco11/SR_Plugin_Loader/wiki/Custom-Upgrades">Custom Upgrades</a>  
Fires whenever we need to alter the players stats for a specified upgrade.  
**Class**: `PlayerState`  
**Args**: `UpgradeFlag upgrade`  
***
  
### Player_CanBuyUpgrade  
**Obsolete**: see <a href="https://github.com/dsisco11/SR_Plugin_Loader/wiki/Custom-Upgrades">Custom Upgrades</a>  
Returns a `boolean` value indicating whether or not the player is able to buy an upgrade.  
**This is POST hook**  
**Class**: `PlayerState`  
**Args**: `UpgradeFlag upgrade`  
**Returns**: `bool`  
***

### Player_Damaged  
Fires whenever the player takes damage, but before the damage is subtracted from the players health, make the sender return true to kill the player.  
**Class**: `PlayerState`  
**Args**: `int damage`  
**Returns**: `bool is_player_dead_now`  
***
  
### Player_LoseEnergy  
Fires whenever the player should loose energy but before the energy is subtracted.  
**Class**: `PlayerState`  
**Args**: `float energy_lost`  
***
  
### Player_SetEnergy  
Fires whenever the players energy value is being altered.  
**Class**: `PlayerState`  
**Args**: `int energy`  
***
  
### Player_AddRads  
Fires whenever the players radiation level is being altered.  
**Class**: `PlayerState`  
**Args**: `float rads`  
***
  
### Player_MoneyChanged
Fires whenever the player lost or received money.  
**Class**: `PlayerState`  
**Args**: `int money`  
***
  
### Player_Death  
Fires whenever the player dies.  
Fires after *Player_Sleep_Begin* and before *Player_Sleep_End*  
When the player dies the game locks character input, turns the screen black, and teleports them to the respawn location resetting their health, etc.  
***
  
### Player_Spawn  
Fires whenever the player spawn into the game world or when they re-spawn after dying.  
***
  
### Player_Sleep_Begin / Player_Sleep_End  
Fires _before_ / _after_ the player sleep cycle starts and ends.  
The player sleep cycle is the event where the screen goes black and time fast-forwards to the next day.  
Put simply; the sleep cycle occurs when the player dies, and when the _sleep until morning_ button is clicked in the ranch house.  
**Args**: (_Player_Sleep_Begin_)`float awakeTime, float delay_seconds`  
***
  
### Pre_Region_Spawn_Cycle / Post_Region_Spawn_Cycle  
Called _before_ / _after_ a CellDirector attempts to spawn animals and slimes.   
**Class**: `CellDirector`  
***  

### Get_Available_Saves  
Returns a list of available save files, for the LoadGame screen on the main menu.  
**Returns**: `List<string> save_files` _A list of available save files_.  
***
  

### Get_Save_Directory  
You can change where the game saves & loads world files from with this.  
**Returns**: `string save_file_path`
***
  

### Game_Saved  
Fires right _before_ the game writes the save file.  
**Args**: `string saveFile_WithoutExt`  
***  
  
### Pre_Game_Loaded / Post_Game_Loaded  
Fires right _before_ / _after_ the game loads a save file.  
**Args**: `string fileName`  
**Returns**: `GameData dat`  
***  
  
### Pre_Silo_Input / Post_Silo_Input  
Fires right _before_ / _after_ a silo tries to accept and store an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Pre_Silo_Output / Post_Silo_Output  
Fires right _before_ / _after_ a silo tries to output an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Garden_Got_Input  
Fires when a player fires an item into a garden's input canister.  
**Class**: `GardenCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Pre_Garden_Set_Type / Post_Garden_Set_Type  
Fires right _before_ / _after_ a garden changes the type of item it will grow due to player input.  
_This excludes the type being set after loading the game!_  
**Class**: `GardenCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### ResourcePatch_Init  
Fires right _after_ a resource patch initializes after being created.  
**Class**: `SpawnResource`  
***  

### Level_Loaded  
Fires right _after_ the game loads a new level.  
**Args**: `int level_idx`  
***  

### MainMenu_Loaded  
Fires right _after_ the game loads the main menu and _after_ the plugin loader hooks into it and the MainMenu helper is able to be used.  
***  
  
  