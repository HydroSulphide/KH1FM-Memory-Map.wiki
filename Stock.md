# General

Every Item has a stock address which holds the amount you have in stock starting at address: 0x2DE97F9

You can use the ID of an item from the [ItemID-Wikipage](https://github.com/HydroSulphide/KH1FM-Memory-Map/wiki/Item-ID) to set the amount of a specific Item in Stock.

# Lua Example
Here is a lua script as an example of how to fix the stocked amount of Power Up (ItemID = 0x98) to 99:

```
isSteamVersion = 0x232DD64

stockStartAddress = 0x2DE97F9

itemID = 0x98 -- 0x98 = Power Up
amount = 99 



function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
        ConsolePrint("SetItemAmountInStock- installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
        WriteByte(stockStartAddress + itemID, amount)
    end
end
``` 

You can also find the script in this repository at: [Lua/ExampleScripts/SetItemAmountInStock.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/SetItemAmountInStock.lua)