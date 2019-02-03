# Explains the classes, methods, and fields in the game's code

For higher quality docs, see the docs directory in the source code.

## Table of Contents - ADD LINKS LATER
 - [TextFighter](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#class-textfighter)

## Class TextFighter

TextFighter is the class that has the main method and has most of the methods

This class has no constructors.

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

The player is the class of the player.

### Fields

All of the default variables can be changed by [mod packages](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs)

#### `static int defaultLevel`

Set to 1 by defalult

Stores the default level.  

#### `static int defaultExperience`

Set to 0 by default.

Stores the default experience.

#### `static int defaultScore`

Set to 0 by default.

Stores the default score.

#### `static int defaulthp`

Set to 50 by default.

Stores the default health.

#### `static int defaultmaxhp`

Set to 50 by default.

Stores the default max health.

#### `static int defaultCoins`

Set to 50 by default.

Stores the default coins.

#### `static int defaultMagic`

Set to 0 by default.

Stores the default magic.

#### `static int defaultMetalScraps`

Set to 0 by default.

Stores the default metal scraps.

#### `static int defaultStrength`

Set to 5 by default (Which is the strength of the player's fists).

Stores the default strength.

#### `static String defaultCurrentWeaponString`

Set to "fists" by default.

It holds the name of the (currentWeapon)[] - ADD LINK

#### `static int defaultHealthPotions`

Set to 0 by default.

Stores the amount of default health potions.

#### `static int defaultStrengthPotions`

Set to 0 by default.

Stores the amount of default strength potions.

#### `static int defaultInvincibilityPotions`

Set to 0 by default.

Stores the default invincibility potions.

#### `static int defaultTurnsWithStrengthLeft`

Set to 0 by default.

Stores the default fight turns with the strength potion left when the player instance is created.

#### `static int defaultTurnsWithInvinciblityLeft`

Set to 0 by default.

Stores the default fight turns with the invincibility potion effect left when the player instance is created.

#### `static int defaultHpHealthPotionsGive`

Set to 30 by default.

Stores the amount of hit points health potions restore

#### `static int defaultTurnsStrengthPotionsGive`

Set to 2 by default.

Stores the amount of turns with the strength effect that strength potions give.

#### `static int defaultTurnsInvincibilityPotionsGive`

Set to 2 by default.

Stores the amount of turns with the invincibility effect that invincibility potions give.

#### `private boolean alive`

Set to true by default.

Stores if the player is alive.

#### `private boolean inFight`

Set to false by default.

Stores if the player is currently fighting an enemy.

#### `private double totalProtection`

Set to 0 by default.

Stores how much the player is protected by armor.

if the value is 57, then the protection is 57%.

#### `private Weapon currentWeapon`

Set to null.

Stores the current weapon the player has equipped.

#### `private int level`

Set to (defaultLevel)[] - ADD A LINK

Stores the player's current level.

#### `private int experience`

Set to (defaultExperience)[] - ADD A LINK

Stores the player's current experience.

#### `private int score`

Set to (defaultScore)[] - ADD A LINK

Stores the player's current score.

#### `private int hp`

Set to (defaulthp)[] - ADD A LINK

Stores the player's current health.

#### `private int maxhp`

Set to (defaultMaxhp)[] - ADD A LINK

Stores the player's maximum health.

#### `private int strength`

Set to (defaultStrength)[] - ADD A LINK

Stores the player's current strength.

NOTE: the strength potion effect does not effect this variable, but doubles the value sent to the enemy's (damaged)[] - ADD A LINK method.

The strength will usually be just the (currentWeapon's)[] - ADD A LINK damage.

#### `private int healthPotions`

Set to (defaultHealthPotions)[] - ADD A LINK

Stores the amount of health potions the player has.

#### `private int strengthPotions`

Set to (defaultStrengthPotions)[] - ADD A LINK

Stores the amount of strength potions the player has.

#### `private int invincibilityPotions`

Set to (defaultInvincibilityPotions)[] - ADD A LINK

Stores the amount of invincibility potions the player has.

#### `private int turnsWithStrengthLeft`

Set to (defaultTurnsWithStrengthLeft)[] - ADD A LINK

Stores how many turns the player has with the strength effect left.

#### `private int turnsWithInvincibilityLeft`

Set to (defaultTurnsWithInvincibilityLeft`)[] - ADD A LINK

Stores how many turns the player has with the invincibility effect left.

#### `private int coins`

Set to (defaultCoins)[] - ADD A LINK

Stores how many coins the player has.

#### `private int magic`

Set to (defaultMagic)[] - ADD A LINK

Stores how much magic (A currency) the player has.

#### `private int metalScraps`

Set to (defaultMetalScraps)[] - ADD A LINK

Stores how many metal scraps (A currency) the player has.

#### `private Location location`

Set to null.

Stores the location the player is currently at.

#### `private boolean gameBeaten`

Set to false.

Stores whether or not the player has beaten the game (Beaten the final boss).

#### `private boolean canBeHurtThisTurn`

Set to true.

Stores whether or not the player can be hurt this turn (Not related to invincibility).

#### `private ArrayList<Item> inventory`

Set to an empty ArrayList<Item>

Stores all items the player has.

#### `private ArrayList<Achievement> achievements`

Set to an empty ArrayList<Achievement>

Stores all the achievements the player has earned.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>

Stores all the customVariables that the play has.

### Methods

#### `public ArrayList<CustomVariables> getCustomVariables()` 

Returns the (customVariables)[] - ADD A LINK array.

#### `public Object getCustomVariableFromName(String name)`

Returns the value of a custom variable that is found with the name given.

#### `public void setCustomVariableByName(String name, Object value)`

Sets the value of the custom variable with the given name to the value given.

#### `public void attack(String customString)`

customString is a custom output message that is printed alongside the regular output.

The attack method is really messed up right now, so I'll fix this later.

#### `public boolean getAlive()`

returns the value of (alive)[] - ADD A LINK

#### `public void setAlive(Boolean b)`

Sets the value of alive to the given value.

If the value of (alive)[] - ADD A LINK is now false, then invoke the (died)[] - ADD A LINK method.

#### `public void died()`

Tells the player that they died, and removes the current save (Unless the game has already been beaten).

#### `public boolean getInFight()`

returns the value of (inFight)[] - ADD A LINK

#### `public void setInFight(boolean b)`

Sets the value of (inFight)[] - ADD A LINK to the value given.

#### `public void getTotalProtection()`

returns the value of (totalProtection)[] - ADD A LINK.

#### `public void calculateTotalProtection()`

Adds the protections of all armors in the player's inventory (Yes, it will add duplicate chestplate protections).

It sets the (totalProtection)[] - ADD A LINK field to this value.

#### `public Weapon getCurrentWeapon()`

Returns the value of (currentWeapon)[] - ADD A LINK.

#### `public String getCurrentWeaponName()`

Returns the (currentWeapon's)[] - ADD A LINK name.

#### `public void setCurrentWeapon(String name)`

Gets a weapon from the player's inventory and sets the (currentWeapon)[] - ADD A LINK field to it.

If the player does not have that weapon, tell the player that they do not have that weapon (not return, but call (TextFighter.addToOutput())[] - ADD A LINK).

#### `public void calculateStrength()`

Sets the (strength)[] - ADD A LINK to the (currentWeapon's)[] - ADD A LINK damage.

#### `public int getStrength()`

returns the value of the (strength)[] - ADD A LINK field.

#### `public void increaseHealthPotions(int a), increaseStrengthPotions(int a), increaseInvincibilityPotions(int a)`

Increases the respective potion type by the amount given. If the amount of that potion type the player has is less than 0, then it is set to 0.

#### `public void decreaseHealthPotions(int a), decreaseStrengthPotions(int a), decreaseInvincibilityPotions(int a)`

Decreases the respective potion type by the amount given. If the amount of that potion type the player has is less than 0, then it is set to 0.

#### `public void setHealthPotions(int a), setStrengthPotions(int a), setInvincibilityPotions(int a)`

Sets the respective potion to the value given. If the amount of that potion type the player has is less than 0, then it is set to 0.

#### `public int getHealthPotions(), getStrengthPotions, getInvincibilityPotions`

Returns the amount of the respective potion type.

#### `public void useHealthPotion()`

Increase the player's (health)[] - ADD A LINK by (hpHealthPotionsGive)[] - ADD A LINK.

If the player's health is greater than (maxhp)[] - ADD A LINK, then set it to maxhp.

#### `public void useStrengthPotion()`

Set (turnsWithStrengthLeft)[] - ADD A LINK to (turnsStrengthPotionsGive)[] - ADD A LINK.

Does not actually change the (strength)[] - ADD A LINK value, but doubles the strength value given to the enemy's (damaged)[] - ADD A LINK method.

#### `public void useInvincibilityPotion()`

Set (turnsWithInvincibilityLeft)[] - ADD A LINK to (turnsInvincibilityPotionsGive)[] - ADD A LINK.

This will make the player immune to taking damage.

#### `public void increaseTurnsWithInvincibility(int a), increaseTurnsWithStrength(int a)`

Increases their respective values by the value given. If the new value is less than 0, then it is set to 0.

#### `public void decreaseTurnsWithInvincibility(int a), decreaseTurnsWithStrength(int a)`

Decreases their respective values by the value given. If the new value is less than 0, then it is set to 0.

#### `public int getTurnsWithStrengthLeft(), getTurnsWithInvincibilityLeft()`

returns their respective values.

#### `public void setTurnsWithStrengthLeft(int a), setTurnsWithInvincibilityLeft(int a)`

Sets their respective values to the values given. If the new value is less than 0, then it is set to 0.

#### `public int getLevel()`

returns the player's current (level)[] - ADD A LINK.

#### `public void increaseLevel(int a)`

Increases the (level)[] - ADD A LINK by the amount given. If the new (level)[] - ADD A LINK is less than 1, then it is set to 1.

#### `public void decreaseLevel(int a)`

Decreases the (level)[] - ADD A LINK by the amount given. If the new (level)[] - ADD A LINK is less than 1, then it is set to 1.

#### `public int getExperience()`

Returns the player's current (experience)[] - ADD A LINK.

#### `public void increaseExperience(int a)`

Increases the (experience)[] - ADD A LINK by the amount given. If the new (experience)[] - ADD A LINK is less than 1, then it is set to 1.

The game checks to see if the player leveled up ((checkForLevelUp))[] - ADD A LINK

#### `public void decreaseExperience(int a)`

Decreases the (experience)[] - ADD A LINK by the amount given. If the new (experience)[] - ADD A LINK is less than 1, then it is set to 1.


#### `public boolean checkForLevelUp()`

returns false if the player does not have enough experience (must be greater than level*10+100).

If true, reset the player's experience to 0, increase the player's level, and tell the player that they have leveled up.

#### `public int getScore()`

returns the player's current (score)[] - ADD A LINK

#### `public void increaseScore(int a)`

increases (score)[] - ADD A LINK by the amount specified. The player's score can go below 0.

#### `public void decreaseScore(int a)`

decreases (score)[] - ADD A LINK by the amount specified. The player's score can go below 0.

#### `public int getHp()`

returns the player's current (hp)[] - ADD A LINK

#### `public int damaged(int a, String customString)`

If the player is invincible right now, then tell the player and don't do any damage.

The game outputs the customString (A string outputted alongside the default output).

The player's (health)[] - ADD A LINK is decreased by a/(totalProtection)[] - ADD A LINK.

If the player's hp goes below 0, then it is set to 0.

#### `public void health(int a)`

Increases the player's (health)[] - ADD A LINK by the amount given.

If the player's hp goes below 0 (Because of a negative input), then it is set to 0.

#### `public int getMaxHp()`

returns the player's (maxhp)[] - ADD A LINK.

#### `public void setMaxHp()`

Sets the player's (maxhp)[] - ADD A LINK. If the maxhp is less than 0, then it is set to 0.

#### `public int getCoins()`

returns the player's (coins)[] - ADD A LINK amount.

#### `public void spendCoins(int a)`

Decreases the player's (coins)[] - ADD A LINK by the amount given. If the value goes below 0, then don't do anything (The coins value should not change).

#### `public void gainCoins(int a)`

Increases the player's (coins)[] - ADD A LINK by the amount given. If the value goes below 0, then set it to 0.

#### `public int getMagic()`

Returns the player's current (magic)[] - ADD A LINK points.

#### `public void spendMagic(int a)`

Decreases the player's (magic)[] - ADD A LINK by the amount given. If the value goes below 0, then don't do anything (The magic value should not change).

#### `public void gainMagic(int a)`

Increases the player's (magic)[] - ADD A LINK by the amount given. If the value goes below 0, then it is set to 0.

#### `public int getMetalScraps()`

Returns the player's (metalScraps)[] - ADD A LINK amount.

#### `public void spendMetalScraps(int a)`

Decreases the player's (metalScraps)[] - ADD A LINK by the amount given. If the value goes below 0, then don't do anything (The magic value should not change).

#### `public void gainMetalScraps(int a)`

Increases the player's (metalScraps)[] - ADD A LINK by the amount given. If the value goes below 0, then don't do anything (The magic value should not change).

#### `public Location getLocation()`

return's the player's current (location)[] - ADD A LINK.

#### `public void setLocation(String loc)`

If loc is null, do nothing.

Sets the player's current (location)[] - ADD A LINK. 

#### `public boolean getGameBeaten()`

returns (gameBeaten)[] - ADD A LINK.

#### `public void setGameBeaten(boolean b)`

Sets (gameBeaten)[] - ADD A LINK to the given value.

#### `public boolean getCanBeHurtThisTurn()`

returns (canBeHurtThisTurn)[] - ADD A LINK.

#### `public void setCanBeHurtThisTurn(boolean b)`

Sets (canBeHurtThisTurn)[] - ADD A LINK to the given value.

#### `public ArrayList<Item> getInventory()`

Returns the player's (inventory)[] - ADD A LINK.

#### `public void addToInventory(String name, String type)`

If either the name or type is null, return false.

Loops through the TextFighter arrayList of the given type (eg. weapon, tool) and adds a clone of the item found with that name to the inventory.

If that item does not exist, it tells the player.

#### `public void removeFromInventory(String name, String type)`

If either the name or type is null, return false.

Loops through the (inventory)[] - ADD A LINK for the item that matches that name and type, then removes the item it finds. If nothing is found, the game tells the player that he/she does not have that item.

#### `public boolean isCarrying(String name, String type)`

If either the name or type is null, return false.

Loops through the (inventory)[] - ADD A LINK looking for an item with the name and type given. If it finds one, return true. If not, return false.

#### `public Item getFromInventory(String name, String type)`

If either the name or type is null, return false.

Loops through the (inventory)[] - ADD A LINK and looks for an item that has the given name and type. If it finds one, return it. If not, tell the user that none was found and return null.

#### `public ArrayList<Achievement> getAchievements()`

returns the (achievements)[] - ADD A LINK array.

### Constructors

#### `Player(int hp, int maxhp, int coins, int magic, int metalScraps, int level, int experience, int score, int healthPotions, int invincibilityPotions, Weapon currentWeapon, boolean gameBeaten, ArrayList<Item> inventory, ArrayList<CustomVariable> customVariables)`

Just sets the fields that correspond with each argument (The names correspond).

Then calls calculateTotalProtection() to set the (totalProtection)[] - ADD A LINK and calls calculateStrength to set (strength)[] - ADD A LINK.

#### `Player(Weapon currentWeapon, ArrayList<CustomVariable> customVariables)`

Sets currentWeapon and customVariables.

#### `Player(ArrayList<CustomVariable> customVariables)

Sets customVariables.

#### `Player()`

Just create a new instance with nothing.

## Class PackMethods

The PackMethods class is intended to store methods that would most likely be used by mods. 

There are no fields in this class.

There are no constructors for this class.

### Methods

#### `public static ArrayList<String> getAllItemSimpleOutputsFromInventory(String type)`

If type is null or "all", then it will get all types, otherwise is should be weapon, tool, armor, or special item.

Loops through player inventory and gets the **simple output** of all items it finds of the given type. It returns all of the outputs in an ArrayList<String>.

#### `public static ArrayList<String> getAllItemOutputsFromInventory(String type)`

If type is null or "all", then it will get all types, otherwise is should be weapon, tool, armor, or special item.

Loops through player inventory and gets the **output** of all items it finds of the given type. It returns all of the outputs in an ArrayList<String>.

#### `public static ArrayList<String> getAllItemSimpleOutputs(String type)`

If type is null or "all", then it will get all types, otherwise is should be weapon, tool, armor, or special item.

Loops through the arrayList in TextFighter of the given type and gets the **simple output** of all items in it. It returns all of the outputs in an ArrayList<String>.

#### `public static ArrayList<String> getAllItemOutputs(String type)`

If type is null or "all", then it will get all types, otherwise is should be weapon, tool, armor, or special item.

Loops through the arrayList in TextFighter of the given type and gets the **output** of all items in it. It returns all of the outputs in an ArrayList<String>.

#### `public static String getOutputByNameAndType(String name, String type)`

If type or name is null, returns a null string.

Loops through the arrayList in TextFighter of the given type and gets the **output** of the item that matches the name given.

#### `public static ArrayList<String> getChoiceOutputs()`

Gets the player's current (location)[] - ADD A LINK and gets the output of all of the possible choices and returns them in a String ArrayList.

#### `public static boolean areThereAnySaves()`

Calls the [getSaveFiles()](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arrayliststring-getsavefiles) method and determines if the array it returns is empty.

#### `public static ArrayList<String> getSaveFiles()`

Iterates through the save directory and sets the [saves](https://github.com/pigcoder3/Text-Fighter/wiki/Docs#public-static-arrayliststring-saves) arraylist.

#### `public static void setPossibleEnemies()`

Loops through the (enemies)[] - ADD A LINK array and determines if the requirements are met for each enemy. If all requirements are met for an enemy it is added to an arrayList that the (possibleEnemies)[] - ADD A LINK array is set to at the end of the method.

Returns all of the saves it finds.

#### `public static ArrayList<String> getPossibleEnemyOutputs()`

Returns all the outputs of the possible enemies.

#### `public static boolean movePlayer(String location)`

Returns `true` if successful.

#### `public static boolean movePlayer(String location)`

returns false if failed to move the player.

If location is null, then return false.

loops through the (locations)[] - ADD A LINK arrayList in (TextFighter)[] - ADD A LINK and sets the player's (location)[] - ADD A LINK to the one it finds (using (Player.setLocation()[] - ADD A LINK). Before it sets the new one, it invokes any premethods of the current location, then sets the new location, then invokes premethods of the new location.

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

## Class CustomVariable

Custom variables are useful for creating new game mechanics that would require fields in the classes themselves such as new currencies.

CustomVariable ArrayLists are in the classes of all types of items, Enemy, and Player.

### Fields

#### `private String name`

Set to null.

Stores the name of the variable which is how it is accessed.

#### `private Object value`

Set to null.

Stores the value of the variable.

#### `private Class valueType`

Set to null.

Stores the class of the value.

#### `private boolean inOutput`

Set to false.

Stores whether or not the variable is displayed in the output of an item/enemy.

#### `private boolean isSaved`

Set to false.

Stores whether or not the variable's value should be stored in a save file for future use.

These variables are never saved if they are parts of enemies.  
If it is a part of the player, then they are stored in the customVariables JSONArray in the save file.  
If it is a part of an item, then they are stored in the JSONObject that the item is stored in.

#### `public String getName()`

returns the (name)[] - ADD A LINK.

#### `public Object getValue()`

returns the (value)[] - ADD A LINK.

#### `public void setValue(Object o)`

o can be null.

sets the (value)[] - ADD A LINK to the value of o.

#### `public Class getValueType()`

returns (valueType)[] - ADD A LINK.

#### `public boolean getInOutput()`

returns (inOutput)[] - ADD A LINK.

#### `public boolean getIsSaved()`

returns (isSaved)[] - ADD A LINK.

### Constructors

#### CustomVariable(String name, Object value, Class valueType, boolean inOutput, boolean isSaved)`

The constructor just sets the fields to their respective arguments (Their names correspond).

## Class Achievement

This class stores achievements that the player can earn.

### Fields

#### `private String name`

Set to null.

Stores the name of the achievement.

#### `private ArrayList<Requirement> requirements`

Set to an empty ArrayList<Requirement>.

holds all the requirements for this achievement to be earned.

#### `private ArrayList<Reward> rewards`

Set to an empty ArrayList<Reward>.

Holds all the reward methods for this achievement.

### Methods

#### `public String getName()`

returns the (name)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public ArrayList<Reward> getRewards()`

returns the (rewards)[] - ADD A LINK.

#### `public String invokeRewards()`

Returns all of the rewards that the player received from the achievement.

Loops through all of its (rewards)[] - ADD A LINK and invokes them.

### Constructors

#### `Achievement(String name, ArrayList<Requirement> requirements, ArrayList<Reward> rewards)`

Just sets the corresponding fields.

## Class TFMethod

TFMethods are methods that are contained in ChoiceMethod arguments and fields, and arguments of all types of methods (Including TFMethods).

### Fields

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Class> argumentTypes`

Set to null.

Stores the classes of the (arguments)[] - ADD A LINK corresponding to index.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

#### `private ArrayList<Requirement> requirements`

Set to null

Stores all of the requirements of this TFMethod. It is only used by premethods and postmethods.

### Methods

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public int putInputInArguments(ArrayList<String> inputArgs, int inputArgsIndex)`

The method replaces any placeholders ("%ph%") with inputArgs and replaces any placeholders in any arguments that are TFMethods.

This is only called if it is a child of a ChoiceMethod or a distant child of one.

If everything goes well, the method returns the inputArgsIndex.
The method returns -1 if there were not enough inputArgs to fill the (arguments)[] - ADD A LINK array to the correct size (The size of the (argumentTypes)[] - ADD A LINK array).

If an argument (not the inputArgs) is null, the game just places null into the new methodArgs array.  
If an argument is just a regular argument, the game just places the argument into the new methodArgs array.  
If an argument is a TFMethod, the the game invokes putInputInArguments() on it (Replaces placeholders with the inputArgs). If a -1 is returned from this, then return a -1, because that means there is a problem.
If an argument is a placeholder ("%ph%"), then the game does inputArgs.get(inputArgsIndex), casts the output to the (argumentType), and increases inputArgsIndex by one.
When done, (arguments)[] - ADD A LINK is set to methodArgs.

If the field is a FieldMethod, then invoke putInputInArguments on it (Which just does the exact same thing as explained here). If that returns -1, then return -1, because that means there is a problem (Likely from not enough input arguments).

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `TFMethod(Method method, ArrayList<Object> arguments, ArrayList<Class> argumentTypes, Object field, ArrayList<Requirement> requirements)`

Sets each field that corresponds with each parameter.

## Class Reward

This class is used for rewards of enemy deaths and achievement gets.

### Fields

#### `public static int defaultChance`

Set to 100. (100% chance)

Stores the chance of the reward being received (Of the method being invoked).

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private ArrayList<Requirement> requirements`

Set to an empty ArrayList<Requirement>.

Stores the requirements.

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that do not change.

#### `private int chance`

Set to (defaultChance)[] - ADD A LINK.

Stores the chance of getting the reward (Of the (method)[] - ADD A LINK being invoked).

#### `private String rewardItem`

Set to null.

A string that tells the user what they were rewarded.

### Methods

#### `public ArrayList<Object> getArguments()`

returns (arguments)[] - ADD A LINK.

#### `public Method getMethod()`

returns (method)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns (requirements)[] - ADD A LINK.

#### `public String invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.


#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `Reward(Method method, ArrayList<Object> arguments, Object object, ArrayList<Requirement> requirements, int chance, String rewardItem)`

Sets each field that corresponds with each parameter.

## Class Requirement

The requirement class is used to determine if requirements for things like achievements are met.

### Fields

#### `public static boolean defaultNeededBoolean`

Set to true.

TFMethods are methods that are contained in ChoiceMethod arguments and fields, and arguments of all types of methods (Including TFMethods).

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Class> argumentTypes`

Set to null.

Stores the classes of the (arguments)[] - ADD A LINK corresponding to index.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

### Methods

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public boolean getNeededBoolean()`

returns then (neededBoolean)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `Requirement(Method method, ArrayList<Object> arguments, Object field, boolean neededBoolean)`
Sets each field that corresponds with each parameter.

## Class FieldMethod

These are methods that go where fields in methods go (If the field is not just a regular field).

### Fields

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Class> argumentTypes`

Set to null.

Stores the classes of the (arguments)[] - ADD A LINK corresponding to index.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

#### `private ArrayList<Requirement> requirements`

Set to null

Stores all of the requirements of this TFMethod. It is only used by premethods and postmethods.

### Methods

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public void setArguments(ArrayList<Object> args)`

sets the (arguments)[] - ADD A LINK to args.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public int putInputInArguments(ArrayList<String> inputArgs, int inputArgsIndex)`

The method replaces any placeholders ("%ph%") with inputArgs and replaces any placeholders in any arguments that are TFMethods.

This is only called if it is a child of a ChoiceMethod or a distant child of one.

If everything goes well, the method returns the inputArgsIndex.
The method returns -1 if there were not enough inputArgs to fill the (arguments)[] - ADD A LINK array to the correct size (The size of the (argumentTypes)[] - ADD A LINK array).

If an argument (not the inputArgs) is null, the game just places null into the new methodArgs array.  
If an argument is just a regular argument, the game just places the argument into the new methodArgs array.  
If an argument is a TFMethod, the the game invokes putInputInArguments() on it (Replaces placeholders with the inputArgs). If a -1 is returned from this, then return a -1, because that means there is a problem.
If an argument is a placeholder ("%ph%"), then the game does inputArgs.get(inputArgsIndex), casts the output to the (argumentType), and increases inputArgsIndex by one.
When done, (arguments)[] - ADD A LINK is set to methodArgs.

If the field is a FieldMethod, then invoke putInputInArguments on it (Which just does the exact same thing as explained here). If that returns -1, then return -1, because that means there is a problem (Likely from not enough input arguments).

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `FieldMethod(Method method, ArrayList<Object> arguments, ArrayList<Class> argumentTypes, Object field, ArrayList<Requirement> requirements)`

Sets each field that corresponds with each parameter.

## Class Location

Locations that the player can go to.

### Fields

#### `private String name`

Stores the name of the location.

##### `private ArrayList<UserInterface> interfaces`

Set to an empty ArrayList<UserInterface>.

Stores all of the (interfaces)[] - ADD A LINK for the location in order of how they are printed.

#### `private ArrayList<Choice> allChoices`

Set to an empty ArrayList<Choice>.

Stores all of the choices of the location.

#### `private ArrayList<Choice> possibleChoices`

Set to an empty ArrayList<Choice>.

Stores all of the choices that meet their own requirements.

#### `private ArrayList<TFMethod> allPremethods`

Set to an empty ArrayList<TFMethod>.

Stores all of the premethods of the location (methods that are invoked when the player moves to the location).

#### `private ArrayList<TFMethod> prossiblePremethods`

Set to an empty ArrayList<TFMethod>.

Stores all of the premethods that meet their own requirements.

#### `private ArrayList<TFMethod> allPostmethods`

Set to an empty ArrayList<TFMethod>.

Stores all of the postmethods of the location (methods that are invoked when the players leaves the location).

#### `private ArrayList<TFMethod> possiblePostmethods`

Set to an empty ArrayList<TFMethod>.

Stores all of the postmethods that meet their own requirements.

### Methods

#### `public String getName()`

Returns the location's (name)[] - ADD A LINK.

#### `public ArrayList<UserInterface> getInterfaces()`

Returns the location's (interfaces)[] - ADD A LINK.

#### `public ArrayList<Choice> getAllChoices()`

Returns (allChoices)[] - ADD A LINK.

#### `public ArrayList<Choice> getPossibleChoices()`

Returns (possibleChoices)[] - ADD A LINK.

#### `public ArrayList<TFMethod> getPremethods()`

returns (possiblePremethods)[] - ADD A LINK.

#### `public ArrayList<TFMethod> getPostmethods()`

returns (possiblePostmethods)[] - ADD A LINK.

#### `public void invokePremethods()`

Filters out the premethods that do not meet their own requirements with (filterPremethods())[] - ADD A LINK, then loops through all of the (possiblePremethods)[] - ADD A LINK and invokes their methods.

#### `public void filterPremethods()`

The game first clears the (possiblePremethods)[] - ADD A LINK array.

Loops through all of the (premethods)[] - ADD A LINK and invokes their requirement methods to determine if they meet the requirements. If so, then it adds the premethod to (possiblePremethods)[] - ADD A LINK.

#### `public void invokePostmethods()`

Filters out the postmethods that do not meet their own requirements with (filterPostmethods())[] - ADD A LINK, then loops through all of the (possiblePostmethods)[] - ADD A LINK and invokes their methods.

#### `public void filterPostmethods()`

The game first clears the (possiblePostmethods)[] - ADD A LINK array.

Loops through all of the (postmethods)[] - ADD A LINK and invokes their requirement methods to determine if they meet the requirements. If so, then it adds the postmethod to (possiblePostmethods)[] - ADD A LINK.

#### `public void filterPossibleChoices()`

The game first clears the (possibleChoices)[] - ADD A LINK array.

Loops through all of the (choices)[] - ADD A LINK and invokes their requirement methods to determine if they meet the requirements. If so, then it adds the choices to (possibleChoices)[] - ADD A LINK.

### Constructors

#### `Location(String name, ArrayList<UserInterface> interfaces, ArrayList<Choice> choices, ArrayList<TFMethod> premethods, ArrayList<TFMethod> postmethods)`

Sets all of the fields with corresponding names.

Filters out any invalid choices.

## Class Choice

Choices store the methods and requirements that each choice needs.

### Field

#### `private String name`

Set to null.

Stores the name of the choice.

#### `private String description`

Set to null.

Stores the description of the choice.

#### `private String usage`

Set to null.

Stores the usage of the choice.

#### `private boolean valid`

Set to true.

Stores whether or not this choice has methods.

#### `private ArrayList<ChoiceMethod> methods`

Set to an empty ArrayList<ChoiceMethod>.

Stores the methods of the choice.

#### `private ArrayList<Requirement> requirements`

Set to an empty ArrayList<Requirement>.

Stores the requirements for the choice to be shown and chosen.

#### `public String getName()`

returns the (name)[] - ADD A LINK.

#### `public String getDescription()`

returns the (description)[] - ADD A LINK.

#### `public String getUsage()`

Returns the (usage)[] - ADD A LINK.

#### `public String getOutput()`

Returns the following:
name + "\n" +
"  description - " + description + "\n" +
"  usage - " + usage + "\n"

#### `public String getValid()`

Returns (valid)[] - ADD A LINK.

#### `public ArrayList<ChoiceMethod> getMethods()`

Returns the (methods)[] - ADD A LINK.

#### `public ArrayList<requirement> getRequirements()`

Returns the (requirements)[] - ADD A LINK.

#### `public boolean invokeMethod(ArrayList<String> inputArgs)`

loops through each (ChoiceMethod)[] - ADD A LINK and calls putInputInArguments() to put the input into the methods, then loops through them again to invoke them after checking to make sure they meet their (requirements)[] - ADD A LINK.

### Constructors

#### `Choice(String name, String description, String usage, ArrayList<ChoiceMethod> methods, ArrayList<Requirement> requirements)`

Sets each value corresponding to the parameters.

If this choice has no methods, then set (valid)[] - ADD A LINK to false.

## Class ChoiceMethod

ChoiceMethods are methods that are contained in (choice)[] - ADD A LINK method arrays.

### Fields

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Class> argumentTypes`

Set to null.

Stores the classes of the (arguments)[] - ADD A LINK corresponding to index.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

#### `private ArrayList<Requirement> requirements`

Set to null

Stores all of the requirements of this TFMethod. It is only used by premethods and postmethods.

### Methods

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public int putInputInArguments(ArrayList<String> inputArgs, int inputArgsIndex)`

The method replaces any placeholders ("%ph%") with inputArgs and replaces any placeholders in any arguments that are TFMethods.

This is only called if it is a child of a ChoiceMethod or a distant child of one.

If everything goes well, the method returns the inputArgsIndex.
The method returns -1 if there were not enough inputArgs to fill the (arguments)[] - ADD A LINK array to the correct size (The size of the (argumentTypes)[] - ADD A LINK array).

If an argument (not the inputArgs) is null, the game just places null into the new methodArgs array.  
If an argument is just a regular argument, the game just places the argument into the new methodArgs array.  
If an argument is a TFMethod, the the game invokes putInputInArguments() on it (Replaces placeholders with the inputArgs). If a -1 is returned from this, then return a -1, because that means there is a problem.
If an argument is a placeholder ("%ph%"), then the game does inputArgs.get(inputArgsIndex), casts the output to the (argumentType), and increases inputArgsIndex by one.
When done, (arguments)[] - ADD A LINK is set to methodArgs.

If the field is a FieldMethod, then invoke putInputInArguments on it (Which just does the exact same thing as explained here). If that returns -1, then return -1, because that means there is a problem (Likely from not enough input arguments).

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `ChoiceMethod(Method method, ArrayList<Object> arguments, ArrayList<Class> argumentTypes, Object field, ArrayList<Requirement> requirements)`

Sets each field that corresponds with each parameter.

## Class Armor extends Item

The class for armor items.

### Fields

Default variables can be changed in (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "armorName" by default.

Stores the default armor name.

#### `public static double defaultProtectionAmount`

Set to 0.0 by default.

Stores the default protectionAmount.

#### `public static String defaultDescription`

Set to "An armor piece".

Stores the default description.

#### `private final String ITEMTYPE`

Set to "armor".

Stores the item type, cannot be changed.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the armor.

#### `private double protectionAmount`

Set to (defaultProtectionAmount)[] - ADD A LINK.

Stores the amount of protection the armor give (2.3 is 2.3% protection).

#### `private String description`

Set to (defaultDescription)[] - ADD A LINK.

Stores the description of the armor.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables)[] - ADD A LINK of this item.

### Methods

#### `public Object getCustomVariableByName(String name)`

Makes sure the name given is not null. If it is, then returns null.

Loops through (customVariables)[] - ADD A LINK and returns the value of the variable it finds.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name given is not null. If it is, then it stops there.

Loops through (customVariables)[] - ADD A LINK and sets the value of the variable it finds to the value given.

#### `public String getItemType()`

Returns (ITEMTYPE)[] - ADD A LINK.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public String getDescription()`

Returns (description)[] - ADD A LINK.

#### `public void setDescription(String s)`

Sets the (description)[] - ADD A LINK to the string given.

#### `public double getProtectionAmount()`

returns (protectionAmount)[] - ADD A LINK.

#### `public void setProtectionAmount(double a)`

Sets (protectionAmount) to the value given. If the value is below 0, then the value is set to 0.

#### `public String getSimpleOutput()`

returns the simple output:
```
name + " -\n" +
"  type:  " + ITEMTYPE + "\n" +
"  protection amount: " + protectionAmount + "\n";
```

#### `public String getOutput()`

Returns the output:
name + " -\n" +
    "  desc:  " + description + "\n" +
    "  type:  " + ITEMTYPE + "\n" +
    "  protection amount:  " + protectionAmount + "%\n";
    and any customVariables that have (inOutput)[] - ADD A LINK set to true).

### Constructors

#### `Armor(String name, String description, double protectionAmount, ArrayList<CustomVariable> customVariables`

Sets each field the corresponds with each parameter.

## Class SpecialItem extends Item

The class for special items.

### Fields

Default variables can be changed in (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "specialItemName" by default.

Stores the default specialitem name.

#### `public static String defaultDescription`

Set to "An armor piece".

Stores the default description.

#### `private final String ITEMTYPE`

Set to "specialitem".

Stores the item type, cannot be changed.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the specialitem.

#### `private String description`

Set to (defaultDescription)[] - ADD A LINK.

Stores the description of the specialitem.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables)[] - ADD A LINK of this specialitem.

### Methods

#### `public Object getCustomVariableByName(String name)`

Makes sure the name given is not null. If it is, then returns null.

Loops through (customVariables)[] - ADD A LINK and returns the value of the variable it finds.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name given is not null. If it is, then it stops there.

Loops through (customVariables)[] - ADD A LINK and sets the value of the variable it finds to the value given.

#### `public String getItemType()`

Returns (ITEMTYPE)[] - ADD A LINK.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public String getDescription()`

Returns (description)[] - ADD A LINK.

#### `public void setDescription(String s)`

Sets the (description)[] - ADD A LINK to the string given.

#### `public String getSimpleOutput()`

returns the simple output:
```
name + " -\n" +
"  type:  " + ITEMTYPE + "\n" +
```

#### `public String getOutput()`

Returns the output:
name + " -\n" +
    "  desc:  " + description + "\n" +
    "  type:  " + ITEMTYPE + "\n" +
    and any customVariables that have (inOutput)[] - ADD A LINK set to true).

### Constructors

#### `SpecialItem(String name, String description, ArrayList<CustomVariable> customVariables`

Sets each field the corresponds with each parameter.

## Class Tool extends Item

The class for tool items.

### Fields

Default variables can be changed in (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "specialItemName" by default.

Stores the default specialitem name.

#### `public static String defaultDescription`

Set to "An armor piece".

Stores the default description.

#### `private final String ITEMTYPE`

Set to "specialitem".

Stores the item type, cannot be changed.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the specialitem.

#### `private String description`

Set to (defaultDescription)[] - ADD A LINK.

Stores the description of the specialitem.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables)[] - ADD A LINK of this specialitem.

### Methods

#### `public Object getCustomVariableByName(String name)`

Makes sure the name given is not null. If it is, then returns null.

Loops through (customVariables)[] - ADD A LINK and returns the value of the variable it finds.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name given is not null. If it is, then it stops there.

Loops through (customVariables)[] - ADD A LINK and sets the value of the variable it finds to the value given.

#### `public String getItemType()`

Returns (ITEMTYPE)[] - ADD A LINK.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public String getDescription()`

Returns (description)[] - ADD A LINK.

#### `public void setDescription(String s)`

Sets the (description)[] - ADD A LINK to the string given.

#### `public int getDurability()`

returns (durability)[] - ADD A LINK.

#### `public int setDurability(int a)`

Sets the (durability)[] - ADD A LINK to the value given.

#### `public int increaseDurability(int a)`

Increases the (durability)[] - ADD A LINK by the amount given. If the durability is now less than 1, then call (broken())[] - ADD A LINK.

#### `public int decreaseDurability(int a)`

Decreases the (durability)[] - ADD A LINK by the amount given. If the durability is now less than 1, then call (broken())[] - ADD A LINK.

#### `public String getSimpleOutput()`

returns the simple output:
```
name + " -\n" +
"  type:  " + ITEMTYPE + "\n" +
"  description:  " + description + "\n";
```

#### `public String getOutput()`

Returns the output:
```
name + " -\n" +
    "  desc:  " + description + "\n" +
    "  type:  " + ITEMTYPE + "\n" +
    "  durability:  " + durability + "\n";
    and any customVariables that have (inOutput)[] - ADD A LINK set to true).
```

#### `public void broken()`

Removes the tool from the player's inventory and tells the player that the tool has broken.

### Constructors

#### `Tool(String name, String description, ArrayList<CustomVariable> customVariables, int durability)`

Sets each field the corresponds with each parameter.

If the durability is less than 1 here, then the tool breaks.

## Class Weapon extends Item

The class for weapon items.

### Fields

Default variables can be changed in (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "weaponName" by default.

Stores the default weapon name.

#### `public static int defaultDamage`

Set to 5 by default.

Stores the default damage (The damage of your fists).

#### `public static int defaultCritChance`

Set to 0 by default.

Stores the default chance for a critical hit.

#### `public static int defaultmissChance`

Set to 10 by default.

Stores the default chance for a miss.

#### `public static String defaultDescription`

Set to "A weapon".

Stores the default description.

#### `private final String ITEMTYPE`

Set to "weapon".

Stores the item type, cannot be changed.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the specialitem.

#### `private int damage`

Set to (defaultDamage)[] - ADD A LINK.

Stores the damage of the weapon.

#### `private int critchance`

Set to (defaultCritChance)[] - ADD A LINK.

Stores the chance for a critical hit.

#### `private int misschance`

Set to (defaultmisschance)[] - ADD A LINK.

Stores the chance for a miss.

#### `private String description`

Set to (defaultDescription)[] - ADD A LINK.

Stores the description of the specialitem.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables)[] - ADD A LINK of this specialitem.

### Methods

#### `public Object getCustomVariableByName(String name)`

Makes sure the name given is not null. If it is, then returns null.

Loops through (customVariables)[] - ADD A LINK and returns the value of the variable it finds.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name given is not null. If it is, then it stops there.

Loops through (customVariables)[] - ADD A LINK and sets the value of the variable it finds to the value given.

#### `public String getItemType()`

Returns (ITEMTYPE)[] - ADD A LINK.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public int getDamage()`

Returns (damage)[] - ADD A LINK.

#### `public void setDamage(int a)`

sets the (damage)[] - ADD A LINK to the value of a.

#### `public int getCritChance()`

returns (critChance)[] - ADD A LINK.

#### `public void setCritChance(int a)`

Sets the (critchance)[] - ADD A LINK to the value of a.

#### `public void getMissChance()`

Returns (misschance)[] - ADD A LINK.

#### `public int setMissChance(int a)`

Sets (misschance)[] - ADD A LINK to the value of a.

#### `public String getDescription()`

Returns (description)[] - ADD A LINK.

#### `public void setDescription(String s)`

Sets the (description)[] - ADD A LINK to the string given.

#### `public int getDurability()`

returns (durability)[] - ADD A LINK.

#### `public int setDurability(int a)`

Sets the (durability)[] - ADD A LINK to the value given.

#### `public int increaseDurability(int a)`

Increases the (durability)[] - ADD A LINK by the amount given. If the durability is now less than 1, then call (broken())[] - ADD A LINK.

#### `public int decreaseDurability(int a)`

Decreases the (durability)[] - ADD A LINK by the amount given. If the durability is now less than 1, then call (broken())[] - ADD A LINK.

#### `public String getSimpleOutput()`

returns the simple output:
```
name + " -\n" +
"  type:  " + ITEMTYPE + "\n" +
"  description:  " + description + "\n";
```

#### `public String getOutput()`

Returns the output:
```
name + " -\n" +
    "  desc:  " + description + "\n" +
    "  type:  " + ITEMTYPE + "\n" +
    "  damage:  " + damage + "\n" +
    "  crit chance:  " + critchance + "%\n" +
    "  miss chance:  " + misschance + "%\n" +
    "  durability:  " + durability + "\n";
    and any customVariables that have (inOutput)[] - ADD A LINK set to true).
```

#### `public void broken()`

Removes the weapon from the player's inventory and tells the player that the weapon has broken.

### Constructors

#### `Weapon(String name, String description, int critchance, int misschance, ArrayList<CustomVariable> customVariables, int durability)`

Sets each field that corresponds with each parameter.

If the durability is less than 1 here, then the weapon breaks.

## Class Item implements Cloneable

The class for special items.

### Fields

Default variables can be changed in (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "itemName" by default.

Stores the default item name.

#### `public static String defaultDescription`

Set to "An item".

Stores the default description.

#### `private final String ITEMTYPE`

Set to "item".

Stores the item type, cannot be changed.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the item.

#### `private String description`

Set to (defaultDescription)[] - ADD A LINK.

Stores the description of the item.

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables)[] - ADD A LINK of this item.

### Methods

#### `public Object getCustomVariableByName(String name)`

Makes sure the name given is not null. If it is, then returns null.

Loops through (customVariables)[] - ADD A LINK and returns the value of the variable it finds.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name given is not null. If it is, then it stops there.

Loops through (customVariables)[] - ADD A LINK and sets the value of the variable it finds to the value given.

#### `public String getItemType()`

Returns (ITEMTYPE)[] - ADD A LINK.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public String getDescription()`

Returns (description)[] - ADD A LINK.

#### `public void setDescription(String s)`

Sets the (description)[] - ADD A LINK to the string given.

#### `public Object clone()`

Returns a clone of the item.

### Constructors

#### `Item(String name, String description)`

Sets each field the corresponds with each parameter.

## Class Enemy implements Cloneable

The class of the enemies.

### Fields

All default fields can be changed with (packs)[] - ADD A LINK.

#### `public static String defaultName`

Set to "enemy" by default.

Stores the default enemy name.

#### `public static in defaultHp`

Set to 50 by default.

Stores the default health.

#### `public static defaultMaxhp`

Set to 50 by default,

Stores the default maximum health.

#### `public static int defaultStrength`

Set to 5 by default,

Stores the default strength.

#### `public static int defaultLevelRequirement`

Set to 1 by default,

Stores the default level requirement.

#### `public static int defaultTurnsWithInvincibilityLeft`

Set to 0 by default.

Stores the default turns with invincibility left.

#### `private String name`

Set to (defaultName)[] - ADD A LINK.

Stores the name of the enemy.

#### `private int maxhp`

set to (defaultMaxhp)[] - ADD A LINK.

Stores the maximum health of the enemy.

#### `private int hp`

Set to (defaultHp)[] - ADD A LINK.

Stores the health of the enemy.

#### `private int strength`

Set to (defaultStrength)[] - ADD A LINK.

Stores the strength of the enemy.

#### `private int difficulty`

Set to 0.

Stores the difficult of the enemy. The formula for difficulty is Math.floor(hp * str * levelRequirement /100).

#### `private int turnsWithInvincibilityLeft`

Set to (defaultTurnsWithInvincibilityLeft)[] - ADD A LINK.

Stores the turns that the enemy has left with invincibility.

#### `private int levelRequirement`

Set to (defaultLevelRequirement)[] - ADD A LINK.

Stores the level the player must be to fight this enemy.

#### `private ArrayList<Requirement> requirements`

Set to an empty ArrayList<Requirement>.

Stores the requirements for this player to be fought.

#### `private ArrayList<EnemyAction> allActions`

Set to an empty ArrayList<EnemyAction>.

Stores all actions of the enemy.

#### `private ArrayList<EnemyAction> possibleActions`

Set to an empty ArrayList<EnemyAction>.

Stores all actions of the enemy that meet their own requirements to be used.

#### `private ArrayList<TFMethod> allPostmethods`

Set to an empty ArrayList<TFMethod>

Stores all postmethods (Methods invoked when the player first starts a fight).

#### `private ArrayList<TFMethod> possiblePostmethods`

Set to an empty ArrayList<TFMethod>

Stores all postmethods that meet their own requirements to be invoked.

#### `private ArrayList<TFMethod> allPremethods`

Set to an empty ArrayList<TFMethod>.

Stores all premethods (methods invoked when the enemy dies).

#### `private ArrayList<TFMethod> possiblePremethods`

Set to an empty ArrayList<TFMethod>

Stores all premethods that meet their own requirements to be invoked.

#### `private ArrayList<Reward> allRewardMethods`

Set to an empty ArrayList<Reward>.

Stores all (rewards)[] - ADD A LINK of the player.

#### `private ArrayList<Reward> possibleRewardMethods`

Set to an empty ArrayList<Reward>.

Stores all rewards that meet their own requirements to be invoked.

#### `private boolean finalBoss`

Set to false.

Stores whether or not the enemy is a final boss.

#### `private boolean canBeHurtThisTurn`

Set to true.

Stores whether or not the enemy can be hurt this turn (not related to invincibility).

#### `private ArrayList<CustomVariable> customVariables`

Set to an empty ArrayList<CustomVariable>.

Stores the (customVariables) of this enemy.

### Methods

#### `public Object getCustomVariableFromName(String name)`

Makes sure the name is not null. If it is, then return null.

Loops through the (customVariable)[] - ADD A LINK array and returns the value of the variable it finds with the given name.

#### `public void setCustomVariableByName(String name, Object value)`

Makes sure the name is not null. If it is, then return null.

Loops through the (customVariable)[] - ADD A LINK array and sets the value of the variable it finds with the given name to the value given.

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public void setName(String n)`

Makes sure the name given is not null. If it is, then do nothing.

Sets the (name)[] - ADD A LINK to the value given.

#### `public int getMaxHp()`

returns (maxhp)[] - ADD A LINK.

#### `public void setMaxHp(int a)`

Sets (maxhp)[] - ADD A LINK to the value given. If the new value is less than 1, then the maxhp equals one.

#### `public void getHp()`

Returns (hp)[] - ADD A LINK.

#### `public void damaged(int a, String customString)`

If the enemy's (turnsWithInvincibilityLeft) > 1 or the enemy (canBeHurtThisTurn)[] - ADD A LINK is false, then tell the player that the enemy cannot be hurt and do nothing.

If not, then decrease the enemy's health by the value given. If the new health is less than 0, then the health is set to 0. If the health is greater than maxhp, then set it to maxhp. The game then prints out the customString and how much the enemy has been hurt for.

#### `public void heal(int a)`

Increase the enemy's health by the value given.

If the enemy's health goes above (maxhp), then the health is set to maxhp.
If the enemy's health goes below 0, then the health is set to 0.

#### `public int getStrength()`

Returns (strength)[] - ADD A LINK.

#### `public void setStrength(int a)`

Sets the (strength)[] - ADD A LINK to the value given.

If the strength is less than 0, then it is set to 0.

#### `public int getDifficulty()`

Returns (difficulty)[] - ADD A LINK.

#### `public int getTurnsWithInvincibilityLeft()`

Returns (turnsWithInvincibilityLeft)[] - ADD A LINK.

#### `public void increaseTurnsWithInvincibilityLeft(int a)`

Increases (turnsWithInvincibilityLeft)[] - ADD A LINK by the number given. If the value is now less than 0, then it is set to 0.

#### `public void decreaseTurnsWithInvincibilityLeft(int a)`

Decreases (turnsWithInvincibilityLeft)[] - ADD A LINK by the number given. If the value is not less than 0, then it is set to 0.

#### `public String getOutput()`

Returns the following:
    name + "-\n" +
    "  difficulty:  " + difficulty + "\n" +
    "  level requirement:  " + levelRequirement + "\n"
    If this is a final boss, then add: "  FINAL BOSS";

#### `public int getLevelRequirement()`

Returns (levelRequirement)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

Returns (requirements)[] - ADD A LINK.

#### `public ArratList<EnemyAction< getPossibleActions()

Calls (filterPossibleActions())[] - ADD A LINK, and returns the new (possibleActions) array.

#### `public void filterPossibleActions()`

Clears the (possibleActions)[] - ADD A LINK array.

Loops through the (allActions)[] - ADD A LINK array and find if each meets its own requirements. Each one that does is added to the possibleActions array.

#### `public boolean getIsFinalBoss()`

Returns (isFinalBoss)[] - ADD A LINK.

#### `public boolean getCanBeHurtThisTurn()`

Returns (canBeHurtThisTurn)[] - ADD A LINK.

#### `public void setCanBeHurtThisTurn(boolean b)`

Sets (canBeHurtThisTurn)[] - ADD A LINK to the value given.

#### `public void invokePostmethods()`

Calls (filterPostmethods)[] - ADD A LINK, then invokes the newly set (possiblePostMethods)[] - ADD A LINK.

#### `public void filterPossiblePostmethods()`

Clears the (possiblePostmethods)[] - ADD A LINK array.

Loops through the (allPostmethods)[] - ADD A LINK array and find if each meets its own requirements. Each one that does is added to the possiblePremethods array.

#### `public void invokePremethods()`

Calls (filterPremethods)[] - ADD A LINK, then invokes the newly set (possiblePremethods)[] - ADD A LINK.

#### `public void filterPossiblePremethods()`

Clears the (possiblePremethods)[] - ADD A LINK array.

Loops through the (allPremethods)[] - ADD A LINK array and find if each meets its own requirements. Each one that does is added to the possiblePremethods array.

#### `public void filterPossibleRewardMethods()`

Clears the (possibleRewardMethods)[] - ADD A LINK array.

Loops through the (allRewardMethods)[] - ADD A LINK array and find if each meets its own requirements. Each one that does is added to the possibleRewardMethods array.

#### `public void invokeRewardMethods()`

Calls (filterRewardMethods)[] - ADD A LINK, then invokes the newly set (possibleRewardMethods)[] - ADD A LINK.

#### `public Object clone()`

Returns a cloned version of this enemy.

#### `public void attack(String customString)`

Makes sure the player's (canBeHurtThisTurn)[] - ADD A LINK is false and that this enemy's (Strength)[] - ADD A LINK is greater than 0. If so, the call Player.attack(strength, customString).

### Constructors

#### `Enemy(String name, int hp, int str, int levelRequirement, ArrayList<Requirement> requirements, boolean finalBoss, ArrayList<TFMethod> premethods, ArrayList<TFMethod> postMethods, ArrayList<Reward> rewardMethods, ArrayList<EnemyAction> actions, ArrayList<CustomVariable> customVariables)`

Sets the fields corresponding to each parameter.

Filters out any invalid EnemyActions.

## Class EnemyAction

Stores methods and requirements of actions of the enemy.

### Fields

#### `private ArrayList<EnemyActionMethod> methods`

Set to an empty ArrayList<EnemyActionMethod>.

Stores all the methods.

#### `private ArrayList<Requirement> requirements`

Set to an empty ArrayList<Requirement>.

Stores all requirements for this action.

#### `private boolean valid`

Set to true.

Stores whether or not this action is valid (whether or not is has any methods).

### Methods

#### `public ArrayList<EnemyActionMethod> getMethods()`

returns the (methods)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public boolean getvalid()`

Returns (valid)[] - ADD A LINK.

#### `public void invokeMethods()`

Loops through all the methods and invokes them.

### Constructors

#### `EnemyAction(ArrayList<EnemyActionMethod> methods, ArrayList<Requirement> requirements)`

Sets fields that correspond with each parameter.

If this does not have any methods, then set valid to false.

## Class EnemyActionMethod

TFMethods are methods that are contained in ChoiceMethod arguments and fields, and arguments of all types of methods (Including TFMethods).

### Fields

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Class> argumentTypes`

Set to null.

Stores the classes of the (arguments)[] - ADD A LINK corresponding to index.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public Object getField()`

Returns the (field)[] - ADD A LINK.

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `EnemyActionMethod(Method method, ArrayList<Object> arguments, ArrayList<Class> argumentTypes, Object field)`

Sets each field that corresponds with each parameter.

## Class Display

This class is used for displaying messages and errors to the user, getting color preferences, and storing the interfaces.

This class has no constructors.

### Fields

#### `public static String packTabbing`

Set to "".

Stores the string printed before a packmessage (as if it is tabbed over).

#### `public static String promptString`

Set to " > ".

Stores the prompt. Can be changed with (config)[] - ADD A LINK.

#### `public static final String[] COLORNAMES`

Set to {"black", "red", "green", "yellow", "blue", "purple", "cyan", "white"}.

Stores the color names that the game allows. Each corresponds with a code in (COLORCODES)[] - ADD A LINK.

#### `public static final String [] COLORCODES`

Set to {"\u001B[30m", "\u001B[31m", "\u001B[32m", "\u001B[33m", "\u001B[34m", "\u001B[35m", "\u001B[36m", "\u001B[37m"}.

Stores the ansi codes that correspond to a color name in (COLORNAMES)[] - ADD A LINK array.

#### `public static final String RESET`

Set to "\u001B[0m".

Stores the ansi code to reset colors, backgrounds, and text styles.

#### `public static final String BOLD`

Set to "\u001B[1m]".

Stores the ansi code to make the bold text style.

#### `public static String previousCommandString`

Set to "".

Stores the player's previous input.

#### `public static String previousCommand`

Set to colorCodes[2] (green).

Stores the color of the previous command when it is outputted.

#### `public static String error`

Set to colorCodes[1] (red).

Stores the color of errors when outputted.

#### `public static String warning`

Set to colorCodes[3] (yellow).

Stores the color of warnings when outputted.

#### `public static String progress`

Set to colorCodes[4] (blue).

Stores the color of progress messages when outputted.

#### `public static String output`

Set to colorCodes[2] (green).

Stores the color of output when outputted.

#### `public static String prompt`

Set to colorCodes[2] (green).

Stores the color of the prompt when outputted.

#### `public static boolean ANSI`

Set to true.

Stores whether or not ansi codes should be used. (They dont work int some terminals, so the user gets the option to disable it in (config)[] - ADD A LINK).

#### `public static ArrayList<UiTag> interfaceTags`

Set to an empty ArrayList<UiTag>.

Stores the interface tags.

#### `public static ArrayList<UserInterface> interfaces`

Set to an empty ArrayList<UserInterface>.

Stores the user interfaces.

### Methods

#### `public static void displayError(String e)`

Displays the message given with "[Error] " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void displayPackError(String e)`

Displays the message given with (packtabbing)[] - ADD A LINK and "[PackError] " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void displayPackMessage(String e)`

Displays the message given with (packtabbing)[] - ADD A LINK and "[PackMessage] " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void chancePackTabbing(boolean plusOrMinus)`

If the boolean is true, then add 2 spaces to pack tabbing. If false, remove two spaces from pack tabbing.

#### `public static void displayWarning(String e)`

Displays the message given with "[Warning] " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void displayOutputMessage(String e)`

Displays the message.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void displayProgressMessage(String e)`

Displays the message given with (packtabbing)[] - ADD A LINK and "[Progress] " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void displayPreviousCommand()`

Displays the (previousCommandString)[] - ADD A LINK given with "Previous choice: " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void promptUser(String e)`

Displays the (prompt)[] - ADD A LINK.

If (ANSI)[] - ADD A LINK is true, then the output will be styled.

#### `public static void achievementEarned(String name)`

Displays the message with "You have earned the achievement " in front.

If (ANSI)[] - ADD A LINK is true, then the output will be styled. This will be in bold.

#### `public static void resetColors()`

prints (RESET)[] - ADD A LINK to the console to reset styling if (ANSI)[] - ADD A LINK is enabled.

#### `public static void clearScreen(String e)`

prints ("\u001b[H \u001b[2J") to the console if (ANSI)[] - ADD A LINK is enabled. This moves the cursor back to the start of the console window and clears the screen.

#### `public static void displayInterfaces()`

Filters the current (location's)[] - ADD A LINK choices.

Parses the interfaces of the current location and prints them to the screen.

#### `public static void loadDesiredColors()`

Loads colors from the display file in the config directory.

It loads each color by key and value. The values should correspond with the names of the colors in (COLORNAMES)[] - ADD A LINK, which corresponds with a (COLORCODE)[] - ADD A LINK by index.

If a line equals "disable", then colors are disabled. If a line equals "disableWarning", then the (color warning)[] - ADD A LINK is disabled.

If the color warning is not disabled it will tell the user that, if they are using a console that does not support ANSI, then ANSI codes will start showing up everywhere, and that they can disable it in the display config file.

## Class TFMethod

TFMethods are methods that are contained in ChoiceMethod arguments and fields, and arguments of all types of methods (Including TFMethods).

### Fields

#### `private ArrayList<Object> arguments`

Set to null.

Stores the arguments of this method.

#### `private ArrayList<Object> originalArguments`

Set to null.

Stores the original arguments that are passed through the (constructor)[] - ADD A LINK.

This is needed because arguments that are methods are changed to their return values when they are invoked, so there needs to be a way to return them to their original state.

#### `private Method method`

Set to null.

Stores the method that is invoked.

#### `private Object field`

Set to null.

Stores either a TFMethod or a Field (java.lang.reflect.Field). If the field given in the pack is a method, then it will be a TFMethod, if it is a field, then the field will be a Field.

#### `private ArrayList<Requirement> requirements`

Set to null

Stores all of the requirements of this TFMethod. It is only used by premethods and postmethods.

### Methods

#### `public ArrayList<Object> getArguments()`

returns the (arguments)[] - ADD A LINK.

#### `public Method getMethod()`

returns the (method)[] - ADD A LINK.

#### `public ArrayList<Requirement> getRequirements()`

returns the (requirements)[] - ADD A LINK.

#### `public Object invokeMethod()`

returns the output of the (method)[] - ADD A LINK.

First, the game invokes all arguments that are methods and replaces the argument that the method occupied with its output. Next, the game determines if the (field)[] - ADD A LINK is a Field or a TFMethod. If it is a TFMethod, then it invokes the method and sets the fieldvalue to the output of the field method (the fieldvalue is a local variable, that is used in invoking the method). If it is a regular Field, then set fieldvalue to the value that the (field)[] - ADD A LINK stores.

#### `public void resetArguments()`

resetArguments sets the (arguments)[] - ADD A LINK to the (originalArguments)[] - ADD A LINK.

The method loops through each argument and invokes resetArguments() on each TFMethod.

It invokes resetArguments() on the field if it is a FieldMethod.

### Constructors

#### `UiTag(String tag, Method method, ArrayList<Object> argument, Object field, ArrayList<Requirement> requirements)`

Sets each field that corresponds with each parameter.

## Class UserInterface

Stores the string of a user interface

### Fields

#### `private String name`

Set to null.

Stores the name of the interface.

#### `private String unparsedui`

Set to null.

Stores the interface that is unparsed (Still has raw tags inside).

#### `private String ui`

Set to null.

Stores the interface that is parsed.

### Methods

#### `public String getName()`

Returns (name)[] - ADD A LINK.

#### `public String getParsedUi`

Returns (ui)[] - ADD A LINK.

#### `public void parseInterface()`

Parses interface tags and replaces each tag with the output of that tags method.

Tags must return and int, string, or arraylist.

### Constructors

#### `UserInterface(String name, String unparsedui)`

Sets each field corresponding to each parameter.