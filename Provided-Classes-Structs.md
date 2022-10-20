# Entity
Entity is a base class that functions similarly to UnityEngine's MonoBehaviour.

## Fields and Static Methods

#### Shape
The `shape` field contains a `Shape` object to serve as its physical mesh and renderer.

#### Name
The identifier for the object, functionally similar to a tag.

#### `bool Move(Vector2D units)`
Moves the entity's shape the specified number of units. If `Manager.borders == true`, will prevent the shape from moving beyond the edges of the window, returning true if it would have otherwise done so.

#### `void Destroy()`
Destroys the entity and its shape.

#### `void SetActive()`
Prevents Entity instance methods from running, hides its shape, and excludes it from collision calculations.

#### `Vector2D GetPosition()`
Returns the object's position on the canvas.

#### `static T Instantiate<T>(string name, Shape shape, double x = 0, double y = 0) where T : Entity, new()`
Instantiates a new Entity of type T (used for derived classes), setting its `name` and `shape` fields and optionally a position on the canvas.

#### `static T Instantiate<T>(string name, Shape shape, int z, double x = 0, double y = 0) where T : Entity, new()`
Same as above function, but sets the z-index on the canvas of the sprite.

#### `static T Instantiate<T>(string name) where T : Entity, new()`
Instantiates an empty Entity of type T.

#### `static TriggerBox InstantiateTrigger(string name, Shape shape, double x = 0, double y = 0, Action<Entity> enter = null, Action<Entity> leave = null, Action<Entity> stay = null)`
Instantiates a new `TriggerBox` with the specified TriggerEnter, TriggerLeave, and TriggerStay actions (can be null).

## Instance Methods

#### `public virtual void Start() { }`
Called when the MainWindow initializes.

#### `public virtual void Awake() { }`
Called when the Entity is created.

#### `public virtual void Update(double deltaTime) { }`
Called every frame, providing the time elapsed between frames (in milliseconds).

#### `public virtual void LateUpdate() { }`
Called after all `Update()` functions are complete.

#### `public virtual void OnEnable() { }`
Called when enabled.

#### `public virtual void OnDisable() { }`
Called when disabled or destroyed.

#### `public virtual void OnCollision(Entity collider) { }`
Called every frame this Entity's shape is colliding with another.

#### `public virtual void OnCollisionEnter(Entity collider) { }`
Called the first frame this Entity's shape collides with another.

####  `public virtual void OnCollisionExit(Entity collider) { }`
Called the frame this Entity's shape is no longer colliding with an another (handled individually).