To create a custom upgrade instantiate an instance of the _PlayerUpgrade_ or _PlotUpgrade_(Not fully implemented) class.  
Then pass the Upgrade instance to the `Upgrade_System.Register()` function.  
**Ex**:  
`Upgrade_System.Register(new PlayerUpgrade(myPlugin, "mega_hp_1", 500, "Mega Health", "It's literally OP!", (GameObject obj) => {
    Player.MaxHealth = 500;
}) );`  