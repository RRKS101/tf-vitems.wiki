This function returns the value of a meta attribute under a weapon, should the `metaKey` not be present then the function will return null.

### Implementation
```Squirrel
function getPlayerWeaponMetaAttribute(playerID, weaponID, metaKey)
{
    local metaAttribs = getPlayerWeaponAttribute(playerID, weaponID, "metaAttribs");
    if (metaKey in metaAttribs) return metaAttribs[metaKey];
    return null;
}
```