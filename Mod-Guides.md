# Mod Guides

Guides help the player learn about the mod (The items, enemies, etc. inside).

A copy of your basic guide (only the files you would modify in the final guide) should be kept separate when compiling so that you can continue modifying your guide without hassle. When you are ready to compile, you should copy your guide files over to your mod's `guide` directory. When compiling, missing files are copied into there from the vanilla textfighter guide (unless they are ommitted). **_Note: You MUST [omit files](https://github.com/seanmjohns/Text-Fighter/wiki/Creating-Packs#omittxt-files) that you overwrite with a mod guide file. Otherwise, your mod guide file will be overwritten during compilation_**

All information files should be plain text files **_without file extensions_**. You will be unable to compile your guide with the vanilla textfighter guide if file extensions are used. The vanilla textfighter guide files have the `.txt` file extension so that they can be easily identified by the game engine and the extension is removed during copying. Repeat: Do NOT have ANY file extensions on your guide files.

## Table Of Contents
 - [Guide Directory Structure](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Guide-Directory-Structure)
 - [Compilation](https://github.com/seanmjohns/Text-Fighter/wiki/Mod-Guides/#compilation)
 - [Welcome](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Welcome)
 - [items](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Items)
 - [locations](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Locations)
 - [Enemies](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Enemies)
 - [Achievements](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Achievements)
 - [Death](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Death)
 - [Levelup](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Levelup)
 - [Player](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Playertxt)

## Guide Directory Structure
```
[modroot]
  - guide
    - welcome
    - items
      - weapons
        - ...
      - tools
        - ...
      - armor
        - ...
      - specialitems
        - ...
    - locations
      - ...
    - enemies
      - ...
    - achievements
      - ...
    - death
    - levelup
    - player
  - ... (assets of the mod)
```

NOTE: Files should have no file extension. There is no functional difference, but it looks better.

## Compilation

To create a complete guide, create guide files using the below formats for everything you create and change, then compile it.

To compile your guide:
- Place your mod into the `packs` folder (as you would do when playing a pack)
- Create a guide for your mod by creating guide files for each thing you have changed with your mod. These files should have the formats following this section and with the file structure in the previous section. Anything overwritten should be omitted in your mod (**_otherwise certain guide files will be overwritten by the compilation_**).
- run the jar with the `compileguide` option like so: `java -jar [jarfile] compileguide` where `[jarfile]` is the name of the textfighter .jar you downloaded.

Compiling guides copies any files from the jar into the guide folder of the pack that are not ommited by the mod.

## Welcome

The Welcome file should contain the following information:

name of mod,
author,
description of the mod, 
any other necessary information.

## Items

Each basic info value should be just like it is shown in the asset json file with a few exceptions.  
Percentage values (such as miss chance for weapons) should have a % (percent) symbol after the value.
Keys should be changed from their parsed name to a name that is easier to be understood by the player.

Item guide pages should conform to a specific format so that they are easier to read. See each type for each format.

### Weapons

```
Basic info:
    Name: 
    Description:
    Damage:
    Critical Hit Chance:
    Miss Chance: 
    Durability: 
    Maximum Durability: 
    Unbreakable: 
    [Any other custom variables]

Obtaining:
    Information about how to obtain this weapon (Or just say "Cannot be obtained" if it cannot be).

More Info:
    Anything that does not go in the other categories.
````

### Tools

```
Basic info:
    Name: value
    Description: value
    Durability: value
    Maximum Durability: value
    Unbreakable: value
    [Any other custom variables]

Obtaining:
    Information about how to obtain this weapon (Or just say "Cannot be obtained" if it cannot be).

More Info:
    Anything that does not go in the other categories.
````

### Armor

```
Basic info:
    Name: value
    Description: value
    Protection Amount: value
    [Any other custom variables]

Obtaining:
    Information about how to obtain this armor piece (Or just say "Cannot be obtained" if it cannot be).

More Info:
    Anything that does not go in the other categories.
````

### Special Items

```
Basic info:
    Name: value
    Description: value
    [Any other custom variables]

Obtaining:
    Information about how to obtain this special item (Or just say "Cannot be obtained" if it cannot be).

Use:
    Explain the importance of the special item.

More Info:
    Anything that does not go in the other categories.
````

## locations

Location guide pages should conform to a specific format so that they are easier to read.

```
Name: value

Description: A description of the location.

Interface:
    Type out all interfaces that represent the names in the location asset files as shown in the interface asset files (Do not include the choices interface).

Choices:
    Name: value
    Description: value
    Function: (Explain here what it does)
    Usage: The usage of the choice
    Requirements: (Explain any requirements for this choice to be shown)
    (Repeat for all the choices within the location)

Entering:
    Explain things that happen when the player goes to this location.

Leaving:
    Explain things that happen when the player leaves the location.

Extra Info:

```

## Enemies

Enemy guide pages should conform to a specific format so that they are easier to read.
Preactions are premethods and postactions and postmethods.

```
Basic Info:
    Name: value
    Description: value
    Strength: value
    Health: value
    Maximum Health: value
    Level Required To Be Fought: value
    [Any other custom variables]

Requirements:
    Explain any requirements needed to fight the enemy (Not including the level requirement)

Special Actions:
    Explain any special actions of the enemy.

Rewards:
    Explain any rewards that can be received from the enemy. Be sure to include chance of receiving it.

Entering fight:
    Explain anything that happens when the player enters the fight (premethods).

Enemy Dies:
    Explain anything that happens when the enemy dies (ppostmethods).

Extra Info:
    Anything that does not go in the other categories.
```

## Achievements

Achievement guide pages should conform to a specific format so that they are easier to read.

```
Basic Info:
    Name:
    Description:

Obtaining:
    Explain how to obtain this achievement.

Rewards:
    Explain any rewards that can be received from this achievement. Be sure to include the chance that it is received.

Extra Info:
    Anything that does not go in the other categories.
```

## Death

There is no format to conform to for deaths.

```
Explain anything that happens when the player dies.
```

## Levelup

There is no format to conform to for leveling up.

```
Explain anything that happens when the player levels up.
```

## Player

Player guide pages should conform to a specific format so that they are easier to read.

```

Values:
    Explain every value that the player has, including custom values. Use the following format:
    Name: 
        Description:
        Default Value:
       
Extra Info:
    Anything that does not go in the other categories.
````