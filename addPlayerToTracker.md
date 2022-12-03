This function is called automatically if an operation involving the `playerID` is performed and the player is not present in the tracker. 
It will initialize an entry in the tracker. This entry will be a table containing two values, the first has a key of the `playerID` and a value of another table that holds all attributes applied to the players body and the second value will have a key of "RemoveAttribsOnDeath" and will be set to [`vitems_default_RemoveAttribsOnDeath`](vitems_default_RemoveAttribsOnDeath) which by default is `false`.

No check is currently performed to check if the player is already registered, it is recommended to leave this function alone unless you know what you are doing. There should not even be a need for you to call it!

### Implementation
```Squirrel
function addPlayerToTracker(playerID)
{
    playerTracker[playerID] <- {};
    playerTracker[playerID][playerID] <- {}
    playerTracker[playerID]["metaAttribs"] <- {};
    playerTracker[playerID]["metaAttribs"]["RemoveAttribsOnDeath"] <- vitems_default_RemoveAttribsOnDeath
}
```
