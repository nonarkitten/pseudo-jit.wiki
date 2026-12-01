On a real Amiga some expansion cards can take over the 68000's bus to move data themselves ("DMA masters": hard-disk controllers on Zorro II cards, for example). A 68000 gives the
bus away on request and takes it back afterwards. The Buffee board ought to do the same, so that such cards work with it. This page says what the behaviour has to be; how it is
built is left open. The problems that stand in the way are listed in [../PLAN.md](Plan).

## What a 68000 does

Three signals carry the handshake:

1. A device asserts **BRn** (bus request). The CPU finishes the bus cycle in progress and then asserts **BGn** (bus grant). It never starts another cycle while BGn is asserted.
2. The device waits until ASn, DTACKn and BGACKn are all negated, then asserts **BGACKn** (bus grant acknowledge) and drives the bus. The CPU negates BGn when it sees BGACKn.
3. While the device owns the bus the CPU's address, data and control outputs (ASn, UDSn, LDSn, R/Wn, the function codes) are high impedance. The E clock keeps running; a
   6800-style cycle of the master is the master's business.
4. When the device negates BGACKn, and BRn is not asserted, the CPU drives the bus again and may start a cycle one clock later.

A real 68000 keeps executing from its prefetch queue until it needs the bus, then waits. An emulation can simply stop while the bus is owned; the only observable difference is
guest code running from the board's own DRAM during the transfer, which a real CPU cannot do.

## What Buffee has to do

* **Notice a request and answer it at a cycle boundary.** BGn may be asserted only when no bus cycle of Buffee's is in progress. The delay between BRn and BGn does not need to be
  short; masters tolerate a microsecond or two.
* **Let go of the bus completely.** While BGACKn is asserted none of Buffee's bus outputs may drive anything, including the address and data lines behind the level shifters, and no
  new cycle may start. An access that the ARM has already issued is held back (it waits, as a normal access waits for DTACK) and completes after the bus comes back.
* **Stop the emulated CPU from using the bus.** Guest accesses to the Amiga's bus wait until the master is done. Nothing may time out while they wait, so the memory controller's timeout
  has to be longer than the longest transfer a master can make.
* **Come back cleanly.** After BGACKn goes away the next cycle must begin on the same clock phase as any other, and Buffee's outputs must be driven again before it starts.
* **Keep the clocks running.** The E clock and the 6800-cycle handling (VMA, VPA) continue while the master owns the bus.
* **Let go while halted, too.** A 68000 that another device holds in HALT (or in RESET, which comes with HALT) floats the same lines; the gate that serves BGACKn serves HALT.

## How the pieces could be arranged

Detecting BRn and BGACKn and driving BGn is a small job, and two places could do it: the ARM, with a GPIO interrupt, or logic in the GreenPAK and a PRU. Gating the outputs belongs in
hardware (the GreenPAK and the level-shifter enables), because an ARM store that is already in flight cannot be recalled in software. Where the level shifters are bus switches
that are always on, as on the current boards, the ARM's pads can be the gate: a switch whose ARM side is an input drives nothing, so the GPMC's pads muxed to GPIO inputs float
the address and data lines, once the last access has completed and before BGn is asserted. The two jobs, the protocol and the gate, can be
solved independently. The bus interface they would plug into is described in [BUS_INTERFACE.md](Bus-Interface).

## Testing it

No stock Amiga exercises bus arbitration (the IDE of the A600 and A1200 is polled, and Agnus's DMA on the A500 does not use BR and BG), so a test needs a bus master. The model for it
is an XT-style DMA controller: a second board, or a set of pins driven from a PRU, that asserts BRn, waits for BGn, asserts BGACKn, drives the bus with an address and data burst
into chip RAM, and releases. Run against the bus test (`tests/buffee/buffee_bus.c`) and watched on a logic analyser: BGn is asserted only while ASn is high, it is negated after
BGACKn falls, Buffee's outputs are high impedance during the burst, and no data are wrong afterwards.

