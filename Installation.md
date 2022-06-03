# Required

 - (MAKE) A C compiler ( GCC, CLang, etc ).
 - (MAKE) Git
 - (MAKE) Python3
 - (MAKE) GNUMake
 - (MAKE) BinUtils
 - (MAKE) GZip
 - LibC ( GLibC, MuslLibC, etc ).

All programs should be in your OSs core repositories.
Links to each are in the README.md file.

# Warning

This is being build on Arch Linux x86_64, it may or may not work on 32-bit systems or other Unix like systems.

# Simple Install

Run `sudo make install` and that's it.

# No Dependencies Install

IMD is designed to be able to run with out **any** dependencies.

Run `sudo make install CFLAGS="--static"`

***Warning: possible security update to LibC will not be auto implemented and will require a rebuild of IMD***

# Uninstall

`sudo make uninstall` as simple as that.

# Customizing

Make sure you know how to use GNUMake.

## Flags

OUT = output binary

CFLAGS = additional flags for the C Compiler

## Running

Run `make` or `make all` to configure, build, and run `${OUT} ./test.md`

`make clean` will clean the repo.

`make build` will configure, build, strip, and compress the program.

`sudo make install` will clean, configure, build, strip, compress, and install file to the system.

`sudo make uninstall` will remove IMD from your system.


