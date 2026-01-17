## Getting ship orientation
### Pitch, Yaw, Roll
```lua
local roll: number = ship.getRoll()
local yaw: number = ship.getYaw()
local pitch: number = ship.getPitch()
-- in radians
-- 0 0 -1 is considered the shipyard's forward (pitching up increases pitch)
-- Pitch, Yaw, Roll, being the rotation order
```

### Euler Angles
```lua
local xyz = ship.getEulerXYZ()
local zyx = ship.getEulerZYX()
local zxy = ship.getEulerZXY()
local yxz = ship.getEulerYXZ()
-- the euler angles are the shipyard rotations around its own axises to transform to the world

{
   x : number
   y : number
   z : number
}
-- each axis in radians
```

### Quaternion
```lua
local quat = ship.getQuaternion()

quat : {
   w : number
   x : number
   y : number
   z : number
}
-- the w i j k parameters of quaternions
-- see https://quaternions.online/
```
```lua
-- example : inversing the rotation
local function inverseQuat(q)
    return {
        w = q.w,
        x = -q.x,
        y = -q.y,
        z = -q.z
    }
end
```
```lua
--example : applying the rotation to a vector
local function transformDirection(q, d) -- q quaternion, d direction vector
    local u = vector.new(q.x, q.y, q.z)
    return u * (u * 2):dot(d) + d*(q.w * q.w - u:dot(u)) + (u * 2 * q.w):cross(d)
end
```


### Transformer Matrix (4 x 4)
```lua
local mat = ship.getRotationMatrix()
local mat = ship.getTransformationMatrix()
-- they return the same values : 
-- 4 x 4 transformation matrices (shipyard -> world translation & rotation)

mat[1 - 4][1 - 4] : number
```

## Getting ship angular velocity
### Omega
```lua
-- the omega is the speed around the space's axises
local omega = ship.getOmega()

omega : {
   x : number
   y : number
   z : number
}
-- in radians
```
### Shipyard's Omega
```lua
-- same as the omega but around the local axises (the ship's x, y, z)
local omega = ship.getShipyardOmega()

omega : {
   x : number
   y : number
   z : number
}
-- in radians
```

