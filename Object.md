These are the functions that can be used with the Script object.
* object:AddMethod([string]name of method, [function]function)
  * > This will add a method.
* object:AddHook([string]name of hook, [string]chosen unique ID, [function]function)
  * > This will add a hook.
* object:Inject()
  * > This will inject all methods and hooks so they can be used.
* object:Eject()
  * > This will eject all methods and hooks so they can no longer be used.
* object:Register()
  * > This will register the script data with the script table so it can be used.
* object:Unregister()
  * > This will unregister the script data from the script table so it can not be used.
* object:Reload()
  * > This will reload the current script.