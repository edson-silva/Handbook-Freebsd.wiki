The DECLARE_MODULE Macro

When a KLD is loaded (by the kldload(8) command, described in ["Hello, world!"](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s03.html)), it must link and register itself with the kernel. This can be easily accomplished by calling the DECLARE_MODULE macro, which is defined in the <sys/module.h> header as follows:

#define DECLARE_MODULE(name, data, sub, order)                          \
        MODULE_METADATA(_md_##name, MDT_MODULE, &data, #name);          \
        SYSINIT(name##module, sub, order, module_register_init, &data)  \
        struct __hack

Here is a brief description of each parameter :

name

    This specifies the generic module name, which is passed as a character string.
data

    This parameter specifies the official module name and event handler function, which is passed as a moduledata structure. struct moduledata is defined in the <sys/module.h> header as follows:

    typedef struct moduledata {
            const char      *name;          /* module name */
            modeventhand_t  evhand;         /* event handler */
            void            *priv;          /* extra data */
    } moduledata_t;

sub

    This specifies the system startup interface, which identifies the module type. Valid entries for this parameter can be found in the <sys/kernel.h> header within the sysinit_sub_id enumeration list.

    For our purposes, we'll always set this parameter to SI_SUB_DRIVERS, which is used when registering a device driver.
order

    This specifies the KLD's order of initialization within the subsystem. You'll find valid entries for this parameter in the <sys/kernel.h> header within the sysinit_elem_order enumeration list.

    For our purposes, we'll always set this parameter to SI_ORDER_MIDDLE, which will initialize the KLD somewhere in the middle.