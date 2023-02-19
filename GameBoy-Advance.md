# Memory Map
TODO

# Save Formats
## VisualBoyAdvance Save State (`.sgm`)
The actual `.sgm` file is a gzip-compressed binary file. The decompressed binary file has the following layout:

|   Start  |    End   | Label                                                    |
| :------: | :------: | :------------------------------------------------------- |
| `0x0000` | `0x0003` | Save Game Version (4-byte little-endian signed `int`)    |
| `0x0004` | `0x0013` | ROM Name/Title (16-byte `0`-terminated ASCII string)     |
| `0x0014` | `0x0017` | Use BIOS? (boolean as 4-byte little-endian signed `int`) |

### Sources
* https://github.com/visualboyadvance-m/visualboyadvance-m/blob/f1d3f631d214b8337e1b98fde2b01c867ede1214/src/gba/GBA.cpp#L703-L738
* https://github.com/visualboyadvance-m/visualboyadvance-m/blob/f1d3f631d214b8337e1b98fde2b01c867ede1214/src/gba/GBA.cpp#L776-L919