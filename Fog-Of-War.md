# Explored Sector Data (esd*)

Stored for each sector in the savegame directory. i.e.: `esd402653192`

Uses the same sector numbering format as the .sec files.

The file is basically one huge bitfield that contains 9 1-bit flags for each tile that indicate whether a sub-tile of the tile has been explored. For this purpose, tiles are divided into 3x3 subtiles.

The format as a C-Struct might look like this (with 1-byte packing):

```c
struct ExploredSectorData {
    uint8_t allExplored; // If this is 1, the rest of the data is assumed to be 0xFF
    uint8_t exploredSubTiles[(64 * 64 * 9) / 8]; // One bit per sub-tile of a sector
};
```

A sector is 64x64 tiles. Each tile is 3x3 subtiles and each subtile needs 1 bit of storage. That's how we arrive at a total size of 4608 for the bitfield data.

Also interesting to know: If allExplored is 1, ToEE does not save or load the bitfield. It only saves the allExplored flag and upon loading the ESD file it will automatically fill the exploredSubTiles bitmap in memory with 0xFF.

The functions for handling ESD data are:

```c 
bool __cdecl fog_esd_write(uint64_t sectorLoc, explored_sector_data *fogSec); // @ 1006FB50
```