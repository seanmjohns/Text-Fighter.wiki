# Config

The game can be configured to the user's preferences.

## Display Colors (On Unix systems)

The display colors file changes the colors of errors, warnings, output, previous commands, loading progress, and the prompt. Note that they do not work in terminals that do not support ansi escape codes.

They can be disabled in the `displayColors` file by typing `disable` on its own line. If codes are outputted then you should disable display colors in the `displayColors` file (This will make the codes not be outputted). It is highly recommended to disable colors if you are using a terminal without ANSI escape code support.

Note that the display colors do not work if you are not using a terminal that supports ANSI escape codes (Most terminals on Unix-like systems do support ANSI escape codes. Older versions of Windows do not support them (prior to Windows 10). If you ware using Windows 10, there is a special hack to enable ANSI escape codes. For other terminals, do a quick google search to find out if they support ANSI escape codes.

Syntax: `key=color`

Possible Keys: `error`, `progress`, `output`, `prompt`, `previousCommand`, `warning`

Possible Colors: `black`, `red`, `green`, `yellow`, `blue`, `purple`, `cyan`, `white`

An example of a displayColors config file. It uses all of the default colors:
```
error=red
progress=blue
output=green
prompt=green
previousCommand=green
warning=yellow
```

Any changes in the `displayColors` file will not take effect until you relaunch the game (Don't worry about your save, it is saved automatically after every time a player value is changed).

### Warnings

Warnings will be outputted that say if colors are enabled or disabled. If you wish to disable the warnings, just type `disableWarnings` in the `displayColors` file on its own line.

## Packs

The game can be modded to ways the users desires.

There are three types of packs
* Mod pack - Modifies/adds/removes locations
* Interface pack - Modifies/adds/removes interfaces and interface tags
* Enemy pack - Modifies/adds/removes enemies

Packs should be placed in their respective directories:
* Mod pack -> packs/modpacks
* Interface pack -> packs/intpacks
* Enemy pack -> packs/enemypacks

To use the packs, modify the packs file in the config directory - `config/packs`

Syntax: `packType=packDirectoryName`  

Possible `packType`s: `intpack`, `modpack`, `enemypack`  

`PackDirectoryName` should match the name of the desired pack

Here is an example of a packs config file: 
```
intpack=myGreatInterfacePack
modpack=myGreatModPack
enemypack=myGreatEnemyPack
```

If you want to create packs go [here](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs).
