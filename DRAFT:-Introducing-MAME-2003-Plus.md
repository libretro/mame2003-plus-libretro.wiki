# Introducing MAME 2003-Plus: a high-performance Arcade emulator core

If you have checked the RetroArch core downloader or the buildbot during the last six months, you may have noticed a new entry in the "Arcade" section. MAME 2003-Plus (also referred to as MAME 2003+ and mame2003-plus) is a arcade emulator core with an emphasis on high performance and broad compatibility with mobile devices, single board computers, embedded systems, and similar platforms.

In order to take advantage of the performance and lower hardware requirements of an earlier MAME architecture, MAME 2003-Plus began with the MAME 2003 codebase which is itself derived from xmame 0.78. Upon that base, MAME 2003-Plus contributors have backported support and bugfixes for several hundred additional games as well as other functionality not originally present in MAME 0.78.

## Comparison to other MAME emulator cores

One of the things that makes MAME 2003-Plus distinct from the other existing libretro MAME cores is an emphasis on full integration between MAME 2003-Plus and the libretro frontend API. For example, this means that there is full support for remapping player controls in the libretro frontend rather than requiring users use the legacy MAME input binding system (although the legacy system can still be activated via core options!)

MAME 2003-Plus also strives to be as easy to start working with as possible. For example, this core incorporates a number of NVRAM "bootstraps" that pre-configure games with sensible default internal settings. In this core, Mortal Kombat 2 plays at an appropriate volume when first launched rather than requiring use of the **Service Menu** and Lunar Lander does not need to go through an NVRAM reset process before it is playable the first time.

## New and fixed games

There is a long tradition in Arcade emulation of producing platform-specific and performance-optimized MAME builds. With the leadership of **arcadez**, MAME 2003-Plus has benefited from the contributions of several new and veteran MAME hackers and backporters. [The most current list of new and fixed games can be found in the CHANGELOG](https://github.com/libretro/mame2003-plus-libretro/blob/master/CHANGELOG.md).

## Getting started with MAME 2003-Plus

* **RetroArch**: MAME 2003-Plus can be installed from the RetroArch buildbot via RA's builtin core updater.
* **RetroPie**: MAME 2003-Plus can be installed in RetroPie in the **Experimental** section of **RetroPie-Setup**.

[Documentation for this core](https://docs.libretro.com/library/mame2003_plus/) can be found in the libretro docs.

## Feature highlights

### Alternate CD Soundtrack Support
Double Dragon
Final Fight
Mortal Kombat
Michael Jackson's Moonwalker
NBA Jam
Out Run

![Out Run snapshot](https://user-images.githubusercontent.com/19554678/47300715-2e8fb180-d5eb-11e8-98a5-3953c203cce9.png)

### Content-aware core options


### 4-way joystick simulation


### Content-aware control names and control mapping

SF2 example of control names
only the buttons and players for that particular content
Invitation to help verify controls.c metadata for addition

### High quality vector rendering
Placeholder

### NVRAM bootstraps


## Need bounty donations and coders

### Mirrored video

### Improve compatibility with Neo Geo Unibios 3.3
![Unibios 3.3 screenshot](https://user-images.githubusercontent.com/19554678/47302176-d0fd6400-d5ee-11e8-9e85-9279afc6d06b.png)

### Analog controller support

### Lightgun support
