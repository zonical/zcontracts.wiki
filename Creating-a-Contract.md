By default, ZContracts comes with some sample Contracts to serve as a guide for server operators on how to create their own Contracts. This is a complete guide on how to create your own Contract with explanations of all the logic and different values.

# Section 1: Creating a basic Contract
This section will focus on creating a Contract with two objectives:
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