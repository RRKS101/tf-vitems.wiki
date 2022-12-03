This function will set meta attributes under a weapon to a specific value, and if the meta attribute does not exist, it will create it. These meta attributes are attributes that are not applied to the actual weapon entity or player entity but rather acts as a method of neatly storing flags for the library and other scripts to interpret. 

### Implementation
```Squirrel
function setPlayerWeaponMetaAttribute(playerID, weaponID, metaKey, metaVal)
{
    if(!(playerID in playerTracker)) addPlayerToTracker(playerID);
    if(!(weaponID in playerTracker[playerID])) addPlayerWeaponToTracker(playerID, weaponID);
    if(metaKey in playerTracker[playerID][weaponID]["metaAttribs"])
    {
        playerTracker[playerID][weaponID]["metaAttribs"][metaKey] = metaVal;
    }
    else
    {
        playerTracker[playerID][weaponID]["metaAttribs"][metaKey] <- metaVal;
    }
}
``` 