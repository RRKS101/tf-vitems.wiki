This function is similar to [`removePlayerWeaponAttribute`](removePlayerWeaponAttribute), however it will also remove the specified attribute from the weapon entity as well as the cache and is **STRONGLY** recommended over it unless you know what you are doing. 

**YOU SHOULD NEVER USE THIS FUNCTION** to remove meta attributes, use [`removePlayerWeaponAttribute`](removePlayerWeaponAttribute) for that purpose. 

The function takes a `player` entity reference/instance, a `weaponID` and an `attribID`. The attribID is a numerical ID that can be determined [here](https://wiki.teamfortress.com/wiki/List_of_item_attributes).

### Implementation
```Squirrel
function removePlayerAttribute(player, weaponID, attribID)
{
    if(weaponID == "metaAttribs") return;

    local attribName = convertIDToName(attribID);
    if(attribName == null) { warn("AttribID did not have an existing AttribName, and therefore could not be added/removed"); return; }

    local playerID = player.GetScriptId();
    if (playerID == null) { warn("A Player Doesn't Have An ID?"); return; }

    local playerAttribs = getPlayerAttributes(playerID);
	if (playerAttribs == null) { warn("A Player Did Not Have Any Attributes"); return; }

    local weapon = Entities.FindByClassnameWithin(null, "tf_weapon_*", player.GetOrigin(), 50);
    if(weapon == null) return;


    if(playerID == weaponID)
    {
        player.RemoveCustomAttribute(attribName);
    }
    else
    {
        while(weapon)
        {
            if(weapon.GetOwner() != null)
            {
                if(weapon.GetOwner().GetScriptId() == playerID && (weapon.GetScriptId() == weaponID || weaponID == null))
                {
                    if(weapon.GetScriptId() in playerAttribs)
                    {
                        if(attribID in playerAttribs[weapon.GetScriptId()])
                        {
                            if(attribID == "metaAttribs") continue;
                            weapon.RemoveAttribute(attribName);
                        }
                    }
                }
            }

            weapon = Entities.FindByClassnameWithin(weapon, "tf_weapon_*", player.GetOrigin(), 50);
        }
    }

    removePlayerWeaponAttribute(player.GetScriptId(), weaponID, attribID);
}
```