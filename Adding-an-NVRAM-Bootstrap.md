## Step 1: Generate a working NVRAM file
The exact process is game-specific.

## Step 2: Compile and execute bin2c

```bash
git clone http://github.com/libretro/mame2003-plus-libretro
cd mame2003-plus-libretro
gcc -o bin2c tools/bin2c/bin2c.c
./bin2c -o bootstrap.c rungunu.nv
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

## Step 3: Create a `struct bin2cFILE`

The next step is manual -- putting the data that bin2c generated into the format that the core uses:

```c
struct bin2cFILE {
  const unsigned int length;
  const unsigned char data[]; 
};
```

## Conclusion: Resulting bootstrap structure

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