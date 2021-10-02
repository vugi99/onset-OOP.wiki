### There isn't any list of functions for each class because the functions are generated, so if Talos makes an update (really ?) the new functions will appear in the classes

### The functions names are the default function name without the class name (example : SetPlayerLocation() --> ply:SetLocation())

### Get the entity id : 
```lua
class.id
```

### Calling a function example : 
```lua
class:GetDimension()
```

### Set a class variable : 
```lua
class.test_var = 20
```

### Create functions are overwritten to return the classes
```lua
local obj = CreateObject(1, 0, 0, 0) -- returns class
print(obj.id)
local objid = _CreateObject(1, 0, 0, 0) -- returns id
```

### Using OOP with events
```lua
AddEvent("OnPlayerJoin", function(ply)
    ply = OOP_IDToClass(ply, "Player")
    if ply then
        print("OnPlayerJoin:OOP_IDToClass", ply.id)
    end
end)
```

### On OOP loaded
```lua
-- server, client
function ON_OOP_LOADED()
   -- stuff
end
```

### Check if OOP is loaded
```lua
-- server, client
if OOP_Loaded then
   -- stuff
end
```

### You can't pass the classes into the events and exported functions, just pass the id
```lua
CallEvent("Somethin", class.id)
```

### Class variables are not shared between packages and between client and server, these are removed when the class is destroyed so when the thing is destroyed serverside AND when the thing is STREAMED OUT / Destroyed clientside