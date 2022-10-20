The Input static class provides an interface for key presses and mouse clicks.

## Fields
#### `public static List<Key> keysPressed`
Contains all currently held keys.

#### `public static List<Key> keysPressedThisFrame`
Contains all keys pressed on the current frame.

#### `public static List<Key> keysReleasedThisFrame`
Contains all keys released on the current frame.

#### `public static bool MouseHeld`
Evaluates to true if the mouse left button is currently held.

#### `public static bool MouseClicked`
Evaluates to true if the mouse left button was pressed on the current frame.

#### `public static bool MouseReleased`
Evaluates to true if the mouse left button was released on the current frame.

## Methods
#### `public static bool IsPressed(Key key)`
Evaluates to true if the given key is currently pressed.

#### `public static bool WasPressedThisFrame(Key key)`
Evaluates to true if the given key was pressed on the current frame.

#### `public static bool WasReleasedThisFrame(Key key)`
Evaluates to true if the given key was released on the current frame.