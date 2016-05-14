This short guide will go over the basics of setting up your own custom _MonoBehaviour_ class, specifically for the purpose of creating your plugins main logic area.  

Create a new class and name it whatever you want, but it needs to inherit from _MonoBehaviour_.  
**Example**: `public class My_Sick_Plugin_2016: MonoBehaviour`  
  
This custom class you have just created is now a Unity GameObject component, you can create a GameObject and add this class to it as a component to change the way the object behaves.  
  
Now the first place your plugin will start running is in it's `Start()` or `Awake()` functions.  
The `Awake()` function will always fire before the `Start()` function will but you might not always want that.  
The reason for this is that the `Start()` function fires after all scripts attached to a GameObject have initialized, so if your script needs to interact with other's which are also attached to the same GameObject then it should only do so after `Start()` has fired!  
So give your class a private function named either _Start_ or _Awake_.  

The last thing you need to do is go back to the SR_Plugin class and in the `Load(GameObject go)` function add your custom class to the GameObject as a component.  
`go.AddComponent<My_Sick_Plugin_2016>();`  
Once the Plugin loader spawns your GameObject in the world it will begin your plugins logic.  
This is really about as much help as I can give you.
  
***  
  
If you are unfamiliar with how unity behavior classes work then I recommend <a href="https://unity3d.com/learn/tutorials/modules/beginner/scripting/awake-and-start">reading this</a>.  
Additional information about _MonoBehaviour_ type classes can be found on the <a href="http://docs.unity3d.com/ScriptReference/MonoBehaviour.html">unity wiki</a>.  