# Magic

## Unlock

Unlock Magic and Summon Command Slot: 0x2DE9BD4 = 0

Set value of desired tier to Tier Address of magic:

|Tier|Value|
|:--:|:---:|
|Base|1    |
|-ra |2    |
|-ga |3    |

|Magic              |Tier Address Steam|Tier Address Epic|Tier Address PS2|
|:------------------|:----------------:|:---------------:|:--------------:|
|Fire               |2DE97F2           |                 |                |
|Blizzard           |2DE97F3           |                 |                |
|Thunder            |2DE97F4           |                 |                |
|Cure               |2DE97F5           |                 |                |
|Gravity            |2DE97F6           |                 |                |
|Stop               |2DE97F7           |                 |                |
|Aero               |2DE97F8           |                 |                |
|Unlock Magic Sora  |2DE93D4           |                 |                |
|Unlock Magic Donald|2DE9448           |                 |                |

Unlock Magic is a one byte long Bitmap:
* 0000 0001: Fire
* 0000 0010: Blizzard
* 0000 0100: Thunder
* 0000 1000: Cure
* 0001 0000: Gravity
* 0010 0000: Stop
* 0100 0000: Aero
* 1000 0000: *Unused?*

### Lua Example

Here is a lua script as an example of how to unlock all Tier 3 spells for Sora and Donald. It uses the Magic table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the Spells:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local unlockCommandSlot = 0x2DE9BD4
local unlockMagicSora = 0x2DE93D4
local unlockMagicDonald = 0x2DE9448
local magicTierStartAddress = 0x2DE97F2 -- Starts at Fire
local desiredMagicTier = 3 -- Tier 3: -ga



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("UnlockMagic - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- Unlock Soras magic and summon command slot
	WriteByte(unlockCommandSlot, 0)

	-- Unlock all Spells for Sora: Set byte to 0b01111111 = 0x7F
	-- Unlock only Fire and Cure: Set byte to 0b00001001 = 0x09
	WriteByte(unlockMagicSora, 0x7F)

	-- Unlock all Spells for Donald
	WriteByte(unlockMagicDonald, 0x7F)

	-- Set magic tier
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().FIRE, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().BLIZZARD, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().THUNDER, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().CURE, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().GRAVITY, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().STOP, desiredMagicTier)
	WriteByte(magicTierStartAddress + GlobalConstants:GetMagic().AERO, desiredMagicTier)
    end
end
```

You can also find the script in this repository at: [Lua/ExampleScripts/UnlockMagic.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/UnlockMagic.lua)

## Damage

Gravity is percentage based. Stop and Aero is duration in seconds.

|Magic              |Steam  |Epic   |PS2    |Default|
|:------------------|:-----:|:-----:|:-----:|:-----:|
|Fire               |2D28CB0|       |       |20     |
|Fira               |2D28D20|       |       |28     |
|Firaga             |2D28D90|       |       |36     |
|Blizzard           |2D28E00|       |       |22     |
|Blizzara           |2D28E70|       |       |27     |
|Blizzaga           |2D28EE0|       |       |34     |
|Thunder            |2D28F50|       |       |16     |
|Thundara           |2D28FC0|       |       |20     |
|Thundaga           |2D29030|       |       |26     |
|Cure               |2D290A0|       |       |15     |
|Cura               |2D29110|       |       |27     |
|Curaga             |2D29180|       |       |36     |
|Gravity            |2D291F0|       |       |40     |
|Gravira            |2D29260|       |       |55     |
|Graviga            |2D292D0|       |       |70     |
|Stop               |2D29340|       |       |2      |
|Stopra             |2D293B0|       |       |2      |
|Stopga             |2D29420|       |       |2      |
|Aero               |2D2945C|       |       |18     |
|Aerora             |2D294CC|       |       |18     |
|Aeroga             |2D2953C|       |       |18     |

### Lua Example

Here is a lua script as an example of how to edit magic damage. It uses the MagicDamage table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua):

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local fireDamage = 100 -- set fire damage to 100 + MP
local gravityDamage = 90 -- set gravity damage percentage to 90% + 5% * MP
local stopraDuration = 10 -- sets stopra duration to 10 + MP seconds
local aerogaDuration = 60 -- sets aeroga duration to 60 + 2 * MP seconds


-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("CustomMagicDamage - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	WriteByte(GlobalConstants:GetMacigDamage().FIRE, fireDamage)
	WriteByte(GlobalConstants:GetMacigDamage().GRAVITY, gravityDamage)
	WriteByte(GlobalConstants:GetMacigDamage().STOPRA, stopraDuration)
	WriteByte(GlobalConstants:GetMacigDamage().AEROGA, aerogaDuration)
    end
end
```

You can also find the script in this repository at: [Lua/ExampleScripts/CustomMagicDamage.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/CustomMagicDamage.lua)

# Summon

Set value of desired summon (from Command Slot Action ID) to Summon Slot Address:

|Name          |Address Steam|Address Epic|Address PS2|
|:------------:|:-----------:|:----------:|:---------:|
|Summon Slot 1 |2DE9B30      |            |           |
|Summon Slot 2 |2DE9B31      |            |           |
|Summon Slot 3 |2DE9B32      |            |           |
|Summon Slot 4 |2DE9B33      |            |           |
|Summon Slot 5 |2DE9B34      |            |           |
|Summon Slot 6 |2DE9B35      |            |           |
|Summon Slot 7 |2DE9B36      |            |           |

## Lua Example

Here is a lua script as an example of how to unlock all summons (including the unimplemented Bahamut. See comment in the script). It uses the Actions table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the Summon:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local unlockCommandSlot = 0x2DE9BD4
local summonSlotStartAddress = 0x2DE9B30



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("UnlockSummon - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- Unlock Soras magic and summon command slot
	WriteByte(unlockCommandSlot, 0)

	-- Set summon command slots to the desired action ID
	WriteByte(summonSlotStartAddress, GlobalConstants:GetActions().DUMBO)
	WriteByte(summonSlotStartAddress + 1, GlobalConstants:GetActions().BAMBI)
	WriteByte(summonSlotStartAddress + 2, GlobalConstants:GetActions().GENIE)
	WriteByte(summonSlotStartAddress + 3, GlobalConstants:GetActions().TINKER_BELL)
	WriteByte(summonSlotStartAddress + 4, GlobalConstants:GetActions().MUSHU)
	WriteByte(summonSlotStartAddress + 5, GlobalConstants:GetActions().SIMBA)
	-- The last summon was never implemented and crashes on use, but I added this to show why there is a seventh summon slot
	-- Just uncomment the following line to remove the Bahamut summon
	WriteByte(summonSlotStartAddress + 6, GlobalConstants:GetActions().BAHAMUT)
    end
end
```

You can also find the script in this repository at: [Lua/ExampleScripts/UnlockSummon.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/UnlockSummon.lua)