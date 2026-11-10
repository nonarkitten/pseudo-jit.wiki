# Getting started: a virgin Buffee

This takes a Buffee board that has never been programmed to the point where the Amiga it sits in boots its own Kickstart through PJIT. It assumes a Buffee in the 68000 socket of an Amiga 500+ (PAL) and a Mac or Linux machine for the cables. The result survives power cycles: bootloader, PJIT, a copy of your Kickstart and the settings all
live in the board's SPI flash and EEPROM.

## 1. What you need

**Hardware**

* the Buffee board, fitted in the Amiga's CPU socket, powered by the Amiga; note that Buffee does use a fair bit of power, ensure that your PSU and capacitors are up to the task!
* a 3.3 V **FTDI USB-serial adapter** on the board's UART connection (a Tag-Connect TC2030 pad; 115200 baud, 8N1, no flow control) — pin-out in [`bootloader/README.md`](Bootloader);
* optional: a **J-Link** on the JTAG header. Only its reset pin is used (`tools/buffee/reset.sh`), so you can restart the
  board without cycling the Amiga. Without it, switch the Amiga off and on.

**Software on your computer** (details in [building.md](Building-and-Testing))

```sh
brew install arm-none-eabi-gcc            # macOS; Linux: apt install gcc-arm-none-eabi
brew install openocd                      # only for tools/buffee/reset.sh
make venv                                 # .venv with pyserial, xmodem, capstone, unicorn, numpy (requirements.txt)
```

Close any terminal program that has the serial port open (the tools need it exclusively). The tools find the adapter
themselves; if you have several, set `BUFFEE_PORT=/dev/cu.usbserial-XXXX` or pass `--port`.

**A Kickstart.** You do not need a ROM file: Buffee copies the ROM out of your own Amiga (step 4).

## 2. Build the firmware

```sh
make firmware
```

builds the two images that go on a board:

| file | what it is |
|---|---|
| `build/firmware/bootloader.bin` | the **bootloader** (about 50 KB, runs from the AM335x's on-chip SRAM) |
| `build/firmware/buffee_boot.lzt` | the **Kickstart bundle**: PJIT with its tables, compressed (about 230 KB) |

(Both can also be built apart: `make bootloader`, `make bundle-boot`. The PRU firmware inside the bootloader is checked in
compiled, so you do not need the PRU toolchain unless you change `bootloader/pru/main_gp4.c`.)

## 3. Put the bootloader on the board

A blank SPI flash makes the AM335x boot ROM fall back to the UART: it prints `CCCC…` (an XMODEM-CRC request) every few
seconds and waits for an image. Switch the Amiga on with the adapter connected, then:

```sh
.venv/bin/python tools/buffee/restore_bootloader.py
```

It waits for the `CCC`, sends `build/firmware/bootloader.bin` over XMODEM into the board's RAM, lets the bootloader start, and
then runs `tools/buffee/update_boot.py`, which uses the bootloader's `U` command to write the same image into the SPI
flash (4 KB sectors, read back and verified) and reboots. You see the bootloader's start-up report — I²C scan (EEPROM,
GreenPAK, PMIC), the main bus clock, the GPMC timing, the clock-phase calibration — and its menu.

From now on the board starts the bootloader by itself. At the `] ` prompt:

```
MENU
 1-5  tests (DDR, SPI flash, printf, BogoMIPS)   L  load a PJIT bundle over xmodem and run it (nothing stored)
 F    stored images in the flash                 R  run the loaded PJIT      B  the whole autoboot sequence
 E    EEPROM settings                            U  update the bootloader    X  reboot
 S    SPI flash                                  M/W  peek / poke memory     H  this help
```

`ESC` three times in a row stops whatever is running and returns to the menu — but **never press ESC within a
second or two of a reset**: ESC held in the first 30 ms of boot is the emergency erase of the flash boot header.

## 4. Store the Kickstart bundle and the settings

```sh
.venv/bin/python tools/buffee/restore_state.py
```

With the menu on the screen this script (it never sends ESC and never touches the bootloader):

