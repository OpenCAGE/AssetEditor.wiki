### THIS FUNCTIONALITY IS COMING IN ALIENPAK v0.2.7.0, AND IS NOT CURRENTLY IMPLEMENTED IN THE MASTER BUILD!

Alien: Isolation uses a material remapping system which allows the game's engine to override the materials assigned to a model without editing the model itself.

While the XML files that specify this remapping information aren't shipped with the final game, enough information is provided in the MATERIAL_MAPPINGS.PAK archive to recreate something similar, with the same functionality.

AlienPAK produces an XML structured with a set of `<map>` elements, each with children `<original>` and `<override>` nodes. The `<original>` node must remain unedited, as this is the name of the material to be overridden. The `<override>` node then specifies the name of the new material, and can be edited to your requirements. The new material name MUST exist within the level, otherwise the textures required to produce the material will be missing, and cause a crash when the engine attempts to load it.

## To edit a material remapping configuration

1. In AlienPAK, open a MATERIAL_MAPPINGS.PAK file.
2. Locate the remap you wish to edit.
3. Select the remap XML file and press "Export Selected". Save the file.
4. Open the file that exports, and find the original material name you wish to override.
5. Edit the override material name to the material of your choice.
6. Back in AlienPAK, select the remap XML again, and press "Replace Selected".
7. Locate the XML and press "Open".

## To find material names

This is a tool that will be released soon.

## To edit existing material configurations

This is something that is currently being explored!