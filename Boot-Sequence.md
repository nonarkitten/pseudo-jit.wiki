# How the board boots

From power-on to Kickstart takes about 0.4 seconds. The AM335x's boot ROM loads the Buffee **bootloader** from the SPI flash into on-chip RAM; the bootloader brings up the hardware,
copies the Amiga's ROM into DRAM (MapROM), unpacks the **PJIT bundle** from the flash, and starts it. PJIT then runs the Amiga's own Kickstart. This page describes the steps, the
flash layout and the settings that control them.

## The steps

1. **The ROM loads the bootloader.** The AM335x boot ROM reads a 4 KB boot header from SPI flash offset 0 (the image's length and the load address `0x402F0400`) and starts the
   image in SRAM. An empty flash makes it fall back to the UART: it sends `CCC` and accepts an XMODEM image.
2. **The bootloader brings up the hardware:** clocks and PLLs, the UART, the PRU, SPI, I2C; it reads the EEPROM settings (CRC-checked; a bad or missing one gives the defaults),
   writes the GreenPAK's register image, starts DDR and the PMIC, runs the self-tests the settings ask for (a long memory test, the bus-clock check), starts the PRU and the GPMC,
   and releases the Amiga's RESET. The Amiga's chipset needs about 200 ms after that before it takes writes, so the loading from the flash (step 4) is done in that time; copying the ROM through the Amiga's bus has to wait for the clock-phase calibration.
3. **ESC three times in a row** at any moment (also while something runs) sets a break flag: the UART interrupt fills a ring buffer and counts the ESCs, and every long step looks
   at the flag and stops at the menu. It is not checked during an XMODEM transfer, where three `0x1B` bytes can occur in the data. *ESC held during the first 30 ms of boot is the
   emergency erase of the boot header* (the ROM then falls back to the UART), so never send ESC right after a reset.
4. **Autoboot.** According to the settings:
   * `maprom_src` = *off*: the Amiga's ROM stays where it is. = *flash*: the ROM slot is read and CRC-checked into DRAM; a missing or damaged image stops at the menu. = *copy*:
     the Amiga's ROM is copied through the GPMC window. The image goes to the megabyte behind guest `$F00000` (the rest of it reads 0xFF) and a page of boot information
     (`0x9F5FFF00`: magic `BOOT`, the settings, whether the ROM is staged) tells the payload, which then only maps it.
   * `BOOT_AUTOLOAD`: the PJIT slot is read (CRC-checked) to `0x90000000` and unpacked to its link addresses; a bad or missing bundle stops at the menu. Without it the sequence stops here.
   * `BOOT_AUTORUN`: PJIT is started. The bootloader calls it like a function; it returns when the Amiga is reset (and is started again after a recalibration) or when ESC is pressed
     three times.
5. **The menu** (`H` prints it): tests, `F` stored images (store a bundle or a ROM image over XMODEM, erase), `L` XMODEM a bundle and run it without storing, `B` the autoboot
   sequence again, `E` the settings, `U` update the bootloader in the flash.

## The SPI flash

| offset | size | content |
|---|---|---|
| `0x000000` | about 48 KB | the bootloader (TI boot header: length and `0x402F0400`) |
| `0x020000` | up to 896 KB | the PJIT bundle slot |
| `0x100000` | up to 1 MB | the MapROM image slot |

A slot is a 256-byte header page (`magic`, `len`, `crc32`, `aux`) followed by the data at +0x100. The header is written last, after the data has been read back and its CRC checked, so
an interrupted write leaves an empty slot, never half of one. The magic is `PJJT` for a bundle and `PROM` for a ROM image. Slots are erased in 64 KB blocks.

## The settings

The settings live in the board's EEPROM as one structure (`bootloader/inc/config.h`, edited with menu `E`). The ones that steer the boot:

| setting | meaning |
|---|---|
| `maprom_src`, `maprom_base_64k`, `maprom_size_log2` | where the ROM comes from (off, flash, copy), where the guest sees it (`0xF8` = `$F80000`) and how big it is (19 = 512 KB) |
| `boot_flags` | `AUTOLOAD` unpacks the bundle from the flash, `AUTORUN` starts it, `24BIT` gives the guest 24 address lines |
| `mem_region[4]` | the guest's RAM: base megabyte, size, and flags (`B` bus RAM, `I` interpret only, `F` unpaced); the default is none, so the Amiga keeps its own RAM; `200000/8` adds 8 MB of the board's DRAM |
| `pace` | percent of a 68000's speed for code that runs from the Amiga's bus; 100 by default, 0 = off |
| `kHz`, `host_type` | the Amiga's bus clock and the machine type recognised from it |
| `post_enable_*`, `cpu_enable_icache`, `cpu_enable_dcache` | which self-tests run; whether the host's caches are on |

Some fields of the structure are unused; they are kept so that stored settings stay valid (marked in the header).


---
*This page is generated from [`docs/buffee/BOOT_SEQUENCE.md`](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/BOOT_SEQUENCE.md); edit it there.*
