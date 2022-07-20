By default, ZContracts comes with some sample Contracts to serve as a guide for server operators on how to create their own Contracts. This is a complete guide on how to create your own Contract with explanations of all the logic and different values.

# Section 1: Creating a basic Contract
This section will focus on creating a Contract for TF2 with two objectives:
1. To kill a player.
2. Killing three players in one life.

## Step 1: Deciding the progression style
There are two primary styles of progression for Contracts: **Contract-Style** and **Objective-Style**. 
- **Contract-Style** progression is based on TF2 Contracts. The Contract has one progress bar with a maximum amount of CP. 
   - When a player triggers an Objective, the reward is added to the Contract's progress bar.
   - Objectives track the amount of times they have been triggered with a maximum defined per Objective.
   - Objectives can be set to fire infinitely with no trigger-cap. 
   - The player does not need to complete all Objectives to finish the Contract.
   - The player cannot complete any Objectives once the Contract is complete. 
   - The Contract is complete when its progress bar is full. 
- **Objective-Style** progression is based on a more traditional quest system. Each Objective has one progress bar with a maximum amount of CP.
   - When a player triggers an Objective, the reward is added to the Objective's progress bar.
   - An Objective cannot have infinite progress.
   - An Objective is complete when its progress bar is full.
   - The player must complete all Objectives to complete a Contract.

For this basic Contract tutorial, we will use both styles of progression.

## Step 2: Basic Contract information
Navigate to your Contracts directory (default: `configs/zcontracts`) and create a new file ending with the allowed extension (default: `.txt`). Every Contract has a few required properties:
- A *universal-unique-identifier* (**UUID**). ZContracts has been designed around this system because a UUID has a very low chance of being duplicated and is reliable. I would recommend using a site like [uuidgenerator.net](https://www.uuidgenerator.net/) to generate a Version 4 UUID. The UUID must be wrapped in curly brackets and the entire string no longer than 64 characters. Example: `"{18c82d12-8172-4996-b28f-b260152997d8}"`
- The display **name** of the Contract. Example: `"My First Contract!"`
- The **directory** of the Contract in the Contracker. The Contracker is sorted into folders containing Contracts. This **must** contain `"root"` at the beginning of the string. If the directory is not specified, it will default to `"root"`. Example: `"root/offense"`.
- The progression style/**type** of Contract. 
   - Objective-Style is type **1**.
   - Contract-Style is type **2**.
- If you are using Contract-Style progression, you **must** specify the **maximum points** for the Contract's progress bar.

### Restrictions
It is possible to specify to conditions on how to complete Contracts using restrictions.
- **Map Restriction**: The Contract will only trigger if the server map name contains this string. Examples: `"pl_upward"`, `"koth_"`.
- **Team Restriction**: The Contract will only trigger if the player is on the correct team. Examples: `"red"`, `"counterterrorists"`.
- **Class Restriction**: The Contract will only trigger if the player is playing the correct class.
  - **NOTE:** TF2 Contracts **must** specify all the classes that can complete the Contract.

### KeyValues Structure
- The root node of the KeyValues file **must** be `"Contract"`.
- Each section one level down from the root is a Contract. The section name is the UUID of the Contract. It is possible to define multiple Contract's in one file with multiple sections.
```vdf
"Contract"
{
	// My First Contract!
	"{18c82d12-8172-4996-b28f-b260152997d8}"
	{
		// Stuff goes here...
	}
	// Another Contract (if I really want it)!
	"{2e1d4cdd-fd23-4521-8739-3f004218dc74}"
	{
		// Stuff goes here...
	}
}
```
*** 
### Basic information Template
```vdf
"Contract"
{
	"{2e1d4cdd-fd23-4521-8739-3f004218dc74}"
	{
		"name"		"My First Contract!"
		"directory"	"root"
		
		// <Insert type information here.>

		// What classes can do this contract?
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
	}
}
``` 