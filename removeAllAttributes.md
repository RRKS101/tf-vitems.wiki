This function is intended to be used by the end-user. This function does have basic garbage input detection but do not rely on it.

This function takes a player reference/instance and will remove all attributes added to the player based on the player's entry in the `playerTracker` table. This function should be called to remove all attributes. A general single-remove function is yet to be added however it does have a high priority for addition to the library. 

There is a considerable amount of similar code between this function and [`applyPlayerAttributes`](applyPlayerAttributes) however this version uses [`entity.RemoveAttribute()`](https://developer.valvesoftware.com/wiki/List_of_TF2_Script_Functions#:~:text=to%20the%20entity-,RemoveAttribute,-void%20RemoveAttribute(string)) and calls [`resetPlayerAttributes`](resetPlayerAttributes) upon its completion, it might be possible to extract this common code however for now it is fine. 

### Implementation
```Squirrel
function removeAllAttributes(player)
{
    local playerID = player.GetScriptId();
    if (playerID == null) { warn("A Player Doesn't Have An ID?"); return; }

    local playerAttribs = getPlayerAttributes(playerID);
	if (playerAttribs == null) { warn("A Player Did Not Have Any Attributes"); return; }

    // Remove Weapon Attributes
    local weapon = Entities.FindByClassnameWithin(null, "tf_weapon_*", player.GetOrigin(), 50);
    if(weapon == null) return;
    
    while(weapon)
    {
        if(weapon.GetOwner() != null)
        {
            if(weapon.GetOwner().GetScriptId() == playerID)
            {
                if(weapon.GetScriptId() in playerAttribs)
                {
                    foreach (attrib,val in playerAttribs[weapon.GetScriptId()]) 
                    {
                        if(attrib == "metaAttribs") continue;
                        local attribName = convertIDToName(attrib);
                        if (attribName != null)
                        {
                            weapon.RemoveAttribute(attribName);
                        }
                    }
                }
            }
        }

        weapon = Entities.FindByClassnameWithin(weapon, "tf_weapon_*", player.GetOrigin(), 50);
    }

    // Remove Player Attributes
    foreach (attrib,val in playerAttribs[playerID]) 
    {
        if(attribID == "metaAttribs") continue;
        local attribName = convertIDToName(attrib);
        if (attribName != null)
        {
            player.RemoveCustomAttribute(attribName);
        }
    }

    // Remove Attributes From Tracker
    resetPlayerAttributes(playerID);
}
```