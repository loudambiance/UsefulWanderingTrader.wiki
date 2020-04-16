This file controls the configuration of extraheads. You can add any number of additional player heads by adding new heads in the following format:

```
unique_player_name:
  name: Player Name displayed to Players
  texture: ee9640186a709377881009848ec7ebda819eb18c4e5967ae1d0ac7146afb4b4e
  enabled: true
```
The settings individually are:  
|Setting Name|Description|
|---|---|
|name|Descriptive name that displays to players|
|texture|Identified from textures.minecraft.net/texture url|
|enabled|Enable/disable the individual block|

The texture identified is taken from a minecraft.net textures URL. An example would be:  
http://textures.minecraft.net/texture/b575a2691b96ed113d3741af38f75780737670d8ea8c27491366e5f254882cf0  
With this example, the identifier is:  
b575a2691b96ed113d3741af38f75780737670d8ea8c27491366e5f254882cf0  
These textures can be searched for on [Minecraft-Heads.com](https://minecraft-heads.com/custom-heads). The identifier is listed as the last item on any head page.

**I will not accept pull requests for player heads**  
The settings data types:
|Setting Name|Data type|
|---|---|
|name|string|
|texture|string|
|enabled|boolean|