## Welcome to the tf-vitems documentation!
We Hope It Helps!

## Functions
* ### [getPlayerID(player)](getPlayerID)
  + Alias To [`GetScriptId`](https://developer.valvesoftware.com/wiki/List_of_TF2_Script_Functions#:~:text=the%20root%20parent-,GetScriptId,-string%20GetScriptId()) and is used for ID's for entities.
* ### [getWeaponID(weapon)](getWeaponID)
  + Alias To [`GetScriptId`](https://developer.valvesoftware.com/wiki/List_of_TF2_Script_Functions#:~:text=the%20root%20parent-,GetScriptId,-string%20GetScriptId()) and is used for ID's for entities.

* ### [addPlayerToTracker(playerID)](addPlayerToTracker)
  + Adds a player to the `playerTracker` table. Should not _ever_ need to be called by library users.
* ### [addPlayerWeaponToTracker(playerID, weaponID)](addPlayerWeaponToTracker)
  + Adds a weapon to the `playerTracker[playerID]` table. Should not _ever_ need to be called by library users. 
* ### [addPlayerWeaponAttributeToTracker(playerID, weaponID)](addPlayerWeaponAttributeToTracker)
  + Adds a attribute to the `playerTracker[playerID][weaponID]` table. Should not _ever_ need to be called by library users. 

* ### [setPlayerWeaponAttribute(playerID, weaponID, attribID, attribVal)](setPlayerWeaponAttribute)
  + Sets an attribute in `playerTracker[playerID][weaponID][attribID]` to `attribVal`.
* ### [resetPlayerAttributes(playerID)](resetPlayerAttributes)
  + Empties all attribute tables for `playerTracker[playerID]`.
* ### [removePlayerWeaponAttribute(playerID, weaponID, attribID)](removePlayerWeaponAttribute)
  + Removes an attribute from the weapon in `playerTracker`. Does not remove it from the entity. Should not need to be called in regular usage.
* ### [removePlayerAttribute(player, weaponID, attribID)](removePlayerAttribute)
  + Removes an attribute from both the weapon entity and cache. Shound **NEVER** be used for removing meta attributes. 
* ### [setPlayerWeaponMetaAttribute(playerID, weaponID, metaKey, metaVal)](setPlayerWeaponMetaAttribute)
  + Sets a meta attribute under a weapon/body 
* ### [setPlayerMetaAttribute(playerID, metaKey, metaVal)](setPlayerMetaAttribute)
  + Sets a meta attribute under a player

* ### [getPlayerAttributes(playerID)](getPlayerAttributes)
  + Returns a reference to `playerTracker[playerID]`
* ### [getPlayerWeaponAttributes(playerID, weaponID)](getPlayerWeaponAttributes)
  + Returns a reference to `playerTracker[playerID][weaponID]`
* ### [getPlayerWeaponAttribute(playerID, weaponID, attribID)](getPlayerWeaponAttribute)
  + Returns the value at `playerTracker[playerID][weaponID][attribID]`
* ### [getPlayerWeaponMetaAttribute(playerID, weaponID, metaKey)](getPlayerWeaponMetaAttribute)
  + Returns the desired meta attribute value under the weapon or null if the entry is not present
* ### [getPlayerMetaAttribute(playerID, metaKey)](getPlayerMetaAttribute)
  + Returns the desired meta attribute value under the player or null if the entry is not present

* ### [applyPlayerAttributes(player)](applyPlayerAttributes)
  + Applies the current attributes in `playerTracker[getPlayerID(player)]` to provided `player` reference/instance
* ### [removeAllAttributes(player)](removeAllAttributes)
  + Removes all current attributes in `playerTracker[getPlayerID(player)]` and applies the changes to the provided `player` reference/instance
## Variables:
* ### [vitems_default_RemoveAttribsOnDeath](vitems_default_RemoveAttribsOnDeath)
  + A boolean value that, when `true` will remove all attributes given to a player when they die. Default `false`