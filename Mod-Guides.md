# Mod Guides

Guides help the player learn about the mod (The items, enemies, etc. inside).

All information files should be plain text files.

## Table Of Contents
 - [Guide Directory Structure](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Guide-Directory-Structure)
 - [Welcome.txt](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Welcometxt)
 - [items](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Items)
 - [locations](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Locations)
 - [Enemies](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Enemies)
 - [Achievements](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Achievements)
 - [Death.txt](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Deathtxt)
 - [Levelup.txt](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Leveluptxt)
 - [Player.txt](https://github.com/pigcoder3/Text-Fighter/wiki/Mod-Guides#Playertxt)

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

## Welcome.txt

Welcome.txt should contain the following information:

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

## Death.txt

There is no format to conform to for deaths.

```
Explain anything that happens when the player dies.
```

## Levelup.txt

There is no format to conform to for leveling up.

```
Explain anything that happens when the player levels up.
```

## Player.txt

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