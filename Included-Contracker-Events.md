## Base Events (across TF2 & CS:GO)
| Event Name | Value | Description |
| :---: | :---: | :---: |
| `CONTRACTS_PLAYER_KILL` | `1` | Sent to a client when they kill another client. |
| `CONTRACTS_PLAYER_DEATH` | `1` | Sent to a client when they get killed by another client. |
| `CONTRACTS_PLAYER_ASSIST_KILL` | `1` | Sent to a unique client who assisted in killing another client. |
| `CONTRACTS_PLAYER_DEAL_DAMAGE` | Various | Sent to a client who deals damage. This event is sent every three seconds if the player has dealt any damage to prevent lag. |
| `CONTRACTS_PLAYER_TAKE_DAMAGE` | Various | Sent to a client who deals damage. Similar to `CONTRACTS_PLAYER_DEAL_DAMAGE`, this event is sent every three seconds if the player has taken any damage to prevent lag. |
| | | |
| `CONTRACTS_GAME_WIN_ROUND` | `1` | Sent to all clients on the winning team of a round. |
| `CONTRACTS_GAME_LOSE_ROUND` | `1` | Sent to all clients on the losing team of a round. |

## Team Fortress 2 Events
| Event Name | Value | Description |
| :---: | :---: | :---: |
| `CONTRACTS_TF2_CAPTURE_POINT` | `1` | Sent to a client when they capture a Control Point. |
| | | |
| `CONTRACTS_TF2_PL_ESCORT` | `1` | Sent to clients in the team pushing the Payload cart. |