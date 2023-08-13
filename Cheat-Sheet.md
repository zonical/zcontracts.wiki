## Native Restrictions
| Key      | Accepted Values |
| ----------- | ----------- |
| `"map_restriction"` | Partial or complete map name (e.g `pl_upward`) |
| `"team_restriction"`| Implemented for each game differently. Aliases and team numbers should be supported |
| `"contract_start_unixtime"`| A UNIX timestamp for the start of a Contract being unlocked |
| `"contract_end_unixtime"`| A UNIX timestamp for the end of a Contract being unlocked |
| `"active_weapon_slot"`| Slot of the weapon being held by the player (e.g `primary`) |
| `"active_weapon_name"`| Economy name of the weapon being held by the player (check `items_game.txt`) |
| `"active_weapon_classname"`| Classname of the entity that represents the weapon being held by the player (check `items_game.txt`) |
| `"active_weapon_itemdef"`| Item definition index of the entity that represents the weapon being held by the player (check `items_game.txt`) |
| `"inventory_item_name"`| Economy name of the weapon in the players inventory (check `items_game.txt`) |
| `"inventory_item_classname"`| Classname of the entity that represents the weapon in the players inventory (check `items_game.txt`) |
| `"inventory_item_itemdef"`| Item definition index of the entity that represents the weapon bin the players inventory (check `items_game.txt`) |
| `"classes"` | See Including Class Restrictions |

## Basic, Barebones Contract
The minimum setup required for a Contract: a name, directory, maximum progress and at least one objective.
```vdf
"Contract"
{
	"{42c93235-93d5-4f4f-a73f-b8c011c7c917}"
	{
		"name"		"Basic, Barebones"
		"directory"	"root"
		"type"		"2"
		"maximum_cp"	"50"
		
		"objectives"
		{
			"1"
			{
				"description"		"Kill a player."
				"infinite"		"1"
				
				// How many points should we give for successfully doing this objective?
				"award"			"2"
				
				// The events that this objective looks out for.
				"events"		
				{
					"CONTRACTS_PLAYER_KILL"
					{
						// What this event should do.
						"type"		"increment"
						
						// How many times does this event need to trigger to add points?
						"threshold"	"1"	
					}
				}
			}
		}
	}
}
```

## Objective with limited uses
Adds a limit to how many times an objective can be fired using the `maximum_uses` key.
```vdf
"1"
{
	"description"		"Score 10 points in a single life."
				
	// How many times can we complete this objective?
	"maximum_uses"		"4"

	// How many points should we give for successfully doing this objective?
	"award"			"15"
				
	// The events that this objective looks out for.
	"events" {...}
}
```

## Event with a Timer
```vdf
"1"
{
	"description"		"Kill three players within 10 seconds."
	"infinite"		"1"
				
	// How many points should we give for successfully doing this objective?
	"award"			"2"
				
	// The events that this objective looks out for.
	"events"		
	{
		"CONTRACTS_PLAYER_KILL"
		{
			// What this event should do.
			"type"		"increment"
						
			// How many times does this event need to trigger to add points?
			"threshold"	"3"

			"timer"
			{
				"time"	"10.0"
			}
	
		}
	}
}
```

## Including Class Restrictions
By default, all classes are set to zero. They must be explicitly set to one in the `classes` section so a class can complete the Contract.
```vdf
"Contract"
{
	"{42c93235-93d5-4f4f-a73f-b8c011c7c917}"
	{
		"name"		"Including Class Restrictions"
		"classes"
		{
			"soldier"	"1"
			"pyro"		"1"
			"heavy"		"1"
			"engineer"	"1"
			"scout"		"1"
			"demoman"	"1"
			"sniper"	"1"
			"medic"		"1"
			"spy"		"1"
		}
		...
	}
}

```