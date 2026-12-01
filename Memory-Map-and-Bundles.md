The Buffee board has 512 MB of DDR3, at physical addresses `0x80000000-0x9FFFFFFF`. The top of it holds everything PJIT needs; the rest is the guest's RAM. The guest's address is
the ARM's virtual address, so PJIT keeps its own memory and the SoC's peripherals at virtual addresses that 68000 software does not use (`$1B000000-$1FFFFFFF`). This page shows the
layout, what the guest sees, and how the PJIT image gets into place.

## The DRAM

Physical addresses. Everything PJIT keeps in the DDR lies in its top 16 MB, from `0x9F000000` up, where PJIT sees each byte at the same place `0x80000000` lower
(`BUFFEE_DDR()` in `platform/buffee/buffee.h`); the 496 MB below are the guest's.

| range | size | what |

| `0x80000000 - 0x9EFFFFFF` | up to 496 MB | the guest's RAM pool: the guest's RAM regions are backed by consecutive megabytes of it |
| `0x9F000000 - 0x9F3FFFFF` | 4 MB | the slot cache (`DR_CACHE_BYTES`; its tags are in the image) |
| `0x9F400000 - 0x9F4FFFFF` | 1 MB | where an image sent through the control page waits to be checked and written ([BUFFEE_CLI.md](Settings-from-AmigaOS)) |
| `0x9F500000 - 0x9F5EFFFF` | 960 KB | the write-detection tables: about 10 KB per translated guest megabyte, room for 95 |
| `0x9F5F0000 -` | 256 bytes | the request page: flash and settings work asked of the bootloader by a debugger ([BOOT_SEQUENCE.md](Boot-Sequence)) |
| `0x9F5FFC00 -` | | diagnostics ring ("crumbs"), boot information (`0x9F5FFF00`) and the mailbox (`0x9F5FFFF0`) that the bootloader hands to the payload |
| `0x9F600000 - 0x9FDFFFFF` | 8 MB | the PJIT image (`platform/buffee/pjit_dram.ld`): code, tables, block ring and counters, a 64 KB stack, the bridge page table |
| `0x9FE00000 - 0x9FEFFFFF` | 1 MB | the MapROM megabyte: the Kickstart image sits at its offset inside the megabyte behind guest `$F00000-$FFFFFF`; the rest reads 0xFF |
| `0x9FF00000 - 0x9FFFFFFF` | 1 MB | free |

During loading the bootloader also uses `0x90000000` for the bundle as received and `0x91000000` as the unpacker's scratch; both are in the guest's pool and free at that time.

The image is about 5.4 MB: about 50 KB of code, 4.7 MB of tables (the dispatch and offset tables 2.4 MB, the block translator's tables with their flag-liveness
variants 2.2 MB, the shared routines) and about 0.7 MB of bss. Without the block translator (`--interp`: interpreter and slot cache) it is 2.7 MB. The bundle's destination addresses are absolute, so moving the image means re-linking and
re-packing it. The image is linked at its virtual address and packed at its physical one.

## What the guest sees

The platform builds the guest's address space with 1 MB sections (`platform/buffee/buffee.c`). Nothing the guest sees is executable by the ARM: its code is 68000 code.

* **`$000000-$FFFFFF`**: the Amiga's 24-bit address space, reached through the GPMC window at physical `0x02000000` (device memory, 16-bit accesses only). Code here is interpreted.
* **The guest's RAM regions**: up to four, from the settings, 1 MB aligned, power-of-two sizes. Code in a region is translated unless the region is flagged as bus RAM.
* **The MapROM megabyte** at `$F00000-$FFFFFF`: translated code reads the ROM from DRAM at full speed. Its lower half is always the board's DRAM: the resident tag that adds
  the fast RAM at `$F00100`, the resident `buffee` command at `$F01000`, and the read-only **control page** at `$F7F000`, through which the `buffee` command talks to PJIT ([BUFFEE_CLI.md](Settings-from-AmigaOS)).
* **The 24-bit repeat**: a 68000 has 24 address lines, so every further 16 MB of the 4 GB repeats the first 16 MB, and a pointer whose top byte carries flags (the Mac's handle
  bits, AmigaBASIC) reaches the same memory as on the real machine. Address arithmetic past 16 MB wraps the same way.

The only exception is the platform's own megabytes, the one place the repeat breaks:

| virtual | what |

| `0x1B000000 - 0x1BFFFFFF` | the Amiga's 16 MB through the GPMC window again: how an emulated access reaches the bus |
| `0x1C000000 - 0x1C8FFFFF` | the SoC's peripherals, one megabyte each: boot ROM and OCMC RAM, L4_WKUP, L4_PER, the GPMC's registers (`BUFFEE_IO()`) |
| `0x1C900000 - 0x1C9FFFFF` | the custom chips, writable while the guest's own mapping of them is traced |
| `0x1CA00000 - 0x1CFFFFFF` | the write-detection tables |
| `0x1EE00000 - 0x1FFFFFFF` | the top of the DDR (the table above); the benchmarks' image (`bench_dram.ld`), whose bss starts at `0x1D700000`, maps the DDR from `0x1D000000` |

Their top byte, `$1B-$1F`, has only bits that no known 68000 software uses as flags (the Mac's are bits 31-29; arithmetic gives `$01`, `$FE`, `$FF`).

## The bundle

The PJIT image is shipped as an **LZTB bundle**: the tables and code cut into parts of at most 1 MB, each stored as bytes sorted into planes (the best of plain, 4, 8 or 16 planes)
and LZ4-compressed. `tools/pack/lzt_elf.py` makes it from a linked image; `pjit/lzt.s` unpacks it with NEON. The whole image of 4.9 MB packs to about 230 KB, which unpacks in
about 40 ms.

> Loading, as the bootloader does it: `lzt_neon_enable()`, then `lztb_load(bundle, 0, scratch)` puts each part at its load address (the scratch buffer needs 1 MB plus 16 bytes);
> the data cache is cleaned and the instruction cache invalidated; and the entry point (the image base, `0x9F600000`, whose reset vector branches to `_start`) is called.
> `_start` runs at the physical address only long enough to save the bootloader's state and switch to a bridge page table: the bootloader's DDR where it is and where the image is
> linked, and the peripherals. It then continues at the linked address, sets VBAR to `0x1F600000` (the vector table is the first thing in `.text`), zeroes the bss, and builds the
> platform's own table, which it switches to with the MMU on. The way back to the bootloader goes through the bridge table again.

