This function is intended to be used by the end-user. This function does have basic garbage input detection but do not rely on it. 

This function takes a player reference/instance and will apply all attributes relevant to the player's ID currently in the `playerTracker` table. 
This function should be called to flush all changes made to the cache onto the player. 

### Implementation
```Squirrel
function applyPlayerAttributes(player)
{
    local playerID = player.GetScriptId();
    if (playerID == null) { warn("A Player Doesn't Have An ID?"); return; }

    local playerAttribs = getPlayerAttributes(playerID);
	if (playerAttribs == null) { warn("A Player Did Not Have Any Attributes"); return; }

    // Add Weapon Attributes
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
                            weapon.AddAttribute(attribName, val, -1);
                        }
                    }
                }
            }
        }

        weapon = Entities.FindByClassnameWithin(weapon, "tf_weapon_*", player.GetOrigin(), 50);
    }

    // Add Player Attributes
    foreach (attrib,val in playerAttribs[playerID]) 
    {
        if(attrib == "metaAttribs") continue;
        local attribName = convertIDToName(attrib);
        if (attribName != null)
        {
            player.AddCustomAttribute(attribName, val, -1);
        }
    }
}
```