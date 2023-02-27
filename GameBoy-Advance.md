# Memory Map
TODO

# Save Formats
## VisualBoyAdvance Save State (`.sgm`)
The actual `.sgm` file is a gzip-compressed binary file. The decompressed binary file has the following layout:

| Size (bytes) | Label                                                                                                       |
| -----------: | :---------------------------------------------------------------------------------------------              |
|            4 | Save Game Version (4-byte little-endian signed integer)                                                     |
|           16 | ROM Name/Title (16-byte `0`-terminated ASCII string)                                                        |
|            4 | Use BIOS? (boolean as 4-byte little-endian signed integer)                                                  |
|          180 | `reg` = 45-length array of 4-byte `reg_pair` objects                                                        |
|            2 | Save Game `struct` — `DISPCNT` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `DISPSTAT` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `VCOUNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG0CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG1CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG2CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG3CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG0HOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG0VOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG1HOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG1VOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG2HOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG2VOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG3HOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG3VOFS` (2-byte little-endian unsigned integer)                                      |
|            2 | Save Game `struct` — `BG2PA` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG2PB` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG2PC` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG2PD` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG2X_L` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG2X_H` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG2Y_L` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG2Y_H` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG3PA` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG3PB` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG3PC` (2-byte little-endian unsigned integer)                                        | 
|            2 | Save Game `struct` — `BG3PD` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `BG3X_L` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG3X_H` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG3Y_L` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BG3Y_H` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `WIN0H` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `WIN1H` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `WIN0V` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `WIN1V` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `WININ` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `WINOUT` (2-byte little-endian unsigned integer)                                       | 
|            2 | Save Game `struct` — `MOSAIC` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `BLDMOD` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `COLEV` (2-byte little-endian unsigned integer)                                        |
|            2 | Save Game `struct` — `COLY` (2-byte little-endian unsigned integer)                                         |
|            2 | Save Game `struct` — `DM0SAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM0SAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM0DAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM0DAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM0CNT_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM0CNT_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1SAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1SAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1DAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1DAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1CNT_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM1CNT_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2SAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2SAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2DAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2DAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2CNT_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM2CNT_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3SAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3SAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3DAD_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3DAD_H` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3CNT_L` (2-byte little-endian unsigned integer)                                     |
|            2 | Save Game `struct` — `DM3CNT_H` (2-byte little-endian unsigned intege )                                     |
|            2 | Save Game `struct` — `TM0D` (2-byte little-endian unsigned integer)                                         |
|            2 | Save Game `struct` — `TM0CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `TM1D` (2-byte little-endian unsigned integer)                                         |
|            2 | Save Game `struct` — `TM1CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `TM2D` (2-byte little-endian unsigned integer)                                         |
|            2 | Save Game `struct` — `TM2CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `TM3D` (2-byte little-endian unsigned integer)                                         |
|            2 | Save Game `struct` — `TM3CNT` (2-byte little-endian unsigned integer)                                       |
|            2 | Save Game `struct` — `P1` (2-byte little-endian unsigned integer)                                           |
|            2 | Save Game `struct` — `IE` (2-byte little-endian unsigned integer)                                           |
|            2 | Save Game `struct` — `IF` (2-byte little-endian unsigned integer)                                           |
|            2 | Save Game `struct` — `IME` (2-byte little-endian unsigned integer)                                          |
|            1 | Save Game `struct` — `holdState` (1-byte boolean)                                                           |
|            4 | Save Game `struct` — `holdType` (4-byte little-endian signed integer)                                       |
|            4 | Save Game `struct` — `lcdTicks` (4-byte little-endian signed integer)                                       |
|            1 | Save Game `struct` — `timer0On` (1-byte boolean)                                                            |
|            4 | Save Game `struct` — `timer0Ticks` (4-byte little-endian signed integer)                                    |
|            4 | Save Game `struct` — `timer0Reload` (4-byte little-endian signed integer)                                   |
|            4 | Save Game `struct` — `timer0ClockReload` (4-byte little-endian signed integer)                              |
|            1 | Save Game `struct` — `timer1On` (1-byte boolean)                                                            |
|            4 | Save Game `struct` — `timer1Ticks` (4-byte little-endian signed integer)                                    |
|            4 | Save Game `struct` — `timer1Reload` (4-byte little-endian signed integer)                                   |
|            4 | Save Game `struct` — `timer1ClockReload` (4-byte little-endian signed integer)                              |
|            1 | Save Game `struct` — `timer2On` (1-byte boolean)                                                            |
|            4 | Save Game `struct` — `timer2Ticks` (4-byte little-endian signed integer)                                    |
|            4 | Save Game `struct` — `timer2Reload` (4-byte little-endian signed integer)                                   |
|            4 | Save Game `struct` — `timer2ClockReload` (4-byte little-endian signed integer)                              |
|            1 | Save Game `struct` — `timer3On` (1-byte boolean)                                                            |
|            4 | Save Game `struct` — `timer3Ticks` (4-byte little-endian signed integer)                                    |
|            4 | Save Game `struct` — `timer3Reload` (4-byte little-endian signed integer)                                   |
|            4 | Save Game `struct` — `timer3ClockReload` (4-byte little-endian signed integer)                              |
|            4 | Save Game `struct` — `dma0Source` (4-byte little-endian unsigned integer)                                   |
|            4 | Save Game `struct` — `dma0Dest` (4-byte little-endian unsigned integer)                                     |
|            4 | Save Game `struct` — `dma1Source` (4-byte little-endian unsigned integer)                                   |
|            4 | Save Game `struct` — `dma1Dest` (4-byte little-endian unsigned integer)                                     |
|            4 | Save Game `struct` — `dma2Source` (4-byte little-endian unsigned integer)                                   |
|            4 | Save Game `struct` — `dma2Dest` (4-byte little-endian unsigned integer)                                     |
|            4 | Save Game `struct` — `dma3Source` (4-byte little-endian unsigned integer)                                   |
|            4 | Save Game `struct` — `dma3Dest` (4-byte little-endian unsigned integer)                                     |
|            1 | Save Game `struct` — `fxOn` (1-byte boolean)                                                                |
|            1 | Save Game `struct` — `windowOn` (1-byte boolean)                                                            |
|            1 | Save Game `struct` — `N_FLAG` (1-byte boolean)                                                              |
|            1 | Save Game `struct` — `C_FLAG` (1-byte boolean)                                                              |
|            1 | Save Game `struct` — `Z_FLAG` (1-byte boolean)                                                              |
|            1 | Save Game `struct` — `V_FLAG` (1-byte boolean)                                                              |
|            1 | Save Game `struct` — `armState` (1-byte boolean)                                                            |
|            1 | Save Game `struct` — `armIrqEnable` (1-byte boolean)                                                        |
|            4 | Save Game `struct` — `armNextPC` (4-byte little-endian unsigned integer)                                    |
|            4 | Save Game `struct` — `armMode` (4-byte little-endian signed integer)                                        |
|            4 | Save Game `struct` — `coreOptions.saveType` (4-byte little-endian signed integer)                           |
|            4 | ***VERSION 3+:*** Stop State? (boolean as 4-byte little-endian signed integer)                              |
|            4 | ***VERSION 4+:*** IRQ Tricks (4-byte little-endian signed integer)                                          |
|       32,768 | Internal RAM (IRAM)                                                                                         |
|        1,024 | Palette RAM (PRAM)                                                                                          |
|      262,144 | Work RAM (WRAM)                                                                                             |
|      131,072 | Video RAM (VRAM)                                                                                            |
|        1,024 | Object Attribute Memory (OAM)                                                                               |
|      153,600 | PIX                                                                                                         |
|        1,024 | Input/Output Memory (IOMEM)                                                                                 |
|            4 | EEPROM Save Data `struct` — `eepromMode` (4-byte little-endian signed integer)                              |
|            4 | EEPROM Save Data `struct` — `eepromByte` (4-byte little-endian signed integer)                              |
|            4 | EEPROM Save Data `struct` — `eepromBits` (4-byte little-endian signed integer)                              |
|            4 | EEPROM Save Data `struct` — `eepromAddress` (4-byte little-endian signed integer)                           |
|            4 | EEPROM Save Data `struct` — `eepromInUse` (1-byte boolean)                                                  |
|          512 | EEPROM Save Data `struct` — `eepromData` (raw bytes)                                                        |
|           16 | EEPROM Save Data `struct` — `eepromBuffer` (raw bytes)                                                      |
|            4 | ***VERSION 3+:*** EEPROM Size (4-byte little-endian signed integer)                                         |
|        8,192 | ***VERSION 3+:*** EEPROM Data (raw bytes)                                                                   |
|            4 | Flash Save Data `struct` — `flashState` (4-byte little-endian signed integer)                               |
|            4 | Flash Save Data `struct` — `flashReadState` (4-byte little-endian signed integer)                           |
|            4 | ***VERSION 5+:*** Flash Save Data `struct` — `flashSize` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 7+:*** Flash Save Data `struct` — `flashBank` (4-byte little-endian signed integer)              |
|            4 | Flash Save Data `struct` — `flashState` (4-byte little-endian signed integer)                               |
|       65,536 | ***VERSION <5:*** Flash Save Data `struct` — `flashSaveMemory` (raw bytes)                                  |
|      131,072 | ***VERSION 5+:*** Flash Save Data `struct` — `flashSaveMemory` (raw bytes)                                  |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[0].readIndex` (4-byte little-endian signed integer)             |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[0].count` (4-byte little-endian signed integer)                 |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[0].writeIndex` (4-byte little-endian signed integer)            |
|           32 | ***VERSION >9:*** GBA State `struct` — `pcm[0].fifo` (raw bytes)                                            |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[0].dac` (4-byte little-endian signed integer)                   |
|           16 | ***VERSION >9:*** GBA State `struct` — Room for Expansion (raw bytes)                                       |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[1].readIndex` (4-byte little-endian signed integer)             |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[1].count` (4-byte little-endian signed integer)                 |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[1].writeIndex` (4-byte little-endian signed integer)            |
|           32 | ***VERSION >9:*** GBA State `struct` — `pcm[1].fifo` (raw bytes)                                            |
|            4 | ***VERSION >9:*** GBA State `struct` — `pcm[1].dac` (4-byte little-endian signed integer)                   |
|           16 | ***VERSION >9:*** GBA State `struct` — Room for Expansion (raw bytes)                                       |
|           64 | ***VERSION >9:*** GBA State `struct` — `state.apu.regs` (raw bytes)                                         |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.frame_time` (4-byte little-endian signed integer)         |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.frame_phase` (4-byte little-endian signed integer)        |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.sweep_freq` (4-byte little-endian signed integer)         |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.sweep_delay` (4-byte little-endian signed integer)        |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.sweep_enabled` (4-byte little-endian signed integer)      |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.sweep_neg` (4-byte little-endian signed integer)          |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.noise_divider` (4-byte little-endian signed integer)      |
|            4 | ***VERSION >9:*** GBA State `struct` — `state.apu.wave_buf` (4-byte little-endian signed integer)           |
|           16 | ***VERSION >9:*** GBA State `struct` — `state.apu.delay` (raw bytes)                                        |
|           16 | ***VERSION >9:*** GBA State `struct` — `state.apu.length_ctr` (raw bytes)                                   |
|           16 | ***VERSION >9:*** GBA State `struct` — `state.apu.phase` (raw bytes)                                        |
|           16 | ***VERSION >9:*** GBA State `struct` — `state.apu.enabled` (raw bytes)                                      |
|           12 | ***VERSION >9:*** GBA State `struct` — `state.apu.env_delay` (raw bytes)                                    |
|           12 | ***VERSION >9:*** GBA State `struct` — `state.apu.env_volume` (raw bytes)                                   |
|           12 | ***VERSION >9:*** GBA State `struct` — `state.apu.env_enabled` (raw bytes)                                  |
|           52 | ***VERSION >9:*** GBA State `struct` — Room for Expansion (raw bytes)                                       |
|            4 | ***VERSION >9:*** GBA State `struct` — `soundEnableFlag` (4-byte little-endian signed integer)              |
|            4 | ***VERSION >9:*** GBA State `struct` — `soundTicks` (4-byte little-endian signed integer)                   |
|           56 | ***VERSION >9:*** GBA State `struct` — Room for Expansion (raw bytes)                                       |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundPaused` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundPlay` (4-byte little-endian signed integer)                |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundTicks` (4-byte little-endian signed integer)               |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `SOUND_CLOCK_TICKS` (4-byte little-endian signed integer)        |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundLevel1` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundLevel2` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundBalance` (4-byte little-endian signed integer)             |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundMasterOn` (4-byte little-endian signed integer)            |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `soundIndex` (4-byte little-endian signed integer)               |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1On` (4-byte little-endian signed integer)                 |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1ATL` (4-byte little-endian signed integer)                |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1Skip` (4-byte little-endian signed integer)               |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1Index` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1Continue` (4-byte little-endian signed integer)           |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1EnvelopeVolume` (4-byte little-endian signed integer)     |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1EnvelopeATL` (4-byte little-endian signed integer)        |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1EnvelopeATLReload` (4-byte little-endian signed integer)  |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1EnvelopeUpDown` (4-byte little-endian signed integer)     |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1SweepATL` (4-byte little-endian signed integer)           |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1SweepATLReload` (4-byte little-endian signed integer)     |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1SweepSteps` (4-byte little-endian signed integer)         |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1SweepUpDown` (4-byte little-endian signed integer)        |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound1SweepStep` (4-byte little-endian signed integer)          |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2On` (4-byte little-endian signed integer)                 |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2ATL` (4-byte little-endian signed integer)                |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2Skip` (4-byte little-endian signed integer)               |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2Index` (4-byte little-endian signed integer)              |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2Continue` (4-byte little-endian signed integer)           |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2EnvelopeVolume` (4-byte little-endian signed integer)     |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2EnvelopeATL` (4-byte little-endian signed integer)        |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2EnvelopeATLReload` (4-byte little-endian signed integer)  |
|            4 | ***VERSION 9-:*** Old GBA State `struct` — `sound2EnvelopeUpDown` (4-byte little-endian signed integer)     |
| TODO | TODO CONTINUE OLD GBA STATE |
|            4 | ***VERSION >1:*** Cheat List — Number of Cheats *c* (4-byte little-endian signed integer)                   |
|        80*c* | ***VERSION <9:*** Cheat List — Cheats                                                                       |
|    1,327,104 | ***VERSION 9+:*** Cheat List — Cheats                                                                       |
|            1 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `byte0` (1-byte unsigned integer)                   |
|            1 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `select` (1-byte unsigned integer)                  |
|            1 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `enable` (1-byte unsigned integer)                  |
|            1 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `command` (1-byte unsigned integer)                 |
|            4 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `dataLen` (4-byte little-endian signed integer)     |
|            4 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `bits` (4-byte little-endian signed integer)        |
|            4 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `state` (raw bytes)                                 |
|           12 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `data` (raw bytes)                                  |
|           12 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `reserved` (raw bytes)                              |
|            1 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `reserved2` (1-byte boolean)                        |
|            4 | ***VERSION >6:*** Real-Time Clock (RTC) Data `struct` — `reserved3` (4-byte little-endian unsigned integer) |

