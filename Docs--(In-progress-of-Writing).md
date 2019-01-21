# Explains the classes, methods, and fields in the game's code

## Class TextFighter

TextFighter is the class that has the main method and has most of the methods

### Fields

#### `public static boolean testMode`

True when the game is running in pack test mode.

True when the `run.sh` script is executed with the `--test` option. 

#### `public static boolean parsingPack`

True when the game is loading resources from a pack (Not the default pack) in the resource loading methods.

#### `public static boolean defaultpackmsgs`

True when the game is running in test pack mode and `run.sh` is run with `--defaultpackmsgs` option.  
Does not do anything if `run.sh` is not run with `--test`.

### Methods

#### `addToOutput(String msg)`

Add to output adds a string to the output string.  
The output string is displayed just after the previous command.

#### `getVersionFromFile()`

Loads the version from the `VERSION.txt` file. Not usually used in mods.