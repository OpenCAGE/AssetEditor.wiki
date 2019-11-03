Alien: Isolation utilises DirectX11 HLSL shaders on PC, storing them in a proprietary PAK archive format. There are level-specific shaders in each map folder, and global shaders in the "DATA/SHADERS/" folder.

The shader PAKs are split into three, being the initial PAK, a _BIN PAK, and _IDX_REMAP PAK. The initial PAK specifies data for Cathode's own shader classification system which defines shader types, such as `CA_HAIR` and `CA_CHARACTER`. The _BIN PAK stores each compiled shader with its own header information defining positions in the archive.

More work needs to be done to understand the Cathode shader classification as currently there is no known link between the shader files in the _BIN PAK and the classifiers in the initial PAK. Work also needs to be done to understand the purpose of the _IDX_REMAP PAK, as each entry is seemingly empty except for an incrementing ID counter.

There are also no file names stored in the shader PAKs, but some broken strings appear in the archive entry headers which appear to be parts of a filename. Work towards understanding this would also be good!