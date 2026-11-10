# Licence and third-party material

The project's own work is licensed Creative Commons BY-NC-SA 4.0; a few files are someone else's and keep their own terms; nothing of Commodore's is distributed. This page lists them all. Nothing here is legal advice. It records what this repository contains that someone else wrote, with the terms **as their sources state them**, so that
anyone passing the repository on can keep to them. The notices those terms ask to accompany copies are in [`NOTICE`](https://github.com/nonarkitten/m68k/blob/main/NOTICE).

## This project

Everything the Buffee Project wrote — the translator (`pjit/`), the table generator (`tools/`), the bootloader (`bootloader/`), the platform layers, the tests and test
programs (`tests/`, `test_progs/tinybasic.c`, the BASIC programs, `test_progs/dhrystone/buffee_rt.c`), the documentation — is licensed
under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** ([`LICENSE`](https://github.com/nonarkitten/m68k/blob/main/LICENSE), <https://creativecommons.org/licenses/by-nc-sa/4.0/>): you may copy,
change and share it, with credit and under the same licence, **not for commercial purposes**. Files without a header are covered by the same licence; the older source files
say so in their headers.

The licence applies to what the Buffee Project wrote. The material below is not covered by it and keeps its own terms.

## In the repository, under their own terms

| what | where | origin | terms |
|---|---|---|---|
| MC68000 portable C interpreter, MC68000 opcode test suite and the image built from it | `golden/mcl68k.c`, `golden/mcl68k_testsuite.c`, `golden/mcl68k_test_image.h` | Ted Fried, MicroCore Labs (MCL68, MicroCoreLabs/Projects) | MIT; the text is in the header of `golden/mcl68k.c` and stays with every copy |
| CP15 and cache routines, start-up code, linker script | `platform/cp15.S`, `platform/cp15.h`, `bootloader/hal/cp15.s`, `bootloader/inc/cp15.h`, `bootloader/clib/init.s`, `bootloader/linker.lds` | Texas Instruments StarterWare | BSD 3-clause (in each file) |
| TPS65217 PMIC access; DDR3 / EMIF set-up | `bootloader/hal/power.c` (from `examples/beaglebone/demo/pmic.c`), `bootloader/hal/ddr_emif.c` (from `bootloader/src/armv7a/am335x/bl_platform.c`), both modified | Texas Instruments StarterWare | BSD 3-clause (notice in each file's header) |
| McSPI initialisation (`InitSPI`), the DMTimer1 functions, the I2C0 setup | `bootloader/hal/flash.c`, `dmtimer.c`, `i2c0.c` | libbbb, University of Applied Sciences Western Switzerland / Fribourg (`src/bbb/am335x_spi.c`, `am335x_dmtimer1.c`, `am335x_i2c.c`), modified | Apache 2.0 ([`LICENSES/Apache-2.0.txt`](https://github.com/nonarkitten/m68k/blob/main/LICENSES/Apache-2.0.txt)); the notice is in the file's header |
| XMODEM receiver | `bootloader/src/xmodem.c` | Georges Menie's xmodem.c (www.menie.org), restructured and modified | BSD 3-clause (in the file's header) |
| Dhrystone 2.1 benchmark (C version) | `test_progs/dhrystone/dhry.h`, `dhry_1.c`, `dhry_2.c`, unmodified | Reinhold P. Weicker, Siemens, 1988 | no licence text: Weicker distributed it freely on floppy and Usenet and asked for results to be reported with the conditions of the measurement; U-Boot, the Linux kernel, LLVM and others redistribute it. Provenance and checksums in [`test_progs/dhrystone/README.md`](https://github.com/nonarkitten/m68k/blob/main/test_progs/dhrystone/README.md) |

The records the translator is tuned with are *counts*, not code: the opcode histograms in `tools/data/profiles/` (Dhrystone, a Tiny BASIC sieve, a static census of Kickstart 3.1)
say how often each opcode word occurs.

## Not in the repository

* **Kickstart ROMs, Workbench disks, and disassemblies of them** are Commodore/Cloanto/Hyperion property. Buffee copies the ROM out of your own Amiga, the tools take ROM and
  disassembly paths as arguments, and `*.rom` and `local/` are git-ignored. `tools/study/rom_scan.py` counts opcodes in an IRA disassembly you make yourself.
* **Gordon Brandly's 68000 Tiny BASIC** ("freely distributed for personal use only") is not distributed. The tests run `test_progs/tinybasic.c` instead, an interpreter written
  for this project.
* **SysInfo** (Nic Wilson Software, shareware), whose results the README quotes, is run from its own disk and is not included.
* **Inputs of optional tests, which have no licence we can pass on:** `tests/data/corpus_data.h` (programs from flype44/M68K, made by `tools/data/corpus.py`),
  `tests/data/doynax_data.h` (the Doynamite68k depacker by Johan Forslöf and a demo's data, made by `tools/data/doynax_pairs.py --depack`), the `lz4w` decompressor that
  `tools/data/corpus/lz4w.py` converts. They are git-ignored; the tests that need them are not part of `make test`.
* **Tools** used but not distributed: capstone (BSD), Unicorn (GPL v2, used as a library by the checks), numpy (BSD), pyserial (BSD), xmodem (MIT), the Saleae automation API, vasm,
  `m68k-elf-gcc` (builds `tests/data/kcmp_data.h`, `tinybasic_image.h` and `dhrystone_image.h`; those images use no library code), the Arm GNU toolchain.

## How it is checked

`tools/audit` compares every source file of the tree, and every source blob in the git history, with the sources the code might have come from: other 68000 emulators for ARM, libbbb,
TI StarterWare, U-Boot (the AM33xx and OMAP directories), Georges Menie's printf and xmodem, and mpaland's printf. The comparison is of 12-token runs of the code, with comments, layout
and tables of constants ignored; a second comparison of the wording of the comments finds ports that changed the register syntax and so escape the first. A run of 20 or more tokens, or a file
with six or more shared comment phrases, is read by a person. What remains is the third-party code listed above with its notices, single lines of idiom (an `mrc p15` access, a loop
header), and architecture constants (processor mode numbers, condition-code names).

The upstream sources are not kept here: `tools/audit/fetch_corpora.sh` fetches them into `local/corpora/`, `tools/audit/shingle.py` does the comparison, so it can be repeated before
a release ([tools.md](Tools)).

## Passing it on

* Keep `LICENSE`, `NOTICE`, `LICENSES/`, the headers of the third-party files above, and this page with any copy of the sources.
* A binary distribution (the Buffee bootloader and Kickstart bundle in `build/firmware/`) contains code under the BSD licence of Texas Instruments and the Apache licence of libbbb;
  both ask for their notices to accompany binaries. Ship `NOTICE` and `LICENSES/Apache-2.0.txt` with them.
* Commercial use of anything under CC BY-NC-SA needs the author's written permission. The third-party files above are not restricted that way; see their own terms.


---
*This page is generated from [`docs/third-party.md`](https://github.com/nonarkitten/m68k/blob/main/docs/third-party.md); edit it there.*
