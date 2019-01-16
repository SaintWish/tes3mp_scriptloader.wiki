## Explanation for methods
Methods are to allow functions from other scripts to be used inside of other scripts, basically they are a way to define a global function of sorts. Like Hooks, the only one that should be used is the CallMethod function.

## Hook Functions
* scriptLoader.CallMethod([string]scriptID, [string]name, [...] arguments)
    * > Call a method with the supplied arguments.
    * > IE: `criptLoader.CallMethod("adminutils", "GetAdmin", pid)` This will call the method "GetAdmin" from the adminutils scripts with the supplied argument of pid.
* scriptLoader.AddMethod([string]stringID, [string] name, [function] function)
    > Add a method to the list of methods.
* scriptLoader.RemoveHook([string]stringID, [string]name)
    > This will remove the selected method by name out of the whatever scriptID.
