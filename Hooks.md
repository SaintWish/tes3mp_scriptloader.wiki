## Explanation for hooks
When adding a hook you have to supply it with a unique ID, otherwise it will override an already existing hook. In general you shouldn't have to add any hooks using the AddHook function, because scripts object already supplies a way to add hooks. The only function you should use from this list is the CallHook function to call a custom hook you've created.

## Hook Functions
* scriptLoader.CallHook([string]name, [...] arguments)
    * > Call a hook to be ran with a list of arguments.
    * > IE: `scriptLoader.CallHook("OnPlayerConnect", pid)` That will call a hook called OnPlayerConnect and supplies pid an argument.
* scriptLoader.AddHook([string] name, [string] id, [function] function)
    * > Add a hook to the lists of hooks that will be called when instructed.
    * > IE: `scriptLoader.CallHook("OnPlayerConnect", "AdminUtilsOnPlayerConnect", function(pid) end)` That will add a hook to be called with a unique id of "AdminUtilsOnPlayerConnect" with an function to be called when the hook gets called.
* scriptLoader.RemoveHook([string]event, [string]key)
    * > This will remove a hook by it's unique ID from the list of Hooks.
    * > IE: `scriptLoader.RemoveHook("OnPlayerConnect", "AdminUtilsOnPlayerConnect")` This will remove a hook under the event of OnPlayerConnect with the ID of AdminUtilsOnPlayerConnect from the list of hooks.
