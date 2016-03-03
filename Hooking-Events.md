To use this library in your plugin you need to reference it's assembly(dll) and make sure users know they need to install the _SiscosHooks_ mod in order for your plugin to work.  
  
This guide assumes you are comfortable using Visual Studio and know C#. It will not teach you either of those things.  
  
Example projects can be found in the examples folder <a href="https://github.com/dsisco11/SiscosHooks/tree/master/Examples">here</a>.  
  
  
To use the hooking library you need to add a reference to it's assembly in SlimeRancher's managed folder which is in it's data folder.  
<img src="http://i.imgur.com/al3qwAo.png"/>
  
**To setup an event hook**  
`SiscoHook.register(this, HOOK_ID, callback);`  
  
**How registering for an event works**  
When you register for an event you are giving the library a _registrar_, _event id_, and _callback_.  
A registrar is an object to tag the event under, each registered event is put into a list of other registered events for a registrar. This is so later you can call `SiscoHook.unregister_all(this);` and clear up all of the events you registered.  
  
**Every event fires the same kind of callback**  
An event callback function is defined as such: `public Sisco_Return my_callback(ref object sender, ref object[] args)`  
In reality weather the callback is public or private doesn't matter though.  
  
**Event callbacks receive two arguments**  
- The first, _sender_, is a reference to the calling functions class instance. So it could be an instance of PlayerState or any other class within SlimeRancher.   
- The second argument is a reference to all of the arguments the calling function received, but in object form.  
Modifying any of the objects in this list will change the event's arguments to match.  
  
Because they are in object form it is important to know argument types the event function received.  
You can find a list of events and their arguments <a href="https://github.com/dsisco11/SiscosHooks/wiki/Events-List">HERE</a>.  
  
**Returning values from an event callback**  
Please note that if you are just wanting to modify an events argument values then you don't need to return anything but _null_ from your callback. The callback return values serve a different purpose.  
All of your functions that get fired by events return an instance of `Sisco_Return` OR _Null_.  
Returning _Null_ lets the system know you want nothing to change.  
Here are the values within `Sisco_Return`.  

**`bool abort`**  
If TRUE then the calling **function**, eg: weapon.update(), will return early without performing the rest of it's logic, and in addition no other event handlers registered for said event will be called this time.  
  
**`bool handled`**  
should we stop calling other event handlers in the list? (Like saying ok my think did a thing and I don't want any other plugin to cancel it out so stop going through the list and firing everyone else's callback for this event now.)  
  
**`object return_value`**  
Allows you to impersonate the function that triggered this event and force it to return a value you choose. (make sure it's the correct Type or you might crash the game)  
_Note_: If you set a return value then you MUST also set `has_custom_return = true` for it to take effect.  

**`bool has_custom_return`**  
Set this to `TRUE` if you set a return value.  