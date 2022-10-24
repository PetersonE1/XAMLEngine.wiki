Adds a new DottedLine instance class.

## Fields
#### `Vector2D[] points`
An array of points to draw straight lines between.

#### `double length`
An automatically calculated total length of all segments.

#### `bool autofill`
Determines the function of `dots`.

#### `int dots`
If `autofill == false`, this determines the total number of dots that make up the line, spread evenly across. If `autofill == true`, this determines the space between the dots, with the total amount being calculated to fit.

## Methods
#### `public DottedLine(Vector2D[] points, int dots = 5, bool autofill = false)`
Instantiates a new dotted line.

#### `public void SetPoint(int point, Vector2D coords)`
Attempts to set point of index `point` to `coords`, recalculating the line. Catches and logs IndexOutOfRange exceptions.

#### `public void Remove()`
Clears a line.

#### `public void UpdateLine()`
Recalculates and redraws a line. Called automatically when setting a point using `SetPoint()`.