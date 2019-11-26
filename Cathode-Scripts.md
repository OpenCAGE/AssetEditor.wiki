Alien: Isolation uses a custom engine named Cathode. Cathode relies on a bespoke scripting system for the logic in each level - this scripting system was developed for Alien: Isolation, and named "Cathode Scripting". The scripting system was edited through a graphical flowchart interface in a tool named "CAGE" (the Creative Assembly Game Editor).

Scripts created through CAGE using Cathode Scripting compile to a file in each game level named COMMANDS.PAK. The COMMANDS.PAK contains all scripts that the level requires in a custom compiled format.

AlienPAK can parse COMMANDS.PAK to allow you to view all script names, however the tool does not yet let you modify them. Below is kinda a "note to self" for me to keep track of the format as I explore it, to try and understand it better and allow for editing some day.

## Current understanding of the format

The COMMANDS.PAK header includes:
* 12 bytes of unknown
* Unknown int
* Count of non-script entries (strings, integers, etc)
* Unknown int
* Count of script entries

The COMMANDS.PAK archive is broken in to a number of "blocks". These blocks contain compiled data from all scripts within the PAK.

The blocks are:
* 1 - Unknown
* 2 - Strings (decreasing in length)
* 3 - Unknown
* 4 - Unknown
* 5 - Unknown
* 6 - Unknown
* 7 - Integers (decreasing in value)
* 8 - Unknown
* 9 - Scripts
* 10 - Unknown
* 11 - Entry indexes (*4)

All scripts are listed with their names. The names of the scripts do not affect anything, and they are instead seemingly read by the game via a binary tagging system. Four unique bytes are assigned to every script, and this identifies them rather than the game reading the filename. A binary tag signifies the start and end of a script.

More work needs to be done to understand the script format, as there seems to be a trend of repeating patterns in each. There also seems to be varying types, with FX scripts being similar to each-other, but different to logic scripts.

Each script is also followed by 24 integers, some of which seem to relate to entity IDs. For example, assigning the a number from the CCTV camera script to an FX script causes the FX script to spawn a CCTV camera instead of the FX. It is possible that these numbers point to an offset or index in the PAK which links to the required data for the script (e.g. strings).