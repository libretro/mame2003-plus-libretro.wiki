## Purpose

mame2003-plus emulates thousands of games, many of which have their own distinct input schemes. These games are emulated on more than a thousand variations of arcade hardware. The purpose of the mame2003-plus input system is to communicate input from the user's physical controls to input format expected by the emulated game.

Because of the sheer variety of the emulated input systems, it is also within the purpose of the mame2003-plus input system to attempt to provide predictable and meaningful defaults for input across this wide range.

#### Note: No system of default input mappings can address the full range of emulated games and supported controls.

Some degree of per-game customization should ways be expected!

![16763096854_5e75692028_o](https://user-images.githubusercontent.com/19554678/40737252-d42a9022-6405-11e8-929f-408e9f62f37a.jpg)

## libretro and RetroArch input considerations

### RetroPad Abstraction

### Netplay Input Consistency
Remapping needs to happen within the frontend for netplay consistency. Core options affecting input mapping (Dual Joysticks, Shared Dials) need to be set the same on both ends of a Netplay session

## MAME input considerations

### `BUTTONX` internal numbering convention

## RetroArch Input Functions

While RetroArch is not by any means the only libretro frontend which people use to enjoy mame2003-plus, it is the "reference" libretro frontend and is very widely used. The following features are described assuming that the user is working with RetroArch -- other frontends may or may not have similar functionality.

## Initial RetroPad mapping

## "Quick Menu" Controls Interface

## Core overrides

## Folder-specific overrides
You can place all of your Neo Geo romsets in a "Neo Geo" subfolder and then apply a remap automatically to all contents of that folder.

## Game-specific overrides

---------------
Image Credits:
* [Rob DiCaterino, "Yestercades, Somerville, NJ 5/3/15" (CC BY 2.0)](https://www.flickr.com/photos/goodrob13/16763096854)