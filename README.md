# STM32 Secure Bootloader

An Embedded C project for the NUCLEO-F446RE. The bootloader checks the
application's SHA-256 hash and ECDSA P-256 signature before starting it.

The demo shows a valid signed app booting and verifies that the bootloader
rejects an image when either its payload or its signature is modified.

Download [stm32-secure-bootloader.zip](./stm32-secure-bootloader.zip)
for both STM32CubeIDE projects, the Python signing script, and the build
and flashing instructions.
