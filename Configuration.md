# Config

The game can be configured to the user's preferences.

The config files (modpack preference and display color preferences) are located:  
  - Windows: `C:\\Program Files\textfighter\config\`  
  - MacOS: `~/Library/Application Support/textfighter/config/`  
  - Linux: `/opt/textfighter/config/`  
## Display Colors (On Unix systems, but not GUI)

The config file changes the colors of errors, warnings, output, previous commands, loading progress, and the prompt. Note that they do not work in terminals that do not support ansi escape codes.

They can be disabled in the `display` file by typing `disable` on its own line. If codes are outputted then you should disable display colors in the `display` file (This will make the codes not be outputted).

Note that the display colors do not work if you are not using a terminal that does not support ANSI escape codes (Most terminals on Unix-like systems do). They must be [enabled](https://docs.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences?redirectedfrom=MSDN) on the Windows command line (only on Windows10). For other terminals, do a quick google search to find out if they support ANSI escape codes. If they are not supported, disable the display colors for a better experience.

Syntax: `key=color`

Possible Keys: `error`, `progress`, `output`, `prompt`, `previousCommand`, `warning`

Possible Colors: `black`, `red`, `green`, `yellow`, `blue`, `purple`, `cyan`, `white`

An example of a display config file. It uses all of the default colors:
```
error=red
progress=blue
output=green
prompt=green
previousCommand=green
warning=yellow
disableWarnings
```

Any changes in the `display` file will not take effect until you relaunch the game (Don't worry about your save, it is saved automatically after every time a player value is changed).

### Warnings

Warnings will be outputted that say if colors are enabled or disabled. If you wish to disable the warnings, just type `disableWarnings` in the `display` file on its own line.

## Packs

The config file also changes the mod used.

The game can be modded to ways the users desires.

Packs should be placed in the `packs` directory at the root of the repository.

To use them, modify the config file and put the name of the pack on its own line.

Syntax: `pack=packDirectoryName`  

`pack=packDirectoryName` should match the name of the desired pack.

If you want to create packs go [here](https://github.com/pigcoder3/Text-Fighter/wiki/Creating-Packs).

# Prompts

The user can customize the prompts to anything he/she likes (There are no restrictions).

Create a new line in the `config.txt` file and use the below syntax:

Syntax: `promptString=prompt`

An example of this used in the file. It uses the default prompt:

`promptString= > `
