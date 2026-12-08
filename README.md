# stm32-nucleo-c071rb-arch-setup-script

This repository provides a setup script and build system for developing for the STM32C071RB microcontroller on Arch Linux.

## Status

Functional.

## Requirements

- Arch Linux
- `arm-none-eabi-gcc`
- `arm-none-eabi-newlib`
- `arm-none-eabi-gdb`
- `openocd`
- `make`

## Build

Run the setup script to initialize the project structure:

```sh
./setup.sh
```

Build the project:

```sh
make
```

## Flash

Flash the compiled binary to the microcontroller:

```sh
make flash
```

## Debug

Start the debugging session:

```sh
make debug
```

## Layout

- build/: build output directory
- debug/: GDB configuration files
- INCLUDE/: project header files
- SOURCE/: source code (`.c`, `.s`)
- debug.sh: GDB launcher
- Makefile: project build rules
- openocd.cfg: OpenOCD configuration
- setup.sh: environment initialization script
- startup_stm32c071xx.s: startup assembly
- STM32C071RB.ld: linker script
