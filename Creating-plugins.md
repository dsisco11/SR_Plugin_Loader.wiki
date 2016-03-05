## Introduction
This guide will walk you through the process of creating a new plugin and specifying it's data such as it's name, description, version, icon, and thumbnail to be used with the plugin loader.  
This guide assumes you have are comfortable using Visual Studio.
This guide will NOT be teaching you how to use Visual Studio" as that topic is far too broad for the scope of this guide.  
  
## Creating a plugin
To create your own plugin you first need to include a few key assemblies from your SlimeRancher's "Managed" folder located under it's data folder.  
A picture is worth a thousand words so here's a picture of the assemblies you'll need, and look they're highlighted!  
<img src="http://i.imgur.com/i1jlwNY.png"/>  
  
So you referenced all the assemblies you need and now you're feelin' really tough huh?  
Well calm down now because here's where it gets hard.  
You see the plugin loader requires all plugins to have a special class by the name of "SR_Plugin" and it has to be _public_ _static_  
So make a new class in your project and name it _SR_Plugin_, then make it _public_ and _static_.  
`public static SR_Plugin`  
  
  
Now include the plugin loader in a _using_ statement at the top of the class file.  
`using SR_PluginLoader;`
  
At this point let's go ahead and side-track to setup the other class that will handle your plugins actual logic.
Create a new class and name it whatever you want, but it needs to inherit from _MonoBehaviour_.  
`public static class My_Sick_Mod_2016 : MonoBehaviour`  
Good. Beautiful. Fantastic.  
  

Now you need to reference the assemblies we imported earlier but I'm not going to baby you so all I'll say is this.
At the top of the file add a _using_ statement for each of those assemblies.
  
  
  
<img src="http://i.imgur.com/SH7gLmF.png"/>  
Well it looks like somebody screencapped it _and_ highlighted it FOR you, How will you ever learn at this rate?  
  
Anyhow let's head back to the _SR_Plugin_ class.  

All plugins *MUST* specify data about themselves, their name at the very least.  
This is done by creating a static instance of the _Plugin_Data_ class with the variable named _PLUGIN_INFO_.  
<img src="http://i.imgur.com/FeYI5af.png"/>  
  
Notice how the description is specified as a literal string with the @ symbol  
Doing this allows you to more easily specify exactly how your plugins description text will appear on the menu ingame.  
Since any tabs or line-breaks are rendered displayed correctly ingame you don't want to tab those lines over just to get them to line up with your variable declaration as doing so would make the text ingame horribly misaligned!  
  
In addition to a _name_, _author_, _version_, and _description_ it is possible to give your plugin an icon and thumbnail/banner.  
Simply add an image named icon.png or thumb.png as a resource to your plugin. The plugin loader will load the first resource named _thumb.png_ and _icon.png_ as the thumbnail and icon for a plugin.  
  
  
Every plugin must also include an entry and exit point.  
You do this by declaring two functions named _Load_ and _Unload_.  
Keep in mind that these functions have to be both _public_ and _static_ as well.  
<img src="http://i.imgur.com/TzgXc6M.png"/>  
Both of these functions receive a `GameObject` as a parameter, this object is a Unity GameObject type and is unique to the plugin that receives it.  
  
  
These functions allow your plugin to be loaded and unloaded.  
In the load function what you want to do is spawn a new unity _GameObject_ in the world and attach a your custom _MonoBehaviour_ class to it.  
In this case the custom class name is _ExtraControls_, so be sure to replace that with the name of your own custom class.  
<img src="http://i.imgur.com/izb4NZn.png"/>  
  
Do not forget to call _UnityEngine.Object.DontDestroyOnLoad(SR_Plugin.root);_ or your plugin's game object will be 
destroyed when the user loads their game from the main menu, or at any other point for that matter.  
Ignore the line below that in the picture, it is a thing specific to using the <a href="">SiscosHooks library</a> and isn't related to the loader.  
  
Now we can't forget to allow the plugin to be unloaded so we need to destroy the plugin's game object in our _Unload_ function.  
<img src="http://i.imgur.com/ixpR9Xv.png"/>  
  
That's it for the _SR_Plugin_ part, now you put your plugins logic in that custom _MonoBehaviour_ class you made earlier to handle your plugins actual logic.  

If you are unfamiliar with how unity behaviour classes work then I recommend <a href="https://unity3d.com/learn/tutorials/modules/beginner/scripting/awake-and-start">reading this</a>.  
Additional information about _MonoBehaviour_ type classes can be found on the <a href="http://docs.unity3d.com/ScriptReference/MonoBehaviour.html">unity wiki</a>.  
  
  
  
Thanks for choosing this as your plugins loader and good luck with all of your future plugins!
