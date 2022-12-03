This function will set meta attributes under a player to a specific value, and if the meta attribute does not exist, it will create it. These meta attributes are attributes that are not applied to the actual weapon entity or player entity but rather acts as a method of neatly storing flags for the library and other scripts to interpret. 

Internally in the library, meta attributes under the player take priority. e.g; if `RemoveAttribsOnDeath` is true for the player, then all attributes will be removed regardless of `RemoveAttribsOnDeath`'s value for the individual weapons. 

### Implementation
```Squirrel
function setPlayerMetaAttribute(playerID, metaKey, metaVal)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(metaKey in playerTracker[playerID]["metaAttribs"])
    {
        playerTracker[playerID]["metaAttribs"][metaKey] = metaVal;
    }
    else
    {
        playerTracker[playerID]["metaAttribs"][metaKey] <- metaVal;
    }
}
```