"Hello, world!"

You now know enough to write your first KLD. Listing 1-1 is a complete "Hello, world!" module.

#include <sys/param.h>
#include <sys/module.h>
#include <sys/kernel.h>
#include <sys/systm.h>

/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;

        switch (cmd) {
        case MOD_LOAD:
                uprintf("Hello, world!\n");
                break;

        case MOD_UNLOAD:
                uprintf("Good-bye, cruel world!\n");
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }

        return(error);

}

/* The second argument of DECLARE_MODULE. */
static moduledata_t hello_mod = {
        "hello",        /* module name */
        load,           /* event handler */
        NULL            /* extra data */

};

DECLARE_MODULE(hello, hello_mod, SI_SUB_DRIVERS, SI_ORDER_MIDDLE);

Listing 1-1: hello.c

As you can see, this module is simply a combination of the sample event handler function from [Module Event Handler](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01.html#module_event_handler) and a filled-out DECLARE_MODULE macro.

To compile this module, you can use the system Makefile[[3](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html#ftn.CHP-1-FN-3)] bsd.kmod.mk. Listing 1-2 shows the complete Makefile for hello.c.

KMOD=   hello           # Name of KLD to build.
SRCS=   hello.c         # List of source files.

.include <bsd.kmod.mk>

Listing1-2: Makefile
Note

Throughout this book, we'll adapt this Makefile to compile every KLD by filling out KMOD and SRCS with the appropriate module name and source listing(s), respectively.

Now, assuming the Makefile and hello.c are in the same directory, simply type make and (if we haven't botched anything) the compilation should proceed—very verbosely—and produce an executable file named hello.ko, as shown here:

$ make
Warning: Object directory not changed from original /usr/home/ghost/hello
@ -> /usr/src/sys
machine -> /usr/src/sys/i386/include
cc -O2 -pipe -funroll-loops -march=athlon-mp -fno-strict-aliasing -Werror -D_
KERNEL -DKLD_MODULE -nostdinc -I-   -I. -I@ -I@/contrib/altq -I@/../include -
I/usr/include -finline-limit=8000 -fno-common  -mno-align-long-strings -mpref
erred-stack-boundary=2  -mno-mmx -mno-3dnow -mno-sse -mno-sse2 -ffreestanding
 -Wall -Wredundant-decls -Wnested-externs -Wstrict-prototypes  -Wmissing-prot
otypes -Wpointer-arith -Winline -Wcast-qual  -fformat-extensions -std=c99 -c
hello.c
ld  -d -warn-common -r -d -o hello.kld hello.o
touch export_syms
awk -f /sys/conf/kmod_syms.awk hello.kld  export_syms | xargs -J% objcopy % h
ello.kld
ld -Bshareable  -d -warn-common -o hello.ko hello.kld
objcopy --strip-debug hello.ko
$ ls -F
@@           export_syms  hello.kld    hello.o
Makefile     hello.c      hello.ko*    machine@

You can load and unload hello.ko with the kldload(8) and kldunload(8) utilities,[[4](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html#ftn.CHP-1-FN-4)] as shown below:

$ sudo kldload ./hello.ko
Hello, world!
$ sudo kldunload hello.ko
Good-bye, cruel world!

Excellent—you have successfully loaded and unloaded code into a running kernel. Now, let's try something a little more advanced.

[[3](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html#CHP-1-FN-3)] 3 A Makefile is used to simplify the process of converting a file or files from one form to another by describing the dependencies and build scripts for a given output. For more on Makefiles, see the make(1) manual page.

[[4](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html#CHP-1-FN-4)] 4 With a Makefile that includes <bsd.kmod.mk>, you can also use make load and make unload to load and unload the module once you have built it.