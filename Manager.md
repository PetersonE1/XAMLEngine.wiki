The Manager static class provides engine settings, global variables, static functions, events, and an interface with XAML objects in the MainWindow. It also manages all Entity objects.

## Engine Settings
#### `borders`
When true, Entities cannot be moved outside of the main window using the `Entity.Move()` function. Readonly.

## XAML References
#### `random`
An instance of `System.Random`.

#### `canvas`
A reference to the Canvas element in the MainWindow.

#### `t_end`
A textbox containing the words "GAME OVER", hidden and disabled by default.

#### `t_score`
A textbox containing the current score.

#### `t_high`
A textbox containing the user's high score, hidden and disabled by default.

#### `b_end`
A button which shuts down the applications.

## Global Variables
#### `runTime`
Stores the length of time the application has been active, in seconds.

## Events
#### `screenHandler`
Fires when the screen loads.

## Methods
#### `public static void Invoke(Action action)`
Invokes the Action on the current application's dispatcher.

#### `public static void EndGame()`
Disables all Entities, enables and makes visible the end of game text boxes and button, and sets a new high score (if applicable).