# Commands and Permissions

## Permission Packs
These are groups of permissions so that you don't have to go through all these permissions and set it manually :)
| PermPack | Permissions | Description |
|----------|-------------|-------------|
| `bedwars.permpack.player` | `bedwars.command`, `bedwars.list`, `bedwars.join`, `bedwars.leave`, `bedwars.list` | Grant all permissions recommended for all players |
| `bedwars.permpack.staff` | `bedwars.permpack.player`, `bedwars.start`, `bedwars.stop` | Grant all permissions recommended for staff |
| `bedwars.permpack.admin` | `bedwars.permpack.staff`, `bedwars.reload`, `bedwars.setup`, `bedwars.info` | Grant all permissions recommended for players who make the game |

## Commands and Permissions list

**Command: /bedwars or /bw**
| Command | Description | Permission |
|---------|-------------|------------|
| `/bedwars help [page]` | Show this help menu | `bedwars.command` |
| `/bedwars list` | List bedwars maps and games | `bedwars.list` |
| `/bedwars stats [player]` | See someone's statistics | `bedwars.statistics` |
| `/bedwars join <name>` | Join a bedwars game | `bedwars.join` |
| `/bedwars quickjoin` | Quickly a bedwars game | `bedwars.join` |
| `/bedwars leave` | Leave a bedwars game | `bedwars.leave` |
| `/bedwars reload` | Reload the plugin's config files | `bedwars.reload` |
| `/bedwars create` | Create a new bedwars game | `bedwars.setup` |
| `/bedwars delete <name>` | Delete a bedwars game | `bedwars.setup` |
| `/bedwars save [name]` | Save a bedwars game | `bedwars.setup` |
| `/bedwars start [name]` | Start a bedwars game | `bedwars.start` |
| `/bedwars stop [name]` | Stop a bedwars game | `bedwars.stop` |
| `/bedwars lobby [disable]` | Set or disable the main lobby | `bedwars.setup` |
| `/bedwars edit <name>` | Prevents a bedwars game from being started (used when editing.permission) | `bedwars.setup` |
| `/bedwars info <name>` | See information about a bedwars game | `bedwars.info` |
| `/bedwars setup [name] ready` | Detects if the game can be saved | `bedwars.setup` |
| `/bedwars setup [name] lobby` | Set the lobby location | `bedwars.setup` |
| `/bedwars setup [name] spec` | Set the spectator spot | `bedwars.setup` |
| `/bedwars setup [name] minplayers [min]` | Set the minimum players | `bedwars.setup` |
| `/bedwars setup [name] maxplayers [max]` | Set the maximum players | `bedwars.setup` |
| `/bedwars setup [name] shop add [tp/teleport]` | Set the villager being looked at as a shop, if teleport/tp arg is set, then the villager will teleport to you | `bedwars.setup` |
| `/bedwars setup [name] shop remove` | Removes the villager being looked at as a shop | `bedwars.setup` |
| `/bedwars setup [name] upgrades add [tp/teleport]` | Set the villager being looked at as an upgrade shop, if teleport/tp arg is set, then the villager will teleport to you | `bedwars.setup` |
| `/bedwars setup [name] upgrades remove` | Removes the villager being looked at as an upgrade shop | `bedwars.setup` |
| `/bedwars setup [name] spawner add <iron/gold/diamond/emerald>` | Add a spawner | `bedwars.setup` |
| `/bedwars setup [name] spawner remove` | Removes a spawner within 5 blocks | `bedwars.setup` |
| `/bedwars setup [name] team` | Get the current teams | `bedwars.setup` |
| `/bedwars setup [name] team add <color>` | Create a team, with the spawn at your location | `bedwars.setup` |
| `/bedwars setup [name] team remove <color>` | Remove a team | `bedwars.setup` |
| `/bedwars setup [name] bed add <color>` | Set the bed of the team color of the bed you are standing on | `bedwars.setup` |
| `/bedwars setup [name] bed remove <color>` | Unsets the bed of the team color | `bedwars.setup` |