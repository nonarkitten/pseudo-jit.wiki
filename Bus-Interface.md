The Buffee board sits in the Amiga's 68000 socket and has to behave, from the chipset's point of view, like a 68000. It does that with three small pieces of hardware working
together: the ARM's memory controller (the GPMC), a programmable logic chip (a GreenPAK), and one of the ARM's two real-time co-processors (a PRU). This page explains who does
what, what a bus cycle looks like, and what it costs.

## Who does what

* **The GPMC** turns an ordinary load or store by the ARM into a bus cycle. The Amiga's 24-bit address space is a 16 MB window at physical address `0x02000000`, set up as a 16-bit
  asynchronous device that is slowed down by a WAIT input: the ARM's access stalls until WAIT is released. The window is device memory: a word or long at an address that is not
  a multiple of its size faults, and the abort handler redoes a 68000 long at a 2-aligned address as two halfwords. A long at a 4-aligned address reaches the GPMC as one 32-bit
  access, which it performs as two 16-bit bus cycles; the bootloader uses 16-bit accesses only.
* **The GreenPAK** is the glue. It makes ASn, UDSn, LDSn and R/Wn from the GPMC's strobes, drives them in step with the bus clock, holds WAIT low from the moment ASn falls until
  the cycle may end, and releases it when it has seen DTACK (or the PRU's stand-in for it) at the right time. Its register image is written into its RAM at every boot, so the
  design that runs is always the one in the bootloader (`bootloader/greenpak/`).
* **The PRU** echoes the bus clock (CLK7) to the GreenPAK as fast and as steadily as it can, so that everything on the bus follows that echo; it generates the E clock, and for the
  6800-style cycles that the CIA chips use (VPA low) it produces VMA and the stand-in for DTACK. It also measures the bus clock. Its loop has 14 PRU cycles per half clock, so it
  cannot be given any other job.
* **The ARM** watches the interrupt priority lines (IPL2..0), RESET and HALT through GPIO interrupts, drives the function-code pins FC1 and FC2 from GPIOs, and drives RESET and
  HALT when the board resets the machine.

## A bus cycle

The timing is that of a 68000, measured against the clock pin: ASn falls just after the rising edge of the clock (state S2), DTACK is ignored until S4, and the data are taken at the
end of S6. The GreenPAK has a parity gate that decides on which of the two clock phases ASn may fall; which truth table is right is random from boot to boot, so the bootloader
chooses it by timing a few reads (`ASNCalibrate`). Both tables are correct, but one costs 8 CLK7 periods per cycle instead of 6.

## What it costs

A read or write of the Amiga's bus takes **6 CLK7 periods** (862 ns, about 2.3 MB/s); a 68000 takes 4 when the chipset is idle. The 6 come from the GPMC's WAIT handling and the
time the GreenPAK needs to release it, not from Agnus; [GPMC.md](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/GPMC.md) has the GPMC's state machine and where each part of the 6 goes. Code and data in the board's own DRAM do not pay this: they run at full speed, and a 1 GHz Cortex-A8 outruns a 68000
many times over.

That is why the runtime keeps the two worlds apart ([../design/OVERVIEW.md](How-PJIT-Works)):

* **Code in the Amiga's chip RAM or on the bus is interpreted, never translated**, so a DMA master that changes it cannot leave stale translations behind. Settings can describe
  RAM on the bus (a Kipper2k, say) so that it is treated the same way (flags `B` bus RAM, `I` interpret only, `F` unpaced).
* **Interpreted code from the bus is paced** to the speed of a 68000 (the pace governor, 100% by default), because software written for the Amiga assumes it cannot outrun the
  chipset: demos and tight polling loops go wrong otherwise. Each instruction takes at least its 68000 time and never less; one that takes longer (a bus access is 6 clocks, a
  68000's 4) is not paid back by running the next ones faster, so code in chip RAM only waits where a 68000 spends time inside the chip: shifts, MULU / DIVU, long register
  arithmetic, taken short branches.
* **Fast RAM can be the board's DRAM** (a region in the settings, e.g. 8 MB at `$200000`; none by default, so an Amiga with its own RAM expansion keeps it), which Kickstart
  finds and adds through a resident tag the board installs. Code in it is translated.
* **The ROM is copied into DRAM** (MapROM) and translated.

## Other signals

* **Interrupts.** IPL2..0 are read as a level; a change raises an interrupt on the ARM, which latches the level for the runtime ([../design/TIERING.md](Tiered-Execution)).
* **RESET and HALT** are open-drain and shared with the Amiga: the board only pulls them low or lets them go, and its own reset pulses are masked from its interrupt handler. After
  it lets them go it waits until both read high, with no time limit, as a 68000 would (a MiniMig holds them until it has loaded Kickstart into its RAM), and then 50 ms more,
  before it touches the bus. When the Amiga resets, the payload returns to the bootloader, which waits the same way, recalibrates the bus and starts it again.
  The guest's `RESET` instruction pulls RESET (not HALT) low for 124 clocks, as a 68000 does, so the CIAs, a Gayle and the expansion boards are reset; the payload then
  returns the same way and the machine starts again from the reset vectors. That is where the Amiga's own uses of `RESET` go next anyway: exec's `ColdReboot` jumps to
  the ROM's entry right after it, and Kickstart 1.3's dead-end path to the vector at `$4`, which the overlay has put back over the ROM.
* **Function codes.** FC2 follows the guest's supervisor bit and FC1 marks interrupt acknowledge cycles; FC0 is tied high on the board.
* **Bus errors and arbitration.** BERRn is not driven on the bus, and the board never releases the bus to another master ([BUS_ARBITRATION.md](Bus-Arbitration) describes how that ought to work).

## Boards without the byte swapper

The Beta boards meet the Amiga's data lines straight: GPMC D7:D0 is Amiga D7:D0. The byte-swapper board crosses the two bytes, and the GreenPAK design, the bootloader and
PJIT were written for that. Without it a 16-bit read sees the 68000's word in little-endian order and a byte travels on the other lane. The firmware handles both:

* **The bootloader** knows the board kind before the bus runs, whatever the host. A swapper board (v0.8 or later) powers its GreenPAK from ball M1; a Beta board (v0.6)
  has nothing there. So at the first boot the bootloader dips M1 for 1 ms and reads the GreenPAK's registers back (the GreenPAK supply test): on a swapper board every
  register that our design sets differently from the GreenPAK's NVM is back at the NVM's value; on a Beta board none is. The answer goes into a record of its own in the
  EEPROM (address `$0100`, outside the settings, so that defaults or a new settings layout never touch it), and later boots read it. A straight board's GreenPAK gets its
  second image (`asn_image_noswap`), in which the byte enables raise the other strobes. Once the host lets RESET go, the second word of the Kickstart ROM (`JMP`, `$4EF9`,
  at `$F80002` or `$FC0002`) shows the lanes too (byte-reversed through the swapper): it decides only when there is no answer yet, and it questions the record only when
  the bus clock says the host is an Amiga and the word reads the other way round; then the supply test runs again and its answer is stored, and that boot follows the
  ROM. Diagnostics, 6 runs the test again by hand. The bootloader's own accesses (the CIA overlay, the ROM copy, peek and poke) go through `bootloader/hal/amiga.c`,
  which writes a byte at `address ^ 1` on a straight board. It tells PJIT through `BOOT_NOSWAP` in the boot information.
* **PJIT** puts the sections of the Amiga's address space into an MMU domain with no access, so every load or store there faults. The abort handler decodes the instruction
  (`buffee_bus_emulate` in `platform/buffee/buffee.c`: single loads and stores of every size, the signed and doubleword forms, `LDM`/`STM`), performs it through the window's own
  address, with every long as two 16-bit accesses, and returns after it. A load gives what the faulting code would have read from memory in the Amiga's byte order, for the
  guest's big-endian code and for the platform's little-endian C (in any mode) alike. The guest's single loads and stores (immediate offset, or register offset
  without write-back, any condition) take a fast path in assembly at the abort vector (`platform/buffee/boot.S`); the rest, about 0.2% in a Kickstart boot (mostly
  longs at 2-aligned addresses, which fault on alignment first), goes through C. Because the parity gate lets a bus access last only 6 or 8 CLK7, a trap either
  hides in the GPMC's tail or costs two clocks: the C path always costs them (a trapped read 1,132 ns instead of 853), the fast path only when two trapped
  accesses follow each other with interpreter work between them, as in code that runs from chip RAM. Stores cost nothing extra: they are posted.
* **RAM that only the CPU reaches** (a region with flag `B`, such as a Kipper's fast RAM) is not trapped: the CPU's own view of it is consistent (a word
  stored byte-reversed reads back the same way, a byte on the other lane is read back from it), so it runs as fast as on a board with the swapper. Chip RAM must
  never be such a region (Agnus reads it), and the rule holds only while no DMA master on the bus writes into that RAM, which nothing allows yet
  ([BUS_ARBITRATION.md](Bus-Arbitration)). Host DRAM (fast RAM from the board, the MapROM image, translated code) is not affected either.

## Where the code is

`bootloader/hal/gpmc.c` (the GPMC set-up, [GPMC.md](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/GPMC.md), and the calibration), `bootloader/hal/amiga.c` (the bootloader's own accesses to the bus), `bootloader/pru/main_gp4.c` (the PRU loop), `tools/buffee/gen_asn_image.py` (the GreenPAK image and what each part of
it does), `platform/buffee/buffee.c` (the platform layer of the payload), `tests/buffee/` (the board tests), and `tools/buffee/shotgun.py` and `tailsweep.py` for experiments with
the GreenPAK netlist and the GPMC timing.

