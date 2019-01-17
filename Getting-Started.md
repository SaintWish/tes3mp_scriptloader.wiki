## Getting started.
* First take your main script file and put it in the addon's folder in your scripts folder. If the addon folder doesn't exist feel free to create one.
* Open up your main script and put these lines in, I'll explain what each line is for.
```lua
local SCRIPT = scriptLoader.DefineScript() --This defines the SCRIPT object
SCRIPT.ID = "adminutils" --This is the ID of your script, it can be any string you want as long as it's unique to this script only.
SCRIPT.Name = "Admin Utilities" --The name of your script, any name will do. Not required
SCRIPT.Author = "Wishbone" --Who is the author of the script. Not required.
SCRIPT.Desc = "Admin utility commands." --The description of what the script will do. Not required.

SCRIPT:Register() --Tell the script to register all of it's methods and hooks to be used.
```
* Now to access core functions. For example, let's say you need to access the core function that's called when the server is initialized, instead of modifying the serverCore.lua file you would simply add a hook. Here's the function you call to add a hook. 
```lua  
SCRIPT:AddHook("OnServerPostInit", "AU_AdminUtilsInit", function()
--You add what you would normally add under the OnServerPostInit function here.
end)
```
* Here's what your script should look like now.
```lua
local SCRIPT = scriptLoader.DefineScript() --This defines the SCRIPT object
SCRIPT.ID = "adminutils" --This is the ID of your script, it can be any string you want as long as it's unique to this script only.
SCRIPT.Name = "Admin Utilities" --The name of your script, any name will do. Not required
SCRIPT.Author = "Wishbone" --Who is the author of the script. Not required.
SCRIPT.Desc = "Admin utility commands." --The description of what the script will do. Not required.

SCRIPT:AddHook("OnServerPostInit", "AU_AdminUtilsInit", function()
--You add what you would normally add under the OnServerPostInit function here.
end)

SCRIPT:Register() --Tell the script to register all of it's methods and hooks to be used.
```
* Now let's say you want a function in your script to be accessible for other scripts to use. You would call this function to create a method.
```lua
SCRIPT:AddMethod("NameOfFunction", function(pid) --You can supply the function any argument you would normally.
--What you need your function to do.
end)
```
To call your method you just created in another script here's how you would do that.```lua scriptLoader.CallMethod("adminutils", "NameOfFunction", pid) ``` The first arg is the script name your accessing the method/function from. The second arg is the actual name of the method/function. The other args are the parameters that are passed.

* Here's a quick TL:DR for those who don't want to read through this whole thing and can figure it out on their own.
```lua
local SCRIPT = scriptLoader.DefineScript() --This defines the SCRIPT object
SCRIPT.ID = "adminutils" --This is the ID of your script, it can be any string you want as long as it's unique to this script only.
SCRIPT.Name = "Admin Utilities" --The name of your script, any name will do. Not required
SCRIPT.Author = "Wishbone" --Who is the author of the script. Not required.
SCRIPT.Desc = "Admin utility commands." --The description of what the script will do. Not required.

SCRIPT:AddMethod("NameOfFunction", function(pid)
--What you need your function to do.
end)

SCRIPT:AddHook("OnServerPostInit", "AU_AdminUtilsInit", function()
--You add what you would normally add under the OnServerPostInit function here.
end)

SCRIPT:Register() --Tell the script to register all of it's methods and hooks to be used.
```
And how you would call your method: ```lua scriptLoader.CallMethod("adminutils", "NameOfFunction", pid)```