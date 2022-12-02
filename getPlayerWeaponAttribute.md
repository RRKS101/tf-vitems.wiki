This function is intended to be used by the end-user. This function will check if all IDs with an exception of the attribID, provided exist within their respective tables under `playerTracker` and if they do not, will call [`addPlayerToTracker`](addPlayerToTracker) and/or [`addPlayerWeaponToTracker`](addPlayerWeaponToTracker), depending on what is missing. Should the provided `attribID` not exist, this function will return `null`. This is done in order to prevent issues where an attribute modifier such as `mod mini-crit airborne` is returned as 1 and modifiers such as `damage bonus` returning 0, which would have the effect of reducing weapon damage. 

This function will return a number that represents the value of the specified `attribID` attached to `weaponID`. This value is purely user-controlled and is not touched or validated by the library at all, as such beware of bad inputs from other scripts.

### Implementation
```Squirrel
function getPlayerWeaponAttribute(playerID, weaponID, attribID)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(!(weaponID in playerTracker[playerID])) addPlayerWeaponToTracker(playerID, weaponID);
    if(!(attribID in playerTracker[playerID][weaponID])) return null;
    return playerTracker[playerID][weaponID][attribID];
}
```