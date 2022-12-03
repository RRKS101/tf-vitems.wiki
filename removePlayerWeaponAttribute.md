This function is not intended for the end-user to use. It is preferable for most users to use [`removePlayerAttribute`](removePlayerAttribute).

This function will remove a specific attribute specified via `attribID` which is a number representing the [ID](https://wiki.teamfortress.com/wiki/List_of_item_attributes) of the attribute. 

This function DOES NOT remove the attribute from the entity! It only removes it from the cache, as such this function should only be called after removing the attribute from the entity either manually or by calling [`removePlayerAttribute`](removePlayerAttribute) which will automatically call `removePlayerWeaponAttribute` after it has removed the desired attribute from the weapon entity. 

### Implementation
```Squirrel
function removePlayerWeaponAttribute(playerID, weaponID, attribID)
{
    if(weaponID == "metaAttribs") return false;
    if(!(playerID in playerTracker)) return false;
    if(!(weaponID in playerTracker[playerID]) && weaponID != null) return false;
    if(!(attribID in playerTracker[playerID][weaponID])) return true;

    // If weaponID is null, remove all occurences of the attribute in the player's weapons and player
    if(weaponID == null)
    {
        foreach (wID,attribs in playerTracker[playerID]) 
        {
            if (wID == "metaAttribs") continue;
            if (attribID in attribs)
            {
                if(attribID == "metaAttribs") continue;
                playerTracker[playerID][wID].rawdelete(attribID);
            }
        }
    }
    else
    {
        playerTracker[playerID][weaponID].rawdelete(attribID);
    }

    return true;
}
```