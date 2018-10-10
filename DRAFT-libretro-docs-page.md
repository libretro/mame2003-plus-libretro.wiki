# MAME 2003-Plus

## Background

MAME 2003-Plus (also referred to as MAME 2003+ and mame2003-plus) is a libretro arcade system emulator core with an emphasis on high performance and broad compatibility with mobile devices, single board computers, embedded systems, and similar platforms. In order to take advantage of the performance and lower hardware requirements of an earlier MAME architecture, MAME 2003-Plus began with the MAME 2003 codebase which is itself derived from xmame 0.78.

This core is a popular choice for the Raspberry Pi family and other low-powered hardware because it supports most 2D-era arcade games and a broad set of features without requiring as much processor and memory resources as later MAME cores.

Author(s): MAMEdev, MAME 2003-Plus team, et al (see [LICENSE.md](https://raw.githubusercontent.com/libretro/mame2003-plus-libretro/master/LICENSE.md) and [CHANGELOG.md](https://raw.githubusercontent.com/libretro/mame2003-plus-libretro/master/CHANGELOG.md))

## Contribute to this documentation

In order to propose improvements to this document, [visit it's corresponding source page on github](https://github.com/libretro/docs/blob/master/docs/library/mame2003-plus.md). Changes are proposed using "Pull Requests."

## See also

MAME 2003

## License

[MAME Non-Commercial](https://raw.githubusercontent.com/libretro/mame2003-libretro/master/LICENSE.md)

## Extensions

zip

## BIOS

BIOS romsets are not needed when using "Full Non-Merged" arcade romsets. For "Split" and "Non-Merged" romsets, place the BIOS in the same directory as the game romset.

## Features

| Feature           | Supported |
|-------------------|:---------:|
| Saves             | ✔         |
| States            | game-dependent |
| Rewind            | ✔         |
| Netplay           | ✔         |
| RetroAchievements | ✕         |
| RetroArch Cheats  | ✕         |
| Native Cheats     | ✔         |
| Controllers       | ✔         |
| Multi-Mouse       | ✔         |
| Rumble            | ✕         |
| Sensors           | ✕         |
| Camera            | ✕         |
| Location          | ✕         |
| Subsystem         | ✕         |

### Core options



-----------

## Directories

* Some games require data from an internal hard drive, CD-ROM, laserdisk, or other media in order to be emulated -- those forms of media are packaged as CHD files. CHD files should be copied to subfolders within the folder where the romset zips have been installed. e.g.:
```
/libretro content dir/blitz/blitz.chd
```
* Some games require an additional zip file with recorded sounds or music in order for audio to work correctly. Audio 'sample' files should be placed in subdirectories within `/libretro system dir/mame2003/` e.g.:
```
/libretro system dir/mame2003-plus/samples/
```
* High score, cheat, and history metadata files should be moved from github's [`/libretro/mame2003-plus-libretro/tree/master/metadata`](https://github.com/libretro/mame2003-plus-libretro/tree/master/metadata) and placed within `/libretro system dir/mame2003-plus/` e.g.:
```
/libretro system dir/mame2003-plus/hiscore.dat
/libretro system dir/mame2003-plus/cheat.dat
/libretro system dir/mame2003-plus/history.dat
```
* User-generated content is placed in sub-directories within `/libretro savefile dir/mame2003-plus/` e.g.:
```
/libretro savefile dir/mame2003-plus/diff/
/libretro savefile dir/mame2003-plus/nvram/
/libretro savefile dir/mame2003-plus/hi/
/libretro savefile dir/mame2003-plus/cfg/
/libretro savefile dir/mame2003-plus/memcard/
```

### MAME UI menu

PLACEHOLDER
If you rebind MAME global inputs ('Input (general)'), it will update a file in  ``` /libretro savefile dir/mame2003-plus/cfg/ ```   **default.cfg**.


## Controllers

UPDATE
The core supports one controller setting(s):

* RetroPad

| MAME 2003                            | [RetroPad](RetroPad)                         |
|--------------------------------------|----------------------------------------------|
| Button 1/Right Stick Down/UI Cancel  | ![](../image/retropad/retro_b.png)           |
| Button 2/Right Stick Left            | ![](../image/retropad/retro_y.png)           |
| Coin in                              | ![](../image/retropad/retro_select.png)      |
| Start                                | ![](../image/retropad/retro_start.png)       |
| Left Joystick                        | ![](../image/retropad/retro_dpad.png)        |
| Button 4/Right Stick Right/UI Select | ![](../image/retropad/retro_a.png)           |
| Button 3/Right Stick Up              | ![](../image/retropad/retro_x.png)           |
| Button 5                             | ![](../image/retropad/retro_l1.png)          |
| Button 6                             | ![](../image/retropad/retro_r1.png)          |
| Button 7                             | ![](../image/retropad/retro_l2.png)          |
| Button 8/TAB Menu                    | ![](../image/retropad/retro_r2.png)          |
| Button 9                             | ![](../image/retropad/retro_l3.png)          |
| Button 10                            | ![](../image/retropad/retro_r3.png)          |
| Left Joystick                        | ![](../image/retropad/retro_left_stick.png)  |
|                                      | ![](../image/retropad/retro_right_stick.png) |

## MAME 2003 Features

### Service menu

UPDATE WITH INFO ABOUT KEYBOARD ACCESS
MAME 2003 can ability to access games' internal service menus to set permanent game options. This allows you to, for example, configure a game to be 'free play' (no need to insert coins). To access the MAME service, press the 'F2' key. After changing options in the service mode, the game's internal memory will be stored to an .nv file in: ``` /libretro savefile dir/mame2003/nvram/ ```

### Dip-switches

UPDATE WITH MAME MENU ACCESS INSTRUCTIONS
Similarly to the [Service menu](#service-menu), many arcade games had hardware switches for arcade owners to modify certain parameters. These can be adjust by pressing the 'TAB' key to access the MAME menu, and select the '**Dip Switches**' option. Here you can turn them on/off.

### High scores

When high scores are saved, they are either stored as NVRAM data in ``` libretro system dir/mame2003-plus/nvram/ ```or as hiscore data in: ``` libretro system dir/mame2003-plus/hi/ ```

### Save states

MAME 2003-Plus supports save states for many, but not all games.

### Cheats

MAME 2003-Plus supports the MAME cheat engine, allowing you to use the MAME menu to enable various in-game cheats. To active these, there is a necessary supplementary file called `cheat.dat`. This file can be [downloaded from the MAME 2003-Plus 'metadata' repository](https://github.com/libretro/mame2003-plus-libretro/tree/master/metadata). Place `cheat.dat` in: ``` libretro system dir/mame2003-plus/ ``` 

Additionally, the 'enabled cheats' core option needs to be turned on. This option is is called: ``` mame2003-plus-cheats = "enabled" ```

-----------

## Mouse/Trackball/Analog Controller support

MAME 2003-Plus has support for multiple mice or touch devices in games that support trackballs, etc.

MAME 2003-Plus also supports one or two spinners/dials via the "Share 2 player dial controls across one X/Y device" core option.

By default, mice/trackballs and analog sticks (the left one, for controllers with 2) are supported in games that would have them, or equivalents. For example, Centipede supports the mouse/trackball, and Afterburner supports the stick. Lightgun games are supported by either. The left and right mouse buttons can be bound to fire/etc using the MAME menu.

### Pointer/Trackpad/Touchscreen support

Absolute pointer devices are supported, but need to be turned on via a setting in the retroarch-core-options.cfg file.

mame2003-plus-mouse_device = "pointer"

### 2 player dial/spinner devices

2 player spinner/dial devices can be represented as 1 device with 2 axes. MAME 2003-Plus can be configured to share this device across both players: Player 1 = X axis, Player 2 = Y axis. This can be enabled via a setting in the retroarch-core-options.cfg file, found in:

mame2003--plus-dialsharexy = "enabled"
NOTE: This will disable Mouse support.

## Dual stick games

The right analog stick can now be used a second joystick. This is enabled by default and controlled via a setting in the retroarch-core-options.cfg file, found in:

mame2003-plus-rstick_to_btns = "enabled"


## External Links

* [Libretro Repository](https://github.com/libretro/mame2003-plus-libretro)
* [Report Core Issues Here](https://github.com/libretro/mame2003-plus-libretro/issues)