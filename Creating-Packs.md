# Creating Packs

Packs can easily be created by anyone with no programming required (Except some understanding of java programming). The code documentation for the Text Fighter engine can be seen [here](https://seanmjohns.github.io/projects/textfighter/docs/index.html).

A good way to learn the syntax of these packs is to look at the defaults. They are located in `src/main/resources/assets/`. The directory structure is exactly the same.

To test any packs you make, all you need to do is specify them in the packs file (see [config](https://github.com/pigcoder3/Text-Fighter/wiki/Configuration#Packs)) and execute the jar with the `test` argument (on the commandline/terminal). If you get any PackErrors (shown in red) or Exceptions (see the log file in the installation folder), you have made a mistake. Note that not all mistakes are caught by the test. If any errors occur, they are logged in the log file for the corresponding game date in the game installation folder. It is NOT recommended to play a mod if any error is shown during the test.

You should invest a few minutes in learning the [json](https://json.org/) syntax if you are planning to create a pack. The syntax is very simple.

All keys a case-sensitive (All are in lower case), otherwise the mod loader cannot find the key.

If you are confused about anything, it is recommended to checkout the [vanilla textfighter assets](https://github.com/seanmjohns/Text-Fighter/tree/master/src/main/resources/assets).

To create guides for your mods, go to the [mod guides](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides) page.

# Table of Contents

 - [Mod Package Structure](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Mod-Pack-Structure)
 - [General Methods](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Methods)
   - [Basic Parts](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#basic-parts)
   - [Different Types](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#different-types)
   - [Arguments](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Arguments)
 - [Locations](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Locations)
 - [Interfaces](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Interfaces)
 - [Tags](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Tags)
 - [Enemies](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Enemies)
 - [Achievements](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Achievements)
 - [Items](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Items)
 - [Default Values](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Default-Values)
 - [Custom Variables](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Custom-Variables)
 - [Death Methods](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Death-Methods)
 - [Level Up Methods](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Level-up-Methods)
 - [Choices Of All Locations](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#Choices-Of-All-Locations)
 - [Omit Files](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs#omittxt-files)

All `methods` of all pack types (eg. methods, requirements, enemy actions, premethods, postmethods, rewardmethods) are restricted to String, int, double, boolean, and Class types. They correspond with 0, 1, 2, 3, and 4.  

## Mod Pack Structure

Make sure that the directory names use the correct case.

```
PackageName
  - customVariables
    - player.json
    - enemy.json
    - item.json
    - weapon.json
    - armor.json
    - tool.json
    - specialitem.json
  - defaultvalues
    - player.json
    - enemy.json
    - item.json
    - weapon.json
    - armor.json
    - tool.json
    - specialitem.json
  - achievements
    - ...
  - enemies
    - ...
  - items
    - armor
      - ...
    - specialitems
      - ...
    - tools
      - ...
    - weapons
      - ...
  - locations
    - ...
  - interfaces
    - ...
  - tags
    - tags.json
  - deathmethods
    - deathmethods.json
  - levelupmethods
    - levelupmethods.json
  - choicesOfAllLocations
    - choicesOfAllLocations.json
  - guide
    - ...
```

## Methods

Methods are a basic building block of packs. Different kinds function almost the same.

### Basic Parts

The basic parts of methods are `method`, `class`, `field`, `fieldclass`, `arguments`, and `argumentTypes`.

`method` stores the method that is used.  
`class` stores the class that contains the `method`. Note that the whole package name is required for this.  
`field` stores the field that the function acts upon. Fields can also be methods (That contain the same parts as normal methods) that generally return things like elements inside an array (Like the player's inventory). If the field is a method, then the fieldclass is not required.  
`fieldclass` stores that class that contains the `field`. Note that the whole package name is required for this.  
`arguments` are the arguments that are given to the methods.  
`argumentTypes` are the `arguments` types so that the game knows what method you are talking about.  

### Different Types

Premethod and postmethod methods are created just like regular methods. Premethods are executed when their enemy is created (If it is part of an enemy), or when the player moves to a certain location (If it is part of a location) if the requirements are met.

Reward methods have an extra key: `chance`. It is the probability that the method will execute (The probability that the reward is received). The `chance` is 1 - 100, so `100` would be 100%, `50` would be 50%, and `1` would be 1%. Reward methods do not have requirements.

Requirement methods do not have extra keys. They are tested to determine if something can be used (eg. enemy, method).

Enemyaction methods are invoked at a random chance. The chance that an action is invoked decreases when there are more actions. One action is automatically possible: attack (not included in the mods). It invokes the damage method in player with the amount of strength the enemy has.  

### Arguments

`Arguments` are basic keys of methods.

They can hold 5 regular types of arguments: `integer`, `string`, `boolean`, `method`, `class` and 3 special types: `objects`, `placeholders`, `null`.

Each regular argument corresponds with a number in the `argumentTypes` array, which tells the engine what type the argument is:  
- `string` : `0`  
- `integer` : `1`  
- `double` : `2` (decimal number)  
- `boolean` : `3`  
- `class` : `4` (Java class)  

Methods that are arguments work just like regular methods. They can also contain methods (and those methods can contain methods, and so on). The return type of the method should match the argumentType that it corresponds with.

#### Special types

Special types have reserved character patterns that should not be used if they are not used for their intended purpose

##### Objects

Some methods require Objects as parameters. Using the `*` character (asterisk) before the number that indicates type will indicate that the method that the argument is used for wants an Object in that parameter position. The argument that corresponds to that will not be casted to Object, but stay the same. Needed for the use of the set custom variable methods in enemy, player, and all item classes.

Syntax: `*[type]`

Example: `*3`

##### Placeholders

Placeholders are intended to be inputted by the user. Any argument that is not specified (And has a corresponding argumentType) needs to have a place holder. A number follows the character pattern that specifies array index in the player's input. If no number is given, then it is treated as a normal argument.

Syntax: `%ph%[indexOfPlayerInput]`

Example: `%ph%0` - This placeholder gets the 1st argument of the player's input (not the choice, but the first argument)

They are put inside the arguments array like all regular arguments except the argumentType should be the type inputted by the user.

##### The Null Type

The null type is special because it is put into the pack files in a specific way. To put the `null` type in the arguments array, put `%null%`. Do not change the ArgumentTypes array, this should match with the corresponding method. Note that the null type cannot be entered by the user.

## Locations

Mod Packs are packs that modify/add/remove locations.  
They change the basic functionality of the game.

`name` is the name of the location.

`interfaces` array is an array of the locations that are displayed. They are displayed in order of appearance in the file. The choices interface or a parody of it must be in the interfaces array.

`choices` array is an array of all the choices the user can make at the location. It is possible (and very likely) that not all choices will be available at once because the requirements determine if the choice is available. There does not have to be any choices in this array because the quit choice is already added.

`requirements` are methods. They have an extra key: `neededBoolean`. These work just like the methods of the choices, except that the player does not input arguments. `neededBoolean` stores the boolean that is needed for the requirement to be met. You can have as many requirements as you like.

`premethods` Are methods that are invoked when the player moves to this location.

`postmethods`  Are methods that are invoked when the player leaves this location.

See the Omit section for omitting things.

Required locations: saves, start, fight.  
They need to keep their name, but they can be edited. If their name is changed, the game will refuse to run.

Example:

```json
{
    "name" : "name",

    "interfaces" : [

        "interface_name",
        "another_interface_name"

    ],

    "choices" : [

        {
            "name" : "choicename",
            "description" : "description",
            "usage" : "usage",
            "methods" : [

                {
                    "method" : "methodNameInCode",
                    "class" : "classThatContainsTheMethod",
                    "field" : "fieldNameInCode",
                    "fieldclass" : "package.name.TheClassThatContainsTheField",
                    "arguments" : [

                        "a string",
                        "237"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                },

                {
                    "method" : "anotherMethodNameInCode",
                    "class" : "classname",
                    "arguments" : [

                        "another string",
                        "232"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                }
            ],

            "requirements" : [

                {
                    "method" : "anotherMethodNameInCode",
                    "class" : "classname",
                    "arguments" : [

                        "another string",
                        "232"

                    ],
                    "argumentTypes" : [

                        "0",
                        "1"

                    ]
                }
            ]
        }
    ],
    "premethods" : [

        {
            "method" : "methodNameInCode",
            "class" : "classname",
            "field" : "fieldNameInCode",
            "fieldclass" : "theClassTheContainsTheField",
            "arguments" : [

                "a string",
                "237"

            ],
            "argumentTypes" : [

                "0",
                "1"

            ]
        },

        {
            "method" : "anotherMethodNameInCode",
            "class" : "classname",
            "field" : "fieldNameInCode",
            "arguments" : [

                "another string",
                "232"

            ],
            "argumentTypes" : [

                "0",
                "1"

            ]
        }
    ]
}
```

## Interfaces

Interface Packs are packs that modify/add/remove interfaces.  
They change the look and feel the of the game.

The `name` is the name of the interface that is used in the locations

The `interface` is what is shown when a location's interfaces are printed. There can be as many lines as you want.

The `tag` in the second line of the interface corresponds to a tag in the default tag file in the resources directory in the source code (or a custom tag that is in a file the pack called 'tags.json'). See the tags section for more information.

See the Omit section for omitting things.

Example:

```json
{

    "name" : "interfaceName",

    "interface" : [

        "first line",
        "second line <tag>",
        "You can have as many lines as you want"

    ]

}
```

## Tags

Tags are strings inside of interface arrays that call a function that returns a String, int, or ArrayList<String>. If it does not, then it is omitted. The returned Object is placed into the interface at the place where the tag is, and the tag is removed.

Custom tags are stored in the tags.json file in the `tags` directory.

Tags are enclosed in angle brackets "<>"

Example: `<choices>`

The `tag` stores the raw string of the tag, including the angle brackets. Required.  
The `class` stores the class of the method to be called. Required.  
The `method` stores the method that is to be called. Required.  
The `arguments` is an array that stores the arguments of the method. This is not required if there are no arguments.  
The `argumentTypes` is an array that stores the argument types of the method. "0" means that the argument is a String, and "1" means that the argument is an int. This must match with the method or it is omitted. This is not required if there are no arguments.  
The `field` stores the field that is the instance that the method is to be called upon. Not required if the `fieldclass` is not given.  
The `fieldclass` stores the class that conatins the field. Not required if the `field` is not given.  
All of these can be in any order.  

An Example of a tags.json file. This is the tags file in the resources directory of the source code at the time of writing:

Tags cannot be omitted, as there is no reason to omit them.

```json
{
    "tags" : [
        {
            "tag" : "<saves>",
            "class" : "org.textfighter.TextFighter",
            "method" : "getSaves",
            "arguments" : [],
            "argumentTypes" : [],
        },
        {
            "tag" : "<coins>",
            "class" : "org.textfighter.Player",
            "method" : "getCoins",
            "arguments" : [],
            "argumentTypes" : [],
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter"
        },
        {
            "tag" : "<mana>",
            "class" : "org.textfighter.Player",
            "method" : "getMagic",
            "arguments" : [],
            "argumentTypes" : [],
            "field" : "player"
            "fieldclass" : "org.textfighter.TextFighter"
        },
        {
            "tag" : "<enemies>",
            "class" : "org.textfighter.TextFighter",
            "method" : "getPossibleEnemyOutputs",
            "arguments" : [],
            "argumentTypes" : []
        }
    ]
}
```
## Enemies

Enemy Packs are packs that modify/add/remove enemies.
They change the fights in the game.

The `name` stores the name of the enemy. Required.  
The `description` stores the description of the enemy. Required.
The `health` stores the health of the enemy. Required.  
The `maxhealth` stores the maximum health of the enemy. Required.  
The `strength` stores the strength of the enemy. Required.  
The `levelRequirement` stores the required level for the enemy to be fought. If not given or less than 1, then it defaults to 1.  
The `requirements` stores methods that are invoked to determine if the enemy can be fought. The methods that are put here must return a boolean. These work just like the ones in the other packs. The levelRequirement requirement does NOT go here. Not required if there are none.  
The `finalBoss` stores if the enemy is the finalBoss. If it is not given, then it defaults to false.  
The `postMethods` array stores the methods that are executed when the enemy dies. The syntax is just like in the other packs. Not required if there are none.  
The `rewardMethods` array stores the rewards that are received from killing the enemy. The syntax is just like in the other packs. Not required if there are none. The `chance` stores the chance that the reward is received. It must be an integer that represents a percentage without a percent sign. Required. The rest of the keys work like in the other packs.  

See the Omit section for omitting things.

An Example of an enemy. The example is of the man enemy, the first enemy added to the game:
```json
{
    "name" : "Insane_Man",
    "description" : "A man that is insane",
    "health" : "50",
    "maxhealth" : "50",
    "strength" : "10",
    "levelRequirement" : "1",
    "requirements" : [],
    "finalBoss" : "false",
    "premethods" : [],
    "postMethods" : [],
    "rewardMethods" : [
        {
            "method" : "getCoins",
            "class" : "org.textfighter.Player",
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter",
            "arguments" : ["10"],
            "argumentTypes" : ["1"],
            "chance" : "100"
        },
        {
            "method" : "increaseExperience",
            "class" : "org.textfighter.Player",
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter",
            "arguments" : ["10"],
            "argumentTypes" : ["1"],
            "chance" : "100"
        }
    ],

    "actions" : []
}
```

## Achievements

Achievement packs hold achievements. Achievements are tested every time the user enters a choice.  
They reward the user with things like experience, coins, and anything that the player can obtain.

The `name` stores the name of the achievement.  
The `requirements` array stores the requirements that are run to see if the player has earned the achievement.  
The `rewards` array hold the reward methods that are run when the user earns the achievement.  

Example of the 'magician' achievement (When the player gains the ManaPouch). It rewards the user with 100 experience:

```json
{

    "name" : "magician",
    "description" : "Obtained by getting the Mana Pouch special item",

    "requirements" : [
        {
            "method" : "isCarryingSpecialItem",
            "class" : "org.textfighter.Player",
            "arguments" : ["ManaPouch"],
            "argumentTypes" : ["0"],
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter"
        }
    ],

    "Rewards" : [
        {
            "method" : "increaseExperience",
            "class" : "org.textfighter.Player",
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter",
            "arguments" : ["100"],
            "argumentTypes" : ["0"]
        }
    ]

}
```

## Items

You can create your own items for use in the game. There are 4 different types: armor, weapons, special items, and tools.

Each type has their own values. Each value needs to have the correct type for the game.  

### Weapons

String `name` - The name of the weapon.  
String `description` - A description of the weapon.  
int `damage` - The amount of damage that the weapon does.  
int `critchance` - The chance for a critical hit. Example: 50 is 50%, 79 is 79%.  
int `misschance` - The chance that the attack will miss. See the above example.  
int `durability` - The number of uses of the weapon.  
boolean `unbreakable` - Whether or not the weapon is unbreakable.

### Armor

String `name` - The name of the armor.  
String `description` - A description of the armor.  
double `protectionamount` - The amount of protection the armor gives. Example: 2.5 . Protection can go up to 100 over all armor.

### Tools

String `name` - The name of the tool.
String `description` - A description of the tool.
int `durability` - The number of uses of the weapon.  
boolean `unbreakable` - Whether or not the weapon is unbreakable.

### SpecialItems

String `name` - The name of the specialitem.
String `description` - A description of the specialitem.

## Default Values

The file that the values are stored in is called `defaultValues`

default values files set game default values.

The values can be put in any order.

Custom variables cannot be omitted. Custom Variables are loaded from the custom pack or the default pack, not both.

Syntax: `"key" : "value"`

Example: `"coins" : "10"`

All Values:

Player Values:
coins: `coins`.  
magic: `magic`.  
metal scraps: `metalscraps`.  
health: `health`.  
max health: `maxhp`.  
total protection: `totalProtection`.
maximum protection: `maxProtection`.
health potions: `healthPotions`.  
strength potions: `strengthPotions`.  
invincibility potions: `invinciblityPotions`.  
health that health potions give: `hpHealthPotionsGive`.  
number of double strength turns that strength potions give: `turnsStrengthPotionsGive`.   
number of invincible turns that invincibility potions give: `turnsInvincibilityPotionsGive`.  
number of turns with double strength that the player has when the game starts: `turnsWithStrengthLeft`.  
number of turns with invincibility that the player has when the game starts: `turnsWithInvincibilityLeft`.  
strength potion multiplier: `strengthPotionMultiplier`.

Enemy Values:  
name: `name`.  
health: `health`.  
max health: `maxhp`.  
strength: `strength`.  
level requirement: `levelRequirement`.  
description: `description`.  
durability: `durability`.  
unbreakable: `unbreakable`.  

Weapon values:  
name: `name`.  
description: `description`.  
damage: `damage`.  
critical hit chance: `critChance`.
miss chance: `missChance`.  
durability: `durability`.  
unbreakable: `unbreakable`.

Armor Values:  
name: `name`.  
description: `description`.  
protection amount: `protectionAmount`.  

Tool Values:  
name: `name`.  
description: `description`.  
durability: `durability`.  
unbreakable: `unbreakable`.  

Special Item Values:  
name: `name`.  
description: `description`.  

## Custom Variables

Custom variables allow you to create new variables.

They are specific to armor, weapons, tools, special items, the player, or enemies.

They are located in the `rootOfPack/customVariables/` directory.

Custom variables cannot be omitted. Custom Variables are loaded from the custom pack or the default pack, not both.

`name` stores the name that the game uses to access the custom variable.  
`value` stores the value of the variable.  
`valueType` stores a class that represents the class of the variable.

Example of a player custom variables file (It only has one custom value but you can have more):
```json
{
    "values" : [
        {
            "name" : "throwingKnives",
            "value" : "1",
            "valueType" : "int"

        }
    ]
}
```

## Death Methods

Death methods are methods that are invoked when the player dies. They are invoked after the player has been moved back to the menu and the player's health has been reset to default health.

File structure:
```
Pack root
  - ...
  - deathmethods
    - deathmethods.json
```

They are created like regular methods but contain one extra required key: "id". It is a string that is used to identify the method. They are used to override default death methods and omit them in omit.txt files.

File example - All methods are located in the `deathmethods` array
```json

{
    "deathmethods" : [
        {
            "id" : "divideCoinsByTwo",
            "method" : "decreaseCoins",
            "class" : "org.textfighter.Player",
            "arguments" : [
                {
                    "method" : "calculateFromTwoIntegers",
                    "class" : "org.textfighter.PackMethods",
                    "arguments" : [
                        {
                            "method" : "getCoins",
                            "class" : "org.textfighter.Player",
                            "field" : "player",
                            "fieldclass" : "org.textfighter.TextFighter"
                        }
                        "/",
                        "2"
                    ],
                    "argumentTypes" : ["1","0","1"],
                }
            ],
            "argumentTypes" : ["1"],
            "field" : "player",
            "fieldclass" : "org.textfighter.TextFighter"
        }
    ]
}

```

## Level up Methods

Level up methods are methods that are invoked when the player levels up. The player's level can never go below 1.

File structure:
```
Pack root
  - ...
  - levelupmethods
    - levelupmethods.json
```

They are created like regular methods but contain one extra required key: "id". It is a string that is used to identify the method. They are used to override default death methods and omit them in omit.txt files.

File example - All methods are located in the `levelupmethods` array
```json

{
    "levelupmethods" : [
        {
             "id" : "increaseMaxHealth",
             "method" : "setMaxHp",
             "class" : "org.textfighter.Player",
             "arguments" : [
                 {
                     "method" : "calculateFromTwoIntegers",
                     "class" : "org.textfighter.PackMethods",
                     "arguments" : [
                         {
                             "method" : "getMaxHp",
                             "class" : "org.textfighter.Player",
                             "field" : "player",
                             "fieldclass" : "org.textfighter.TextFighter"
                         },
                         "+",
                         "10"
                     ],
                     "argumentTypes" : ["1","0","1"]
                 }
             ],
             "argumentTypes" : ["1"],
             "field" : "player",
             "fieldclass" : "org.textfighter.TextFighter"
         },
     ]
}

```

## Choices Of All Locations

These choices are put into all locations (Except ones that are excluded)

File structure:
```
Pack root
  - ...
  - choicesOfAllLocations
    - choicesOfAllLocations.json
```

They are created just like regular choices from locations, except they have one extra key: "excludes". Place any locations that should not receive this choice in there.

File example - All choices are located in the `choices` array
```json

{
    "choices" : [
        {
            "name" : "inventory",
            "description" : "View your inventory.",
            "methods" : [
                {
                    "method" : "movePlayer",
                    "class" : "org.textfighter.PackMethods",
                    "arguments" : ["inventory"],
                    "argumentTypes" : ["0"]
                }
            ],
            "usage" : "inventory",
            "excludes" : [
                "saves",
                "start",
                "inventory"
            ]
        },
    ]
}


```

## Omit.txt Files

Omit files can omit every type of asset in the game just by specifying the name (or id in levelupmethods and deathmethods cases)

The file should be called `omit.txt` or the game will not be able to find it. Place them in their respective pack directories. You cannot omit defaultvalues and customvariables

All you have to do is write the name of the thing to be omitted in the file on it's own line.

Syntax: `name`

Example File in the locations directory:  
NOTE: you should not omit the saves, menu, or fight locations if they are not replaced by a one with the same exact name

```
menu
saves
```