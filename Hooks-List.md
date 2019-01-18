## List of available hooks
* ScriptInit
  * > Initialization of script
* OnServerPostInit
  * > Post initialization of server
* OnPlayerConnect([playerID] pid)
  * > When player connected to server
* OnPlayerDisconnect([playerID] pid)
  * > When player disconnects from the server
* OnPlayerLoginFinish([playerID] pid)
  * > Called when a player is finished logging in.
* OnPlayerResurrect([playerID] pid)
  * > When player resurrects from the dead.
* OnPlayerSendMessage([playerID] pid, [string]message)
  * > When player sends a message.
* ProcessCommand([playerID]pid, [string]command, [string]message, [bool]serverOwner, [bool]admin, [bool]moderator)
  * > Called when a command is processed. This is where you add your own commands.
* OnObjectLoopTimeExpiration([int] loopIndex)
  * > When object loop expires
* OnDeathTimeExpiration([playerID] pid)
  * > When the death timer expires
* OnPlayerDeath([playerID] pid)
  * > When a player dies.
* OnPlayerAttribute([playerID] pid)
  * > When a player assigns an attribute?
* OnPlayerSkill([playerID] pid)
  * > When a player assigns a skill?
* OnPlayerLevel([playerID] pid)
  * > When a player levels up.
* OnPlayerShapeshift([playerID] pid)
  * > When a player shapeshifts.
* OnPlayerCellChange([playerID] pid)
  * > When a player's cell changes.
* OnPlayerEquipment([playerID] pid)
  * > When a player puts/takes off equipment?
* OnPlayerInventory([playerID] pid)
  * > When a changes something in their inventory?
* OnPlayerSpellbook([playerID] pid)
  * > When a change happens to a player's spell book?
* OnPlayerQuickKeys([playerID] pid)
  * > When a change happens to a player's quick keys?
* OnPlayerJournal([playerID] pid)
  * > When a change happens to a player's journal?
* OnPlayerFaction([playerID] pid)
  * > When a change happens to a player's faction?
* OnPlayerTopic([playerID] pid)
  * > When a change happens to a player's topic?
* OnPlayerBounty([playerID] pid)
  * > When a change happens to a player's bounty?
* OnPlayerReputation([playerID] pid)
  * > When a change happens to a player's reputation?
* OnPlayerBook([playerID] pid)
  * > When a change happens to a player's book?
* OnPlayerItemUse([playerID] pid)
  * > When a player uses an item.
* OnPlayerMiscellaneous([playerID] pid)
  * > When a player uses a misc. item?
* OnPlayerEndCharGen([playerID] pid)
  * > When a player gets done creating their character.
* OnCellLoad([playerID]pid, [string]cellDescription)
  * > When a cell loads.
* OnCellUnload([playerID]pid, [string]cellDescription)
  * > When a cell unloads.
* OnCellDeletion([string]cellDescription)
  * > When a cell gets deleted.
* OnActorList([playerID]pid, [string]cellDescription)
  * > Actor list.
* OnActorEquipment([playerID]pid, [string]cellDescription)
  * > Actor equipment.
* OnActorAI([playerID]pid, [string]cellDescription)
  * > Actor AI.
* OnActorDeath([playerID]pid, [string]cellDescription)
  * > Actor death.
* OnActorCellChange([playerID]pid, [string]cellDescription)
  * > When a actor's cell changes.
* OnObjectActivate([playerID]pid, [string]cellDescription)
  * > When an object gets activated.
* OnObjectPlace([playerID]pid, [string]cellDescription)
  * > When an object gets placed.
* OnObjectSpawn([playerID]pid, [string]cellDescription)
  * > When an object spawns.
* OnObjectDelete([playerID]pid, [string]cellDescription)
  * > When an object gets deleted.
* OnObjectLock([playerID]pid, [string]cellDescription)
  * > When an object gets locked.
* OnObjectTrap([playerID]pid, [string]cellDescription)
  * > When an object is trapped?
* OnObjectScale([playerID]pid, [string]cellDescription)
  * > When an object is scaled?
* OnObjectState([playerID]pid, [string]cellDescription)
  * > When an object state changes?
* OnDoorState([playerID]pid, [string]cellDescription)
  * > When an door state changes?
* OnContainer([playerID]pid, [string]cellDescription)
  * > When a container is used by a player.
* OnVideoPlay([playerID]pid)
  * > When a video gets played.
* OnRecordDynamic([playerID]pid)
  * > Dynamic record
* OnWorldKillCount([playerID]pid)
  * > Kill count.
* OnWorldMap([playerID]pid)
  * > World map
* OnWorldWeather([playerID]pid)
  * > When the weather changes in the world a player is in?
* OnGUIAction([playerID]pid, [GUIID]idGui, [string]data)
  * > On GUI action.
* OnMpNumIncrement(currentMpNum)
  * > On current multiplayer number?
