# What things cost on the Cortex-A8

The code PJIT generates is shaped by what the Cortex-A8 (a 1 GHz, in-order, dual-issue ARM core) charges for each kind of instruction. This page is the reference for those costs
and for the rules of thumb that follow. The numbers were measured on a BeagleBone Black with the core's cycle counter (`tests/bbb/bbb_micro.c` and the other `bbb_*` programs,
[../building.md](Building-and-Testing)); the dated measurement notebook is in [../HISTORY.md](History).

## The costs

Cycles per body in a tight loop, caches on, the same in little- and big-endian mode:

| operation | cycles | note |
|---|---|---|
| dependent ALU instruction | 1 | |
| `mrs rX, apsr` | about 9 | serialises the pipeline: avoid reading the flags as a value |
| `msr apsr_nzcvq, rX` | about 1 | writing them is cheap |
| `setend be` / `setend le` | about 10 each | paid once on entry to and exit from guest code |
| direct `bl f` and `bx lr` | 4.4 | 5.3 with eight different targets |
| predicted taken conditional branch | about 2.4 above the compare | |
| `bx rX` to the next instruction | about 2.4 | |
| load, modify and store of a memory-resident D register | 3 | |
| the 68000's carry after a subtract (C inverted), built with `mrs`/`eor`/`msr` | 12.1 | |
| the same built from condition codes | 7.1 | |
| X flag saved with `sbc r,r,r` and `uadd8 r,r,r` | about 0.9 | against about 2.0 for conditional moves and a store |
| a mispredicted branch | about 12 | |

## Branches

* In translated loops no control-flow construct mispredicts (`SUBQ`+`BNE`, `DBF`, `BSR`/`RTS`, `JSR`/`RTS`, `BRA`). The interpreter mispredicts about 2.5 times per instruction,
  because its dispatch is a computed jump.
* The branch target buffer has 512 entries and is indexed by 8-byte fetch block. A loop of more than about 200 distinct, non-inline instructions starts to mispredict every call
  site. Call sites at a 16-byte stride use only half of the buffer, so the call (`bl`) in a translated slot sits right after the leader instruction, not at the end, and the hot
  cores are aligned to 64 bytes.
* Code alignment matters on this core: adding a few instructions to one routine moved unrelated timings by 5-10%. Compare builds A/B over several layouts (`tools/bbb/scan.sh`)
  and repeat runs; do not trust a difference of 1-2%.

## The X flag in the GE flags

The 68000's X flag has no ARM equivalent. PJIT keeps it in the four GE flags of the CPSR, stored inverted (GE = 1111 when X is clear). No ordinary instruction writes GE, so X
survives moves, compares and logical operations with no memory round trip, and every `mrs`/`msr` park-and-restore in the runtime keeps it for free.

* A producer is two instructions with no flags and no store: `sbc r0,r0,r0` turns the carry into data (0 or -1) and `uadd8 r0,r0,r0` makes every byte lane carry exactly when
  the data is -1.
* A reader (`ADDX`, `SUBX`) uses `sel` between two constants and `adds r0,r0,r0` to turn X back into the carry. `ROXL`/`ROXR` and `NEGX` use `mrs`, `ubfx` and `eor`.
* The byte at `cpu->sr + 1` is the canonical X only outside guest execution: it is loaded into GE when guest code starts or resumes and stored from GE on every exit.
* **The rule:** nothing between two guest instructions may write GE (no SIMD, no `msr cpsr_fs` with other bits). Ordinary C does not.

An optional build (`X_LAZY=1`) does not save X in instructions whose X nobody reads, and keeps an exact twin of every sequence for the lines near an instruction that does read it.

## Rules of thumb that follow

* Subtraction is computed as `~(~a + b)` (`mvn`, `adds`, `mvns`) so that the carry and overflow come out as the 68000's with no fix-up.
* In blocks, a compare followed by a conditional branch is generated in the natural polarity, so the branch needs no flag conversion.
* Fewer instructions beat clever ones: a call and return around a one-instruction body costs more than the body, so short bodies are copied into the slot (the inline table).
* Small loops, above all the byte-copy idiom (`MOVE.B (A1)+,(A0)+` followed by `DBF` or `BNE`), are compacted or replaced by a native ARM loop when a slot is filled (`compact_try`, `fill_fuse_try`).
* The Cortex-A8 has no hardware divide: division is a helper routine, and the code is checked against a model of the core without `udiv`/`sdiv` (`make a8-test`), because QEMU's
  newer cores would accept instructions the real chip cannot execute.
* Unaligned `ldr`/`str` work silently on the A8 (QEMU faults on them), so generated code does not reproduce address errors for misaligned data.

## Where the time goes in a program

The tool chain `bbb_dhrystone` (dynamic opcode histogram), `tools/study/opcost_cases.py` (one instance of each opcode) and `bbb_opcost` (cycles per opcode on the board) gives a cost
table per opcode; `tools/study/profile_cost.py` weights it by a program's histogram and explains about 78% of the measured cycles, the rest being mispredictions and cold effects.

## What the benchmarks give

The headline figures are in the [README](https://github.com/nonarkitten/m68k/blob/main/README.md). The same images produce the finer ones: `bbb_claimcost` (a line claim, warm: about 4,100 cycles to store 1,024 words,
3,300 to clean 64 lines, 4,900 to invalidate the instruction cache for them), `bbb_window` (an interrupt window `cpsie; cpsid` costs 20 cycles a pass, a flag poll 3),
`bbb_cadence` (a repeated loop takes the same number of cycles every time, within a layout; between layouts it moves by about 10%) and `bbb_wcet` (the best and worst latency of
single instructions). They run on a BeagleBone Black or, with `make ONBUFFEE=1`, on a Buffee board ([tests/README.md](Tests)).


---
*This page is generated from [`docs/design/CORTEX_A8.md`](https://github.com/nonarkitten/m68k/blob/main/docs/design/CORTEX_A8.md); edit it there.*
