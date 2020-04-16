This file controls the global settings. The defaults are:
```
heads:
  enabled: true
  payment: EMERALD
  price: 1 
  max: 3 
  min: 1 
  quantity: 3
  stacksize: 1 
  restock: 0 
  extraheads: true 

miniblocks:
  enabled: true
  requireblock: true 
  payment: EMERALD 
  price: 1 
  max: 8 
  min: 5 
  quantity: 1 
  stacksize: 8 
  restock: 0 
```
The two sections control the settings for playerheads (heads) and the miniblocks.

The settings individually are:  
|Setting Name|Description|Applies to|
|---|---|---|
|enabled|Controls whether or not that type of trade is enabled|Both|
|payment|What item is used for payment, this must be an exact match to something in the [Spigot Materials list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)|Both|
|price|How many of the payment items are required for the trade|Both|
|max|The maximum number of potential trades that will be added of this type to a single Wandering Trader|Both|
|min|The minimum number of potential trades that will be added of this type to a single Wandering Trader|Both|
|quantity|The number of items the Wandering Trader carriers without needing to restock|Both|
|stacksize|The number of items received in a single trade|Both|
|restock|The number of times the Wandering Trader will restock the trade per day|Both|
|extraheads|Enable extra heads from the playerheads.yml config file|heads|
|requireblock|Require a full block as part of the payment to acquire a miniblock|miniblock|

The settings data types:
|Setting Name|Data type|Applies to|
|---|---|---|
|enabled|boolean|Both|
|payment| [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)|Both|
|price|integer|Both|
|max|integer|Both|
|min|integer|Both|
|quantity|integer|Both|
|stacksize|integer|Both|
|restock|integer|Both|
|extraheads|boolean|heads|
|requireblock|boolean|miniblock|