### Cheats List
The `.sgm` Cheats List (VBA version >1) has two possible formats. Both formats start with a 4-byte little-endian signed integer representing the number of cheats *c*.

#### Version <9
Each cheat is represented as an 80-byte `struct` as follows, and there are exactly *c* of them.

| Size (bytes) | Label                                                     |
| -----------: | :-------------------------------------------------------- |
|            4 | Code (4-byte little-endian signed integer)                |
|            4 | Size (4-byte little-endian signed integer)                |
|            4 | Status (4-byte little-endian signed integer)              |
|            4 | Enabled? (boolean as 4-byte little-endian signed integer) |
|            4 | Address (4-byte little-endian unsigned integer)           |
|            4 | Value (4-byte little-endian unsigned integer)             |
|            4 | Old Value (4-byte little-endian unsigned integer)         |
|           20 | Name (string)                                             |
|           32 | Description (string)                                      |

#### Version 9+
Each cheat is represented as an 81-byte `struct` as follows, and there are exactly `MAX_CHEATS` = 16,384 of them (only the first *c* are valid; everything after is garbage data).

| Size (bytes) | Label                                                     |
| -----------: | :-------------------------------------------------------- |
|            4 | Code (4-byte little-endian signed integer)                |
|            4 | Size (4-byte little-endian signed integer)                |
|            4 | Status (4-byte little-endian signed integer)              |
|            1 | Enabled? (1-byte boolean)                                 |
|            4 | Raw Address (4-byte little-endian unsigned integer)       |
|            4 | Address (4-byte little-endian unsigned integer)           |
|            4 | Value (4-byte little-endian unsigned integer)             |
|            4 | Old Value (4-byte little-endian unsigned integer)         |
|           20 | Name (string)                                             |
|           32 | Description (string)                                      |

### Sources
* https://github.com/visualboyadvance-m/visualboyadvance-m/blob/f1d3f631d214b8337e1b98fde2b01c867ede1214/src/gba/GBA.cpp