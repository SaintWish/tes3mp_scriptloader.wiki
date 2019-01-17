### Here's how your script should be formatted, or at least the core parts of it.
* The first part of your script should contain the object definition and the core parts of the script information, like so.
```lua
local SCRIPT = scriptLoader.DefineScript()
SCRIPT.ID = "adminutils"
SCRIPT.Name = "Admin Utilities"
SCRIPT.Author = "Wishbone"
SCRIPT.Desc = "Admin utility commands."
```
* The middle part should contain your methods and hooks like so
```lua
SCRIPT:AddMethod("NameOfMethod", function()
--function internals
end)

SCRIPT:AddHook("ProcessCommand", "AU_Commands", function(pid, cmd, message, isOwner, isAdmin, isMod)
--function internals
end)
```
* And finally, the end of your script should contain this to register the script.
```lua
SCRIPT:Register()
```