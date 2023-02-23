Linker Files and Modules

Before wrapping up this chapter, let's take a brief look at the kldstat(8) command, which displays the status of any files dynamically linked into the kernel.

$ kldstat
Id Refs Address    Size     Name
 1    4 0xc0400000 63070c   kernel
 2   16 0xc0a31000 568dc    acpi.ko
 3    1 0xc1e8b000 2000     hello.ko

In the above listing, three "modules" are loaded: the kernel (kernel), the ACPI power-management module (acpi.ko), and the "Hello, world!" module (hello.ko) that we developed in ["Hello, world!"](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html).

Running the command kldstat -v (for more verbose output) gives us the following:

$ kldstat -v
Id Refs Address    Size     Name
 1    4 0xc0400000 63070c   kernel
        Contains modules:
                Id Name
                18 xpt
                19 probe
                20 cam
. . .
 3    1 0xc1e8b000 2000     hello.ko
        Contains modules:
                Id Name
                367 hello

Note that kernel contains multiple "submodules" (xpt, probe, and cam). This brings us to the real point of this section. In the preceding output, kernel and hello.ko are technically linker files, and xpt, probe, cam, and hello are the actual modules. This means that the arguments(s) for kldload(8) and kldunload(8) are actually linker files, not modules, and that for every module loaded into the kernel, there is an accompanying linker file. (This point will come into play when we discuss hiding KLDs.)
Note

For our purposes, think of a linker file as an usher (or escort) for one or more kernel modules, guiding them into kernel space.