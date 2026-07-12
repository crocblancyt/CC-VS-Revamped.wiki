## Welcome to the CC:VS Revamped wiki!
The wiki will always be updated for the newest build

- [Ship Info](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Ship-Info)
```lua
ship.getMass()
ship.getId()
ship.getSlug()
ship.getScale()
```
- [Ship Space](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Ship-Space)
```lua
ship.shipyardToWorld.transformPosition()
ship.shipyardToWorld.transformDirection()
ship.worldToShipyard.transformPosition()
ship.worldToShipyard.transformDirection()
ship.getWorldspacePosition()
ship.getShipyardPosition()
ship.getShipyardAABB()
ship.getWorldspaceAABB()
ship.getVelocity()
ship.getRotationMatrix()
ship.getTransformationMatrix()
ship.getComputerPosition()
ship.getComputerFacing()
```
- [Ship Rotation](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Ship-Rotation)
```lua
ship.getRoll()
ship.getYaw()
ship.getPitch()
ship.getEulerXYZ()
ship.getEulerZYX()
ship.getEulerZXY()
ship.getEulerYXZ()
ship.getQuaternion()
ship.getRotationMatrix()
ship.getTransformationMatrix()
ship.getOmega()
ship.getShipyardOmega()
```
- [Others](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Others)
```lua
ship.pullBlockChanges()
os.pullEvent("physics_ticks")
```
- [Quaternions](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Quaternions)
```lua
quaternion.new()
quaternion.fromAxisAngle()
quaternion.fromVectors()
quaternion.fromMatrix()
q:length()
q:normalize()
q:conjugate()
q:inverse()
q:transformVector()
q:toAxisAngle()
q:toMatrix()
```

- [VS Core](https://github.com/crocblancyt/CC-VS-Revamped/wiki/Command%E2%80%90sided-API)
```lua
vscore.isCommand()
vscore.getAllShips()
vscore.getShipManagingBlockPos()
vscore.getShipManagingEntity()
vscore.getShipsIntersecting()
vscore.getShipById()
vscore.teleportShip()
vscore.renameShip()
vscore.scaleShip()
vscore.createShip()
vscore.deleteShip()
```