Alien: Isolation uses a custom format known as PAK2 for UI and animation archives. This is a format that was carried over from Viking: Battle for Asgard (a game which used an older version of the engine).

The PAK2 format is quite simple, with a header defining a few offsets, a list of file start/end offsets, and then the files themselves stacked one after another. There is no form of compression used.

PAK2 is byte-aligned, so if a file doesn't end at a binary offset with a division of four, null padding is used up to an appropriate offset. This is unusual compared to other Alien: Isolation archive files, and likely due to the format being carried over from the older Viking engine which was targeted for Xbox 360 and PS3.

AlienPAK fully supports PAK2 creation and editing. You can create your own PAK2 archive from a folder, or open an existing archive and add/edit/delete files within it.