## Requiring command access on the computer :

```lua
local hasAccess = vscore.isCommand()
hasAccess : boolean
```

### Getting ships

```lua
local ships = vscore.getAllShips()
-- ships : {ShipAPI, ...}
```

```lua
local ship = vscore.getShipManagingBlockPos(x: number, y: number, z: number)
-- ship : ShipAPI
```

```lua
local ship = vscore.getShipManagingEntity(uuid: string)
-- ship : ShipAPI
```

```lua
local ships = vscore.getShipsIntersecting(x1: number, y1: number, z1: number, x2: number, y2: number, z2: number)
-- ships : {ShipAPI, ...}
```

```lua
local ship = vscore.getShipById(id: number)
-- ship : ShipAPI
```

### Actions

```lua
vscore.teleportShip(id: number, teleportConfigs: {...})

teleportConfigs: {
   position: nil | {x: number, y: number, z: number},
   rotation: nil | {w: number, x: number, y: number, z: number},
   velocity: nil | {x: number, y: number, z: number},
   omega: nil | {x: number, y: number, z: number},
   dimension: nil | string
   scale: nil | number
}
```

```lua
vscore.renameShip(id: number, newName: string)
```

```lua
vscore.scaleShip(id: number, newScale: number)
```

```lua
local newShip = vscore.createShip(x1: number, y1: number, z1: number, x2: number, y2: number, z2: number)
newShip: ShipAPI
```

```lua
vscore.deleteShip(id: number)
```
