## ZContracts Player Commands
| Command | Description |
| :---: | :---: |
| `sm_contract`, `sm_contracts`, `sm_c`, `sm_zc` | Opens the Contracker, or if active, a description of the active Contract. |
| `sm_cpref`, `sm_zcpref` | Opens a menu of client preferences. |
| `sm_zchelp`, `sm_chelp` | Opens a help panel. |

## ZContracts ConVars

| ConVar | Default Value | Description |
| :---: | :---: | :---: |
| `zc_schema_search_path` | "configs/zcontracts" | "The path, relative to the "sourcemods/" directory, to find Contract definition files. Changing this value will cause a reload of the Contract schema."
| `zc_schema_required_ext` | ".txt" | "The file extension that Contract definition files must have in order to be considered valid. Changing this value will cause a reload of the Contract schema."
| `zc_schema_disabled_path` | "configs/zcontracts/disabled" | "If a search path has this string in it, any Contract's loaded in or derived from this path will not be loaded. Changing this value will cause a reload of the Contract schema."
| `zc_database_retry_time` | 30 |"If a connection attempt to the database fails, reattempt in this amount of time."
| `zc_database_update_time` | 30 |"How long to wait before sending Contract updates to the database for all players.
| `zc_database_max_failures` | 3 |"How many database reconnects to attempt. If the maximum value is reached, the plugin exits."
| `zc_updates_per_second` | 8 |"How many objective updates to process per second."
| `zc_display_hud_messages` | 1 |"If enabled, players will see a hint-box in their HUD when they gain progress on their Contract or an Objective."
| `zc_play_sounds` | 1 |"If enabled, sounds will play when interacting with the Contracker and when progress is made when a Contract is active."
| `zc_display_hud_progress` | 1 | "If enabled, players will see text on the right-side of their screen displaying Contract progress."
| `zc_bot_contracts` | 0 | "If enabled, bots will be allowed to select Contracts. They will automatically select a new Contract after completion."
| `zc_repeatable_contracts` | 0 | "If enabled, a player can choose to select a completed Contract and reset its progress to complete it again."
| `zc_autoreset_completed_contracts` | 0 | "If enabled, when a Contract is completed, its progress will automatically be reset so the player can complete it again."

## ZContracts Admin Commands
| Command | Arguments | Admin Flag | Description |
| :---: | :---: | :---: | :---: |
| `sm_setcontract` | `<target>, <uuid>` | ADMFLAG_KICK | Set the Contract of a client(s). Does not take Contract requirements into consideration. |
| `sm_setcontractprogress` | `<target>, <uuid>, <value>` | ADMFLAG_BAN | Sets the progress of a clients Contract in the database. |
| `sm_setobjectiveprogress` | `<target>, <uuid>, <objective_id> <value>` | ADMFLAG_BAN | Sets the progress of a clients Contract Objective in the database. |
| `sm_triggerevent` | `<target>, <event>, <value>` | ADMFLAG_BAN | Triggers a Contracker event for a client. |
| `sm_savecontract` | `<target>` | ADMFLAG_KICK | Saves the active Contract of a client to the database. |
| `zc_reload` | N/A | ADMFLAG_ROOT| Reloads all Contracts. |
| `zc_connect` | N/A | ADMFLAG_ROOT| Reconnects to the database. |