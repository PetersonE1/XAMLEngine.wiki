An Entity derivative which calls the Actions passed during construction on collision.

## Fields
#### `TriggerEnter`
The action called `OnCollisionEnter()`.

#### `TriggerLeave`
The action called `OnCollisionExit()`.

#### `TriggerStay`
The action called `OnCollision()`.

## Methods
On collision enter, exit, or stay, the TriggerBox invokes the corresponding Action<Entity>, passing the collider.