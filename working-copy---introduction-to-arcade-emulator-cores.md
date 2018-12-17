# Getting started with arcade emulation

Arcade emulation requires a different planning approach than console emulation. Arcade emulator terminology can also differ from the terms used in other kinds of emulation.

### Process
  1. **Choose an arcade emulator to match your system**
  2. **Use the correct version romsets for that emulator**

The libretro core ecosystem includes a variety of arcade emulators, each with specific strengths and each requiring its own distinct version of arcade "romsets" which the emulator supports. Every arcade emulator core is optimized for different hardware and different games. This guide is intended to help you decide which core to use and find out what romset version is required for that emulator.

## Step 1: Choose an arcade emulator to match your system

There are two families of multi-system arcade emulator available as libretro cores: Final Burn Alpha (FBA) and MAME. These emulators are available in multiple versions to allow users to best match a core to their system.

**There are two principle criteria which affect arcade emulator core choice:**
  * Frontend integration
  * Processor performance requirements versus supported game library

### Frontend integration
The arcade cores available 


### Processor performance requirements versus supported game library
As the years have passed, emulators have become able to recreate arcade games with more and more accuracy to the original system. Arcade emulators have also added support for emulating more games over time. Particularly with MAME cores, increasing emulation accuracy requires increasing amounts of processing power, meaning that cores based on more recent emulators require greater processor power than cores based on older versions.

#### Ulta-low power devices
For purposes of this guide, ultra-low power devices are those such as the Raspberry Pi 0 as well as older smartphones and tablets.

|  | Recommended MAME Emulator | Recommended FB Alpha Emulator |
| :---: | :---: | :---: |
| Primary recommendation | mame2000 | fbalpha2012 |
| Secondary recommendation | mame2003-plus | fbalpha |

_Note: Secondary recommendations do not run at full speed on all systems in this category, but may allow the user to play games which are available via the primary recommendation._

#### Low power devices
For purposes of this guide, low power devices include:
  * Single board computers like the Raspberry Pi2 and Raspberry Pi3, Odroid-XU3/4, and Amlogic S905 boxes
  * Consoles like the original XBox, the PlayStation 3, Wii, WiiU, and Switch
  * Modern smartphones and tablets
  * Desktop and laptop computers with processors from the Pentium 4/Athlon XP generation to the Sandy Bridge/K10 generation.

| | Recommended MAME Emulator | Recommended FB Alpha Emulator |
| :---: | :---: | :---: |
| Primary recommendation | mame2003-plus | fbalpha |
| Secondary recommendation | mame2010, mame2016 | N/A |

_Note: Secondary recommendations do not run at full speed on all systems in this category, but may allow the user to play games which are available via the primary recommendation._

#### Full power devices
Users with modern desktop and laptop processors, and other full power systems, have the greatest flexibility in terms of which arcade emulator cores to use.

## Step 2: Use the correct version romsets for that emulator
**For best results, start with a full ROM collection with a version that matches the emulator you're using.**

In general, you will only get good results with a full collection of arcade romsets. Downloading individual arcade romset zip files is unlikely to work well because individual romsets are often not tagged with what MAME version they are built for.

Also, some "Split" format arcade romsets are dependent on files in other romset zip files; for example Pac-Man is actually an american clone (the "Child" romset) of the original Japanese game Puck Man (the "Parent" romset). If you are using a Split formatted `pacman.zip` romset and don't also have `puckman.zip`, then Pac-Man will not work.

### Keep arcade romsets zipped
Unlike some other systems, arcade romsets should remained zipped when used. If you extract arcade romsets, they won't work.

[Validating, Rebuilding, and Filtering ROM Collections](Validating,-Rebuilding,-and-Filtering-ROM-Collections)