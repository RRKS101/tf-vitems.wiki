This function is called automatically if an operation involving the `playerID`, `weaponID` and `attribID` is performed and the `attribID` is not present in the tracker. Should the `playerID` also not be present in the tracker, it will call the [`addPlayerToTracker`](addPlayerToTracker) function to initialize an entry for the `playerID`. Additionally should the `weaponID` not be present under the `playerID` in the tracker, it will call the [`addPlayerWeaponToTracker`](addPlayerWeaponToTracker) function to initialize an entry for the `weaponID`.

This function will create a new attribute under the `weaponID` table present in the `playerID` table which is present in the `playerTracker` table. This new attribute will have a key of the `attribID` and a value of `attribVal`

### Implementation
```Squirrel 
function addPlayerWeaponAttributeToTracker(playerID, weaponID, attribID, attribVal)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(!(weaponID in playerTracker[playerID])) addPlayerWeaponToTracker(playerID, weaponID);
    playerTracker[playerID][weaponID][attribID] <- attribVal;
}
```