# The Amiga bus interface

The Buffee board sits in the Amiga's 68000 socket and has to behave, from the chipset's point of view, like a 68000. It does that with three small pieces of hardware working
together: the ARM's memory controller (the GPMC), a programmable logic chip (a GreenPAK), and one of the ARM's two real-time co-processors (a PRU). This page explains who does
what, what a bus cycle looks like, and what it costs.

## Who does what

* **The GPMC** turns an ordinary load or store by the ARM into a bus cycle. The Amiga's 24-bit address space is a 16 MB window at physical address `0x02000000`, set up as a 16-bit
  asynchronous device that is slowed down by a WAIT input: the ARM's access stalls until WAIT is released. Because the window is device memory, only 16-bit accesses are allowed
  (a 32-bit access can hang the controller), and the bootloader and the runtime split longer accesses into halfwords.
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
time the GreenPAK needs to release it, not from Agnus. Code and data in the board's own DRAM do not pay this: they run at full speed, and a 1 GHz Cortex-A8 outruns a 68000
many times over.

That is why the runtime keeps the two worlds apart ([../design/OVERVIEW.md](How-PJIT-Works)):

* **Code in the Amiga's chip RAM or on the bus is interpreted, never translated**, so a DMA master that changes it cannot leave stale translations behind. Settings can describe
  RAM on the bus (a Kipper2k, say) so that it is treated the same way (flags `B` bus RAM, `I` interpret only, `F` unpaced).
* **Interpreted code from the bus is paced** to the speed of a 68000 (the pace governor, 100% by default), because software written for the Amiga assumes it cannot outrun the
  chipset: demos and tight polling loops go wrong otherwise.
* **Fast RAM is the board's DRAM**: 8 MB at `$200000` by default, which Kickstart finds and adds through a resident tag the board installs. Code in it is translated.
* **The ROM is copied into DRAM** (MapROM) and translated.

## Other signals

* **Interrupts.** IPL2..0 are read as a level; a change raises an interrupt on the ARM, which latches the level for the runtime ([../design/TIERING.md](Tiered-Execution)).
* **RESET and HALT** are open-drain and shared with the Amiga; the board's own reset pulses are masked from its interrupt handler. When the Amiga resets, the payload returns to the
  bootloader, which recalibrates the bus and starts it again.
* **Function codes.** FC2 follows the guest's supervisor bit and FC1 marks interrupt acknowledge cycles; FC0 is tied high on the board.
* **Bus errors and arbitration.** BERRn is not driven on the bus, and the board never releases the bus to another master ([BUS_ARBITRATION.md](Bus-Arbitration) describes how that ought to work).

## Where the code is

`bootloader/hal/gpmc.c` (the GPMC set-up and the calibration), `bootloader/pru/main_gp4.c` (the PRU loop), `tools/buffee/gen_asn_image.py` (the GreenPAK image and what each part of
it does), `platform/buffee/buffee.c` (the platform layer of the payload), `tests/buffee/` (the board tests), and `tools/buffee/shotgun.py` and `tailsweep.py` for experiments with
the GreenPAK netlist and the GPMC timing.


---
*This page is generated from [`docs/buffee/BUS_INTERFACE.md`](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/BUS_INTERFACE.md); edit it there.*
