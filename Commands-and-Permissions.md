### Tips
- **You can use /hs instead of /hubselector**  
- **You can use `*` instead of hub name using `/hub` command to teleport to random hub.** It's usefull
- You can use `*` to give access to all permissions from a category. For example `hub.command.*` will give access to all permissions from subcategory `commands`, and `hub.*` will give access to all plugin permissions.
- Player who has the `hub.choose.others` permission automatically also gets `hub.choose` permission. You don't have to add them both. The same applies to `hub.command.menu` and `hub.command.menu.others` permissions.

## Basic
| Command | Description | Permission |
| - | - | - |
| `/hub` | Teleport to hub | `-`|
| `/hub <hub>` | Teleport to specified hub | `hub.choose` |
| `/hub <hub> <player>` | Teleport specified player to specified hub. <br> You can use `*` instead of hub name <br> to teleport player to random hub. | `hub.choose.others` |
| `-` | Join vip hubs | `hub.vip` |

## Staff
| Command | Description | Permission |
| - | - | - |
| `-` | Gives access to all staff commands | `hub.command.*` |
| `/hs help` | Display help page | `hub.command.help` |
| `/hs reload` | Reload the plugin | `hub.command.reload` |
| `/hs setname <hub> <name>` | Change hub's name | `hub.command.setname` |
| `/hs setslots <hub> <slots>` | Change hub's slots | `hub.command.setslots` |
| `/hs setactive <hub> <true/false>` | Change hub's state | `hub.command.setactive` |
| `/hs setvip <hub> <true/false>` | Change hub's vip state | `hub.command.setvip` |
| `/hs kick <hub>` | Kick all players from the hub | `hub.command.kick` |
| `/hs pausequeue <true/false>` | Pause or resume queue | `hub.command.pausequeue` |
| `/hs skipqueue <player>` | Make the player skip the queue | `hub.command.skipqueue` |
| `/hs menu` | Open hubs menu | `hub.command.menu` |
| `/hs menu <player>` | Open hubs menu for specified player | `hub.command.menu.others` |

## Bypasses
| Permission | Description |
| - | - |
| `hub.bypass.*` | Bypass all join limitations |
| `hub.bypass.full` | Join full hubs |
| `hub.bypass.inactive` | Join inactive hubs |
| `hub.bypass.cooldown` | Bypass join cooldown |
| `hub.bypass.queuepaused` | Bypass paused queue |
| `hub.bypass.commandblocker` | Bypass queue command blocker |
