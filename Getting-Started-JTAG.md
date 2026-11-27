# Bring-up over JTAG

This installs or updates the firmware of a Buffee board through its JTAG pads alone, with a J-Link (or another adapter OpenOCD supports) and one
command. It works on a board that has never been programmed, on one whose flash is damaged, and on one that runs an older firmware. The serial
cable is not needed for anything here; [getting-started.md](getting-started.md) is the same job over the serial port, with the menus.

## What you need

* the Buffee board in the Amiga's CPU socket; the Amiga powers it, so the Amiga is switched on throughout;
* a **J-Link** and a **Tag-Connect TC2050** cable on the board's JTAG pads (with the adapter that fits the J-Link's 20-pin socket; the pads carry
  the standard ARM 10-pin layout, drawn in the [bootloader's README](https://github.com/nonarkitten/m68k/blob/main/bootloader/README.md));
* **Python 3** and **OpenOCD 0.12** or later:

| system | how |
|---|---|
| macOS | `brew install python openocd` |
| Debian, Ubuntu, Raspberry Pi OS | `sudo apt install python3 openocd` |
| Windows | Python from python.org; OpenOCD from the xPack builds (put its `bin` folder on the PATH). OpenOCD reaches the J-Link through libusb: give the J-Link the WinUSB driver once, with Zadig or SEGGER's J-Link Configurator. |

* the **firmware**: `buffee-firmware.zip` from a release (or `make firmware-zip` in the repository). It holds `buffee_jtag.py`, `bootloader.bin` and
  `buffee_boot.lzt` (keep the three in one folder), the `buffee` floppy `buffee.adf`, this page and the serial one.

## Install

Switch the Amiga on, then, in the folder with the three files:

```sh
python3 buffee_jtag.py install
```

The script resets the board through the JTAG pads, stops it before it reads its flash, loads `bootloader.bin` into the board's own RAM and starts
it there. That bootloader brings the board up and prints its report (the script shows it), including a test of all of the board's memory the
first time (about 30 seconds: a first boot runs the processor at 300 MHz). It then writes, checking each one on the way in and reading it back:

1. the Kickstart bundle (`buffee_boot.lzt`) into the flash, as the backup copy;
2. the bootloader into the start of the flash, unless the same one is there already.

At the end it resets the board, which now boots from its flash, and prints that boot too, up to `Starting PJIT` (after an install on a new
board that boot tests the memory again, about 15 seconds). The whole run takes about three minutes: the
Cortex-A8's debug port answers only at a slow JTAG clock (100 kHz, about 3 KB/s), and the images are about 290 KB. If anything fails
it says so, and running the command again is always safe: the board is started from the J-Link each time, whatever its flash holds.

## Settings

The board's settings are changed with `--set` (during an install) or `settings`, using the item numbers of the settings page:

```sh
python3 buffee_jtag.py settings '4=200000/8'          # 8 MB of the board's memory as fast RAM at $200000
python3 buffee_jtag.py settings '1=flash' --copy-rom   # keep a copy of the Amiga's Kickstart in the flash and boot it
python3 buffee_jtag.py settings '11='                  # back to the defaults
```

| item | setting | values |
|---|---|---|
| 1 | where the Kickstart comes from | `off` (the Amiga's own ROM on its bus, the default), `copy` (copied from the Amiga's ROM at each boot), `flash` (the copy stored with `--copy-rom`) |
| 4 | fast RAM | `0` none (the default, for an Amiga with its own RAM expansion); `200000/8` 8 MB from the board; `200000/8BIF` a RAM board on the Amiga's bus |
| 5 | pace (percent of a 68000's speed for code in chip RAM) | `100` (the default), `0` off |
| 9 | boot report | `quiet`, `verbose` |
| 10 | self-test | `short` or `full` (all of the memory at every boot), and `bus` (the default) or `nobus`: the test of the lines to the Amiga |
| 11 | restore the defaults | (no value) |

Several go in one string with `;` between them: `'1=flash;4=200000/8'`.

## Other commands

| command | what it does |
|---|---|
| `status` | prints what the flash holds (the two Kickstart bundles, the ROM copy) and the settings |
| `log` | prints the bootloader's report of the current boot, without resetting the board (the Kickstart's own messages go to the serial port only) |
| `erase-update` | removes an update installed from the Amiga, so that the backup copy boots |
| `wipe` | erases all of the flash (the bootloader, both bundles, the ROM copy) and the settings, and checks that both read back blank: the board is then like one never programmed, and does nothing at power-on until `install` (or the serial port) brings it back. It asks you to type `wipe` first (`--yes` skips that) |

`--help` lists the options: another adapter (`--interface interface/ftdi/….cfg`), the JTAG clock (`--speed`, in kHz), other image files, `--verbose`
to see OpenOCD's own output.

## The two copies of the Kickstart bundle

The flash keeps two bundles: the **backup**, which this script (and the serial menu) writes, and the **update**, which is written from the Amiga.
Each has a sequence number and a checksum; the board boots the newer good one. A bundle that fails its checksum or does not unpack is marked bad
and the other one boots. `erase-update` goes back to the backup by hand.

## When something is off

| symptom | what to do |
|---|---|
| `OpenOCD did not start` | the J-Link is not plugged in, the Amiga is off, or the cable sits badly on the pads; `--verbose` shows OpenOCD's complaint |
| the board's report stops or the bootloader does not get ready | read the last lines of the report; a memory or flash failure is named there |
| `the data arrived with a bad CRC` or `Invalid ACK` | the JTAG clock is too fast for the link: the default is 100 kHz; try `--speed 50` |
| `Amiga bus test:` and a line named (`A11 floats`, `D3 stuck low or open`, `A5, A6 shorted`, `IPL1 …`) | that pin does not reach the Amiga reliably: switch off, reseat the board in the socket and look at the pin (A1-A23 are CPU pins 29-48 and 50-52, D0-D15 pins 5-1 and 64-54); `Self-test: the lines to the Amiga` then stops the boot at the menu |
| `ROM at F80000: … read differently twice` in the boot | the board misread the Amiga's ROM and reads it again; when it ends in `no good copy … the bus misreads`, an address line does not reach the Amiga: switch off, reseat the board in the socket and look at its pins |
| the screen stays black after the install | `python3 buffee_jtag.py log` shows how far the bootloader got; if it ends with `Starting PJIT`, the bootloader did its part and handed over |
