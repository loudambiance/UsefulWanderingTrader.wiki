This file controls the configuration of each miniblock. You can add any number of additional blocks by adding new blocks in the following format:

```
unique_block_name:
  name: Name To Display to Players
  texture: 36d1fabdf3e342671bd9f95f687fe263f439ddc2f1c9ea8ff15b13f1e7e48b9
  block: Material
  block_quantity: 1
  enabled: true
```
The settings individually are:  
|Setting Name|Description|
|---|---|
|name|Descriptive name that displays to players|
|texture|Identified from textures.minecraft.net/texture url|
|block|Block that will need to traded as part of the purchase|
|block_quantity|Number of blocks that will be needed as part of the trade|
|enabled|Enable/disable the individual block|

The texture identified is taken from a minecraft.net textures URL. An example would be:  
http://textures.minecraft.net/texture/b575a2691b96ed113d3741af38f75780737670d8ea8c27491366e5f254882cf0  
With this example, the identifier is:  
b575a2691b96ed113d3741af38f75780737670d8ea8c27491366e5f254882cf0  
These textures can be searched for on [Minecraft-Heads.com](https://minecraft-heads.com/custom-heads). The identifier is listed as the last item on any head page.

**I will not accept pull requests for non-vanilla blocks**  
The settings data types:
|Setting Name|Data type|
|---|---|
|name|string|
|texture|string|
|block|[Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)|
|block_quantity|integer|
|enabled|boolean|