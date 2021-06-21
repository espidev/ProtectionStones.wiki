Some commands have extra permissions. Please be sure to check out the [[permissions]] page for more details about them.

| Command | Permission | Description |
| --------------- |:-----------:|:-----------|
| `/ps get [block]` | protectionstones.get | Get a protection stone. Can be charged with currency set in the config (requires Vault) |
| `/ps give [block] [player] [amount (optional)]` | protectionstones.give | Give a protection stone to another player as admin (free). |
| `/ps info members\|owners\|flags` | protectionstones.info | Use this command inside a ps region to see more information about it. |
| `/ps add\|remove [playername]` | protectionstones.members | Use this command to add or remove a member of your protected region. Add -a (`/ps add -a [name]` to add to all regions you own. |
| `/ps addowner\|removeowner [playername]` | protectionstones.owners | Use this command to add or remove an owner of your protected region. |
| `/ps flag [flag] [value\|null\|default]` | protectionstones.flags | Allows players to set their region flags. |
| `/ps rent [lease\|rent\|stopleasing\|stoprenting]` | protectionstones.rent | Allows players to lease out their own regions, and rent other regions. |
| `/ps tax` | protectionstones.tax | Allows players to pay and manage tax payments. |
| `/ps buy` | protectionstones.buysell | Buy the region you are currently in. |
| `/ps sell [price\|stop]` | protectionstones.buysell | Sell the region you are currently in. | 
| `/ps hide` | protectionstones.hide | Use this command to hide your protectionstones block. |
| `/ps unhide` | protectionstones.unhide | Use this command to unhide your protectionstones block. |
| `/ps setparent [region\|none]` | protectionstones.setparent | Set the region you are in to inherit properties from another region you own [[https://worldguard.enginehub.org/en/latest/regions/priorities/]] |
| `/ps name [name\|none]` | protectionstones.name | Nickname your region to help identify it easily. |
| `/ps home [name/id (optional)]` | protectionstones.home | Teleports you to one of your owned protected regions. |
| `/ps sethome` | protectionstones.sethome | Set the home location of an owned region. |
| `/ps tp [id/player] [num (optional)]` | protectionstones.tp | Teleports you to a region, or one of a given player's regions. |
| `/ps toggle\|on\|off` | protectionstones.toggle | Use this command to turn on or off placement of protection stones blocks for yourself. |
| `/ps view` | protectionstones.view | Use this command to view the region's boundaries. |
| `/ps unclaim` | protectionstones.unclaim | Use this command to pickup a placed protection stone and remove the region. |
| `/ps priority [number\|null]` | protectionstones.priority | Use this command to set your region's priority. |
| `/ps region [list\|remove\|disown] [player]` | protectionstones.region | This is an administrative command, not recommended to be given to players. Use this command to find information or edit other players' (or your own) protected regions. |
| `/ps list [playername (optional)]` | protectionstones.list | List the regions you or another player owns. |
| `/ps count [playername (optional)]` | protectionstones.count | Count the number you or another player owns. |
| `/ps merge` | protectionstones.merge | Merge the region you are in into a neighbouring region. |

## Admin Commands

| Command | Permission | Description |
| --------------- |:-----------:|:-----------|
| `/ps admin help` | protectionstones.admin | Shows the help menu. |
| `/ps admin version` | protectionstones.admin | Show the version number of the plugin. |
| `/ps admin hide\|unhide` | protectionstones.admin | Hide or unhide all of the protection stone blocks in the world you are in. |
| `/ps admin cleanup remove [-t typealias (optional)] [days] [world (console)]` | protectionstones.admin | Remove inactive players that haven't joined within the last [days] days from protected regions in the world you are in (or specified). Then, remove any regions with no owners left. |
| `/ps admin cleanup disown [-t typealias (optional)] [days] [world (console)]` | protectionstones.admin | Remove inactive players that haven't joined within the last [days] days from protected regions in the world you are in (or specified). |
| `/ps admin flag [world] [flag] [value\|null\|default]` | protectionstones.admin | Set a flag for all protection stone regions in a world. |
| `/ps admin lastlogon [player]` | protectionstones.admin | Get the last time a player logged on. |
| `/ps admin lastlogons` | protectionstones.admin | List all of the last logons of each player. |
| `/ps admin stats [player (optional)]` | protectionstones.admin | Show some statistics of the plugin. |
| `/ps admin recreate` | protectionstones.admin | Recreate all PS regions using radius set in config. |
| `/ps admin settaxautopayers` | protectionstones.admin | Add a tax autopayer for every region on the server that does not have one. |
| `/ps admin forcemerge [world]` | protectionstones.admin | Merge overlapping PS regions together if they have the same owners, members and flags. |
| `/ps admin changeblock [world] [fromblockalias] [toblockalias]` | protectionstones.admin | Change all of the PS blocks of a block type to a different block. Both blocks must be configured in config. |
| `/ps admin changeregiontype [world] [fromblocktype] [toblocktype]` | protectionstones.admin | Change the internal type of all PS regions of a certain type. Useful for error correction. |
| `/ps admin fixregions` | protectionstones.admin | Use this command to correct errors for all of the PS regions in a world. Useful if you have issues with the plugin. |
| `/ps admin debug` | protectionstones.admin | Toggles debug mode in the plugin. |
| `/ps reload` | protectionstones.admin | Reload the plugin with settings from the config. |
