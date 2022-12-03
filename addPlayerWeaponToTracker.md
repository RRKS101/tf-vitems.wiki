This function is called automatically if an operation involving the `playerID` and `weaponID` is performed and the `weaponID` is not present in the tracker. Should the `playerID` also not be present in the tracker, it will call the [`addPlayerToTracker`](addPlayerToTracker) function to initialize an entry for the `playerID`.
This function will create a new entry under the playerID in the tracker table, this new entry will have a key of the `weaponID` and a value of an empty table that will hold all custom attributes.

### Implementation
```Squirrel
function addPlayerWeaponToTracker(playerID, weaponID)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    playerTracker[playerID][weaponID] <- {};
    playerTracker[playerID][weaponID]["metaAttribs"] <- {};
}
```