> Note: This is the wiki for Vireo I, which is an older unsupported version of the Vireo kernel. The statements in this wiki may not always be correct. **For up-to-date documentation, you may wish to read the Vireo refman in the root of the repository on the VireoII branch.**

## Memory

The kernel uses physical memory management to allocate memory. Paging will be supported at some point in the future.

The kernel is loaded at 2 MiB and loads any additional modules and drivers in those first two available Mibibytes. The kernel then reserves 1 MiB for itself to grow (meaning, when the kernel binary grows bigger because of code updates) and starts allocating additional kernel data at 3MiB.

It does not support PAE (Physical Address Extension) which means the max. supported memory size is 4 GiB.

## Supported start-up conditions

Right now, the kernel does not support a lot of hardware. Because of this, it is very picky about its start-up conditions. 

Supported hardware: 

* ATA harddrives
* Keyboard
* Basic screen (supports only 80x25 resolution) until VESA/VBE is supported

The kernel only supports the FAT32 file system (there are plans to support more) and needs GRUB for its memory detection. The kernel does not support UEFI yet, which means it can only run on a system with a legacy BIOS.