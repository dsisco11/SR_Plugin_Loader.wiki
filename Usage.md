## Introduction
This guide will walk you through the process of creating a new plugin and specifying it's data such as it's name, description, version, icon, and thumbnail to be used with the plugin loader.  
This guide assumes you have knowledge of and are comfortable using C# and Visual Studio.
If you are not then... Well i don't know what to tell you aside from "this guide will NOT be teaching you C# or VisualStudio" as those topics are far too broad for the scope of this guide.  
  
## Creating a plugin
To create your own plugin you first need to include a few key assemblies from your SlimeRancher's "Managed" folder located under it's data folder.  
A picture is worth a thousand words so here's a picture of the assemblies you'll need, and look they're highlighted!  
<img src="http://i.imgur.com/i1jlwNY.png"/>  
  
So you referenced all the assemblies you need and now you're feelin' really tough huh?  
Well calm down now because here's where it gets hard.  
You see the plugin loader requires all plugins to have a special class by the name of "SR_Plugin" and it has to be _public_ _static_  
So make a new class in your project and name it _SR_Plugin_, then make it _public_ and _static_.  
<img src="http://i.imgur.com/WL5SnuM.png"/>
  
Now include the plugin loader in a _using_ statement at the top of the class file.  
<img src="http://i.imgur.com/K8ipHrp.png"/>  

All plugins *MUST* specify data about themselves, their name at the very least.  
This is done by creating a static instance of the _Plugin_Data_ class with the variable named _PLUGIN_INFO_.  
<img src="http://i.imgur.com/xFAQ8Ch.png"/>  
  
Notice how the description is specified as a literal string with @""  
Doing this allows you to more easily specify exactly how your plugins description text will appear on the menu ingame.  
Since any tabs or line-breaks are rendered displayed correctly ingame you don't want to tab those lines over just to get them to line up with your variable declaration as doing so would make the text ingame horribly misaligned!  
  
Every plugin must also include an entry and exit point.  
You do this by declaring two functions named _Load_ and _Unload_.  
Keep in mind that these functions have to be both _public_ and _static_ as well.  
<img src="http://i.imgur.com/TzgXc6M.png"/>  
I'm getting really tired of making all these screenshots.  
  
These functions allow your plugin to obviously be loaded and unloaded.  
In the load function what you want to do is spawn a new unity _GameObject_ in the world and attach a your custom _MonoBehaviour_ class to it (we'll get to this custom class next).  
<img src="http://i.imgur.com/izb4NZn.png"/>  
  
Do not forget to call 









Now you need to reference the assemblies we imported earlier but I'm not going to baby you so all I'll say is this.
At the top of the file add a _using_ statement for each of those assemblies.
  
  
  
<img src="http://i.imgur.com/SH7gLmF.png"/>  
Well it looks like somebody screencapped it _and_ highlighted it FOR you, How will you ever learn at this rate?  
  
