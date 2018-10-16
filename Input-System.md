# Purpose

mame2003-plus emulates thousands of games, many of which have unique control layouts. These games are emulated on more than a thousand variations of arcade hardware. The purpose of the input system is to communicate input from the user's physical controls through the libretro frontend, the mame2003-plus emulator core, and into the emulated game itself.

No system of default input mappings can address the full range of emulated games and supported controls. Some degree of per-game customization should ways be expected. However, to the extent possible it is also within the purpose of the mame2003-plus input system to attempt to provide predictable and meaningful defaults for input across this wide range.

# Input System

## RetroPad Input Modes

### Gamepad

The `gamepad` layout sets mame2003-plus to the same input configration as Final Burn Alpha (FBA). This layout is the fight stick & pad layout popularized by Street Fighter IV and assumes an 8+ button controller. Gamepad is also and alternative xbox/PSX-style layout for Street Fighter 2. https://github.com/libretro/mame2003-plus-libretro/blob/master/metadata/wipcontrols/modern.png

## 6-Button
6 button is for snes pad (sf2 layout) and 6 button arcade panels arcade panels should be mapped like below
https://github.com/libretro/mame2003-plus-libretro/blob/master/metadata/wipcontrols/snesmapping.png

8 button is a mapping of an arcade panel that is configured like this:
https://github.com/libretro/mame2003-plus-libretro/blob/master/metadata/wipcontrols/10PANEL.png




if you want keyboard to controls to work like the old mame2003 you need to go to rgui->options and change input interface to simultaneous,

## 8-Button

### Classic

The `classic` input mode has the same default mapping as Final Burn Alpha's "classic" mapping -- both of which are based on mainline MAME's default Xbox 360 controller layout. This layout is not a good match for 6-button fighters, but may suit other games.

## Keyboard Input

`mame_keyboard` sets the core to process keyboard input directly through the legacy "MAME" keyboard interface. Use this input mode only if your input device is seen as a keyboard, including some arcade control panel hardware.

# Connecting MAME input to libretro input 

## RetroPad Abstraction

The RetroPad abstraction lies at the heart of the libretro input API. As defined by the libretro API docs:
> The RetroPad is a joypad abstraction interface defined by the Libretro API. It is the primary input device for a libretro frontend. Unless a core absolutely requires the use of a keyboard with no possible fallback for gamepad-type controls, a Libretro core should always be implemented as such that it is directly controllable by the RetroPad.

In terms of button layout and functionality, the RetroPad is based on a PlayStation/Super Nintendo joypad.

![RetroPad mapping for an XBox 360 gamepad](https://wiki.libretro.com/images/6/68/Retropad_360pad.png)

As implied by those docs, the Libretro keyboard input interface is intended for emulator cores that are emulating devices that used keyboards for input. **This is an important distinction, because libretro's input API is oriented towards accurately describing the system which is being emulated. The libretro frontend is intended to provide the flexibility needed for users to map between their input devices and the RetroPad abstraction.**

The RetroPad is a powerful abstraction because it expresses basic spatial relationships between gamepad buttons and other controls. Therefore it is generally straightforward to "semantically" map the RetroPad to the controls of an emulated system, especially when the original emulated system used some variety of gamepad or joystick control originally.

Many games that MAME emulates are simple enough that a standard default mapping is possible to map the arcade controls to a RetroPad. Most arcade games with 1, 2, and 3 buttons can be mapped to a RetroPad's face buttons in an automated way and function without any customization.

## MAME's input abstration

If someone were to write a new, multi-arcade emulator today that used the Libretro API natively, they would probably map each of the games inputs to the RetroPad abstraction as semantically as possible on a "driver-by-driver" basis.

One of mame2003-plus's legacies from MAME is its own input abstraction which, like the RetroPad, attempts to provide some level of semantic meaning to the way the emulated games' inputs are mapped by default across the range of drivers. The MAME input system uses an indexed system where games that use only 1 button have a default mapping defined for `IPT_BUTTON1`, games with two buttons have a default mapping for `IPT_BUTTON2`, etc.

### Netplay Input Consistency
Remapping needs to happen within the frontend for netplay consistency. Core options affecting input mapping (Dual Joysticks, Shared Dials) need to be set the same on both ends of a Netplay session

## Pitfalls in default mapping
When coding the RetroPad abstraction for a core that emulates a console system, it is generally possible to cover the full range of RetroPad default mapping scenarios with one or a handful of RetroPad "subtypes" -- think 3-Button Sega controller versus 6-Button controller. Individual users and controllers which require alternate mappings use a combination of core, folder, and game control overrides to customize the mappings to their needs.

### Issue 1: No reference RetroPad mappings for emulated arcade games
Unlike most consoles which use the Libretro API, there are no reference mappings for how the RetroPad is mapped to individual arcade games or multi-title arcade game platforms. In addition to this, there is also no 1:1 mapping between the RetroPad and MAME's `IPT_BUTTONX` abstraction that provides intuitive default RetroPad mappings for all of the popular arcade games emulated by mame2003-plus.

### Example: Reference Jaguar RetroPad mapping
![](https://raw.githubusercontent.com/libretro/docs/master/docs/image/controller/jaguar.png)

### Issue 2: No reference RetroPad mappings for user arcade control hardware
Users with gamepad and joystick-type controls can generally either refer to the reference RetroPad mapping diagrams in the documentation -- RetroArch's autoconfiguration feature if they are RetroArch users -- and enjoy sensible default mappings across the Libretro ecosystem in general. At the moment, there are no such reference RetroPad mappings to help users of fightsticks, arcade control panels, and other similar arcade panel know how to map the RetroPad to their hardware.

## RetroArch Input Functions
While RetroArch is not by any means the only libretro frontend which people use to enjoy mame2003-plus, it is the "reference" libretro frontend and is very widely used. The following features are described assuming that the user is working with RetroArch -- other frontends may or may not have similar functionality.

## User Controls to RetroPad mapping
Needs to be accurate/intentional to start with but should be changed for the sake of one core or one game.

## "Quick Menu" Controls Interface

### Core overrides

### Folder-specific overrides
You can place all of your Neo Geo romsets in a "Neo Geo" subfolder and then apply a remap automatically to all contents of that folder.

### Game-specific overrides

---------------
Image Credits:
* [Rob DiCaterino, "Yestercades, Somerville, NJ 5/3/15" (CC BY 2.0)](https://www.flickr.com/photos/goodrob13/16763096854)