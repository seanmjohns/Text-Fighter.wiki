# Explains the classes, methods, and fields in the game's code

## Table of Contents - ADD LINKS LATER
 - [TextFighter](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#class-textfighter)

## Class TextFighter

TextFighter is the class that has the main method and has most of the methods

### Fields

#### `public static boolean testMode`

True when the game is running in pack test mode.

True when the `run.sh` script is executed with the `--test` option. 

#### `public static boolean parsingPack`

True when the game is loading resources from a pack (Not the default pack) in the resource loading methods.

#### `public static File versionFile`

The file that stores the version (VERSION.txt).
Set to `new File("../../../VERSION.txt")`

#### `public static String version`

Stores the version.

#### `public static String gameName`

Stores the current save's name.

#### `public static Player player`

Stores the player instance.

#### `public static Enemy currentEnemy`

Stores the current enemy.
Set to 'new Enemy()'

#### `public static File currentGameFile`

Stores the file that the save is located in.

#### `public static String output`

The string that stores the output of player actions.
Set to `""`

#### `public static File packUsed`

Stores the directory of the current pack.

#### `public static File resourcesDir, tagFile, interfaceDir, locationDir, enemyDir, savesDir, achievementDir, itemDir`

Stores the different directories in the default pack.

#### `public static File configDir`

Stores the directory of the config stuff.

#### `public static File packFile`

Stores the config file that defines the wanted pack.

#### `public static File packDir`

Stores the directory where mods go.

#### `public static JSONParser parser`

Stores the json parser.

#### `public static ArrayList<Location> locations`

Stores all the locations.

#### `public static ArrayList<String> saves`

Stores all the save names.

#### `public static ArrayList<Enemy> enemies`

Stores all the enemies.

#### `public static ArrayList<Enemy> possibleEnemies`

Stores all the enemies that the player can fight (filtered by setPossibleEnemies()).

#### `public static ArrayList<Achievement> achievements`

Stores all the achievements.

#### `public static ArrayList<Armor> armors`

Stores all the armors.

#### `public static ArrayList<Weapon> weapons`

Stores all the weapons.

#### `public static ArrayList<SpecialItems> specialItems`

Stores all the special items.

#### `public static ArrayList<Tool> tools`

Stores all the tools.

#### `public static boolean needsSaving`

True if a game variable that is stored in the save file is changed (If it needs to be saved).

#### `public static <CustomVariable> playerCustomVariables, enemyCustomVariables, toolCustomVariables, armorCustomVariables, weaponCustomVariables, specialitemCustomVariables`

Hold the custom variables of each type of thing respectively. Each type is passed their respective array to their constructor.

#### `public static (respective type) getWeaponByName(String name), getArmorByName(String name), getToolByName(String name), getSpecialItemByName(String name), getEnemyByName(String name)

Returns the item of the name given from the respective item array.

### Methods

#### `public static void addToOutput(String msg)`

Add to output adds a string to the output string.  
The output string is displayed just after the previous command.

#### `public static String getVersionFromFile()`

Loads the version from the `VERSION.txt` file. Not usually used in mods.

Returns the version

#### `getVersion()`

Returns the version (The [version](https://github.com/pigcoder3/Text-Fighter/wiki/Docs--(In-progress-of-Writing)#public-static-file-versionfile) field).

#### `public static boolean loadResources()`

Sets all of the resource files and directories.

Loads config, then custom default values, then custom variables loads all of the resources in the following order: items, parsing tags, interfaces, locations, enemies, achievements.

Then it determines if the saves directory exists. If not, try to make a new one. If it cant do that, return false.

Returns true if there are no problems in loading all except the config and custom default values.

#### `public static Object loadMethod(Class type, JSONObject obj, Class parentType)`

The `type` is the type of method.  
The `obj` is the object that the method is stored in.
The `parentType` is the type of method or other class that the parent is.

Loads a singular method.

The game loads the method, class, field, and field class as strings from the file.

The game then turns the raw argument types (`argumentTypesString`) into classes from the file.

The game then gets the class, field class, field, and method from the strings given.

Then the arguments are converted from their original string type to the correct corresponding argumentType.

The game then creates the method from the type and returns it. Some variables are created here that define some special parts of certain methods (Like `chance` of Reward methods).

#### `public static ArrayList loadMethods(Class type, JSONArray methodArray, Class parentType)`

The `type` stores the type of methods being loaded.  
The `methodArray` is the array where all the methods are stored that are to be loaded.
The `parentType` is the type of the Object that owns the methods.

The game iterates through the JSONArray and calls loadmethod on each JSONObject and adds them to an array.

The method then returns an array that contains all of the methods loaded.

#### `public static boolean loadInterfaces()`

returns `true` if interface loading was successful (To a non-fatal extent).

First determines if there is a pack to be loaded from. If so, load from it.

The game then determines what interfaces should be omitted from the default pack (Assuming that there is a pack to be loaded from).

The game then loads from the pack, then loads from the default pack.

#### `public static boolean loadLocations()`

returns `true` if location loading was successful (To a non-fatal extent).

Does the same as above in finding if a mod is to be loaded from and finding things to be omitted.

The game then loads choices, premethods, and postmethods.

#### `public static boolean loadEnemies()`

returns `true` if location loading was successful (To a non-fatal extent).

Does the same as above in finding if a mod is to be loaded from and finding things to be omitted.

The game then loads their values, actions, premethods, and postmethods.

#### `public static boolean loadParsingTags()`

returns `true` if location loading was successful (To a non-fatal extent).

Does the same as above in finding if a mod is to be loaded from, but NOT to find anything to be omitted, because there are not omit files.

The game then loads the tags and their methods.

#### `public static boolean loadAchievements`

returns `true` if location loading was successful (To a non-fatal extent).

Does the same as above in finding if a mod is to be loaded from and finding things to be omitted.

The game then loads each achievement and their methods and requirements.

#### `public static boolean loadItems()`

returns `true` if location loading was successful (To a non-fatal extent).

Does the same as above in finding if a mod is to be loaded from and finding things to be omitted.

The game then loads each item by type and puts them into their respective array fields of the TextFighter class.

#### `public static boolean loadCustomVariables`

returns false if it fails to load the custom variables

Loads the custom variables from the specified modpack(If there is one) then the default pack.

#### `public static void loadConfig()`

Does not return if failed because config is not fatal if it fails to load.

The game loads the pack that is specified in the `[packFile](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-file-packfile)`

Then it loads the colors from the `display` file.

#### `public static void loadDefaultValues()`

Loads the custom default values from the mod pack.

The game determines if a pack is to be loaded. If not, there are no custom default values to be loaded.

It then loads every custom default value there is.

#### `public static boolean loadGame(String saveName)`

If it fails to load, return false.

The game loads all of the values from the save file given.

#### `public static boolean newGame(String name)`

If it fails to write a new file, return false.

The game writes to a save file the defaults and creates a new Player instance.

#### `public static boolean saveGame() {

If it fails to write a new file, return false.

The game writes all of the game values to a save file.

#### `public static void addSave(String name)`

Adds the name to the [saves](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arrayliststring-saves) array field.

#### `public static void removeSave(String name)`

Removes a save from the save array and removes the save file given.

#### `public static void setPossibleEnemies()`

Filters the possible enemies based on their levelRequirements and Requirement methods.

Sets the `[possibleEnemies](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arraylistenemy-possibleenemies)` arraylist field.

#### `public static void sortEnemies()`

Sorts the enemies by their difficulty (from highest to lowest).

Sets the `[enemies](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arraylistenemy-possibleenemies) arraylist` field.

#### `public static ArrayList<String> getPossibleEnemyOutputs()`

Returns all the outputs of the possible enemies.

#### `public static boolean movePlayer(String location)`

Returns `true` if successful.

Moves the player to a new location. Invokes the postmethods of the previous location and the premethods of the new location.

#### `public static boolean invokePlayerInput()`

Returns `true` if the player put in valid input.

It invokes the methods of the choice the player chose.

#### `public static boolean fight(String enemy)`

Returns false if the game is supplied with an invalid enemy.

Makes the player and the enemy fight each other.

The player makes a choice, then the enemy makes a choice (Randomized, with attack having a guaranteed 50% chance of occurring).

#### `public static void playerWins()`

Moves the player to the win location.

This will likely do more in the future.

#### `public static void exitGame(int code)`

Calls System.exit(code)

#### `public static boolean gameLoaded()`

Determines if a game is loaded by testing if the currentSave file is not null and returns the value.

#### `public static void playGame()`

The basic function that gets player input, outputs output, saves game if needed, and clears the screen.

#### `public static void main(String[] args)`

Determines if the game is being run in pack test mode.

#### `public static void doNothing()`

Does literally nothing.

## Class Player

### Fields

All of the default variables can be changed by [mod packages](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs)

#### `static void defaultLevel`

Set to 1 by defalult

Stores the default level.  

## Class PackMethods

### Methods

#### `public static boolean areThereAnySaves()`

Calls the [getSaveFiles()](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arrayliststring-getsavefiles) method and determines if the array it returns is empty.

#### `public static ArrayList<String> getSaveFiles()`

Iterates through the save directory and sets the [saves](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arrayliststring-saves) arraylist.

Returns all of the saves it finds.

#### `public static ArrayList<String> getChoiceOutputs()`

Returns all of the outputs of the current locations possible choices.

#### `public static int calculateFromTwoIntegers(int value1, String calculation, int value2)`

Returns the output of `value1` `calculation` `value2`.

The calculation must be `+`, `-`, `*`, `/`.

eg. 1 + 2.

#### `public static double calculateFromTwoDoubles(double value1, String comparison, double value2)`

Returns the output of `value1` `calculation` `value2`.

The calculation must be `+`, `-`, `*`, `/`.

eg 1.2 + 2.56

#### `public static variableComparison(String value1, String value2)`

Compares the two values and returns true if they are the same.

#### `public static variableComparison(double value1, String comparison, double value2)`

Compares the two values and returns true if the comparison returns true.

the comparison must be `=`, `<`, `>`, `<=`, `>=`.

#### `public static variableComparison(int value1, String comparison, int value2)`

Compares the two values and returns true if the comparison returns true.

the comparison must be `=`, `<`, `>`, `<=`, `>=`.