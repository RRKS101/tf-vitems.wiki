This function returns the value of a meta attribute under a player, should the metaKey not be present then the function will return null.

### Implementation
```Squirrel
function getPlayerMetaAttribute(playerID, metaKey)
{
    local metaAttribs = getPlayerAttributes(playerID)["metaAttribs"];
    if(metaKey in metaAttribs) return metaAttribs[metaKey];
    return null;
}
```