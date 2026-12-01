## **INTRODUCTION**

* [A Brief bit of Background](A-Brief-bit-of-Background)
Short history of threading and the principles behind PJIT

## **USING IT**

*  [Building and testing](Building-and-Testing) 
-- Prerequisites, every `make` target, variants and knobs, where output goes 
* [Bring-up over UART](Bring-up-over-UART) 
-- A virgin Buffee to a booting Amiga: cables, firmware, flash, settings, first boot, troubleshooting 
* [Bring-up over JTAG](Bring-up-over-JTAG) 
-- A virgin Buffee to a booting Amiga using only a JTAG: cables, firmware, flash, settings, first boot, troubleshooting 
*  [Repository map](Repository-Map) 
-- What each directory holds, how an instruction becomes ARM code, "where do I find ..." 
*  [Tools](Tools) 
-- Every script and program under `tools/`, one line each, by group 
*  [Tests](Tests) 
-- The three test families (QEMU, BeagleBone, board) and what each test checks 
*  [Third-party material](Third-Party-Material) 
-- What is borrowed, under which terms, and how that was checked 

## **HOW PJIT WORKS**
* [How PJIT works](How-PJIT-Works) 
-- The idea, the machine model, the tables 
*  [Tiered execution](Tiered-Execution) 
-- Interpreter, slot cache and blocks; how code moves up; interrupts; build switches 
*  [Blocks](Blocks) 
-- The optimised tier: formation, the ring, chaining, calls, interrupts and faults 
*  [The table generator](Table-Generator) 
-- How `tools/gen` produces the tables and how it is checked 
*  [What things cost on the Cortex-A8](Cortex-A8-Costs) 
-- The timings the design is shaped by 

## **THE BUFFEE BOARD**
*  [The Amiga bus interface](Bus-Interface) 
--The GPMC, the GreenPAK and the PRU; a bus cycle; what it costs 
*  [How the board boots](Boot-Sequence) 
-- ROM, bootloader, MapROM, PJIT bundle, Kickstart; the flash layout; the settings 
*  [Memory map and bundles](Memory-Map-and-Bundles) 
-- Where PJIT lives in DRAM, what the guest sees, the bundle format 
* [Bus arbitration](Bus-Arbitration) 
-- How DMA masters ought to share the bus (not built) 
*  [The `buffee` command](Settings-from-AmigaOS) 
-- How settings ought to be changed from AmigaOS (not built) 
*  [The bootloader](Bootloader) 
-- What it is made of and how to build it 
*  [BeagleBone Black](BeagleBone) 
-- Running images on the benchmarking host 

## **TESTING**

*  [Golden oracle](Golden-Oracle) 
-- Ted Fried's 68000 core as a reference, and his test suite 

## **PROGRESS**
*  [History](History) 
-- How the project got here: a summary, the dated log of findings and decisions, the measurement notebook 
*  [Plan](Plan) 
-- What is still to be done, and the problems in the way 