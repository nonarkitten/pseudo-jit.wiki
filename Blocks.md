A block is a stretch of guest code that PJIT translates as a whole and optimises, instead of one instruction at a time. Blocks are kept in a ring of code that is recycled a segment
at a time, and they jump directly from one to the next once the jump has been taken. Code only becomes a block when it has proved hot ([TIERING.md](Tiered-Execution)); this page describes what a block is and how the ring works.

The goals, in priority order: **small** (no block header, tiny exit stubs), **deterministic** (every runtime step has a bound), **simple enough to verify** (the invariants below are
each checked by a test), then fast.

## What a block is

A block starts at a guest address and follows the code forward until an unconditional transfer or a size limit (256 guest bytes of source, at most 8 KB of ARM). It is just
code: **there is no header.** Whatever a header would hold is somewhere cheaper: the guest address is in the tag, the length is not needed because nothing walks the ring, and
invalidation is a flush of everything at once. After the code come the exit stubs, one per distinct way out of the block.

The translator (`blk.s`, with the scheduler in `blksched.s`; the host-side prototype and its tables come from `tools/gen/blockasm.py`) does what a compiler would: values written
and read again are forwarded instead of going through memory, constants are folded into immediates, flag work whose result is never read is removed, and the instructions are
reordered and the scratch registers reallocated so the pipeline stays full. Instructions that may raise an exception are guarded (see below).

## Where blocks live

The code ring is a power-of-two number of bytes divided into equal **segments**. A cursor hands out space in order; a block never straddles a segment. When a block does not fit in what
is left of the segment, the cursor moves to the next one, which holds the oldest code, and **turns it over**: every block in it dies at once.

> Each block has a tag `{guest address, seq}` in a 4-way set, where `seq` is the cursor value the block was written at. A tag is alive if `hw - seq` is less than the ring size
> (`hw` is the end of the segment being written), so entering a segment kills everything that was in it without touching it. A set's victim is its way with the lowest `seq`,
> which is exactly the one the ring is about to overwrite: first-in-first-out, with no recency state. `bc_flush` kills every block by moving `hw` one ring ahead.

Reclaiming a segment at a time is what makes eviction cheap and bounded. The price is that a segment's worth of code is translated again if it is still hot.

## How blocks are linked

Every way out of a block goes through a stub. An exit to a known address is three words:

> ```
> unlinked                          linked (after it was taken once and the target exists)
> mov  lr, pc                       b    Y
> b    pjit_exit                    b    pjit_exit      (dead)
> .word T                           .word T             (dead)
> ```
> `mov lr, pc` followed by a plain `b` gives the trampoline both the target (read from the word at `lr`) and the address of the stub, without a `bl` that never returns (which would
> leave a stale entry in the Cortex-A8's return predictor). Linking rewrites one word; unlinking writes it back.

A static call is a stub whose last word is a real `bl`, so the hardware return stack predicts the callee's return. A dynamic target (an address register, a jump table) is computed
into r0 and goes to the router, `pjit_goto`, which probes the promoted-block table and the tags in about 14 flag-free instructions on a hit.

**The rule that keeps linking safe: no live stub is linked to a dead block.** Each segment has a list of the stubs that point into it (four bytes per link; the list has room for one link per 16 bytes of segment). When the
segment is turned over, every stub in its list that is still alive is put back to its unlinked form, and the list and the return-address shadow table are cleared. A full list
only means that one more stub stays unlinked and takes the slower route through the router.

## Calls and returns

A static call pushes the guest return address, records `{guest address, host continuation}` in a shadow table keyed by the stack pointer, and continues in the same block with
the code after the call. A return pops the address and compares it with the shadow entry for that stack pointer: on a match it returns by `bx lr` to the recorded continuation (and
the hardware predicts it), on a mismatch (the callee changed the return address) it goes through the router. Both are correct; the shadow table is only a predictor and is cleared
at every turnover and flush. Callees are not inlined: that would duplicate shared ROM code.

## Interrupts and faults

* **Interrupts** are the latch described in [TIERING.md](Tiered-Execution). A chained loop reaches the router within one iteration because the latch also unlinks the registered
  backward stubs (up to 128); the router then delivers the 68000 interrupt. Polling a flag in every backward stub would cost 12-14% on tight programs, so the latch does the work
  instead and the steady state pays nothing. When the registry is full, the router undoes every registered link before it links a new loop: each of the others links
  again on its next exit to the router, while an unlinked back edge would enter the router on every iteration.
* **Instructions that can trap** do not change anything before they are sure: explicit traps (`TRAP`, `TRAPV`, `ILLEGAL`, line A/F, `RESET`, `STOP`, `RTE`, privileged
  instructions, writes to SR) end the block in front of them and leave to the interpreter for that one instruction; data-dependent ones (`DIVU`/`DIVS` by zero, `CHK`) test first with a flag-free
  test and leave to the interpreter on failure. State at the exit is the state before the instruction, so the interpreter takes the exception precisely. Blocks therefore need no
  table that maps host addresses back to guest PCs.
* **Address errors** on misaligned data accesses are not reproduced inside blocks (the Cortex-A8 performs unaligned loads and stores silently); an odd jump target is still caught by the router.
* **A double fault** halts, as a 68000 does: when a bus or address error's own vector holds an odd address, `pjit_run()` returns `PJIT_VEC_HALT` with that address
  and the vector, the registers as they were and nothing pushed. On the board the payload reports it and waits for the Amiga's reset (or ESC x3, the menu). Any other
  exception whose vector is odd gets its frame and then an address error at that address, as on a 68000.
* **Self-modifying code** flushes everything: the platform asks for a flush and the router performs it at its next entry, so the guest is never under a flush.

## Parameters and bounds

| item | value |

| ring and segments | runtime parameters; 256 KB in 8 segments of 32 KB by default |
| source cap / host cap | 256 guest bytes / half a segment, at most 8 KB of ARM |
| link list per segment | `max(256, segment / 16)` bytes, one record per stub |
| tags | their own array: 1024 sets of 4 ways, 8 bytes per way |
| guest addresses | full 32 bits; whether a range may be translated at all is the platform's decision |
| interior entry points | not supported: each entry address gets its own block (duplication measured at 1.2-1.5 times) |

| step | worst case |

| translating a block | proportional to the source cap, with a fixed cost per instruction |
| router hit | about 14 instructions, no loops |
| a link | one word written, one cache line cleaned and invalidated |
| turnover | one link list plus clearing the shadow table, once per segment of translation |
| flush | constant |
| interrupt latency | the longest forward-only path between two places where the flag is looked at |

## Where the code is

`pjit/bcache.s` and `bcache.h` (the ring, tags and links; `tests/qemu/smoke_bcache.c` checks the invariant after every operation), `pjit/blk.s` and `blkstate.c` (the router, the
translator, the stubs), `pjit/blksched.s` (the scheduler and register allocator), `tier.s` (the counters).

