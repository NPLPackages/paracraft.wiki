```lua
local shapeFac = ParaScene.CreateObject("ShapeFactory", ...)

shapeFac:SetField("objType", "XXXShape")
shapeFac:SetField("origin", {})
shapeFac:SetField("size", {})
shapeFac:CallField("Create")
local newObj = shapeFac:GetChild(0)

shapeFac:SetField("origin", {})
shapeFac:SetField("size", {})
shapeFac:CallField("Create")
local newObj = shapeFac:GetChild("LastObject")
```