1. **menu F, 1** — sends `build/firmware/buffee_boot.lzt` into the flash slot PJIT (`0x20000`); the bootloader checks the CRC
   and writes the slot header last, so an interrupted transfer leaves an empty slot, never a half one;
2. **menu F, 5** — copies *your Amiga's* Kickstart (`$F80000`, 512 KB) from the ROM sockets into the flash slot ROM
   (`0x100000`) and verifies it;
3. **menu E, 3** — sets MapROM to *SPI flash image*, the guest RAM region (below), autoload and autorun on; **E, 2** saves,
   **E, 1** reloads, and the script checks what it reads back.

`--check` shows the state without writing anything; `--bundle` and `--region` override the defaults. The settings can be changed later from the menu (`E`, `3`, `R`, then `2` to save).

**The guest RAM region** says what lives at `$200000` and up. The default adds nothing, so an Amiga with its own RAM expansion keeps it:

| `--region` | meaning |
|---|---|
| `0` | no fast RAM from the board; the Amiga's own RAM is left alone. The default. |
| `200000/8` | 8 MB of Buffee's own DRAM as Amiga fast RAM at `$200000` (code in it is translated, full speed). For a stock Amiga with no RAM there. |
| `200000/8BIF` | there is a RAM board on the Amiga bus at `$200000` (a Kipper2k, say): `B` = it is on the bus, `I` = its code is only interpreted (DMA masters can reach it), `F` = no pacing. |

## 5. First boot

Reset the board (`tools/buffee/reset.sh`, or power-cycle the Amiga) and **leave the terminal alone**. The report ends with

```
MapROM: 524288 bytes from the flash at F80000 in 0.118 s
Unpacked 222848 bytes: rc 0 in 0.041 s
Starting PJIT (ESC x3 inside PJIT: menu)
```

about 0.4 s after power-up, and the Amiga's screen shows Kickstart 3.1's "insert disk" screen. `restore_state.py --verify`
does the reset, logs 30 seconds, then sends ESC ×3 and prints the payload's report (the memory list, the board list, the
exception and abort counters) so you can see that exec went idle with no aborts.

To get back to the menu from a running Amiga press ESC three times on the terminal; to leave a setting changed, use the
menus (`E`, `F`) and `X` to reboot.

## When something is off

| symptom | what to do |
|---|---|
| `CCCC…` forever | the flash is blank or the boot header was erased: run step 3 again |
| `cannot open … (another program has the port)` | quit the terminal emulator; `lsof /dev/cu.usbserial-*` shows who has it |
| the script says *not at the bootloader menu* | power-cycle, wait for `Ready`, run it again; never ESC right after a reset |
| `ASn: … no clean clock phase` in the report | the Amiga was not out of reset when the board calibrated; switch the Amiga off, wait, on |
| Kickstart gets a Guru in the first seconds | `E` → `3` and check G (MapROM) and R (regions); `H`/`I`/`J`/`K` are the POST items |
| another firmware is on the board and the menu does not appear | `restore_bootloader.py --yes-erase-boot-sector` (it erases 4 KB at the start of the flash, not the whole chip) |
| you want a clean slate | menu `F`, `3` / `4` erase the PJIT / ROM slot; `restore_state.py --check` shows what is stored |

## Where to go next

* [`tests/buffee/`](https://github.com/nonarkitten/m68k/tree/main/tests/buffee) holds the board tests; `make bundle-hello` and
  `tools/buffee/run_local.py build/buffee/buffee/buffee_hello.lzt` run the first one (a loop, the chipset's registers, an
  interrupt) without storing anything.
* [buffee/BOOT_SEQUENCE.md](Boot-Sequence) is the boot flow and the flash layout, [buffee/BUFFEE_MAP.md](Memory-Map-and-Bundles)
  the memory map, [tools.md](Tools) every tool.
* The bus-timing experiments (GreenPAK netlist, GPMC timing) are done with `tools/buffee/shotgun.py` and `tailsweep.py`; [buffee/BUS_INTERFACE.md](Bus-Interface) explains the
  interface, and the measurements are in [HISTORY.md](History).


---
*This page is generated from [`docs/getting-started.md`](https://github.com/nonarkitten/m68k/blob/main/docs/getting-started.md); edit it there.*
