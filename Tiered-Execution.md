# Tiered execution: interpreter, slot cache, blocks

PJIT runs guest code in three ways, from cheap-to-start to fast-to-run, and moves code from one to the next as it proves itself hot. All three are in one image. Cold code is
interpreted straight from the tables, anything that runs gets translated into a "slot cache" the first time it is executed, and the few places that run thousands of times are
promoted to optimised blocks. The point is that code which runs once is never paid for twice.

| tier | code | used for | cost |
|---|---|---|---|
| interpreter | `runtime.s`: the dispatch-table entries run in place | guest code below `cpu->dr_threshold` (16 MB), or in a region the platform marks "do not translate" (Amiga bus RAM) | about 60 cycles per 68000 instruction |
| slot cache | `runtime_dr.s`: 16 bytes per guest halfword, filled on first execution | everything else, at first | about 6 cycles per instruction, about 300 to translate one |
| blocks | `blk.s`, `bcache.s`: straight-line code chained into a ring, optimised (forwarding, folding, scheduling) | targets that proved hot | about 3.7 cycles per instruction, about 435 (more from slot cache) to translate one |

Blocks win by structure: no call and return around every instruction, and consecutive blocks jump straight to each other. They lose for code that runs once, because translating a
block costs more than the slot cache's per-instruction fill. A block built for run-once code is a net loss; the tiers exist to avoid building it.

## How code moves up

* **One router joins the tiers.** Every transfer of control that the translated code cannot follow itself goes through `pjit_goto` (flags live, guest target in r0). It looks in
  the table of promoted blocks first, then in the slot cache's tags, and only then takes the slow path. Nothing in a slot is patched, so evicting a slot never strands a block and
  evicting a block never strands a slot.
* **Counting.** A table of 1,024 counters (`pjit_tier_cnt`, direct-mapped on the guest target) counts transfers to a target: slot hits in the router, backward branches (a
  small core the slot cache calls for a branch that goes backwards), and block exits to targets that have no block. When a target has been counted `TIER_T` times (64 by default)
  it is promoted. Calls and branches that the slot cache has linked to each other are not counted; hot code is found through the loops and dynamic transfers around it.
* **Promotion.** The block router parks the guest, translates a block for the target (or reuses one that is still in the ring), records it in the table of promoted blocks and
  enters it. A block exit to a cold target counts it and, below the threshold, hands the guest back to the slot cache.
* **The ring.** Blocks live in one ring of 256 KB in 8 segments (`BLK_RING_KB`). A translation reserves its space only after the first pass, for the worst case of what it will
  emit. A thrash guard refuses promotions when too many blocks are being rebuilt (more than 8 rebuilds in 32 builds stops the next 256 promotions).

> The mechanism of the ring, the links between blocks and the stubs they exit through are in [BLOCK_RUNTIME.md](Blocks).

## Interrupts: a latch and a polled flag

Guest code runs with the host's interrupts enabled. The host interrupt handler (`pjit_irq_entry`, running on its own banked stack, so no guest register is touched) records the
68000 interrupt level in `cpu->irq_level`. If the level beats the guest's mask it sets `cpu->irq_flag`, empties the table of promoted blocks, unlinks the block stubs that point
backwards and points the slot cache's tag table at an array in which every lookup misses; the next transfer of control therefore enters the router. The router, the slot
cache's back-edge core, the block exit stubs and the interpreter (one byte read per instruction) look at the flag; `pjit_irq_deliver` builds the 68000 exception frame.

Every unbounded loop in guest code passes one of those places before it is promoted, and a bounded one (`DBF`) needs none, so the time between an interrupt and its handler is
bounded by the longest forward path. There are no interrupt windows in the default build.

## Build switches

| switch | meaning |
|---|---|
| `TIER=1` (default) | all three tiers |
| `BLK=1` | blocks alone (for comparison) |
| `TIER=0` | the slot cache alone; needs `PIN_D0=0` and the older window-based interrupt model |
| `TIER_T=n` | the promotion threshold, 1 to 128 (0 = never promote) |
| `BLK_CEXTRA=-DBLK_RING_KB=n` | the ring size; any other C define can be passed the same way |
| `TIER_EXTRA=`, `BBB_ASEXTRA=` | more assembler switches (tiered build, board builds) |

A very low threshold (`TIER_T=1`) forces constant movement between the tiers, and is the stress test: the whole suite has to pass at 1, 3 and 64
(`make VARIANT=t1 TIER_T=1 test`).

## Measuring it

`tools/bbb/scan.sh <label> "<asm switches>" "<C switches>" <pads...>` runs Dhrystone and the BASIC sieve over several code layouts (timings move 5-10% with alignment);
`bbb_chain` measures first-run latency; `bbb_irq` the cost of a timer tick; `tools/study/tiersim.py` is a trace-driven model of the promotion policy. The costs behind the
table above are in [CORTEX_A8.md](Cortex-A8-Costs).


---
*This page is generated from [`docs/design/TIERING.md`](https://github.com/nonarkitten/m68k/blob/main/docs/design/TIERING.md); edit it there.*
