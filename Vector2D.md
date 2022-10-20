A struct providing a single variable which contains two doubles: x and y.

## Initializers
#### `public Vector2D()`
Initializes with `x, y = 0`.

#### `public Vector2D(double x, double y)`
Sets the corresponding values.

#### `public Vector2D(Vector2D input)`
Copies the given Vector2D.

## Operator Overloads
When the four basic operations are performed between a Vector2D and a one-dimensional number, the resultant Vector2D has had each of its individual values performed upon in the same manner.

Additionally, Vector2Ds can be compared.

When converted to a string, it returns $@"{x}, {y}"