### detecting block changes :
```lua
-- multiple blocks removed on the same tick will return the Center of Mass of these blocks
local world_pos, shipyard_pos, change_of_mass = ship.pullBlockChanges() 

world_pos : {
   x : number
   y : number
   z : number
}

shipyard_pos: {
   x : number
   y : number
   z : number
}

change_of_mass : number
```