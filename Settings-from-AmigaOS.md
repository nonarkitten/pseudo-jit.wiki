# The `buffee` command: the board from AmigaOS

`buffee` is a Shell command that shows the board's state and changes it from the Amiga: the settings the bootloader uses, the ARM's clock, the pace governor and the caches
while PJIT runs, and the PJIT bundle and Kickstart image in the board's flash. On Kickstart 3.0 and later it is **resident**: PJIT carries it, and any Shell runs it without a
disk. It also comes on a bootable floppy, `buffee.adf` (`make adf`), with the PJIT bundle of the same firmware, which is the way on Kickstart 1.2 to 2.x. Either way the
command does its work and exits.

## Using it

The floppy boots into a Shell and runs `buffee`, which prints what runs (bus, fast RAM, MapROM, ARM clock, pace, caches), the flash slots, the settings the next boot
uses (written as the `KEY=value` words the command takes) and whether the command is resident. The arguments follow a template, as a Commodore command's do:
`buffee ?` shows it, `buffee HELP` explains each option, and a keyword's value follows it after `=` or a blank (`PACE=50` or `PACE 50`). Then, for example:

```
buffee PJIT=pjit.lzt              update PJIT from the floppy (the board reboots into it)
buffee PJIT=pjit.lzt VERIFY       compare it with the flash; change nothing
buffee ROM=DF1:kick31.rom         store a Kickstart image for MapROM
buffee COPYROM                    store a copy of the Amiga's own Kickstart
buffee MAPROM=FLASH               boot that image from now on
buffee FASTRAM=200000/8           8 MB of the board's RAM at $200000
buffee PACE=0                     interpreted code at full speed, now
buffee CLOCK=600 SAVE             the ARM at 600 MHz, now and at every boot
buffee L2=OFF                     the ARM's level-2 cache off, now
buffee HELP                       everything it takes
```

Several can go on one line. A change of what the board boots with (the images, MapROM, the fast RAM, the bus clock, the self-test, the boot report, the core voltage) takes
effect at the next boot, and the board reboots after it unless `NOREBOOT` is given. A change of what runs now (pace, clock, caches) takes effect at once and lasts until
the board is reset; `SAVE` keeps pace and clock for the next boot as well. The return code is 0 when all went through, 5 when a `VERIFY` found a different image, 10 when
something was refused, 20 when there is no board.

## What it checks before anything is written

* An image is sent to the board in 16 KB pieces with its CRC-32; the board writes nothing unless the whole image arrived with that CRC.
* A PJIT bundle has to start like one, and goes into the flash's **update slot** only. The backup slot, which the UART and JTAG installers write, is never touched from
  the Amiga, and the bootloader falls back to it if the update does not start ([BOOT_SEQUENCE.md](Boot-Sequence)).
* A Kickstart image has to be 256 KB, 512 KB or 1 MB, start like a Kickstart and carry a correct Kickstart checksum; the board says which version it is.
* A copy of the Amiga's own ROM is read twice through the bus and stored only if both reads agree.
* Settings are parsed by the same code as the bootloader's settings page, so a value means the same in both places; they are saved in the EEPROM and read back.
* The clock can be set from 10 MHz up to the clock the board started at, whose core voltage the bootloader set; a higher one is saved for the next boot instead.

## How it talks to the board

PJIT keeps a **control page** at guest `$F7F000`, in the half of the MapROM megabyte that is always in the board's DRAM ([`platform/buffee/control.h`](https://github.com/nonarkitten/m68k/blob/main/platform/buffee/control.h)).
The page starts with `BUFC` and a version; the command reads them first, so on anything that is not a Buffee running a PJIT with the page (a real 68000, an older PJIT) it
writes nothing and says so. The page is read-only: the command writes the address of a 64-byte request block (in its own memory) to the page's first long, the write
faults, and PJIT's fault handler serves the request with the guest stopped at that instruction, then writes the result and the board's messages into the block. When the
instruction finishes, the answer is there. No bus cycle, interrupt or polling is involved, and nothing else on the Amiga runs meanwhile, so a flash write of a few seconds
is safe.

