# General

Magic and Abilites expect MP * 100 as short (2 Bytes). Summons expect the MP without any calculations as byte.

# Magic

|Name                |Steam  |Epic   |PS2    |Size (Bytes)|Default|
|:-------------------|:-----:|:-----:|:-----:|:----------:|:-----:|
|Fire                |2D28C98|       |       |2           |30     |
|Fira                |2D28D08|       |       |2           |30     |
|Firaga              |2D28D78|       |       |2           |30     |
|Blizzard            |2D28DE8|       |       |2           |30     |
|Blizzara            |2D28E58|       |       |2           |30     |
|Blizzaga            |2D28EC8|       |       |2           |30     |
|Thunder             |2D28F38|       |       |2           |100    |
|Thundara            |2D28FA8|       |       |2           |100    |
|Thundaga            |2D29018|       |       |2           |100    |
|Cure                |2D29088|       |       |2           |100    |
|Cura                |2D290F8|       |       |2           |100    |
|Curaga              |2D29168|       |       |2           |100    |
|Gravity             |2D291D8|       |       |2           |100    |
|Gravira             |2D29248|       |       |2           |100    |
|Graviga             |2D292B8|       |       |2           |100    |
|Stop                |2D29328|       |       |2           |200    |
|Stopra              |2D29398|       |       |2           |200    |
|Stopga              |2D29408|       |       |2           |200    |
|Aero                |2D29478|       |       |2           |200    |
|Aerora              |2D294E8|       |       |2           |200    |
|Aeroga              |2D29558|       |       |2           |200    |

# Abilities

|Name                |Steam  |Epic   |PS2    |Size (Bytes)|Default|
|:-------------------|:-----:|:-----:|:-----:|:----------:|:-----:|
|Sonic Blade         |2D22E8C|       |       |2           |200    |
|Ars Arcanum         |2D22E8C|       |       |2           |300    |
|Strike Raid         |2D22E8C|       |       |2           |200    |
|Ragnarok            |2D22E8C|       |       |2           |300    |
|Trinity Limit Min   |2D22E8C|       |       |2           |300    |
|Charge              |2D22E8C|       |       |2           |100    |
|Rocket              |2D22E8C|       |       |2           |100    |
|Tornado             |2D22E8C|       |       |2           |100    |

# Summons

|Name                |Steam  |Epic   |PS2    |Size (Bytes)|Default|
|:-------------------|:-----:|:-----:|:-----:|:----------:|:-----:|
|Dumbo               |2D22E30|       |       |1           |3      |
|Bambi               |2D22E38|       |       |1           |1      |
|Genie               |2D22E40|       |       |1           |2      |
|Tinker Bell         |2D22E48|       |       |1           |3      |
|Mushu               |2D22E50|       |       |1           |3      |
|Simba               |2D22E58|       |       |1           |2      |

# Lua Example

Here is a lua script as an example of how to MP costs. It uses the MPCosts table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua):

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

-- spells and abilities expect MP * 100 or 30 like fire and blizzard
local thundagaMPCost = 30
local arsArcanumMPCost = 100 -- 1 MP
local tornadoMPCost = 200 -- 2 MP
-- summons expect plain MP value 
local tinkerBellMPCost = 1 -- 1 MP


-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("CustomMPCost - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
    	WriteShort(GlobalConstants:GetMPCosts().THUNDAGA, thundagaMPCost)
    	WriteShort(GlobalConstants:GetMPCosts().ARS_ARCANUM, arsArcanumMPCost)
    	WriteShort(GlobalConstants:GetMPCosts().TORNADO, tornadoMPCost)
    	WriteShort(GlobalConstants:GetMPCosts().TINKER_BELL, tinkerBellMPCost)
    end
end
```

You can also find the script in this repository at: [Lua/ExampleScripts/CustomMPCosts.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/CustomMPCosts.lua)