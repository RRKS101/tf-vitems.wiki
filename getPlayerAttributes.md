This function is intended to be used by the end-user. This function will check if the `playerID` is present within `playerTracker`, if it is not it will call [`addPlayerToTracker`](addPlayerToTracker) to create a new instance. 

This function will return a reference to the table under the `playerID`, i.e; All attributes relative to the player and their weapons as well as relevant config properties such as [`"RemoveAttribsOnDeath"`](vitems_default_RemoveAttribsOnDeath)

### Implementation
```Squirrel
function getPlayerAttributes(playerID)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    return playerTracker[playerID];
}
```