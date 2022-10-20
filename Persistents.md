Provides the ability to store and retrieve persistent data, stored in a text file.

## Methods
#### `public static void SetValue(string key, string value)`
Stores the string `value` under the corresponding `key`.

#### `public static string GetValue(string key, string defaultValue)`
Attempts to retrieve the value attached to `key`. If unsuccessful, returns `defaultValue`.