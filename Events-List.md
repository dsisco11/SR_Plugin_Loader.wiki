Here you can find a list of all the events offered by the library and information about the arguments they give and the value types they can return.  
  
All of these events are under the `SiscosHooks.HOOK_ID enum`.  
  
  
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
  
### EntitySpawner_Init  
You can change the default spawn ratios here. Look at `((DirectedActorSpawner)sender).cell` which is an instance of the `CellDirector` class.  
**Class**: `DirectedActorSpawner`  
***
  
### Pre_Economy_Init  
Called _before_ the economy has initialized. Modify the senders `baseValueMap` var to change item base values.  
**Class**: `EconomyDirector`  
***
  
### Post_Economy_Init  
Called _after_ the economy has initialized.  
**Class**: `EconomyDirector`  
***

### Spawn_Player_Upgrades_UI  
**POST HOOK**  
You can use this to add custom upgrades.  
Called after the player upgrade UI has instantiated all of the vanilla upgrade items.  
The return value is a gameobject which is THE upgrade market UI.  
To add an upgrade: grab the gameobject's `PurchaseUI` component and call `AddButton(my_upgrade);` on it and pass it a new instance of `PurchaseUI.Purchasable`.  
**Class**: `PersonalUpgradeUI`  
**Returns**: `GameObject upgrades_Kiosk_UI`  
***  

  
### Player_ApplyUpgrade  
Fires whenever we need to alter the stats on something because the player is spawning.  
**Class**: `PlayerState`  
**Args**: `UpgradeFlag upgrade`  
***
  
### Player_CanGetUpgrade  
Returns a `boolean` value indicating weather or not the player is able to buy an upgrade.  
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
  
### Player_MoneyChanged
Fires whenever the player lost or received money.  
**Class**: `PlayerState`  
**Args**: `int money`  
***
  
### CellDirector_Pre_Update  
Called _before_ a CellDirector performs it's logic each frame.   
**Class**: `CellDirector`  
***
  
### CellDirector_Post_Update  
Called _after_ a CellDirector performs it's logic each frame.  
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
  

### Pre_Save_Game  
Fires right _before_ the game writes the save file.  
***  

### Post_Save_Game  
Fires right _after_ the game writes the save file.  
***  
  
### Pre_Load_Game  
Fires right _before_ the game loads a save file.  
**Args**: `string fileName`  
**Returns**: `GameData dat`  
***  
  
### Post_Load_Game  
Fires right _after_ the game loads a save file.  
**Args**: `string fileName`  
**Returns**: `GameData dat`  
***  
  
### Pre_Silo_Input  
Fires right _before_ a silo tries to accept and store an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Post_Silo_Input  
Fires right _after_ a silo accepts and stores an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Pre_Silo_Output  
Fires right _before_ a silo tries to output an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
### Post_Silo_Output  
Fires right _after_ a silo outputs an item.  
**Class**: `SiloCatcher`  
**Args**: `Collider obj` _Collider is a unity physics object class_  
***  
  
