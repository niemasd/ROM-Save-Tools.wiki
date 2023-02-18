# Memory Map
`[0x0000, 0x7FFF]` are the ROM banks (i.e., on the cartridge), and `[0x8000, 0xFFFF]` are the rest of the memory.

|   Start  |    End   | Label                                                 |
| :------: | :------: | :---------------------------------------------------- |
| `0x0000` | `0x00FF` | Restart and Interrupt Vector Table                    |
| `0x0100` | `0x0103` | Header — Entry Point                                  |
| `0x0104` | `0x0133` | Header — Nintendo Logo                                |
| `0x0134` | `0x013E` | Header — Title                                        |
| `0x013F` | `0x0142` | Header — Manufacturer Code (or Title continued)       |
| `0x0143` | `0x0143` | Header — CGB Flag (or Title continued)                |
| `0x0144` | `0x0145` | Header — New Licensee Code                            |
| `0x0146` | `0x0146` | Header — SGB Flag                                     |
| `0x0147` | `0x0147` | Header — Cartridge Type                               |
| `0x0148` | `0x0148` | Header — ROM Banks                                    |
| `0x0149` | `0x0149` | Header — RAM Banks                                    |
| `0x014A` | `0x014A` | Header — Destination Code                             |
| `0x014B` | `0x014B` | Header — Old Licensee Code                            |
| `0x014C` | `0x014C` | Header — ROM Version Number                           |
| `0x014D` | `0x014D` | Header — Checksum of `[0x0134, 0x014C]`               |
| `0x014E` | `0x014F` | Header — Checksum of Entire Cartridge                 |
| `0x0150` | `0x3FFF` | Cartridge ROM — Bank 0                                |
| `0x4000` | `0x7FFF` | Cartridge ROM — Switchable Banks 1+                   |
| `0x8000` | `0x97FF` | Video RAM (VRAM) — Tile Data                          |
| `0x9800` | `0x9BFF` | Video RAM (VRAM) — Tile Map 1                         |
| `0x9C00` | `0x9FFF` | Video RAM (VRAM) — Tile Map 2                         |
| `0xA000` | `0xBFFF` | External RAM                                          |
| `0xC000` | `0xCFFF` | Work RAM (WRAM)                                       |
| `0xD000` | `0xDFFF` | Work RAM (WRAM)                                       |
| `0xE000` | `0xFDFF` | ECHO RAM (mirror of `[0xC000, 0xDDFF]`)               |
| `0xFE00` | `0xFE9F` | Sprite Attribute Table (Object Attribute Memory, OAM) |
| `0xFEA0` | `0xFEFF` | Not Usable                                            |
| `0xFF00` | `0xFF7F` | I/O Registers                                         |
| `0xFF80` | `0xFFFE` | High RAM (HRAM)                                       |
| `0xFFFF` | `0xFFFF` | Interrupt Enable (IE) Register                        |

# Save Formats
## Static RAM (SRAM) Dump (`.sav`/`.srm`)
This is a literal dump of all 32,768 bytes that come after the ROM/cartridge (`0x8000-0xFFFF` in the [Memory Map](#memory-map)).

# Sources
* http://gameboy.mongenel.com/dmg/asmmemmap.html
* https://gbdev.io/pandocs/The_Cartridge_Header.html