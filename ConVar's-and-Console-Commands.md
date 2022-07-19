## ZContracts ConVar's

| ConVar | Default Value | Description |
| :---: | :---: | :---: |
| `zc_database_update_time` | `"30"` | "How long to wait before sending Contract updates to the database for all players." |
| `zc_updates_per_second` | `"4"` | "How many objective updates to process per second." |
| `zc_display_hud_messages` | `"1"` | "If enabled, players will see a hint-box in their HUD when they gain progress on their Contract or an Objective." |
| `zc_schema_search_path` | `"configs/zcontracts"` | "The path, relative to the `"sourcemods/"` directory, to find Contract definition files. Changing this Value will cause a reload of the Contract schema." |
| `zc_schema_required_ext` | `".txt"` | "The file extension that Contract definition files must have in order to be considered valid. Changing this Value will cause a reload of the Contract schema." |
| `zc_schema_disabled_path` | `"configs/zcontracts/disabled"` | "If a search path has this string in it, any Contract's loaded in or derived from this path will not be loaded. Changing this Value will cause a reload of the Contract schema." |
| `zc_print_query_info` | `"0"` | "If enabled, queries will print to the console when they're about to be sent to the datbase. Mainly used for debugging." | 