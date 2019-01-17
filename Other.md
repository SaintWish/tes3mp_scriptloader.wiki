* scriptLoader.LoadScripts()
    * > Will load all scripts from the scripts.json file.
* scriptLoader.OverwriteDefaultChat()
    * > Checks to see if the disableDefaultChat is true or false.
* scriptLoader.ProcessCommand([PlayerID]pid, [string]cmd, [string]message)
    * > This is used to process our own commands using our own function. Called by OnPlayerSendMessage function.
* scriptLoader.GetActiveScripts()
    * > Returns a table of the currently active scripts on the server.
* scriptLoader.Kill([string] script ID)
    * > Completely kills the selected active script. The script will have to be re-included afterwards.
* scriptLoader.Unregister([string] script ID)
    * > This will unregister the selected script. This doesn't unload it, just disables it.
    * > Untested, so it might not work at all.
* scriptLoader.Register([string] script ID)
    * > This will register the selected script if it's been disabled.
    * > Untested, so it might not work at all.
* scriptLoader.Reload([string] script ID)
    * > This will unregister and then register the selected script AKA reloading it.
    * > Untested, so it might not work at all.
* scriptLoader.DefineScript()
    * > This will define the script object.