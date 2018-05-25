Note: By learning how to submit functioning code as a PR, you can expedite the process of adding button names to your favorite game. This top half of this doc is written for users who cannot submit code themselves so that coders have the information necessary to assist. The bottom half has the process written from a coding perspective.

# Users: Necessary Information

## Games affected
Often clones and even different games that share the same hardware platform and operating system share the same button names. Please do as best you can to submit a complete list of all games which share the button names you are submitting so that it can be applied comprehensively.

**This information doesn't necessarily have to be in a literal list format if there is another more appropriate way of communicating.** For example "all Neo Geo games use these button names" or "all games listed in the CPS1 driver as being a clone of sf2 or a clone of sf2ce have these button names" could also be helpful ways to communicate the games affected.

## List of button names
Please submit your list of button names in a plain text list following the format below with one name to a line and the button number on the left.

For example the button names for Street Fighter 2 should be submitted as:
```
BUTTON1: "Weak Kick"
BUTTON2: "Medium Kick"
BUTTON3: "Strong Punch"
BUTTON4: "Weak Punch"
BUTTON5: "Medium Punch"
BUTTON6: "Strong Kick"
```

# Coders: Implementation

Custom button names are added by creating a function in the driver such as in `cps1.c` where I added the sf2 custom labels:
```
const char *sf2_btn_label(int input)
{
  switch(input)
  {
    case IPT_BUTTON1:
      return BTN1 "Weak Kick";
    case IPT_BUTTON2:
      return BTN2 "Medium Kick";
    case IPT_BUTTON3:
      return BTN3 "Strong Punch";
    case IPT_BUTTON4:
      return BTN4 "Weak Punch";
    case IPT_BUTTON5:
      return BTN5 "Medium Punch";
    case IPT_BUTTON6:
      return BTN6 "Strong Kick";
  } 
  return generic_btn_label(input);
}
```

Then you indicate the change for the appropriate romsets by adding a new letter to the macro name and adding a function pointer to the button labeling function.

### Before:
`GAME(1991, sf2,      0,        sf2,      sf2,      cps1,     ROT0,   "Capcom", "Street Fighter II - The World Warrior (World 910522)" )`

### After:
`GAMEC(1991, sf2,      0,        sf2,      sf2,      cps1,     ROT0,   "Capcom", "Street Fighter II - The World Warrior (World 910522)", &sf2_btn_label )`