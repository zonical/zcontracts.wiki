* `"name"` - String of the Contract's display name.
* `"directory"` - String value of what folder this Contract will be in the Contracker menu. This must include "root" at the beginning and uses forward-slashes to define folders. Do not put a forward slash at the end of the directory. 
    > Example: `"root/offense"`
* `"type"` - Integer value of the type of Contract. A value of `"1"` uses Objective Progress and a value of `"2"` uses Contract Progress.
* `"maximum_cp"` - If `"type"` is set to Contract (`"2"`), this Integer value represents the maximum amount of points that can be earned for this Contract. Omitting this key or using Objective (`"1"`) will disable this feature.
* `"no_multiply"` - If set to `"1"`, CP will not be multiplied when an Objective is triggered. Because of the combine-event logic, there is a chance that the value passed to ProcessLogicForContractObjective() may be over the threshold. By default, the award is multiplied by the value to reflect the events that were combined together (e.g 3 kills for 1 CP awards 3CP). Omitting this key will use the default logic.
* `"weapon_name_restriction"` _**NOT IMPLEMENTED**_
* `"weapon_itemdef_restriction"` - Integer value of the weapon item-definition index that can trigger this Contract. Particularly useful for TF2 Contracts. Omitting this key will disable this restriction.
* `"weapon_classname_restriction"` - String value of the weapon classname that can trigger this Contract. Omitting this key will disable this restriction.
* `"map_restriction"` - String value of the map that can trigger this Contract. This can accept partial map names. Omitting this key will disable this restriction.
    > Example: `"pl_upward"`, `"ctf_"`, `"cp_steel_v123"`
* `"classes"` - TF2 only section to determine which classes can trigger this Contract. The name of each class must be inserted into the list with a `"1"` to represent true. If a class is omitted or has a value of `"0"`, that class will not trigger the Contract.
    > Example:
    ```
    "classes"
    {
        "soldier"     "1"
        "pyro"        "1"
        "heavy"       "1"
        "engineer"    "1"
        "scout"       "1"
        "demoman"     "1"
        "sniper"      "1"
        "medic"       "1"
        "spy"         "1"
    }
    ```
* `"team_restriction"` - String value to determine which team can trigger this Contract. Omitting this key will disable this restriction. There is a list of accepted values for TF2 and CSGO.
    * For TF2: `red`, `blu`, `blue`
    * For CSGO: `t`, `terrorists`, `ct`, `counterterrorists`, `counter-terrorists`
* `"objectives"` A section with a list of Objectives for the Contract.
    * The name of each element inside this list does not matter. An ID is assigned to each Objective internally based on the order in the schema. This happens when all the Contracts are parsed. For convenience, use an integer value such as `"1"`.
    * `"description"` - String value of the Objective's display name. This is displayed in the Contracker and on the players HUD when the Objective is triggered (if enabled).
    * `"award"` - Integer value of how much CP to award towards the Contract or the Objective when the Objective is triggered.
    * `"no_multiply"` - If set to `"1"`, CP will not be multiplied when an Objective is triggered. Because of the combine-event logic, there is a chance that the value passed to ProcessLogicForContractObjective() may be over the threshold. By default, the award is multiplied by the value to reflect the events that were combined together (e.g 3 kills for 1 CP awards 3CP). Omitting this key will use the default logic.
    * `"infinite"` If set to `"1"`, this Objective can be triggered continuously. Omitting this key will disable this feature.
    * `"maximum_uses"` If `"infinite"` is set to `"0"` or omitted, this Objective can only be triggered a certain amount of times. Omitting this key when setting `"infinite"` to `"1"` will disable this feature.
    * `"maximum_cp"` If `"type"` is set to Objective (`"1"`), this Integer value represents the maximum amount of points that can be earned for this Objective. Omitting this key or using Contract (`"2"`) will disable this feature.
    * `"events"` A list of pre-defined events that triggers the Objective.
        * The name of each element inside this list must be the name of an Event. Events are defined in plugins.
        > Example: `"CONTRACTS_PLAYER_KILL"`
        * `"threshold"` - Integer value that will trigger the Event once reached. The threshold is added to by the value parsed from game events (e.g damage dealt).
        * `"type"` - String value to determine what this event will do when it reaches the threshold. There are two pre-defined values:
            * `"reset"` - Resets `"threshold"` for all Events in the Objective.
            * `"increment"` - Triggers Objective to increment progress.
        * `"timer"` - See Timers page.