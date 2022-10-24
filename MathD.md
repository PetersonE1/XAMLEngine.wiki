A static class containing useful math functions.

## Methods
#### `public static double Repeat(double min, double max, double value)`
Loops a value between the minimum and maximum values (a value of `4` given `1, 3` returns `1`, a value of `5` returns `2`, and so on).

#### `public static double Distance(Vector2D point1, Vector2D point2)`
Returns the distance between two points.

#### `public static double Lerp(double x, double y, double percent)`
Return a value `percent` of the way between `x` and `y`, looping for percentages over `1`.

#### `public static Vector2D VLerp(Vector2D point1, Vector2D point2, double percent)`
Returns a point `percent` of the way between `point1` and `point2`, looping for percentages over `1`.

#### `public static double RLerp(double x, double y, double value)`
Returns the percent of the way `value` is between `x` and `y`.