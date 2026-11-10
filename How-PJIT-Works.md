# How PJIT works

PJIT runs Motorola 68000 programs on an ARM Cortex-A8. Instead of working out what each instruction means every time it runs, it looks the answer up in tables of ready-made
ARM code that were generated once, on a developer's computer. Code that runs often is copied out of those tables into a straight line, so the processor can run it at nearly
the speed of native code. This page explains the idea and the machine model; the three ways of running code are in [TIERING.md](Tiered-Execution).

## The idea

A 68000 program is a list of 16-bit words. An ordinary emulator reads each word, decides which instruction it is, and runs the C or assembly that does it. Deciding costs more
than doing. A "just in time" translator avoids that by translating a program while it runs, but it needs a compiler inside the emulator, and that is a lot of code, memory and
start-up time.

PJIT takes a middle way, hence "pseudo" just in time. There are only 65,536 possible opcode words, so the ARM code for every one of them is worked out ahead of time by the
generator in [`tools/gen`](Table-Generator) and linked into PJIT as static tables. At run time nothing is compiled. The runtime picks entries out of the tables, and
for hot code it puts the picked entries next to each other. The guest's registers stay in ARM registers, so most 68000 instructions become two to five ARM instructions.

> A real generated sequence (`make listing` writes all of them), the 68000 instruction `ADD.L D1,D0`:
>
> ```
> ldr   r1, [r5, #-0x3c]   ; D1, read from the guest state just below the table
> adds  r4, r4, r1         ; D0 is r4; the flags N Z V C are the ARM's own
> sbc   r3, r3, r3         ; the carry out ...
> uadd8 r3, r3, r3         ; ... becomes the 68000's X flag, kept in the ARM's GE flags
> bx    lr                 ; on to the next instruction
> ```

## The guest inside the host

While guest code runs, the ARM registers hold the 68000's state like this:

| ARM | holds | notes |
|---|---|---|
| r0-r3 | scratch | r1 and r2 carry the source and destination extension value (an immediate, an address, or a displacement plus index) |
| r4 | D0 | pinned in a register; the other data registers live in memory |
| r5 | the dispatch table | the guest state (`cpu_t`) sits just below it, so every field is a short negative offset from r5; D1-D7 are big-endian words there |
| r6-r13 | A0-A7 | A7 is the ARM stack pointer, so the guest stack is a real stack |
| r14 | link register | the "next instruction" |

* **Flags.** N, Z, V and C are the ARM's own flags; the 68000's X flag is kept in the ARM's GE flags (GE[3:0] = 1111 means X is clear). Everything that runs between two guest
  instructions has to leave those flags alone, or save and restore them.
* **Byte order.** The 68000 is big-endian and the ARM is told to be big-endian for data while guest code runs (`SETEND BE`), so a plain load or store sees the 68000's byte
  order. Ordinary C code runs little-endian; the entry and exit of guest code switch.
* **No stack of its own.** Because the guest owns the stack pointer, generated code never pushes or calls: every sequence ends in a branch or return, and shared routines are
  entered with a plain branch. Nothing in the runtime is C once guest code is running.
* **Addresses.** A 68000 has 24 address lines; the platform decides which guest addresses are code to translate, RAM, the Amiga's bus, or a fault.

## The tables

Everything lives in one static block (`pjit_arena`, [`pjit/pjit.h`](https://github.com/nonarkitten/m68k/blob/main/pjit/pjit.h)):

| table | one entry per | holds |
|---|---|---|
| dispatch table (DT) | opcode word (16 bytes) | the ARM code of a short instruction, or the first words of a long one and a branch to its shared routine |
| shared routines (DRSR) | distinct body | the bodies that several opcodes share, such as the long parts of ADDX or DIV |
| offset table (OT) | opcode word | where the shared routine is, and how many extension words the opcode has |
| extension table | opcode word | which extension words follow, and what they mean (an immediate, a displacement, an index) |
| MOVEM and inline tables | register mask / opcode | specialised sequences for pushing and popping registers; whether a body can be copied into a slot |

An instruction can have extension words (an immediate, a displacement, an index register). The translated code first computes them into r1 and r2, then runs the opcode's own
sequence.

## Interrupts and exceptions

Interrupts are enabled while guest code runs. The ARM interrupt handler does not run the guest's interrupt; it only records the 68000 interrupt level and, if the level beats the
guest's mask, raises a flag. The runtime looks at the flag at the places where a loop closes or control moves to a new place, and then builds the 68000 exception frame and
jumps to the guest's handler. A loop in guest code always passes one of those places, so the latency is bounded. Details are in [TIERING.md](Tiered-Execution).

Instructions that raise exceptions (`TRAP`, `ILLEGAL`, line A and F, privilege violations, division by zero, `CHK`) leave the translated code for the interpreter, which raises the
exception with the exact PC and state. On the Buffee board a memory fault on the host becomes a 68000 bus error. Self-modifying code is detected by the platform where it can (the Buffee board
write-protects translated code) and flushes the caches.

## Testing it

The sequences are checked three ways: against an independent 68000 simulator and against Ted Fried's published 68000 core (`make check-gen`, `make golden`); by running the
generated tables under QEMU (`make test`); and by running his opcode test suite through PJIT, interpreted and cached. See [../building.md](Building-and-Testing).

## What PJIT does not do

PJIT emulates the 68000 only. The 68010 and later (`Bcc.L`, `LINK.L`, `RTD`, bit fields, scaled indexing, the FPU, the MMU) are not emulated, and instructions in those encodings are
treated as illegal. Cycle-exact timing is not a goal; on the Buffee board code that runs from the Amiga's chip RAM can be paced to the speed of a 68000 ([buffee/BUS_INTERFACE.md](Bus-Interface)).


---
*This page is generated from [`docs/design/OVERVIEW.md`](https://github.com/nonarkitten/m68k/blob/main/docs/design/OVERVIEW.md); edit it there.*
