Alien: Isolation uses a custom built PAK/BIN combination format for asset streaming. This is in practice for models and textures.

The BIN file for the archive contains basic header information for each asset, along with the full list of filenames.

The PAK file is the main archive and contains some more header information along with the asset itself. The assets are not compressed in the PAK due to the way that they are loaded into the game using offsets.

This system is designed to allow Cathode to stream assets at runtime, rather than load an entire level into memory all at once. Segments of the level in Alien: Isolation are loaded in different ways - some by door blockers (the level behind the door is loaded while both door lights flash), and some by distance-based culling (for example, a long level will be split into a grid to cull out an area the player most likely cannot see anymore around a corner). A developer noted that on older systems, such as the Xbox 360, it is actually possible to outrun the level streaming in the distance-based uses, it was however a bug that was rarely spotted due to the lack of running in the game.

Models and textures differ slightly in their header formats and so their PAK/BIN files are handled differently in AlienPAK rather than using a common parser.

Work is being done to understand all entries in the headers of these archives.

To optimise the content being loaded, models have different LODs which can be pulled to load at runtime, and textures have two variants: one being a low quality texture which is loaded persistenty through the lifetime of a level, and another which is a mipmapped texture loaded when its zone is active. These higher quality assets are brought in to render based on the player's distance to them.