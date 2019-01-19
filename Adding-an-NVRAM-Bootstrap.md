# Purpose and criteria for bootstraps
The purpose of the NVRAM bootstrap functionality is to create a good user experience the first time a game is booted. When the behavior of a game on its first boot is impossible for a new user to tell from a crash, then a bootstrap is in order.

More specifically, the conditions for adding a bootstrap are:
* It is not clear what the user needs to do to get into the game **and/or**
* It is not reasonably possible for the user to get into the game using a SNES controller or arcade control panel

## Example commit
This doc will use the process of adding an nvram bootstrap for the game "Run and Gun (US ver. UAB)" with the driver name `rungunu`.

## Step 1: Generate a working NVRAM file
The exact process is game-specific.

## Step 2: Compile and execute bin2c

```bash
git clone http://github.com/libretro/mame2003-plus-libretro
cd mame2003-plus-libretro
gcc -o bin2c tools/bin2c/bin2c.c
./bin2c -o rungunu_bootstrap.c rungunu.nv
```

#### The output will look like this:
```c
const unsigned char rungunu_nv_bytes[] = {
    4, 38,251,217,146, 71, 85, 65, 66,  0, 16,  3,  7,  3,  0,  0,  0,  0,
    0,  7,  7,  0,  7, 26,  1, 16, 26,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,
};

const unsigned int rungunu_nv_length = 128;
```

## Step 3: Create a bin2cFILE

The next step is manual -- putting the data that bin2c generated into the format that the core uses:

```c
struct bin2cFILE {
  const unsigned int length;
  const unsigned char data[]; 
};
```

### Resulting bootstrap structure

```c
const struct bin2cFILE rungunu_bootstrap = {
  128,
 {
    4, 38,251,217,146, 71, 85, 65, 66,  0, 16,  3,  7,  3,  0,  0,  0,  0,
    0,  7,  7,  0,  7, 26,  1, 16, 26,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,
  } 
};
```

## Step 4: Setup the various source files

Add `rungunu_bootstrap` to `bootstrap.c` and `bootstrap.h`.

If `rungun.c` didn't already include the necessary headers from a prior bootstrap project I would have needed to add:
```c
#include "bootstrap.h"
#include "inptport.h"
```

## Step 5: Declare the bootstrap in the driver

### Original:
```c
GAMEX( 1993, rungunu,   0,      rng, rng, rng, ROT0, "Konami", "Run and Gun (US ver. UAB)", GAME_IMPERFECT_GRAPHICS | GAME_IMPERFECT_COLORS | GAME_IMPERFECT_SOUND )
```

### Bootstrapped:
```c
GAMECX( 1993, rungunu,   0,      rng, rng, rng, ROT0, "Konami", "Run and Gun (US ver. UAB)", GAME_IMPERFECT_GRAPHICS | GAME_IMPERFECT_COLORS | GAME_IMPERFECT_SOUND, &generic_ctrl, &rungun_bootstrap )
```

Note that the newer driver macros that support setting the bootstrap pointer also need a button labeling function pointer -- passing `&generic_ctrl` suffices.