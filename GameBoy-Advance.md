# Memory Map
TODO

# Save Formats
## VisualBoyAdvance Save State (`.sgm`)
The actual `.sgm` file is a gzip-compressed binary file. The decompressed binary file has the following layout:

|   Start  |    End   | Label                                                   |
| :------: | :------: | :------------------------------------------------------ |
| `0x0000` | `0x0003` | Save Game Version (4-byte little-endian signed `int`)   |
| `0x0004` | `0x0013` | ROM Name/Title (16-byte `0`-terminated ASCII string)    |
| `0x0014` | `0x0017` | Use BIOS? (`bool` as 4-byte little-endian signed `int`) |
| `0x0018` | `0x00CB` | `reg` = 45-length array of 4-byte `reg_pair` objects    |

reg_pair: https://github.com/visualboyadvance-m/visualboyadvance-m/blob/8f1b5dae904a48a10b1a27ff6f1de72d451454a6/src/gba/GBA.h#L69-L97

reg: https://github.com/visualboyadvance-m/visualboyadvance-m/blob/ae09ae7d591fb3ff78abbe3f762184534905405d/src/gba/Globals.h#L18

### Sources
* https://github.com/visualboyadvance-m/visualboyadvance-m/blob/f1d3f631d214b8337e1b98fde2b01c867ede1214/src/gba/GBA.cpp#L703-L738
* https://github.com/visualboyadvance-m/visualboyadvance-m/blob/f1d3f631d214b8337e1b98fde2b01c867ede1214/src/gba/GBA.cpp#L776-L919