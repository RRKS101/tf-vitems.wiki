This function is intended to be used by the end-user. This function will check if all IDs provided exist within their respective tables under `playerTracker` and if they do not, will call [`addPlayerToTracker`](addPlayerToTracker) and/or [`addPlayerWeaponToTracker`](addPlayerWeaponToTracker), depending on what is missing.

This function will return a reference to the table of attributes applied to a specific weapon belonging to a specific player. This returned table will have keys of the numerical ID of an attribute with a value of the attribute's value. It is not guaranteed that the attributes are valid due to the possibility of attributes not being applied or being applied directly rather than through this library. 

### Implementation
```Squirrel
function getPlayerWeaponAttributes(playerID, weaponID)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(!(weaponID in playerTracker[playerID])) addPlayerWeaponToTracker(playerID, weaponID);
    return playerTracker[playerID][weaponID];
}
```
