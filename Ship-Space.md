## Transforming positions & direction :
```lua
ship.shipyardToWorld.transformPosition(vector) -> vector
ship.shipyardToWorld.transformDirection(vector) -> vector
ship.worldToShipyard.transformPosition(vector) -> vector
ship.worldToShipyard.transformDirection(vector) -> vector
```
### Examples
```lua
-- example : x direction of the ship in the world
local x = vector.new(1,0,0)
local world_x = ship.shipyardToWorld.transformDirection(x)
```
```lua
-- example : world center relative to the shipyard
local center = vector.new(0,0,0)
local relative = ship.worldToShipyard.transformPosition(center)
```


## Getting ship position & velocity :
### Position
```lua
-- position of the Center of Mass in the world
local pos = ship.getWorldspacePosition() 

-- position of the Center of Mass in the shipyard
local pos = ship.getShipyardPosition() 

pos : {
   x : number
   y : number
   z : number
}
```

### AABB boxes
```lua
local shipyard_AABB= ship.getShipyardAABB()

shipyard_AABB : {
   min_x : number
   min_y : number
   min_z : number
   max_x : number
   max_y : number
   max_z : number
}
```
```lua
local world_AABB = ship.getWorldspaceAABB()

-- the AABB has 8 corners :
world_AABB["front" | "back"]["top" | "bottom"]["right" | "left"]

-- for example : "world_AABB.front.top.right" is the upper front right corner
```

### Velocity
```lua
local vel = ship.getVelocity()
vel : {
   x : number
   y : number
   z : number
}
```

### Transformer Matrix (4 x 4)
```lua
local mat = ship.getRotationMatrix()
local mat = ship.getTransformationMatrix()
-- they return the same values : 
-- 4 x 4 transformation matrices (shipyard -> world translation & rotation)

mat[1 - 4][1 - 4] : number
```

### Computer position & direction
```lua
local shipyard_pos = ship.getComputerPosition()

shipyard_pos : {
   x : number
   y : number
   z : number
}
```

```lua
local facing = ship.getComputerFacing()

facing : "north" | "south" | "east" | "west"
```