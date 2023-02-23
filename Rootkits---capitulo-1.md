The simplest way to introduce code into a running kernel is through a loadable kernel module (LKM), which is a kernel subsystem that can be loaded and unloaded after bootup, allowing a system administrator to dynamically add and remove functionality from a live system. This makes LKMs an ideal platform for kernel-mode rootkits. In fact, the vast majority of modern rootkits are simply LKMs.
Note

In FreeBSD 3.0, substantial changes were made to the kernel module subsystem, and the LKM Facility was renamed the Dynamic Kernel Linker (KLD) Facility. Subsequently, the term KLD is commonly used to describe LKMs under FreeBSD.

In this chapter we'll discuss LKM (that is, KLD) programming within FreeBSD for programmers new to kernel hacking.
Note

Throughout this book, the terms device driver, KLD, LKM, loadable module, and module are all used interchangeably.
Module Event Handler

Whenever a KLD is loaded into or unloaded from the kernel, a function known as the module event handler is called. This function handles the initialization and shutdown routines for the KLD. Every KLD must include an event handler.[[1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01.html#ftn.CHP-1-FN-1)] The prototype for the event handler function is defined in the <sys/module.h> header as follows:

typedef int (*modeventhand_t)(module_t, int /* modeventtype_t */, void *);

where module_t is a pointer to a module structure and modeventtype_t is defined in the <sys/module.h> header as follows:

typedef enum modeventtype {
        MOD_LOAD,       /* Set when module is loaded. */
        MOD_UNLOAD,     /* Set when module is unloaded. */
        MOD_SHUTDOWN,   /* Set on shutdown. */
        MOD_QUIESCE     /* Set on quiesce. */
} modeventtype_t;

Here is an example of an event handler function:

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

This function will print "Hello, world!" when the module loads, "Good-bye, cruel world!" when it unloads, and will return with an error (EOPNOTSUPP)[[2](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01.html#ftn.CHP-1-FN-2)] on shutdown and quiesce.