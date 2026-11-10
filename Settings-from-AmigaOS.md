# The `buffee` command: settings from AmigaOS

A small program in the Amiga's ROM should let the user change the board's settings from a shell, without rebuilding anything: the CPU clock, the pace governor, which tiers are
allowed, the cache sizes, the fast RAM, and loading a new ROM or a new PJIT. This page describes how it ought to work. What stands in the way is in [../PLAN.md](Plan).

## What it is

One ROM-resident program, `buffee`, that talks to the PJIT runtime through a trapped page. It lives in the lower half of the MapROM megabyte (`$F00000-$F7FFFF`), next to the `buffee.ram`
resident tag that adds the fast RAM (`buffee_install_tag` in [`platform/buffee/buffee.c`](https://github.com/nonarkitten/m68k/blob/main/platform/buffee/buffee.c)). Nothing else is made resident; other modules
(an SD driver, A314 drivers) would be separate and optional.

## What it costs the Amiga

* The code, strings, tables and the RomTag execute in place: no RAM.
* To be a shell command it adds one entry to dos.library's resident-segment list (`AddSegment`): a node of about 16 bytes and its name, allocated once after dos.library is up
  (`RTF_AFTERDOS`).
* Running it uses the calling shell's stack and what `ReadArgs` allocates, freed on exit.
* A boot demo that never starts dos.library sees nothing. A flag in the settings can drop even the `AddSegment`.

## How it talks to the board

A 4 KB control page in the MapROM half (for example `$F7F000`), backed by host DRAM and mapped read-only for the guest:

* **Reads** return status: version, current clock, tier mask, pace percent, cache geometry, region list, counters, the last command's result.
* **Writes** are permission faults: the fault handler decodes the store, and a write to the command register runs the command on the host while the guest is stopped at that
  instruction. The result appears in the status words, so the program writes, then reads back.

No bus cycles to the Amiga, no interrupt and no polling are involved: the guest is simply paused inside the handler while the host works, which is what makes the changes below safe.

## Commands

| command | takes effect | how |
|---|---|---|
| CPU clock (300 to 1000 MHz) | at once | the CPU PLL multiplier and the PMIC voltage, in the right order (lower the clock, then the voltage; raise the voltage, then the clock), with host interrupts masked; the pace governor's constant follows the real clock |
| pace governor (percent, 0 = off) | at once | switch the interpreter's prefetch hook between its plain and paced forms; enabling it also restricts the tiers |
| allowed tiers | at once | set the translation threshold and map, then request a flush; the router flushes at its next entry, so the guest never runs stale translations |
| cache amount | after a flush | quiesce at the next router entry, re-initialise tags and ring with the new geometry, resume |
| fast RAM blocks | up: at once; down: reboot | the host maps the new megabytes and the program announces them to exec (`AddMemList`); removing RAM exec may have handed out needs a cold restart |
| reload a ROM for MapROM | pseudo-cold reboot | the host checks size and checksum, copies the image into the MapROM megabyte and requests a clean guest reset |
| reload PJIT | pseudo-cold reboot | the host checks the CRC, stages the bundle in DRAM and returns to the bootloader with a "run the staged bundle" flag; storing it in flash is a separate, confirmed step |
| save settings | at once | the host writes the EEPROM |

Syntax, using `ReadArgs` (dos 2.0 and later): `buffee [STATUS] [CLOCK=<mhz>] [PACE=<percent>] [TIERS=<i|s|b>] [CACHE=<kb>] [FASTRAM=<mb>] [ROM=<file>] [PJIT=<file>] [SAVE/S]`.

## Packaging

A flash slot "EXT" holds the extension-ROM image: a list of position-fixed modules linked for `$F01000` and up (`m68k-elf-gcc -m68000 -Os -nostdlib` with a linker script that
puts the RomTags first), packed with a header and a CRC. The bootloader copies it into the lower half of the MapROM megabyte next to the Kickstart image. Module 0 is the memory tag;
module 1 is `buffee` (`RTF_AFTERDOS`, whose init does `AddSegment`). The control page and the guest's view of it are the only new platform pieces; the program itself is ordinary 68000 C.


---
*This page is generated from [`docs/buffee/BUFFEE_CLI.md`](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/BUFFEE_CLI.md); edit it there.*
