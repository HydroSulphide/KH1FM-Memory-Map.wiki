# General

The names are related to my own definition of x, y and z axis:
* x = forward
* y = right
* z = down

The default values change depending on the location. The values listed were noted at Traverse Town: First District.

## Mode ID

|ID |Name             |
|:-:|:----------------|
|00 |None             |
|01 |Standard         |
|02 |First Person Look|
|03 |Lock On          |
|04 |Climb            |
|05 |Hang             |
|06 |Pole             |
|07 |Fixed Room Origin|
|08 |Wall             |
|09 |Small Room       |
|0A |Pooh's Book      |
|0B |First Person Run |

## Modifiers

|Name              |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-----------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Mode ID           |299BB08      |            |           |0            |Byte |
|Min Angle Y       |3EA3C8       |            |           |-0.2617993951|Float|
|Max Angle Y       |3EA384       |            |           |0.8726646304 |Float|

# Standard

|Name              |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-----------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Rotation Y        |2538060      |2538970     |           |0.174999997  |Float|
|Local Offset X    |253806C      |253897C     |           |340          |Float|
|Local Offset Y    |2538070      |2538980     |           |0            |Float|
|Local Offset Z    |2538074      |2538984     |           |-100         |Float|
|Smooth Offset X   |2538078      |2538988     |           |-50          |Float|
|Global Offset X   |253807C      |253898C     |           |1            |Float|

# Lock On

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Rotation X    |506DF4       |            |           |-100         |Float|
|Local Offset X|506DF8       |            |           |350          |Float|

# Climb

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Rotation X    |506E14       |            |           |-100         |Float|
|Local Offset X|506E18       |            |           |300          |Float|

# Hang

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Rotation X    |506E34       |            |           |-150         |Float|
|Local Offset X|506E38       |            |           |300          |Float|

# Pole

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Rotation X    |506E54       |            |           |-100         |Float|
|Local Offset X|506E58       |            |           |300          |Float|

# Wall

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Local Offset X|506E88       |            |           |0            |Float|
|Local Offset Z|506E84       |            |           |-100         |Float|

# Slide

|Name          |Address Steam|Address Epic|Address PS2|Default Value|Type |
|:-------------|:-----------:|:----------:|:---------:|:-----------:|:----|
|Local Offset X|2DE9114      |            |           |0            |Float|

# Lua Example

## Camera Zoom

Here is a lua script as an example of how to change the camera in every mode to a more zoomed out alternative.
It uses the Camera table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the item:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local standardLocalOffsetX = 550
local standardRotationY = 0.3

local lockOnLocalOffsetX = 500
local lockOnRotationY = -200

local climbLocalOffsetX = 600
local climbRotationY = -200

local hangLocalOffsetX = 600
local hangRotationY = -200

local poleLocalOffsetX = 600
local poleRotationY = -200

local wallLocalOffsetX = -400
local wallLocalOffsetZ = -250

local slideLocalOffsetX = 600



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("FieldOfView - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- sets the distance to Sora
	WriteFloat(GlobalConstants:GetCamera().STANDARD.LOCAL_OFFSET_X, standardLocalOffsetX)
	-- set orbit rotation around Soras y-axis
	WriteFloat(GlobalConstants:GetCamera().STANDARD.ROTATION_Y, standardRotationY)
	
	WriteFloat(GlobalConstants:GetCamera().LOCK_ON.LOCAL_OFFSET_X, lockOnLocalOffsetX)
	WriteFloat(GlobalConstants:GetCamera().LOCK_ON.ROTATION_Y, lockOnRotationY)
	
	WriteFloat(GlobalConstants:GetCamera().CLIMB.LOCAL_OFFSET_X, climbLocalOffsetX)
	WriteFloat(GlobalConstants:GetCamera().CLIMB.ROTATION_Y, climbRotationY)
	
	WriteFloat(GlobalConstants:GetCamera().HANG.LOCAL_OFFSET_X, hangLocalOffsetX)
	WriteFloat(GlobalConstants:GetCamera().HANG.ROTATION_Y, hangRotationY)
	
	WriteFloat(GlobalConstants:GetCamera().POLE.LOCAL_OFFSET_X, poleLocalOffsetX)
	WriteFloat(GlobalConstants:GetCamera().POLE.ROTATION_Y, poleRotationY)
	
	WriteFloat(GlobalConstants:GetCamera().WALL.LOCAL_OFFSET_X, wallLocalOffsetX)
	WriteFloat(GlobalConstants:GetCamera().WALL.LOCAL_OFFSET_Z, wallLocalOffsetZ)
	
	WriteFloat(GlobalConstants:GetCamera().SLIDE.LOCAL_OFFSET_X, slideLocalOffsetX)
    end
end
```
You can also find the script in this repository at: [Lua/ExampleScripts/CameraZoom.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/CameraZoom.lua)

## Camera Range

Here is a lua script as an example of how to change the cameras range from straight under to straight above Sora.
It uses the Camera table in module [Lua/ExampleScripts/io_packages/GlobalConstants.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/io_packages/GlobalConstants.lua) to get the ID of the item:

```
require("GlobalConstants")

local isSteamVersion = 0x232DD64

local cameraMinAngle = -1.5
local cameraMaxAngle = 1.5



-- Initalizing the script
function _OnInit()
    if ENGINE_TYPE == "BACKEND" then
	ConsolePrint("CameraRange - installed")
    end
end



function _OnFrame()
    if ReadInt(isSteamVersion) == 0x41455453 then
	-- Sets min angle straight under Sora
	WriteFloat(GlobalConstants:GetCamera().MIN_Y_ANGLE, cameraMinAngle)
	-- Sets max angle straight above Sora
	WriteFloat(GlobalConstants:GetCamera().MAX_Y_ANGLE, cameraMaxAngle)
    end
end
```
You can also find the script in this repository at: [Lua/ExampleScripts/CameraRange.lua](https://github.com/HydroSulphide/KH1FM-Memory-Map/blob/main/Lua/ExampleScripts/CameraRange.lua)