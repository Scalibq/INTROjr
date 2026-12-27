# INTROjr
Reverse-engineering INTROjr and converting it into a cartridge

INTROjr is a demo for the PCjr, released in 2013 by Hornet: https://www.pouet.net/prod.php?which=61547
Original code by Trixter.
Music and graphics by Phoenix.

In 2015, NewRisingSun released a version that was patched to work on various Tandy 1000 models: http://www.vintage-computer.com/vcforum/showthread.php?50324-IntroJR-demo-modified-to-work-properly-on-Tandy-1000s

This version puts the PCjr and Tandy 1000 routines together in a single binary, cuts down the size so it can run on an unexpanded 128k PCjr under DOS, and also offers booter and cartridge formats. The cartridge gives the best performance, as the ROM does not suffer from waitstates. The cartridge should also work on unexpanded 64k PCjr models, with no floppy drive.

Folders:
bin: Contains the binaries for DOS (COM file), booter disk image (IMG file) and cartridge ROM image (JRC file).
src: Contains the disassembled and modified source code and build scripts to generate all the binaries.
tools: Some additional DOS binaries and cartridge ROM images that were generated to debug, optimize and fine-tune the rasterbars on real hardware.


Full write-up available at https://scalibq.wordpress.com/2026/12/27/reversing-introjr-less-is-more/
