_Note: This top half of this doc is written for users who cannot submit code themselves so that coders have the information necessary to assist. The bottom half is the process written from a coding perspective._

# Users: Necessary Information

## Games affected
Often clones and even different games that share the same hardware platform and operating system share the same button names. Please do as best you can to submit a complete list of all games which share the button names you are submitting so that it can be applied comprehensively.

For example there are quite a few games in the CPS1 driver which use the same button labels as `sf2`, Street Fighter 2. In that driver, the `sf2` button labels are applied all games listed as being a clone of `sf2` or a clone of `sf2ce`.

## List of button names
Please submit your list of button names in a plain text list following the format below with one name to a line and the button number on the left.

### Naming standard
The standard we use for determining the proper text to use for the name is to refer to current MAME. That is considered the canonical reference.

For example the button names for Street Fighter 2 should be submitted as:
```
BUTTON1: "Jab Punch"
BUTTON2: "Strong Punch"
BUTTON3: "Fierce Punch"
BUTTON4: "Short Kick"
BUTTON5: "Forward Kick"
BUTTON6: "Roundhouse Kick"
```

# Coders: Implementation

Custom button names are added by creating a function in the driver such as in `cps1.c` where I added the sf2 custom labels:

```
const char *sf2_btn_label(int input)
{
  switch(input)
  {
    case IPT_BUTTON1:
      return BTN1 "Jab Punch";
    case IPT_BUTTON2:
      return BTN2 "Strong Punch";
    case IPT_BUTTON3:
      return BTN3 "Fierce Punch";
    case IPT_BUTTON4:
      return BTN4 "Short Kick";
    case IPT_BUTTON5:
      return BTN5 "Forward Kick";
    case IPT_BUTTON6:
      return BTN6 "Roundhouse Kick";
  } 
  return generic_btn_label(input);
}
```

Then you indicate the change for the appropriate romsets by adding a new letter to the macro name and adding a function pointer to the button labeling function.

### Before:
`GAME(1991, sf2,      0,        sf2,      sf2,      cps1,     ROT0,   "Capcom", "Street Fighter II - The World Warrior (World 910522)" )`

### After:
`GAMEC(1991, sf2,      0,        sf2,      sf2,      cps1,     ROT0,   "Capcom", "Street Fighter II - The World Warrior (World 910522)", &sf2_btn_label )`