The work is done by the payload itself ([`platform/buffee/control.c`](https://github.com/nonarkitten/m68k/blob/main/platform/buffee/control.c)): the bootloader's own flash, EEPROM and settings code is built into
it, so an image or a setting is checked and laid out exactly as the bootloader's menus do it, and the board does not have to go back to the bootloader to write. An image
waits in a megabyte of DRAM kept for it at the top of the guest's pool ([BUFFEE_MAP.md](Memory-Map-and-Bundles)).

## Resident from the board

PJIT puts a RomTag at `$F01000`, next to the one that adds the fast RAM, in the half of the MapROM megabyte that is always the board's DRAM
([`amiga/buffee/resident.S`](https://github.com/nonarkitten/m68k/blob/main/amiga/buffee/resident.S)). Kickstart's resident scan finds it, and once dos.library is up (`RTF_AFTERDOS`) its init copies the program
into RAM as a segment and adds it to the Shell's resident list (`AddSegment`): about 8 KB of RAM, and a `buffee` that runs from any Shell. The entry starts with a use
count of 1, as the `Resident` command makes its own (which lists it as `0`): Kickstart 3.1's Shell passes over an entry whose count is 0.

**Kickstart 3.0 and later only.** `RTF_AFTERDOS` is exec 39's: Kickstart 2.0x lists the tag but never runs it, and every tag it does run comes before dos.library
exists. A task started from a cold-start tag can wait for dos and add the command, but on 2.05 the Shell does not find such an entry afterwards (HISTORY,
2026-11-23), so the command does not try. On 2.x, 1.3 and 1.2 the command runs from the floppy (or from wherever it is copied to), and its status says `Resident  no (Kickstart 3.0 and later)`.
A real 68000 or an older PJIT has no tag there. The status's `Resident` line says whether the Shell finds the command and, if not, what the tag's init reported to
the board, or whether exec found the tag (`ExecBase->ResModules`) without running it. The tag and the program are checked in as `platform/buffee/buffee_cmd.h`, so the firmware builds
without the 68000 compiler; `make amiga-embed` writes it again and `make amiga-test` fails while it is out of date.

## The program

[`amiga/buffee/buffee.c`](https://github.com/nonarkitten/m68k/blob/main/amiga/buffee/buffee.c) is plain C for the 68000, built with `m68k-elf-gcc` and no Amiga SDK: a start-up stub and the few exec.library and
dos.library calls it makes are in [`amiga/lib/`](https://github.com/nonarkitten/m68k/tree/main/amiga/lib), and [`tools/amiga/elf2hunk.py`](https://github.com/nonarkitten/m68k/blob/main/tools/amiga/elf2hunk.py) turns the linked program into an AmigaDOS
executable. It is PC-relative throughout, so the executable has no relocations. [`tools/amiga/adf.py`](https://github.com/nonarkitten/m68k/blob/main/tools/amiga/adf.py) writes the floppy.

The arguments are read with dos's `ReadArgs` on Kickstart 2.0 and later; 1.2 and 1.3 have no `ReadArgs` (their commands parse with BCPL's), so there the program reads
the same template itself, with the same forms and the same error texts. The resident copy is shared by every run, so the program keeps no state from one run to the
next: its only writable data is the bss, which the start-up stub zeroes at each start (the linker script refuses initialised data), and a second Shell's `buffee`
waits until the first has finished.

`make amiga-test` runs the command, and the resident tag's init followed by the command it added, on the golden 68000 core (`golden/mcl68k.c`) with a small simulation of exec and dos, and serves its requests with the payload's
`control.c` and the bootloader's store and settings code against a simulated flash and EEPROM ([`tests/amiga/`](https://github.com/nonarkitten/m68k/tree/main/tests/amiga)).