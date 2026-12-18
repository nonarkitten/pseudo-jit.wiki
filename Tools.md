Every script and program under [`tools/`](https://github.com/nonarkitten/m68k/tree/main/tools), grouped by what it is for, one line each. Python tools run from the
repository root with the virtual environment (`make venv`; `make` itself calls `.venv/bin/python`). Most write to or read from
`build/<variant>/` ([building.md](Building-and-Testing)); `PJIT_BUILD=build/<variant>` selects another variant when you run one by hand.

| group | directory | for |
|-|-|-|
| [Table generator](#the-table-generator) | `tools/gen/` | writes the static tables the translator runs from |
| [Generator checks](#generator-checks) | `tools/gen/check/` | proves the generated code right against a 68000 oracle |
| [Test-data generators](#test-data-generators) | `tools/data/` | writes the data files that are checked in |
| [Bundle packer](#bundle-packer) | `tools/pack/` | compresses images for the bootloader |
| [Buffee board tools](#buffee-board-tools) | `tools/buffee/` | installs, runs, soaks and probes a Buffee board |
| [BeagleBone tools](#beaglebone-tools) | `tools/bbb/` | runs and times images on a BeagleBone Black |
| [Amiga differential harness](#amiga-differential-harness) | `tools/amiga/` | compares PJIT with an independent 68000 on a scripted Amiga; makes AmigaDOS executables and floppies |
| [Studies](#studies) | `tools/study/` | models and measurements that the design decisions came from |
| [Audits](#audits) | `tools/audit/` | compares the tree and the history with the upstream sources the code might have come from; checks that the links, paths and file names in the documents and comments exist |
| [Documentation](#documentation) | `tools/wiki.py` | publishes `docs/` as a GitHub wiki |

## The table generator

`make` runs `maketables.py` and `btables.py`; everything else here is what they import. How it fits together: [`tools/gen/README.md`](Table-Generator).

| tool | for |
|-|-|
| `maketables.py` | writes `gen/tables.s`: the dispatch table (DT), the class table (OT), the shared routines (DRSR), the extension-word, MOVEM and inline tables |
| `btables.py` | writes `gen/btables.s`: the block translator's per-opcode leader, body, kind and flag information |
| `gen.py` | `Gen.generate(opcode)`: the ARM word sequence for any of the 65,536 opcodes (the dispatcher; the emitters are mixins) |
| `emitters/` | the emitters, one module per instruction group: `ea` (effective addresses), `alu`, `shift`, `misc`, `xops` (ADDX/SUBX/NEGX), `flow` (branches, calls, traps), `sr` (SR/CCR/privileged), `complex` (DIV, MOVEM, BCD, …) |
| `optab_rows.py`, `optab.py` | which emitter handles which opcode: the rows `(mask, value, emitter)` and the resolver |
| `arm32.py` | ARM instruction encoders (`add()`, `ldr()`, `bx()`, …) that return 32-bit words with their assembly text |
| `abstract.py`, `weights.py` | shrinks the DRSR by sharing tails and runs of rarely used bodies, within a budget weighted by opcode profiles |
| `listing.py` | writes a readable listing of every opcode's sequences (`make listing`) |
| `paths.py` | where the build puts files (`PJIT_BUILD`) |
| `blockasm.py` | the block assembler: 68K at a guest address → one straight ARM block (the host-side model of the runtime translator) |
| `armdce.py` | ARM-level dead-flag elimination: cuts what only produces flags nobody reads |
| `fwd.py`, `constfold.py`, `regalloc.py` | load forwarding, constant folding and register renaming inside a block |
| `schedtab.py`, `sched_asm.py` | the Python mirror of the assembly scheduler's word decoder, and a harness that runs the assembly scheduler under Unicorn |
| `known.py`, `a7.py` | static evaluation of what a block knows (constants, stack depth) and the A7 effect of an instruction |

## Generator checks

`make check-gen` runs `check_rules.py`, `sim_test.py`, `trap_test.py` (and `check-asm`); the rest are run by hand when the part they test changes.

| tool | for |
|-|-|
| `check_rules.py` | the hard rules for emitted code on all 131,072 sequences: ends in a branch, no `bl`, no hardware divide, no literal-pool load |
| `sim_test.py` | every modelled family run under Unicorn on random and edge states against the 68000 oracle and the independent model |
| `trap_test.py` | CHK and DIVU/DIVS trap decisions (the oracle harness cannot follow a trap) |
| `sim.py` | the Unicorn harness: runs a sequence with the runtime's register conventions and helper routines |
| `oracle1.c` | the oracle: runs one 68000 instruction at a time through `golden/mcl68k.c`, in batch |
| `model68k.py` | an independent 68000 model written from the manual, to settle disagreements between the code and the oracle |
| `rox_test.py` | ROXL/ROXR by register count, every count 0–63, against the oracle |
| `flagmeta.py`, `dce_test.py` | measures each opcode's condition-code behaviour on the oracle; checks the dead-flag eliminator against it |
| `fold_test.py`, `alloc_test.py` | fuzz the constant folder and the register allocator |
| `known_test.py` | fuzzes the static evaluator against the oracle |
| `block_test.py` | random programs through the block assembler against the oracle chain |
| `sched_test.py` | checks scheduled segments against the originals |
| `audit.py` | sequence lengths per family, weighted by profiles: where the cruft is |

## Test-data generators

Their output is checked in under `tests/` or `pjit/` / `platform/`; run one only when its input changes.

| tool | writes |
|-|-|
| `gen_kernels.py` | `tests/data/kernels.inc`: the assembled 68000 kernels of `smoke_kernels` |
| `kcmp.py` | `tests/data/kcmp_data.h`: C kernels compiled for the 68000 with `m68k-elf-gcc` (needs it), for `smoke_kcmp` |
| `dhrystone.py` | `tests/data/dhrystone_image.h`: Weicker's Dhrystone 2.1 (`test_progs/dhrystone/`) compiled for the 68000 with `m68k-elf-gcc` (needs it); the guest of `smoke_dhrystone` and `bbb_dhrystone` |
| `tinybasic.py` | `tests/data/tinybasic_image.h`: the BASIC interpreter `test_progs/tinybasic.c` compiled for the 68000 with `m68k-elf-gcc` (needs it); the guest of `smoke_tinybasic` and `bbb_tinybasic` |
| `gen_pace_tab.py`, `cycles68k.py` | `platform/buffee/pace_tab.h`: estimated 68000 cycles of every opcode word, for the pace governor |
| `corpus.py`, `corpus/` | `tests/data/corpus_data.h`: small 68000 programs as byte arrays (needs a checkout of flype44/M68K; the file is not committed) |
| `doynax_pairs.py` | `tests/data/doynax_data.h`: Doynax depacker test pairs, from a depacker source and a demo's data you supply (not committed: neither has a licence we can pass on) |
| `profiles/` | opcode histograms (`dhrystone`, `tinybasic_sieve`, `kickstart31.static`) the DRSR budget and the cost studies read |

## Bundle packer

| tool | for |
|-|-|
| `lzt.py` | the LZT1 table-image format: 16-byte records, byte-plane split, LZ4; the decoder is `pjit/lzt.s` |
| `lzt_elf.py` | packs a linked image into the LZTB bundle (`.lzt`) the bootloader unpacks (`make bundle-…`) |
| `lzt_vec.py` | writes the decoder's test vectors (`tests/data/lzt_vec.h`) |

## Buffee board tools

They talk to the bootloader over the UART (`uart.py` finds the adapter; `BUFFEE_PORT` or `--port` overrides). The ones that write the flash or the EEPROM say so in their header and never send ESC right after a reset.

| tool | for |
|-|-|
| `restore_bootloader.py` | puts the bootloader on a board: XMODEM into RAM when the ROM asks (`CCC`), then `update_boot.py`; also recovers a board that runs the pseudo-jit_1 firmware |
| `update_boot.py` | writes a bootloader image into the SPI flash through the running bootloader's menu (3 Flash images, 6) |
| `restore_state.py` | stores the Kickstart bundle and a copy of the Amiga ROM in the flash and sets the EEPROM (MapROM, fast RAM region); `--check`, `--verify` |
| `store_pjit.py` | stores a bundle in the PJIT flash slot (menu 3, 1) |
| `run_local.py` | loads a bundle over XMODEM and runs it, streaming its output (nothing stored) |
| `run_bench.py` | runs the benchmarks of `tests/bbb` (built with `make ONBUFFEE=1`) on a Buffee board one after the other and keeps each console |
| `run_region.py` | the same with a RAM-region / pace setting that lives in the bootloader's RAM only |
| `reset.sh` | resets the board through the J-Link's nSRST (openocd) |
| `buffee_jtag.py` | installs the bootloader and the bundle, changes settings, wipes the flash and the EEPROM and reads the board's console log over JTAG alone (OpenOCD; no UART): [getting-started-jtag.md](Bring-up-over-JTAG) |
| `test_slots.py` | the two PJIT slots on the board: has the debugger call the bootloader's store functions to make each slot state (newer update, damaged CRC, not a bundle, newer backup, both bad), then checks which slot the boot from the flash starts; writes both slots and leaves the backup good and the update empty; `--only`, `--dry-run` |
| `gen_asn_image.py` | generates the GreenPAK register image `bootloader/greenpak/asn_image.h` (the netlist of the "GreenPAK drives ASn" design) |
| `pru_gcc.sh` | compiles the PRU firmware with pru-gcc and writes `bootloader/src/pru_text.c`, `pru_data.c` |
| `shotgun.py` | the lab tool for the bus timing: applies GreenPAK matrix/register and GPMC edits live through `tests/buffee/buffee_shotgun.c`, reports errors and cycle times, can arm a Saleae capture |
| `tailsweep.py` | sweeps the GPMC cycle that runs after the GreenPAK releases WAIT (10 ns granularity), with a model of the prediction |
| `logic_capture.py` | one triggered Saleae Logic 2 capture through its automation server |
| `phase_cck.py` | reduces a capture to per-colour-clock-phase statistics (where ASn falls, when DTACK comes) |
| `bus_timeline.py`, `chain_timeline.py` | per-class medians of a capture; the edge sequence of one probed GreenPAK node per cycle |
| `soak.py` | overnight soak of the stored bundle across guest-RAM configurations |
| `uart_watch.py` | a long soak through the UART alone: the console logged with times, resets and power cycles told apart, a judged ESC report every so often |
| `jtag_watch.py` | a long soak through the J-Link alone: PJIT's counters read every few minutes (the ARM halted under a second), power cycles and hangs recognised |
| `report_check.py` | the rules both soaks judge an ESC report by |
| `stallwatch.py` | unattended stall hunt: resets, loads a payload and watches a video capture of the Amiga's screen for the picture freezing |
| `uart.py` | the shared serial and XMODEM helpers |

## BeagleBone tools

| tool | for |
|-|-|
| `run.py` | copies a bare-metal image to a BeagleBone that runs Debian, reboots into U-Boot, runs it and prints the console |
| `scan.sh` | warm Dhrystone and Tiny BASIC numbers over several code layouts (builds the variants in parallel, runs them serially) |
| `corpus_scan.sh` | per-program cold/warm cycles of the 68000 corpus over several layouts |

## Amiga differential harness

PJIT's interpreter and the independent core `golden/mcl68k.c` run Kickstart against one scripted Amiga model; the first differing snapshot is a bug.

| tool | for |
|-|-|
| `amiga.c`, `amiga.h` | the deterministic Amiga model: chip RAM, ROM overlay, CIAs, custom registers, VERTB events on a virtual clock |
| `oracle_host.c` | the model plus the golden core, run natively |
| `run_pjit.sh` | builds `tests/qemu/amiga_diff.c` and runs the model around PJIT's interpreter under QEMU |
| `compare.py` | the first snapshot (instruction count, hardware hash, PC, registers) at which two logs differ |

The same directory has the tools that make the Amiga programs of `amiga/` ([buffee/BUFFEE_CLI.md](Settings-from-AmigaOS)):

| tool | for |
|-|-|
| `elf2hunk.py` | an m68k-elf program linked by `amiga/amiga.ld` into an AmigaDOS executable (one code hunk; `--no-relocs` insists on a PC-relative program) |
| `embed.py` | the resident command (`build/amiga/resident.bin`) as `platform/buffee/buffee_cmd.h`, which the payload copies to `$F01000` (`make amiga-embed`; `--check` compares) |
| `adf.py` | an 880 KB OFS floppy image with the files and directories given, bootable with `--boot` (`make adf` writes `build/amiga/buffee.adf`) |

## Studies

Trace-driven models and measurements; [HISTORY.md](History) and the design documents quote their results. Board data they fit against: `blocks_board.txt`, `branch_board.txt`.

| tool | for |
|-|-|
| `blockrun.py` | model of the block runtime on the Cortex-A8: forms blocks as the translator does and replays a trace through them |
| `blockdyn.py`, `blockstats.py`, `blockbench.py` | how long blocks run, what assembling them costs, and which hot segments to time on the board |
| `blockstudy.py` | the first block-shape study (what a length-capped block translator gets out of real streams; register homes) |
| `blocksched.py`, `schedbench.py`, `schedregions.py`, `sched.py` | instruction scheduling: list scheduler, board benchmark data, the regions the assembly scheduler changes, the first scheduling estimate |
| `tiersim.py` | simulates the tiering policy (what gets promoted from the slot cache to a block) |
| `tiers.py` | one small program (`tests/qemu/smoke_tiers.c`) through the interpreter, the slot cache and blocks: ARM instructions and modelled cycles per run by routine, and the slot and block code disassembled |
| `fusestat.py`, `pairstat.py`, `regreuse.py` | compare+branch fusion potential, the most frequent instruction pairs, how often a D register is still in hand |
| `census.py` | how many words of each opcode's sequence are its own and how many are shared |
| `cyclemodel.py`, `cyclerun.py`, `blkcyclerun.py`, `fitmodel.py`, `branchcal.py` | the Cortex-A8 pipeline model, runs of it over QEMU traces, and its fit/calibration against the board |
| `profile_cost.py`, `opcost_cases.py` | where a program's cycles go by opcode; one repeatable instance per opcode for the board to time |
| `corpus_compare.py` | compares two `corpus_scan.sh` outputs per program |
| `amitrace.py`, `trace_lha.sh` | record instruction traces of AmigaOS programs (LhA compress/decompress) under vamos |
| `rom_scan.py` | static opcode census of a Kickstart disassembly you made yourself (IRA, from your own ROM) |
| `native_bogomips.c` | the delay loop in native ARM under Linux, the baseline for the BogoMIPS tests |

## Documentation

| tool | for |
|-|-|
| `wiki.py` | converts the Markdown pages of the repository into a flat GitHub wiki (page names, rewritten links, sidebar) — see [wiki.md](https://github.com/nonarkitten/m68k/blob/main/docs/wiki.md) |

## Audits

| tool | for |
|-|-|
| `audit/fetch_corpora.sh` | fetches the upstream sources to compare with (Emu68, Cyclone 68K, Castaway, libbbb, TI StarterWare, U-Boot, Menie's printf and xmodem, mpaland's printf) into `local/corpora/` and indexes them |
| `audit/shingle.py` | the copy detector: `scan` compares 12-token shingles of the code (comments, layout and constant tables ignored) of a list of files, `blobs` does it for every source blob of the git history, `show` prints the shared text, and `phrases` compares the wording of the comments, which finds ports that changed the code's syntax (`blobs --phrases` does that for the whole history). How to read it: its docstring and [third-party.md](Third-Party-Material) |
| `audit/refs.py` | the reference check: every Markdown link, every path inside the repository and every Markdown file name that a document, a comment or a script mentions must exist (`docs/HISTORY.md`, which names the paths of earlier days, is left out; git-ignored files count as existing); `python3 tools/audit/refs.py` exits 1 when something is reported |

