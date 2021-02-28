# Setup and Usage
Once installed, you can control the required and blacklisted mods for your server via the following commands.

`/wg [blacklist|required] add [<modId>] [<versionPredicate>]`

Adds a mod to either the blacklist or the required mods list.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required]` | Which list to add the given mod to | True |
| `[<modId>]` | The ID of the mod to add | True |
| `[<versionPredicate>]` | Allows you to blacklist/require specific versions of mods<br>`>=1.0.0`, `<2.0.0`, `1.6.2` for example | False |

<br>`/wg [blacklist|required] remove [<modId>]`

Removes a mod from either the blacklist or the required mods list.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required]` | Which list to remove the given mod from | True |
| `[<modId>]` | The ID of the mod to remove| True |

<br>`/wg [blacklist|required] get [<modId>]`

Gets the current blacklisted/required versions for the mod, if present.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required]` | Which list to query | True |
| `[<modId>]` | The ID of the mod to get info on | True |


<br>`/wg [blacklist|required] list`

Gets the current list of blacklisted/required versions of mods.

| Argument | Description | Required |
|-|-|-|
| `[blacklist\|required]` | Which list to query | True |