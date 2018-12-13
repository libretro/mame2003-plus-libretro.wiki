# Getting started with arcade emulation

**Arcade emulation requires a different planning approach than console emulation. Arcade emulator terminology can also differ from the terms used in other kinds of emulation.**

Process:
  1. Pick an arcade emulator to match your system
  2. Find (or build) a matching collection of game romset files

## Overview

Multiple arcade emulators and each emulator requires a specific romset to work.

Each emulator is optimized for different hardware and different games so read the following sections to know which emulator to use and subsequently which romset is required for that emulator.

## Step 1: Choose your arcade emulator(s)

RetroPie's arcade emulators come in two main flavors: [MAME](MAME) and [FinalBurn Alpha](FinalBurn-Alpha).

[MAME](MAME) is the most well-known and works with thousands of games. [FinalBurn Alpha](FinalBurn-Alpha) is optimized for classic beat-em-up games like those from [Neo Geo](Neo-Geo) and Capcom.

RetroPie includes multiple versions of both MAME and FinalBurn Alpha. Older versions require less processing power, but newer versions support more games.

## Step 2: Select the right ROM set

In general, you will only get good results with a full set of ROMs. Incomplete ROM sets (i.e. smaller collections of individual ROMs) are unlikely to work well. This is because certain roms (known as child roms) are dependent on files in other ROMs (known as parent ROMs) for example Pacman is actually an american clone (child) of the original japanese game Puckman (Parent) . Without both files, most games will immediately exit.

There are a number of different rom set versions. Different versions contain different games (although there's plenty of overlap). This table tells you which rom set version you need for each emulator, and which games are in each set:


To sum up, for best results:

* use a full ROM collection;
* use the ROM collection version that matches [the emulator you're using](#step-1-choose-your-arcade-emulators).

Unlike some other system, arcade games should be zipped, if you extract them, they won't work.

[Validating, Rebuilding, and Filtering ROM Collections](Validating,-Rebuilding,-and-Filtering-ROM-Collections)