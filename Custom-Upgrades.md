To create a custom upgrade instantiate an instance of the _PlayerUpgrade_ or _PlotUpgrade_(Not fully implemented) class.  
Then pass the Upgrade instance to the `Upgrade_System.Register()` function.  
**Note**: All custom upgrades need to be registered within your plugins Load() function.  
**Ex**:  
`
        public static void Load(Plugin plugin, GameObject gmObj)  
        {  
            Upgrade_System.Register(new PlayerUpgrade(plugin, "mega_hp_1", 500, "Mega Health", "It's literally OP!", (GameObject obj) => { Player.MaxHealth = 500; }));  
        }  
`  