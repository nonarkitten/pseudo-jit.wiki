# Plan: what is still to be done

This page lists the work that remains, with the problems that stand in the way of each item. It is the only place where unfinished work is described: the other pages say
how things are, or how an unbuilt feature ought to work. When an item is finished, what was learned goes into [HISTORY.md](History) and the item is deleted here.

The scope is the 68000. The 68010 and later (long branch displacements, scaled indexing, bit fields, `RTD`, the FPU) are not planned.

## Publishing the project

* **Choose the history.** Two ready-made candidates, one that keeps the commits and one that starts from a single commit, are in `local/history-candidates/` (its README
  says how to check and use them). GitHub keeps force-pushed-away commits reachable by their ids for a while, so the clean way to publish is a new repository.
* **Commit.** The working tree has not been committed since the repository was reorganised; the new top commit of either candidate holds it.
* **Audit before every release.** `tools/audit` compares the tree and the history with the upstream sources the code might have come from
  ([third-party.md](Third-Party-Material)), and `tools/audit/refs.py` checks that what the documents and comments point at exists.

## The Amiga bus

**Speed.** Every access to the bus takes 6 CLK7 periods (862 ns, 2.3 MB/s); a 68000 needs 4. The limit is how the GPMC handles WAIT and how long the GreenPAK takes to release
it, not Agnus. A sweep of the GPMC's tail timing, a write-stream test and a latch variant found no configuration that reaches 4 clocks safely. The options are:

* keep 6 clocks (robust, nothing to do);
* rework the GreenPAK netlist for the write release (a half-clock release, a one-LUT WAIT0, faster clearing of the release flops); it has to take out at least 0.4 clock;
* narrow the window in which ASn may fall, instead of using the latch;
* read in bursts (`LDM`, `LDRD`) so that the ARM does not pay its turnaround per access.

What does work today is keeping code and data in host DRAM, where they run at full speed ([buffee/BUS_INTERFACE.md](Bus-Interface)).

**Bus arbitration** ([buffee/BUS_ARBITRATION.md](Bus-Arbitration)). Nothing arbitrates yet. The hurdles:

* no stock Amiga needs it (the IDE of the A600/A1200 is polled, Agnus does not use BR/BG on an A500); Zorro II DMA cards (A2091, A590, GVP SCSI) do, and so would an IDE
  half on a RAM board or an A314. A test needs a bus master: a second board, or a pin set driven from a PRU or the ARM that behaves like an XT-style DMA controller;
* BRn and BGACKn are inputs and BGn an output on pins that belong to PRU0, which has no spare time in its loop, so the ARM has to watch BRn with a GPIO interrupt and answer in
  about a microsecond; a master that waits on BGn while the ARM sits in a section with interrupts masked is the remaining risk (the interpreter polls every instruction, translated
  code does not);
* the Buffee outputs (ASn, UDS, LDS, R/W, FC, address and data through the level shifters) must go high-Z for the whole time the master owns the bus, and no new cycle may
  start; that needs a GreenPAK input and the shifter enables to follow it, and how those enables are wired on the board is not yet known;
* an ARM access in flight when the grant happens has to complete (stores are posted and cannot be recalled), and the GPMC's timeout (set to 511) must be longer than the
  longest DMA burst that can overlap a stalled access;
* after the bus is released the first ASn must land on the right clock phase again (the parity gate); to be measured.

**Function codes and bus errors.** FC0 is tied high on the board and FC1 and FC2 are driven from GPIOs, but no board has the wires to test them against a real bus; BERR needs a
bodge wire. Both are unverified on hardware.

**NTSC machines.** Only PAL Amigas have been tried.

## Speed of the Amiga's own software

* **Exec's resident scan** (`CMP.W (A4)+,D2 ; DBEQ` at `$F80E5A`, 524,288 iterations) runs interpreted although it is translated ROM code. The cause is not found (it is not DBcc).
* **Micro-stutter in demos** is unexplained; the pace governor and the interrupt path are not the cause.
* **Unpaced translated code that polls a custom register** back to back lengthens blitter runs by 35-55%, because the poll cycles compete with the blitter for the bus.

