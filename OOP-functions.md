

### OOP_IDToClass(id, classname) - Turns an id into a class
* id : the entity id
* classname : the classname of the entity
#### Returns the class on success, false on error

### OOP_GenerateClass(classname) - Advanced function, generate a new class by looking at the functions names, (Create function overwritten) (You need to set OOP_Auto_Destroy_Events[classname] first)
* classname : new classname
#### Example : 
```lua
-- client example
OOP_Auto_Destroy_Events["Particle"] = "StreamOut"
OOP_GenerateClass("Particle")

-- server example
OOP_Auto_Destroy_Events["Particle"] = "Destroyed"
OOP_GenerateClass("Particle")
```
#### Returns true