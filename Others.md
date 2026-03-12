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

### receiving physics ticks:
```lua
local event, physShip, ms = os.pullEvent("physics_ticks")

physShip : PhysShipAPI
ms : number --time in milliseconds
```

## PhysShipAPI
```lua
local id = physShip.getId()
id: number
```

```lua
local isStatic = physShip.isStatic()
isStatic: boolean
```

```lua
local mass = physShip.getMass()
mass: number
```

```lua
local buoyantFactor = physShip.getBuoyantFactor()
factor: number
```

```lua
local doFluidDrag = physShip.getDoFluidDrag()
doFluidDrag: boolean
```

```lua
local forceInducers = physShip.getForceInducers()
forceInducers: {string, ...}
```

```lua
local position = physShip.getPosition()
position: {
   x: number,
   y: number,
   z: number
}
```

```lua
local velocity = physShip.getVelocity()
velocity: {
   x: number,
   y: number,
   z: number
}
```

```lua
local omega = physShip.getOmega()
omega: {
   x: number,
   y: number,
   z: number
}
```

```lua
local quaternion = physShip.getQuaternion()
quaternion : {
   w: number
   x: number,
   y: number,
   z: number
}
```

```lua
local dynamicFrictionCoefficient = physShip.getDynamicFrictionCoefficient()
dynamicFrictionCoefficient: number
```

```lua
local staticFrictionCoefficient= physShip.getStaticFrictionCoefficient()
staticFrictionCoefficient: number
```

```lua
local restitutionCoefficient= physShip.getRestitutionCoefficient()
restitutionCoefficient: number
```