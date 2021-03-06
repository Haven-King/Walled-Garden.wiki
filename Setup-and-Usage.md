Once installed, you can control the required and blacklisted mods for your server via the following commands.

<br>

`/wg require_mods_that_add_blocks_and_items [true|false]`

Whether or not to automatically require mods that add blocks and items.

<br>

`/wg [blacklist|required|whitelist] add [<modId>] [<versionPredicate>]`

Adds a mod to either the blacklist or the required mods list.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required\|whitelist]` | Which list to add the given mod to | True |
| `[<modId>]` | The ID of the mod to add | True |
| `[<versionPredicate>]` | Allows you to blacklist/require/whitelist specific versions of mods<br>`>=1.0.0`, `<2.0.0`, `1.6.2` for example | False |

<br>`/wg [blacklist|required|whitelist] remove [<modId>]`

Removes a mod from either the blacklist, the required mods list, or the whitelist.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required\|whitelist]` | Which list to remove the given mod from | True |
| `[<modId>]` | The ID of the mod to remove| True |

<br>`/wg [blacklist|required|whitelist] get [<modId>]`

Gets the current blacklisted/required/whitelisted versions for the mod, if present.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required\|whitelist]` | Which list to query | True |
| `[<modId>]` | The ID of the mod to get info on | True |


<br>`/wg [blacklist|required|whitelist] list`

Gets the current list of blacklisted/required/whitelisted versions of mods.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required\|whitelist]` | Which list to query | True |