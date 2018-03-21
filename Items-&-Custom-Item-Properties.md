**Overview**

Freescape has a handful of custom item properties which affect core systems. These are specified in the Items table. When an item is examined or acquired, these properties will be applied to the item automatically. It's possible to set these variables on the item in the toolset, but if there is an entry in the database those values will be overwritten.

**Properties**

* Resref: The item resref which has these properties. This should match the resref of an item in the module.
* AC: The amount of base AC to grant players when they equip the item.
* ItemTypeID: The ID number of the custom item type. Refer to the ItemTypes table for which ID to use. This determines what skill is used and gains XP in some cases.
* RecommendedLevel: This is the level which is required for all skills associated with the item. A player can equip items if their skill level is under the recommended level, but they won't receive the same level of benefits as someone who is.
* LoggingBonus: This increases the percent chance of receiving items while logging.
* MiningBonus: This increases the percent chance of receiving items while mining.
* CastingSpeed: This increases or decreases the amount of time it takes to cast spells.