## The `buffee` command

A ROM-resident program through which AmigaOS changes settings ([buffee/BUFFEE_CLI.md](Settings-from-AmigaOS)). Suggested order: the control page and `STATUS` (read-only, proves the
packaging); pace and tiers; clock (the pace governor's constant has to follow the real clock); cache sizes (needs the flush-and-rebuild path to be solid, tested with
`TIER_T=1`); ROM and PJIT reload with a pseudo-cold reboot, and saving settings; fast RAM up and down. Open points:

* a 1 MB-ROM hack in someone's machine may own the lower MapROM half, where the extension image would live;
* `AddSegment` exists from dos 2.0; on Kickstart 1.3 the command would have to be loaded from disk;
* changing the clock while a DMA master is active on the bus has not been tried.

## The translator

* **Shorter sequences.** The generator's audit (`tools/gen/check/audit.py`) finds the following still to be shortened, in order of weight:
  1. shifts and rotates (clear V without `mrs`/`bfi`, the ASL overflow test, ROL's carry), the bit operations (only Z changes) and the flag build of DIV;
  2. the status-register image, which is pasted into ten opcodes (MOVE from/to SR, ORI/ANDI/EORI to SR and CCR, MOVE USP, RESET, RTE, RTR, STOP); each should call one routine;
  3. immediates that are sign-extended at run time (ADDQ/SUBQ, ADDI and friends) although the fill's prefix could produce them already extended;
  4. shifts of memory by one, which take the register-count path;
  5. `CLR Dn` loading the register it overwrites; `MULS`/`MULU` extending operands that were just loaded sign-extended.
* **The shape of a table entry.** A dispatch-table entry could be the slot template itself: operand loads, then a `bl` to one shared routine per operation and size, then the store. ADDX
  would be one routine for its 384 opcodes, and the interpreter and the slot cache would run the same words. It changes the table layout, the fill, the offset and shared-routine tables
  and the interpreter's extension-word handlers, not the content of the sequences.
* **Build variants.** The slot cache alone (`TIER=0`) cannot be combined with the default pinned D0 (`PIN_D0=1` needs the latch interrupt model); with `PIN_D0=0` it fails to link
  `smoke_blkfast_empty`, and the unpinned design has one mismatch in the allocator fuzz test (`tools/gen/check/alloc_test.py`). Either fix these variants or drop them.

## The bootloader

* It leans on `-fpermissive` for functions that are used before they are declared; they need prototypes and the flag should go.
* `bootloader/src/writeimage.c` does not check the CRC of the image it writes to the flash.
* Interrupts for BRn and BGACKn are not enabled (see bus arbitration).

## Tests and the board

* **Two flagged boots in a 1,400-boot soak** (the Kipper2k did not answer autoconfig after a J-Link reset: [HISTORY.md](History), 2026-11-09). To find out whether the reset sequence
  or the Kipper is at fault, soak with a full power cycle of the Amiga between boots, or reset the Amiga's own RESET line as well, and compare. An Arduino that drives the reset line (as the CIA's reset does) would make that soak automatic and would replace the J-Link reset.
* The PMU cache-miss counters read a constant in the Buffee builds of the benchmarks (`bbb_pmu_event`); the event numbers or the counter set-up differ from the BeagleBone's.
* `platform/beaglebone` and `tools/bbb` are no longer needed: the benchmarks run on Buffee (`make ONBUFFEE=1`). Remove them, or keep them for people who have only a BeagleBone.

* `tests/buffee/buffee_fried.c` is a copy of `golden/mcl68k_testsuite.c` with the board's memory map and start-up (about 40 lines differ), so the two can drift apart. One source with the
  board's parts selected by a macro would end that; the board build cannot be run here, so the change has to be proved by comparing the object code of the two builds before and after.


---
*This page is generated from [`docs/PLAN.md`](https://github.com/nonarkitten/m68k/blob/main/docs/PLAN.md); edit it there.*
