This installs or updates a Buffee's firmware through its serial port (UART) with a USB-serial cable and a terminal program: the
bootloader first, then the Kickstart bundle, then the settings, all from the board's own menus. It works on a board that has never been
programmed and on one that runs an older firmware. With a J-Link and no serial cable, [getting-started-jtag.md](Bring-up-over-JTAG) does
the same job in one command. Everything ends up in the board's SPI flash and EEPROM, so it survives power cycles.

## What you need

* the Buffee board in the Amiga's 68000 socket; the Amiga powers it, so the Amiga is switched on throughout;
* a **3.3 V FTDI USB-serial adapter** on the board's UART pads (a Tag-Connect TC2030 footprint; the pin-out is in the
  [bootloader's README](https://github.com/nonarkitten/m68k/blob/main/bootloader/README.md));
* a **terminal program that can send a file with XMODEM**, set to 115200 baud, 8 data bits, no parity, 1 stop bit, no flow control:

| system | program | sending a file |

| Windows | Tera Term | File → Transfer → XMODEM → Send |
| macOS | `brew install minicom lrzsz` | Ctrl-A S, then `xmodem` |
| Linux | `sudo apt install minicom lrzsz` | Ctrl-A S, then `xmodem` |

* the **firmware**: `buffee-firmware.zip` from a release (or `make firmware-zip` in the repository). Of its files this page uses
  `bootloader.bin` and `buffee_boot.lzt`; `buffee.adf` is the floppy for afterwards.

You do not need a Kickstart file: by default the board runs your Amiga's own ROM where it is, on the Amiga's bus, at a 68000's speed, with no fast RAM.
Setting 1 (`copy`) copies the ROM into the board's memory at every boot instead, where it runs much faster.

## 1. Start the bootloader from the serial port

Open the terminal on the adapter's port, then switch the Amiga on.

* **A board that has never been programmed** (or whose flash was wiped) has nothing to start, so the processor's own ROM asks for a
  program over the serial port: the terminal shows `CCCC…`, one `C` every few seconds. Send `bootloader.bin` with XMODEM.
* **A board with a bootloader** starts it by itself. Press **ESC** a few times while the Amiga switches on: the bootloader stops at its
  menu instead of starting the Kickstart. (On a board running the Kickstart, ESC three times in a row returns to the menu.)

The bootloader prints its report. The first time it runs on a board it tests all of the board's memory (about 15 seconds) and shows
everything it found: the GreenPAK, the Amiga's bus clock (PAL or NTSC), the memory, the flash. With nothing in the flash yet it stops at its



 1. Boot PJIT from the flash
 2. Run a PJIT bundle sent over XMODEM (not stored)
 3. Flash images
 4. Settings
 5. Diagnostics
 0. Reboot

]


Type a number and Enter. A menu that receives a file says `Beginning XMODEM-1K` and waits about 25 seconds for the terminal to start the


## 2. Store the bootloader in the flash

Only needed when the bootloader came over the serial port in step 1, or to update it. Choose **3** (Flash images), then **6** (Update the
bootloader), and send `bootloader.bin`. The bootloader writes it into the start of the flash and reads it back (`Verify passed`).

## 3. Store the Kickstart bundle

Still in the flash menu, choose **1** (Store a PJIT bundle) and send `buffee_boot.lzt`. The bootloader checks it and writes it into the flash
as the *backup* copy; the menu then shows `PJIT  : ok, … bytes`. A transfer that breaks off leaves the slot empty, never half written: just
do it again. **0** returns to the main menu.

## 4. Settings

**4** opens the settings page. Type an item's number, then its new value; **0** leaves the page and asks whether to save the settings
in the EEPROM (answer `y`). The ones that matter first:

| item | setting | values |

