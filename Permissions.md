By default, no permissions are given (except for op).

| Permission | Description | Recommended to be given to players |
|------------|-------------|:-:|
| protectionstones.create | Protect a region by placing a ProtectionStones block. | Yes |
| protectionstones.destroy | Allow players to remove their own protected regions (block break). | Yes |
| protectionstones.merge | Allow players to merge their regions with other regions they own. | Yes |
| protectionstones.unclaim | Allow players to unclaim their region using `/ps unclaim`. | Yes |
| protectionstones.unclaim.remote | Allow players to unclaim their regions using `/ps unclaim [region-id]` | No |
| protectionstones.view | Allows players the use of `/ps view`. | Yes |
| protectionstones.view.others | Allows players the use of `/ps view` in unowned regions. | Yes |
| protectionstones.info | Allows players the use of `/ps info`. | Yes |
| protectionstones.info.others | Allows players the use of `/ps info` in unowned regions. | Yes |
| protectionstones.get | Allows players the use of `/ps get`. | No, unless a price is set on each PS |
| protectionstones.give | Allows players the use of `/ps give` (give protectionstones to others as admin). | No |
| protectionstones.count | Allows players the use of `/ps count`. | Yes |
| protectionstones.count.others | Allows players the use of `/ps count [player]`. | Yes |
| protectionstones.list | Allows players the use of `/ps list`. | Yes |
| protectionstones.list.others | Allows players the use of `/ps list [player]` | No |
| protectionstones.hide | Allows players to hide their protectionstones block. | Yes |
| protectionstones.unhide | Allows players to unhide their protectionstones block. | Yes |
| protectionstones.setparent | Allows access to `/ps setparent`. | Yes |
| protectionstones.setparent.others | Allow players to set their region to inherit properties from other regions they don't own. | No |
| protectionstones.name | Access to the `/ps name` command. | Yes |
| protectionstones.home | Access to the `/ps home` command. | Yes |
| protectionstones.sethome | Access to the `/ps sethome` command. | Yes |
| protectionstones.tp | Access to `/ps tp` command. | No |
| protectionstones.tp.bypasswait | Bypass the wait time set in the config for `/ps home` and `/ps tp`. | No |
| protectionstones.tp.bypassprevent | Bypass `prevent_teleport_in` option in config. | No |
| protectionstones.priority | Allows players to set their region's priority. | No |
| protectionstones.owners | Allows players to add or remove region owners (`/ps addowner` & `/ps removeowner`). Allows players to use `/ps info owners` command. | Yes |
| protectionstones.members | Allows players to add or remove region members  (`/ps add` & `/ps remove`). Allows players to use `/ps info members` command. | Yes |
| protectionstones.flags | Allows players to set their region flags. | Yes |
| protectionstones.flags.edit.[flag] | Set the permission to false for a flag (ex. protectionstones.flags.edit.tnt) so that players cannot edit the flag with /ps flag even if it is on the "allowed_flags" list. | |
| protectionstones.buysell | Allows players to use `/ps buy` and `/ps sell`. | Yes |
| protectionstones.tax | Allows players to access `/ps tax` commands. | Yes |
| protectionstones.rent | Allows players to use `/ps rent`. | Yes |
| protectionstones.toggle | Allows players to toggle ProtectionStones placement for their self. | No |
| protectionstones.region | Allows players to use the `/ps region` commands. | No |
| protectionstones.adjacent.x | Sets the number of non-adjacent regions players can have if `regions_must_be_adjacent` is true. Unlimited with -1. | |
| protectionstones.admin | This permission allows users to override all ProtectionStones regions and use `/ps admin` and `/ps reload`. | No |
| protectionstones.limit.x | Replace x with a limit for the number of players' placed protection stones (includes regions they are added as an owner of). If you don't want a limit, do not give this permission. x can only be replaced with an integer number. | |
| protectionstones.limit.alias.x | Replace alias with the protection block alias and x with the limit of that protection block the player can place. If you don't want a limit, do not give this permission. x can only be replaced with an integer number. | |
| protectionstones.superowner | Allows players to override region permissions, and use ps commands without being the owner of a region. | No |