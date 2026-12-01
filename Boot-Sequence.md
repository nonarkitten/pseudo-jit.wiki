From power-on to Kickstart takes about 0.4 seconds (a first boot takes about 15 seconds more: its full memory test runs with the ARM at 300 MHz). The AM335x's boot ROM loads the Buffee **bootloader** from the SPI flash into on-chip RAM; the bootloader brings up the hardware,
tests it, copies the Amiga's ROM into DRAM (MapROM), unpacks the **PJIT bundle** from the flash, and starts it. PJIT then runs the Amiga's own Kickstart. This page describes the steps, the
flash layout and the settings that control them.

## The steps

1. **The ROM loads the bootloader.** The AM335x boot ROM reads a 4 KB boot header from SPI flash offset 0 (the image's length and the load address `0x402F0400`) and starts the
   image in SRAM. An empty flash makes it fall back to the UART: it sends `CCC` and accepts an XMODEM image.
2. **The bootloader brings up the hardware:** clocks and PLLs, the UART, the PRU, SPI, I2C, and the GreenPAK's supply pin (ball M1, driven high); it reads the EEPROM
   settings (CRC-checked; a bad or missing one gives the defaults) and writes the GreenPAK's register image. It then knows the board kind, whether the data lines go
   through the byte swapper ([BUS_INTERFACE.md](Bus-Interface)): from its own EEPROM record, or at the first boot from the GreenPAK supply test, whose answer it stores;
   a straight board gets the GreenPAK's other image. It sets the ARM's clock through the PMIC, starts DDR, measures the Amiga's bus clock, starts the PRU's E clock and the
   GPMC, and releases the Amiga's RESET. The loading from the flash (step 4) comes next, because it does not use the Amiga's bus: the host's own power-on reset (a 555
   in an Amiga, 200-300 ms) usually still holds RESET and HALT, and the time is not lost. The bootloader then waits for the host to let go (when it is still holding them
   100 ms into the wait it says so; a MiniMig holds them while it loads its Kickstart; ESC ends the wait) and reads the Kickstart ROM's second word, which decides only
   when the board kind is still unknown. The chipset takes writes about 200 ms after the release; the clock-phase calibration waits for that, and copying the ROM
   through the Amiga's bus waits for the calibration.
3. **The self-test (POST)** runs along the way. Every boot checks the DDR's data and address lines, the SPI flash's ID, that the GreenPAK answers and that the bus clock is between
   5 and 16 MHz; after the clock-phase calibration it tests the lines to the Amiga (`bootloader/hal/bustest.c`, about 0.15 s): D0-D15, UDS and LDS, A1-A20 in chip RAM
   (stuck, open, shorted to each other, or floating: at the wrong level for stretches of time), A18-A23 through the ROM and the address decoding, IPL0-2 through Paula's
   interrupt levels and the CIA-A, and names the line that is wrong ("A11 floats"). The settings can switch that test off (item 10, `nobus`); menu 5, 7 runs it on demand. A *first boot* (the defaults were just loaded, or the menu asked for one) also writes and reads back all 512 MB of the DDR and measures the bus clock for 40 ms,
   and prints the whole report with time stamps. The first boot that passes saves the settings with the full test and the report switched off, so later boots print one line and
   take the short path. The settings can keep either on for every boot. A failed self-test stops at the menu, and the next boot runs the ARM at 300 MHz.
4. **Autoboot.** If the self-test so far passed, the newer good PJIT slot (below) is read (CRC-checked) to `0x90000000` and unpacked to its load addresses, and the MapROM image is staged according to
   `maprom_src`: *off* leaves the Amiga's ROM where it is; *flash* reads the ROM slot (CRC-checked) into DRAM; *copy* copies the Amiga's ROM through the GPMC window, twice, and takes the copy only when both reads agree and a Kickstart's checksum is right (up to four tries; then the boot stops at the menu: an address line that does not reach the Amiga shows up here). The image goes
   to the megabyte behind guest `$F00000` (the rest of it reads 0xFF) and a page of boot information (`0x9F5FFF00`: magic `BOOT`, the settings, whether the ROM is staged) tells
   the payload, which then only maps it; it also says whether the boot report is on, and a quiet boot's payload prints nothing before `starting at` (at 115200 baud its
   start-up details cost about 120 ms). If all of that worked, PJIT is started: the bootloader calls it like a function; it returns when the Amiga is reset (and is started again
   after a recalibration), when ESC is pressed three times, or with a request (below). No good bundle, or a missing or damaged ROM image, stops at the menu.
5. **ESC** stops the boot at the menu: one ESC at any point before PJIT starts is enough, so pressing it repeatedly while the Amiga is switched on always reaches the menu. While
   something runs (PJIT, a flash operation) three ESC in a row stop it. Neither is looked at during an XMODEM transfer, where `0x1B` bytes can occur in the data.
