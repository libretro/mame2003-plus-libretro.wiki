# Getting started with arcade emulation

Arcade emulation requires a different planning approach than console emulation. Arcade emulator terminology can also differ from the terms used in other kinds of emulation.

### Process
  1. **Choose an arcade emulator to match your system**
  2. **Use the correct version romsets for that emulator**

The libretro core ecosystem includes a variety of arcade emulators, each with specific strengths and each requiring its own distinct version of arcade "romsets" which the emulator supports. Every arcade emulator core is optimized for different hardware and different games. This guide is intended to help you decide which core to use and find out what romset version is required for that emulator.

## Step 1: Choose an arcade emulator to match your system

RetroPie's arcade emulators come in two main flavors: [MAME](MAME) and [FinalBurn Alpha](FinalBurn-Alpha).

[MAME](MAME) is the most well-known and works with thousands of games. [FinalBurn Alpha](FinalBurn-Alpha) is optimized for classic beat-em-up games like those from [Neo Geo](Neo-Geo) and Capcom.

RetroPie includes multiple versions of both MAME and FinalBurn Alpha. Older versions require less processing power, but newer versions support more games.

## Step 2: Use the correct version romsets for that emulator
**For best results, start with a full ROM collection with a version that matches the emulator you're using.**

In general, you will only get good results with a full collection of arcade romsets. Downloading individual arcade romset zip files is unlikely to work well because individual romsets are often not tagged with what MAME version they are built for.

Also, some "Split" format arcade romsets are dependent on files in other romset zip files; for example Pac-Man is actually an american clone (the "Child" romset) of the original Japanese game Puck Man (the "Parent" romset). If you are using a Split formatted `pacman.zip` romset and don't also have `puckman.zip`, then Pac-Man will not work.

### Keep arcade romsets zipped
Unlike some other systems, arcade romsets should remained zipped when used. If you extract arcade romsets, they won't work.

[Validating, Rebuilding, and Filtering ROM Collections](Validating,-Rebuilding,-and-Filtering-ROM-Collections)