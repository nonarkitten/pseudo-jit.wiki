One Makefile builds everything. `make help` prints the targets; this page explains them. The pieces of the
build live in [`mk/`](https://github.com/nonarkitten/m68k/tree/main/mk): `pjit.mk` (the translator's sources and flags), `gen.mk` (the table generator and its
checks), `qemu.mk` (tests under QEMU, golden/), `board.mk` (BeagleBone, Buffee, bootloader, firmware).

## What you need

| tool | needed for | install |
|-|-|-|
| GNU make 3.81 or newer | everything (macOS's own is fine) | — |
| `arm-none-eabi-gcc` (GCC 12 or newer) | every target | `brew install arm-none-eabi-gcc` · `apt install gcc-arm-none-eabi` |
| Python 3.9+ with `venv` | the table generator and all `tools/` | `make venv` (installs `requirements.txt` into `.venv`) |
| `qemu-system-arm` | `make test`, `a8-test`, `golden` | `brew install qemu` · `apt install qemu-system-arm` |
| a host C compiler (`cc`) | the 68000 oracle used by `check-gen` | Xcode command line tools · `build-essential` |
| `openocd` + a J-Link | `tools/buffee/reset.sh` (reset the board without cycling the Amiga) | `brew install openocd` |
| GNU PRU gcc (`pru-gcc`) | only if you change `bootloader/pru/main_gp4.c` | [gnupru](https://github.com/dinuxbg/gnupru); the compiled firmware is checked in, `make bootloader` uses it when `pru-gcc` is absent. `PRU_GCC_ROOT=<prefix>` points make at an install. |
| `m68k-elf-gcc` | only to regenerate `tests/data/kcmp_data.h`, `tests/data/tinybasic_image.h` and `tests/data/dhrystone_image.h` | `brew install m68k-elf-gcc` |

`make toolchain-check` tells you what is missing for the QEMU build.

## Targets

| target | does |
|-|-|
| `make test` | generates the tables, builds the 58 tests of `tests/qemu/` and runs them under QEMU; exits non-zero if any fails |
| `make check-gen` | the generator's own checks: GNU `as` re-derives every word from the text (`check-asm`), the hard rules on all 131,072 sequences, every modelled family under Unicorn against the 68000 oracle (332,076 of 332,096 cases agree; the 20 are documented oracle limits), the trap decisions |
| `make golden` | Ted Fried's MC68000 test suite through the interpreter and through the cache |
| `make check` | `test` + `check-gen` + `golden` |
| `make a8-test` | the tests that can run on QEMU's Cortex-A8 core model (it rejects the `udiv` that QEMU's A15 would accept) |
| `make tables` / `make listing` | only the generated tables / a readable listing of every opcode's sequence (`build/<variant>/gen/listing/opcodes.txt`) |
| `make bbb-<test>` | a BeagleBone Black image `build/<variant>/bbb/<test>.bin`, e.g. `make bbb-bbb_dhrystone`; `bbb-all` builds the benchmarks |
| `make buffee-<test>` / `make bundle-<test>` | a Buffee payload as ELF / as the `.lzt` bundle the bootloader loads, e.g. `make bundle-boot` (Kickstart), `make bundle-hello` (board test suite) |
| `make bootloader` | the Buffee bootloader `build/bootloader/asn/bootloader.bin` (`BL=asn_cal` also prints the clock-phase calibration) |
| `make firmware` | the bootloader and the standard Kickstart bundle → `build/firmware/bootloader.bin`, `build/firmware/buffee_boot.lzt` |
| `make amiga` / `make amiga-test` / `make adf` | the `buffee` command for AmigaOS (`build/amiga/buffee`, needs `m68k-elf-gcc`) / its test on the golden 68000 core against a simulated board / the bootable floppy `build/amiga/buffee.adf` with the command and the firmware's PJIT bundle |
| `make qemu-<test>` / `make run-<test>` | build / build and run a single QEMU test (`make run-smoke_div`) |
| `make clean` / `make distclean` | remove `build/<variant>` / all of `build/` |

## Variants

Everything is written to `build/<VARIANT>/` (default `default`; Buffee targets default to `buffee`). A *variant* is one
build configuration. Switches that change the generated tables (`PIN_D0`, `X_LAZY`, `FC`, `BLK_LIVE`) or the
runtime (`BLK`, `TIER`, `TIER_T`, `BLK_*`) need a variant of their own, so builds can be compared side by side:

```sh
make VARIANT=lazy X_LAZY=1 test                 # build/lazy/
make VARIANT=blocks BLK=1 bbb-bbb_dhrystone     # the block runtime alone
make VARIANT=t16 TIER_T=16 bbb-bbb_dhrystone    # promotion threshold 16
```

Compiler and assembler flags are tracked: change `BLK_CEXTRA`, `BBB_ASEXTRA` or `EXTRA_CFLAGS` and the objects
that depend on them are rebuilt (a hidden stamp file per object family), and headers are tracked (`-MMD`). Timings on the
Cortex-A8 move 5–10% with code alignment, so judge a change over several layouts: `tools/bbb/scan.sh` builds a
set of padded variants and runs them on a BeagleBone.

| knob | default | meaning |
|-|-|-|
| `VARIANT` | `default` | name of the output directory under `build/` |
| `PIN_D0` | 1 | D0 lives in r4 in every tier (0: r4 is a second link register) |
| `X_LAZY` | 0 | pure X producers do not save X (faster, inexact) |
| `FC` | 0 (1 for Buffee targets) | every SR write updates the FC2 supervisor GPIO |
| `BLK` / `TIER` | 0 / 1 | `TIER=1`: slot cache first, hot code promoted to blocks; `BLK=1`: blocks alone; both 0: slots alone (needs `PIN_D0=0`) |
| `TIER_T` | 64 | events at one target before it is promoted to a block |
| `BLK_LIVE`, `BLK_FWD`, `BLK_INLINE_RTS`, `BLK_INLINE_GOTO`, `BLK_FOLD`, `BLK_SCHED`, `BLK_ALIGN` | measured winners | block-runtime switches, see [design/BLOCK_RUNTIME.md](Blocks) |
| `EXTRA_CFLAGS` | — | more C flags for the QEMU build |
| `BLK_CEXTRA` | — | more C flags for the board builds (`-DBLK_RING_KB=32`, the Kickstart payload's `-DCLEAN -DPACE=100`) |
| `BBB_ASEXTRA` / `ASX` | — | more assembler switches for the board builds (`-Wa,--defsym,PJIT_PACE=1`) |
| `JOBS` | all CPUs | parallel test runs and sub-makes |

## Where things end up

```
build/<variant>/gen/       asm_offsets.inc, tables.s, btables.s, listing/    written by tools/gen
build/<variant>/host/      oracle1, helpers.bin, flagmeta.json               host-side support for the checks
build/<variant>/qemu/      objects (o/), test ELFs, .lst, .out.log, .report  tests/qemu under QEMU
build/<variant>/bbb/       objects (o/), images (.elf .bin .lst)             BeagleBone and Buffee payloads
build/<variant>/buffee/    <test>.lzt                                        bundles for the bootloader
build/<variant>/a8/        the A8-model test ELFs
build/bootloader/<BL>/     bootloader.bin, .elf, .map, .asm, .sz                    the bootloader
build/firmware/            bootloader.bin, buffee_boot.lzt                         what `make firmware` hands you
```

## Common jobs

**Change what an instruction compiles to.** Edit the emitter in `tools/gen/emitters/` ([tools/gen/README.md](Table-Generator)
says which file), then `make check-gen test`. Touching `tools/gen/` regenerates the tables on the next build.

**Add a QEMU test.** Put `tests/qemu/smoke_<name>.c` in place, add `smoke_<name>` to `TEST_NAMES` in
[`mk/qemu.mk`](https://github.com/nonarkitten/m68k/blob/main/mk/qemu.mk) (that is the only list), and `make run-smoke_<name>`.

**Run something on a Buffee.** `make bundle-<name>`, then `.venv/bin/python tools/buffee/run_local.py build/buffee/buffee/buffee_<name>.lzt`
([getting-started.md](Bring-up-over-UART) sets the board up).

**Compare two builds on the BeagleBone.** `tools/bbb/scan.sh <label> "<assembler switches>" "<C switches>" 0 160 400 1000`
builds one image per code layout in parallel, then runs them one after the other on the board.

## Gotchas

* macOS has no `timeout`; the scripts here do not use it.
* `FC` is also make's built-in name for the Fortran compiler, so the Makefile only honours it when you set it
  (`FC=1`); Buffee targets set it for you.
* Python scripts need the virtual environment (`make venv`); the Makefile picks `.venv/bin/python` by itself.
* The bootloader embeds its build time, so two builds of the same source differ in a few bytes.

