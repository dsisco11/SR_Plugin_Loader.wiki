To create a custom upgrade instantiate an instance of the _PlayerUpgrade_ or _PlotUpgrade_(Not fully implemented) class.  
Then pass the Upgrade instance to the `Upgrade_System.Register()` function.  
**Note**: All custom upgrades need to be registered within your plugins Load() function.  
**Ex**:  
`public static void Load(Plugin plugin, GameObject gmObj)`  
`        {`  
`            var fireSpeed1 = new PlayerUpgrade(plugin, "firing_speed_1", 2000, "Firing Speed I", "Increases the VacPak's firing speed and force.", (GameObject obj) => {`  
`                Player.Weapon.shootCooldown = 0.125f;`  
`                Player.Weapon.ejectSpeed += 1f;`  
`            });`  
``  
`            var fireSpeed2 = new PlayerUpgrade(plugin, "firing_speed_2", 2500, "Firing Speed II", "Increases the VacPak's force and firing speed even more!", (GameObject obj) => {`  
`                Player.Weapon.shootCooldown = 0.110f;`  
`                Player.Weapon.ejectSpeed += 0.25f;`  
`            });`  
`            fireSpeed2.Requires(fireSpeed1);`  
`        }`    