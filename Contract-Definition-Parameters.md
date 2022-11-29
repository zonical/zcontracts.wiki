* `"name"` - String of the Contract's display name.
* `"directory"` - String value of what folder this Contract will be in the Contracker menu. This must include "root" at the beginning and uses forward-slashes to define folders. Do not put a forward slash at the end of the directory. 
    > Example: `"root/offense"`
* `"type"` - Integer value of the type of Contract. A value of `"1"` uses Objective Progress and a value of `"2"` uses Contract Progress.
* `"maximum_cp"` - Integer value of the maximum amount of points that can be earned for this Contract.
* `"weapon_name_restriction"` _**NOT IMPLEMENTED**_
* `"weapon_itemdef_restriction"` - Integer value of the weapon item-definition index that can trigger this Contract. Particularly useful for TF2 Contracts.
* `"weapon_classname_restriction"` - String value of the weapon classname that can trigger this Contract.
* `"map_restriction"` - String value of the map that can trigger this Contract. This can accept partial map names.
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
* `"team_restriction"` - String value to determine which team can trigger this Contract. If this field is omitted, any team can trigger this Contract. There is a list of accepted values for TF2 and CSGO.
    * For TF2: `red`, `blu`, `blue`
    * For CSGO: `t`, `terrorists`, `ct`, `counterterrorists`, `counter-terrorists`
* `"objectives`" A section with a list of objectives for this Contract.