This function is intended to be used by the end-user. This function will check if all IDs provided exist within the table, and if they do not will create a new entry from them via [`addPlayerToTracker`](addPlayerToTracker), [`addPlayerWeaponToTracker`](addPlayerWeaponToTracker), [`addPlayerWeaponAttributeToTracker`](addPlayerWeaponAttributeToTracker) depending on what was missing. 

This function will set the value under the attribute table at `attribID` to `newVal`, but WILL NOT apply these attributes to the player. To apply these attributes you must call [`applyPlayerAttributes`](applyPlayerAttributes) with a player entity reference/instance. That call will flush all changed attributes onto the player and as such should only be called once all desired changes have been made in order to reduce unnecessary operations. 

### Implementation
```Squirrel
function setPlayerWeaponAttribute(playerID, weaponID, attribID, newVal)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(!(weaponID in playerTracker[playerID])) addPlayerWeaponToTracker(playerID, weaponID);
    if(!(attribID in playerTracker[playerID][weaponID])) 
    {
        addPlayerWeaponAttributeToTracker(playerID, weaponID, attribID, newVal);
        return;
    }
    playerTracker[playerID][weaponID][attribID] = newVal;
}
```