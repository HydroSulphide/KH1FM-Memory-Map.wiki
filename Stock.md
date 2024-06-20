# General

Every Item has a stock address which holds the amount you have in stock starting at address: 0x2DE97F9

You can use the ID of an item from the [ItemID-Wikipage](https://github.com/HydroSulphide/KH1FM-Memory-Map/wiki/Item-ID) to set the amount of a specific Item in Stock.

### Lua Example
Here is a lua script as an example of how to fix the stocked amount of Power Up to 99.
It uses the Items table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the item:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local stockStartAddress = 0x2DE97F9
local amount = 99



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("SetItemAmountInStock - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- Set the Byte of the address of the item in stock to the desired amount
    	WriteByte(stockStartAddress + GlobalConstants:GetItems().POWER_UP, amount)
    end
end
``` 

You can also find the script in this repository at: [Lua/ExampleScripts/SetItemAmountInStock.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/SetItemAmountInStock.lua)