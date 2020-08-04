Alien: Isolation uses a custom engine named Cathode. Cathode relies on a bespoke scripting system for the logic in each level - this scripting system was developed for Alien: Isolation, and named "Cathode Scripting". The scripting system was edited through a graphical flowchart interface in a tool named "CAGE" (the Creative Assembly Game Editor).

All scripts for the game are available to add as a node in CAGE. Adding a script as a node imports it to the level, and allows you to edit its parameters. Scripts have a series of editable parameters, able to be tweaked on the node (think of UE4 Blueprints). It is these parameters that compile to COMMANDS.PAK, and are read by Cathode at runtime. This allowed scripts to be tweaked at runtime, and more importantly, allows modding of script parameters such as integers and strings.

Currently, AlienPAK can parse the COMMANDS.PAK file to load all script names, however work is still being completed to allow editing. Below are notes on current progress with the format - getting close to completion! Work on the scripting format is being carried out on a private repo due to its complexity, so public updates may seem sparse.

## Current understanding of the format

The COMMANDS.PAK header includes:
* The ID of the level's main flowgraph to start up (root).
* The ID of the GLOBAL and PAUSEMENU flowgraphs.
* Offset to start of non-script entry offset list
* Count of non-script entries (strings, integers, etc)
* Offset to start of script entry offset list
* Count of script entries

The COMMANDS.PAK archive is broken in to three main blocks. The first block contains strings, integers, and other values used by scripts. The second block contains identifiers for the scripts themselves and pointers to their parameters within the first block. The third block contains offset values for all entries in the previous two blocks.

All scripts are listed with their names, however this is redundant as Cathode finds the script by a binary tagging system. Similarly, within the scripts, binary tags are used to identify each parameter of the script. These binary tags are paired with pointers which point to values within the first block of integers, strings, etc.

As well as this, scripts have pointers within their list of reference pointers to different sections, and the entire script reference list is followed by a list of integers pointing to sections of references, and the count included.

There are varying internal lists and structures used per script, which is where the bulk of work is being placed - since a full understanding of this is required to be able to re-write the file for more advanced editing (such as adding new parameters or scripts).

While COMMANDS.PAK is used in the Steam version of the game, COMMANDS.BIN is used in the Windows Store version. This is because the Steam build is 32-bit, and the Windows Store build is 64-bit: the 32-bit build is used on Xbox 360 and PS3, while the 64-bit version is used on PS4 and Xbox One. The Steam PC build utilises the 32-bit build, but is classified as "next-gen" in the flowgraph optimisations, making it an odd combination of the two. While COMMANDS.BIN holds more information and is "uncompressed", COMMANDS.PAK is where modding work is being focussed, as the Windows Store build is non-moddable.

Logic flow in COMMANDS.PAK is controlled by a spaghetti of four-byte binary references used per script, and work continues to find reliable methods for parsing this. Below is a diagram manually placed together representing nodes in the script which controls the player's reaction to being set on fire...
![](https://pbs.twimg.com/media/EM6wFveXYAACoRK.png)

Here's a more up-to-date screenshot in a new-ish build of the WIP editor tool, showing the flowgraph for the start of mission 15 (M27_PT01)...
[![](https://pbs.twimg.com/media/Ebiq6IHXgAUgvmS?format=jpg&name=orig)](https://twitter.com/MattFiler/status/1276958883920195585)