| 1 | where the Kickstart comes from | `off` (the Amiga's own ROM on its bus, the default), `copy` (copied from the Amiga's ROM at each boot), `flash` (a copy stored with menu 3, 3) |
| 4 | fast RAM | `0` none (the default, for an Amiga with its own RAM expansion); `200000/8` 8 MB of the board's memory at $200000; `200000/8BIF` a RAM board on the Amiga's bus |
| 5 | pace (percent of a 68000's speed for code in chip RAM) | `100` (the default), `0` off |
| 9 | boot report | `quiet`, `verbose` |
| 10 | self-test | `short` or `full` (all of the memory at every boot), and `bus` (the default) or `nobus`: the test of the lines to the Amiga |
| 11 | restore the defaults | |

## 5. Boot

Choose **0** (Reboot) and answer `y`, or switch the Amiga off and on, and leave the terminal alone. A boot after the first is short:

```
Buffee 1.0 (…): press ESC for the menu
Starting PJIT


and the Amiga shows its Kickstart's screen (for Kickstart 3.1 without a disk, the "insert disk" animation) about as soon as it would with
its own 68000, or about half a second after power-on with item 1 set to `copy`.

## The `buffee` floppy

The firmware's `buffee.adf` is a bootable floppy (write it to a disk, or put it on a Gotek). It boots into a Shell and runs `buffee`, which
shows what the board runs and the settings the next boot uses, and changes them from the Amiga: `buffee HELP` lists everything it takes,
`buffee PJIT=pjit.lzt` updates the Kickstart bundle from the floppy. On Kickstart 3.0 and later the command is also in every Shell without
the floppy. [buffee/BUFFEE_CLI.md](Settings-from-AmigaOS) describes it.

## Updating later

ESC at power-on, then **3**, **1** with a new `buffee_boot.lzt`, and **3**, **6** with a new `bootloader.bin` when the release has one.
The flash keeps two bundles: the **backup**, which this menu writes, and the **update**, which is written from the Amiga. Each has a sequence
number and a checksum; the board boots the newer good one, and a bundle that fails its checksum or does not unpack is marked bad so that the
other boots. **3**, **7** removes the update by hand.

## When something is off

| symptom | what to do |

| no `CCCC…` on a new board | check the adapter (3.3 V, TX and RX the right way round), the port and the 115200 8N1 setting; the Amiga must be on |
| `CCCC…` at every power-on | the flash has no bootloader: send `bootloader.bin` again and do step 2 |
| the terminal cannot open the port | another program holds it: close it |
| `Amiga bus test:` and a line named (`A11 floats`, `D3 stuck low or open`, `A5, A6 shorted`, `IPL1 …`) | that pin does not reach the Amiga reliably: switch off, reseat the board in the socket and look at the pin (A1-A23 are CPU pins 29-48 and 50-52, D0-D15 pins 5-1 and 64-54); `Self-test: the lines to the Amiga` then stops the boot at the menu |
| `ROM at F80000: … read differently twice` | the board misread the Amiga's ROM (the boot reads it again); when it ends in `no good copy … the bus misreads`, an address line does not reach the Amiga: switch off, reseat the board in the socket and look at its pins |
| `ASn: … no clean clock phase` in the report | the Amiga was not out of reset when the board calibrated: switch the Amiga off, wait, on |
| `The self-test failed: stopped at the menu` | the line before it says what failed; menu 5, 1 sums up the board, menu 5, 7 tests the lines to the Amiga again; menu 5, 3 makes the next boot a first boot (the full test) |
| the Kickstart gets a Guru in the first seconds | menu 4: check item 1 (where the Kickstart comes from) and item 4 (fast RAM) |
| another firmware is on the board and ESC does not bring this menu | install over JTAG ([getting-started-jtag.md](Bring-up-over-JTAG)), or, from a checkout, `restore_bootloader.py --yes-erase-boot-sector` (below) |

## From a checkout of the repository

The same steps are scripted for development boards (Python with the `.venv` of `make venv`; they find the adapter themselves, `--port` or
`BUFFEE_PORT` choose another, and they need the port to themselves):

| script | does |

| `tools/buffee/restore_bootloader.py` | waits for the ROM's `CCC`, sends `build/firmware/bootloader.bin`, then runs `update_boot.py` (menu 3, 6) to store it |
| `tools/buffee/restore_state.py` | menu 3, 1 with `build/firmware/buffee_boot.lzt`, menu 3, 3 (a copy of the Amiga's ROM in the flash), then MapROM = flash and the fast-RAM region (`--region`) saved in the EEPROM; `--check` writes nothing, `--verify` resets, logs 30 s and prints the payload's report |
| `tools/buffee/reset.sh` | resets the board through a J-Link's reset pin, without switching the Amiga off |

`make firmware` builds the two images ([building.md](Building-and-Testing)); [buffee/BOOT_SEQUENCE.md](Boot-Sequence) is the boot flow and the
flash layout, [tools.md](Tools) every tool.

