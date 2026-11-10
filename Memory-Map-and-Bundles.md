# Memory map and bundles

The Buffee board has 512 MB of DDR3, at physical addresses `0x80000000-0x9FFFFFFF`. The top of it holds everything PJIT needs and is out of the guest's reach; the rest is the guest's
RAM. This page shows the layout, what the guest sees, and how the PJIT image gets into place.

## The DRAM

| range | size | what |
|---|---|---|
| `0x80000000 - 0x9EFFFFFF` | up to 495 MB | the guest's RAM pool: the guest's RAM regions are backed by consecutive megabytes of it |
| `0x9EFFF800 -` | 2 KB | the slot cache's tags |
| `0x9F000000 - 0x9F3FFFFF` | 4 MB | the slot cache (`DR_CACHE_BYTES`) |
| `0x9F5FFC00 -` | | diagnostics ring ("crumbs"), boot information (`0x9F5FFF00`) and the mailbox (`0x9F5FFFF0`) that the bootloader hands to the payload |
| `0x9F600000 - 0x9FBFFFFF` | 6 MB | the PJIT image (`platform/buffee/pjit_dram.ld`): code, tables, block ring and counters, a 64 KB stack |
| `0x9FE00000 - 0x9FEFFFFF` | 1 MB | the MapROM megabyte: the Kickstart image sits at its offset inside the megabyte behind guest `$F00000-$FFFFFF`; the rest reads 0xFF |

During loading the bootloader also uses `0x90000000` for the bundle as received and `0x91000000` as the unpacker's scratch; both are in the guest's pool and free at that time.

The image is about 4.9 MB: 46 KB of code, 4.5 MB of tables (the dispatch and offset tables 2.4 MB, the block translator's tables 1.9 MB, the shared routines) and about 0.35 MB of
bss. Without the block translator (`--interp`: interpreter and slot cache) it is 2.7 MB. The bundle's destination addresses are absolute, so moving the image means re-linking and
re-packing it.

## What the guest sees

The platform builds the guest's address space with 1 MB sections (`platform/buffee/buffee.c`):

* **`$000000-$FFFFFF`**: the Amiga's 24-bit address space, reached through the GPMC window (device memory, 16-bit accesses only); it repeats at `$1000000-$1FFFFFF`, as a 68000's
  address lines would. Code here is interpreted.
* **The guest's RAM regions**: up to four, from the settings, 1 MB aligned, power-of-two sizes. Code in a region is translated unless the region is flagged as bus RAM.
* **The MapROM megabyte** at `$F00000-$FFFFFF`: translated code reads the ROM from DRAM at full speed.
* **Everything else faults**, so a wild guest access is a bus error and not a write into a peripheral. The host's own peripherals are mapped only where the platform needs them.

## The bundle

The PJIT image is shipped as an **LZTB bundle**: the tables and code cut into parts of at most 1 MB, each stored as bytes sorted into planes (the best of plain, 4, 8 or 16 planes)
and LZ4-compressed. `tools/pack/lzt_elf.py` makes it from a linked image; `pjit/lzt.s` unpacks it with NEON. The whole image of 4.9 MB packs to about 230 KB, which unpacks in
about 40 ms.

> Loading, as the bootloader does it: `lzt_neon_enable()`, then `lztb_load(bundle, 0, scratch)` puts each part at its link address (the scratch buffer needs 1 MB plus 16 bytes);
> the bss is zeroed, the data cache is cleaned and the instruction cache invalidated; VBAR is set to `0x9F600000`, where the image's vector table is the first thing in `.text`; and the
> entry point (the image base, whose reset vector branches to `_start`) is called.


---
*This page is generated from [`docs/buffee/BUFFEE_MAP.md`](https://github.com/nonarkitten/m68k/blob/main/docs/buffee/BUFFEE_MAP.md); edit it there.*
