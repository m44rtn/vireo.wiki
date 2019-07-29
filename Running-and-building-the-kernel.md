> Note: This is the wiki for Vireo I, which is an older unsupported version of the Vireo kernel. The statements in this wiki may not always be correct. **For up-to-date documentation, you may wish to read the Vireo refman in the root of the repository on the VireoII branch.**

What you'll need to run the kernel without building it:

* birdos.iso

* virtualbox

* FreeDOS 1.2 (install iso)

What you'll need to build:

* Xenops

* MAKE

* GCC

* NASM

* xorriso

* mkisofs

* grub-pc

* virtualbox

* FreeDOS 1.2 (install iso)

The current makefile assumes you have Linux, though it is of course possible to port it to your specific platform. 

### Setup
Make a new virtual machine in virtualbox with an ATA/IDE storage controller. Make sure the machine can use at least 128 MB of RAM to make GRUB happy. Make sure that the primary or secondary IDE master device is a 2 GiB virtual harddrive and that either the primary or secondary IDE master device is a cd-rom device.

Install FreeDOS 1.2 on the virtual machine, follow the instructions in the setup but make sure the drive is formatted as FAT32.

When FreeDOS is done installing, reboot and insert test_setup.iso (which you can find in the SETUP folder) and run main.bat. Main.bat will install some modules used by the kernel.

### Running the kernel
You can now insert birdos.iso and test the thing out.

### Building the kernel
run 'make kernel' in a terminal, it will build the kernel.