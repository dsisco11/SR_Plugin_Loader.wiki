All Plugins _MUST_ include certain pieces of information for them to be recognized by the loader.  
Below we will go over all of the data a plugin can include about itself and which data is mandatory.  
  
Firstly, the plugin loader looks for information about a plugin within the `public static SR_Plugin` class.  
Within this class you need  
`
public static Plugin_Data PLUGIN_INFO = new Plugin_Data()
        {
        }
`  
An example of what your final PLUGIN_INFO definition might look like can be found at the bottom of this page.  
It is within this Plugin_Data definition that you will specify all the information about your plugin. 
Available fields are as follows:  
  
### <a id="NAME" href="#NAME">NAME</a> _(required)_  
The name of your plugin.  
This is required because a plugin is uniquely identified based on the hash of its author+plugin names.  
If you make multiple plugins you cannot give two of them the SAME name or the system will only show one of them.  
**Example**: `NAME = "My sick plugin 2016",`  
***  
  
### <a id="AUTHOR" href="#AUTHOR">AUTHOR</a> _(required)_  
The author name you want to show up for your plugin.  
This is required because a plugin is uniquely identified based on the hash of its author+plugin names.  
**Example**: `AUTHOR = "Sisco++",`  
***  
  
### <a id="VERSION" href="#VERSION">VERSION</a> _(required)_  
Your plugins version, this MUST be an instance of `Plugin_Version(major, minor)`.  
**Example**: `VERSION = new Plugin_Version(1, 5),` This would make your plugin show as version 1.5  
***
  
### <a id="DESCRIPTION" href="#DESCRIPTION">DESCRIPTION</a>  
This property is _NOT_ required but it is recommended.  
**Note**: When specifying this property I recommend using a literal string, this will make it so your description text can contain special non-printable characters such as tabs and newlines.  
**Example**: `
DESCRIPTION = @"
- Enhances run speed.
- Adds dirt slimes.
"`  
***  
  
### <span id="DEPENDENCIES" ><a href="#DEPENDENCIES">DEPENDENCIES</a></span>  
This property allows you to require that the user have certain other plugins installed in order for yours to work.  
It must be a LIST of `Plugin_Dependency` instances.  
**Example**: `DEPENDENCIES = new List<Plugin_Dependency>() {
new Plugin_Dependency(other_plugin_name, other_plugin_author_name),
new Plugin_Dependency(other_plugin_name, other_plugin_author_name)
}`  
***  
  
### <a id="UPDATE_METHOD" href="#UPDATE_METHOD">UPDATE_METHOD</a>  
The plugin loader makes adding auto updates to your plugins super easy!  
If you want to support auto updates for your plugin you can specify which of the update methods should be used to do so.  
For more information about the different methods supported and how they work, see: <a href=""></a>  
**Example**: `UPDATE_METHOD = new Update_Method("https://github.com/dsisco11/SR_Plugin_Loader", UPDATER_TYPE.GIT),`  
***  
  