6. **The menu** has numbered entries: 1 boots PJIT from the flash, 2 receives a bundle over XMODEM and runs it without storing it, 3 manages the flash images (store a PJIT bundle
   in the backup slot or a ROM image over XMODEM, store a copy of the Amiga's ROM, erase either, update the bootloader, erase the update slot), 4 the settings, 5 diagnostics
   (a summary of the board, the full DDR test, a first boot next time, reading and writing memory), 0 reboots.

## The SPI flash

| offset | size | content |

| `0x000000` | about 52 KB | the bootloader (TI boot header: length and `0x402F0400`) |
| `0x020000` | up to 448 KB | the PJIT backup slot: written over the UART (menu 3, 1) or JTAG |
| `0x090000` | up to 448 KB | the PJIT update slot: written from the Amiga (the `buffee` command, [BUFFEE_CLI.md](Settings-from-AmigaOS)) |
| `0x100000` | up to 1 MB | the MapROM image slot |

A slot is a 256-byte header page (`magic`, `len`, `crc32`, `seq`) followed by the data at +0x100. The header is written last, after the data has been read back and its CRC checked, so
an interrupted write leaves an empty slot, never half of one. The magic is `PJJT` for a bundle and `PROM` for a ROM image. Slots are erased in 64 KB blocks.

A bundle is stored with a sequence number one higher than either slot's, so the one written last has the higher number. The boot reads the good slot with the higher number and
falls back to the other; a bundle that fails its CRC or does not unpack is marked bad (the word at header +0x10, erased while the slot is good, is programmed to zero) and is
skipped from then on, until that slot is written again. The boot information tells the payload which slot it came from and both slots' states and numbers.

## Started from a debugger

The bootloader can be loaded into the on-chip RAM and started by a JTAG debugger instead of the ROM (`tools/buffee/buffee_jtag.py`, [getting-started-jtag.md](Bring-up-over-JTAG)): the
debugger resets the board, stops the ARM before the ROM runs, loads the image at `0x402F0400` and starts it with r0 = `JTAG` (`0x4A544147`). That run is a normal boot up to step 4
with the report on; instead of starting PJIT it waits for requests. Whatever the bootloader prints is also kept in an 8 KB ring in the on-chip RAM (its address is at
`0x402F0424`, after the magic `BLOG`), so a debugger can show the report without the UART, in this mode or on a normal boot.

## Requests

A request asks the bootloader for flash or settings work: store a bundle, a ROM image or (from the debugger only) the bootloader, copy the Amiga's ROM, change settings as on the settings
page and save them, erase the update slot, reboot, print the status, or (from the debugger only) wipe the whole flash and the EEPROM and check that they read blank; or (from the payload only) run a bundle staged in the DRAM without storing it. It is a page at `0x9F5F0000` in the DRAM (`bootloader/src/request.h`): the command, the address, length and CRC-32 of
the data in the DRAM's free pool, and the bootloader's answer. The bootloader checks the data's place and CRC and that it looks like what the command names before it touches the flash.
The debugger writes requests one after another while the bootloader waits; the payload fills the page and returns `0x120`, and the bootloader serves it and resets the board, which
then boots the newer bundle (a bundle to run is started instead, from a clean Amiga reset, and the next reset boots the flash again). A bundle stored by the payload goes into the update slot, so the backup is never overwritten from the Amiga. The `buffee` command does not go this way: the PJIT payload carries the bootloader's flash, EEPROM and settings code and writes the update slot, the ROM image and the settings itself, the same way and with the same checks, so that a reboot can wait ([BUFFEE_CLI.md](Settings-from-AmigaOS)).

## The settings

The settings live in the board's EEPROM as one structure (`bootloader/inc/config.h`, edited with menu 4). The ones that steer the boot:

| setting | meaning |

| `maprom_src`, `maprom_base_64k`, `maprom_size_log2` | where the ROM comes from (off, flash, copy), where the guest sees it (`0xF8` = `$F80000`) and how big it is (19 = 512 KB) |
| `boot_flags` | `24BIT` gives the guest 24 address lines (always set) |
| `mem_region[4]` | the guest's RAM: base megabyte, size, and flags (`B` bus RAM, `I` interpret only, `F` unpaced); the default is none, so the Amiga keeps its own RAM; `200000/8` adds 8 MB of the board's DRAM |
| `pace` | percent of a 68000's speed for code that runs from the Amiga's bus; 100 by default, 0 = off |
| `kHz`, `host_type` | the Amiga's bus clock and the machine type recognised from it |
| `first_boot`, `post_full`, `boot_verbose` | the next boot is a first boot; the full self-test and the boot report at every boot |
| `post_checkclk` | measure the bus clock at every boot (otherwise `kHz` is used as set) |
| `dpll_mul`, `pmic_voltage`, `last_boot_good` | the ARM's clock and core voltage, used when the PMIC answers and the last boot passed its self-test |

Some fields of the structure are unused; they are kept so that stored settings stay valid (marked in the header).

