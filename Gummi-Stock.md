# General

Every Gummi has a stock address which holds the amount you have in stock starting at address: 0x2DF51DC

You can use the ID of a Gummi from the [Gummi-ID-Wikipage](https://github.com/HydroSulphide/KH1FM-Memory-Map/wiki/Gummi-ID) to set the amount of a specific Gummi in Stock.

## Lua Example
Here is a lua script as an example of how to fix the stocked amount of Ultima-G to 99.
It uses the Gummi table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the Gummi:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local gummiStartAddress = 0x2DF51DC
local amount = 99



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("SetGummiAmountInStock - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- Set the Byte of the address of the item in stock to the desired amount
        WriteByte(gummiStartAddress + GlobalConstants:GetGummi().ULTIMA_G, amount)
    end
end
``` 

You can also find the script in this repository at: [Lua/ExampleScripts/SetGummiAmountInStock.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/SetGummiAmountInStock.lua)