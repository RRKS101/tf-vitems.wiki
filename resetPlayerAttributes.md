This function is NOT intended to be used by the end-user. This function will check if the provided `playerID` exists, and if it does not, it will return null.

This function will remove all weapon attributes from the cache by emptying all weapon tables. It is worth noting that meta-attributes such as [`RemoveAttribsOnDeath`](vitems_default_RemoveAttribsOnDeath) will be ignored, custom meta-attributes are currently not supported, however at some point will be added. 

**PLEASE NOTE** that this function does not apply the effects to the player or their weapons and calling [`applyPlayerAttributes`](applyPlayerAttributes) WILL NOT DO ANYTHING as there will be no attributes to apply. Please call [`removeAllPlayerAttributes`](removeAllPlayerAttributes) instead! It will handle cleaning up the attribute tables for you!

### Implementation
```Squirrel
function resetPlayerAttributes(playerID)
{
    if(!(playerID in playerTracker)) return false;
    foreach(k,item in playerTracker[playerID])
    {
        if(k == "metaAttribs") continue;
        playerTracker[playerID][k] <- {};
    }
    return true;
}
```