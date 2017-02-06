# Installing libhydrogen

## Unix-like systems

Review the `Makefile` file and use the `make` command to create a static `libhydrogen.a` library.

Alternatively, just add `hydrogen.c` to your project, and use `hydrogen.h` for prototypes definitions.

## Windows

Use MingW with the standard Makefile.

## Arduino IDE

Review the `Makefile.arduino` file and use the `make package` command to create a `zip` file (requires the `p7zip` tool to be installed) that can be directly imported as a library in the Arduino IDE.

The header file to include in your projects is `<hydrogen.h>`.

Call `hydro_init()` as soon as possible in the `setup()` function of your sketch.
