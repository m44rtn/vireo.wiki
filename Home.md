# Overview

> Note: This is the wiki for Vireo I, which is an older unsupported version of the Vireo kernel. The statements in this wiki may not always be correct. **For up-to-date documentation, you may wish to read the Vireo refman in the root of the repository on the VireoII branch.**

## What is Vireo?

Vireo is the kernel which powers the BirdOS project. BirdOS will be an open source operating system written from scratch in C and Assembly for learning purposes. It will have a GUI (which is called Bluebird), it will support the multitasking of apps and above all it should be fast (eventually).

## Specifications 

Although the kernel hasn't been released yet, here are some of the specifications...

* While the kernel itself is only 50 KiB, the kernel itself needs 4 MiB of RAM to run by design. The default bootloader is GRUB, which needs 128 MiB to run. If you know a better loader (which is easy to use), please let me know!

* An x86 CPU (Pentium P5+)

* The kernel only runs with a BIOS (UEFI isn't supported yet)


## Contact
Website: [https://feathercode.github.io/BirdOS.html](https://feathercode.github.io/BirdOS.html)

Email: [birdos.2015@gmail.com](mailto:birdos.2015@gmail.com)
