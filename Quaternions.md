- Quaternions are a mean of representing rotations.
- Just like Rotation Matrices or Euler Angles, except they aren't subject to gimbal lock (but are more difficult to deal with) hence the goal of this library!
## Accessing the quaternion library
```lua
-- the quaternion library is directly built into the lua environement
-- wich means that it's already avalaible as a variable!
print(quaternion.new()) -->  1w 0x 0y 0z
```
# Creating a quaternion
## new
```lua
local w, x, y, z = ... -- any numbers here

local q = quaternion.new(w, x, y, z)
-- or
local q = quaternion.new{w=w, x=x, y=y, z=z}
-- or
local q = quaternion.new() -- to get the identity quaternion (no rotation)
```

## fromAxisAngle
```lua
local axis = vector.new(0,1,0)
local angle = math.rad(90)
local q = quaternion.fromAxisAngle(axis, angle)
```

## fromVectors
```lua
local from = vector.new(1,0,0)
local to = vector.new(0,0,1)
local q = quaternion.fromAxisAngle(from, to)
```

## fromMatrix
```lua
local mat = ... -- 3x3 matrix here (could be ship.getRotationMatrix())
local q = quaternion.fromMatrix(mat)
```

# Quaternion Operations
```lua
local q1, q2 = ... -- 2 quaternions

local q_add = q1 + q2 -- adds their parameters (w1+w2, x1+x2, ..)
local q_sub = q1 - q2 -- subtracts their parameters

local q3 = q1 * q2       -- combines the rotations of the 2 quaternions
local q4 = q1 * (1 / q2) -- combines q1 and the inverse rotation of q2
local q5 = q1 / q2 -- equivalent of q1 * (1 / q2)
```

# Instance methods
## :length()
```lua
-- just like vectors, quaternions have a length but expressed as sqrt(w^2 + x^2 + y^2 + z^2)
local q = ...
local length = q:length()
```

## :normalize()
```lua
local q = ...
local q_unit = q:normalize() -- returns a quaternion with a length of 1
```

## :conjugate()
```lua
local q = ...
local q_inv = q:conjugate() -- returns the opposite rotation for the quaternion (without inversing the length)
```

## :inverse()
```lua
local q = ...
local q_inv = q:inverse() -- returns the opposite rotation & opposite length
```

## :transformVector(vector)
```lua
local q, v = ...
local rotated_vector = q:transformVector(v) -- rotates the vector by the rotation of the quaternion
```

## :toAxisAngle()
```lua
local q = ...
local axis, angle = q:toAxisAngle() -- returns the axis angle given to create the quaternion
```

## :toMatrix()
```lua
local q = ...
local mat = q:toMatrix() -- returns the matrix given to create the quaternion
```