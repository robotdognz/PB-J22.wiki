### Introduction
StatBlocks are what controls how much Health, Stamina and Attack an actor / enemy has at any given level between 0 and 99.

### Creating a StatBlock
To create a StatBlock, you first _MUST_ ensure that you're creating it in Assets/Resources/StatBlocks, otherwise the game won't be able to load it. Once inside the correct directory, right click anywhere in the folder, then click on the option "Create StatBlock". After you've created and appropriately named your StatBlock, you can edit the curve used for determining max values by just clicking on it.

### Stats and their uses
There are currently six stats in this system. There's health, stamina, attack, arcana, agility and luck. Their uses?

**Health**
Health determines how many hits a player can take before they up and die.

**Stamina**
Stamina determines how effective each stat is (aside from health)

**Attack**
Attack (paired with luck) determines how often, and how hard the player physically hits. The higher the players attack, the more damage the deal and the more crits they dish out

**Arcana**
Arcana determines how powerful the players magic is. A high arcana will allow the player to restore more health with healing spells, and deal more damage with the rest

**Agility**
Agility determines how fast the player is. A fast agility will fill the ATB bar faster, as well as grant a greater chance of dodging enemy attacks

**Luck**
Luck, as the name suggests, determines how "lucky" the player character is. A high luck will help with dodging, hitting and blocking