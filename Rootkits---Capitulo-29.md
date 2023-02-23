Allocating Kernel Memory

In this section I'll describe a set of core functions and macros used to allocate and deallocate kernel memory. We'll put these functions to use later on, when we explicitly solve the problem outlined above.
The malloc Function

The malloc function allocates a specified number of bytes of memory in kernel space. If successful, a kernel virtual address (that is suitably aligned for storage of any data object) is returned. If an error is encountered, NULL is returned instead.

Here is the function prototype for malloc:

#include <sys/types.h>
#include <sys/malloc.h>

void *
malloc(unsigned long size, struct malloc_type *type, int flags);

The following is a brief description of each parameter.

size

    This specifies the amount of uninitialized kernel memory to allocate.
type

    This parameter is used to perform statistics on memory usage and for basic sanity checks. (Memory statistics can be viewed by running the command vmstat -m.) Typically, I'll set this parameter to M_TEMP, which is the malloc_type for miscellaneous temporary data buffers.

Note

For more on struct malloc_type, see the malloc(9) manual page.

flags

    This parameter further qualifies malloc's operational characteristics. It can be set to any of the following values:

    M_ZERO

        This causes the allocated memory to be set to zero.
    M_NOWAIT

        This causes malloc to return NULL if the allocation request cannot be fulfilled immediately. This flag should be set when calling malloc in an interrupt context.
    M_WAITOK

        This causes malloc to sleep and wait for resources if the allocation request cannot be fulfilled immediately. If this flag is set, malloc cannot return NULL.

Either M_NOWAIT or M_WAITOK must be specified.
The MALLOC Macro

For compatibility with legacy code, the malloc function is called with the MALLOC macro, which is defined as follows:

#include <sys/types.h>
#include <sys/malloc.h>

MALLOC(space, cast, unsigned long size, struct malloc_type *type, int flags);

This macro is functionally equivalent to:

(space) = (cast)malloc((u_long)(size), type, flags)

The free Function

To deallocate kernel memory that was previously allocated by malloc, call the free function.

#include <sys/types.h>
#include <sys/malloc.h>

void
free(void *addr, struct malloc_type *type);

Here, addr is the memory address returned by a previous malloc call, and type is its associated malloc_type.
The FREE Macro

For compatibility with legacy code, the free function is called with the FREE macro, which is defined as follows:

#include <sys/types.h>
#include <sys/malloc.h>

FREE(void *addr, struct malloc_type *type);

This macro is functionally equivalent to:

free((addr), type)

Note

At some point in 4BSD's history, part of its malloc algorithm was inline in a macro, which is why there is a MALLOC macro in addition to a function call.[[1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch05s04.html#ftn.CHP-5-FN-1)] However, FreeBSD's malloc algorithm is just a function call. Thus, unless you are writing legacy-compatible code, the use of the MALLOC and FREE macros is discouraged.
Example

Listing 5-4 shows a system call module designed to allocate kernel memory. The system call is invoked with two arguments: a long integer containing the amount of memory to allocate and a long integer pointer to store the returned address.

#include <sys/types.h>
#include <sys/param.h>
#include <sys/proc.h>
#include <sys/module.h>
#include <sys/sysent.h>
#include <sys/kernel.h>
#include <sys/systm.h>
#include <sys/malloc.h>

struct kmalloc_args {
        unsigned long size;
        unsigned long *addr;
};

/* System call to allocate kernel virtual memory. */
static int
kmalloc(struct thread *td, void *syscall_args)
{
        struct kmalloc_args *uap;
        uap = (struct kmalloc_args *)syscall_args;

        int error;
        unsigned long addr;

        ❶MALLOC(addr, unsigned long, uap->size, M_TEMP, M_NOWAIT);
        ❷error = copyout(&addr, uap->addr, sizeof(addr));

        return(error);
}

/* The sysent for the new system call. */
static struct sysent kmalloc_sysent = {
        2,                      /* number of arguments */
        kmalloc                 /* implementing function */
};

/* The offset in sysent[] where the system call is to be allocated. */
static int offset = NO_SYSCALL;
/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;

        switch (cmd) {
        case MOD_LOAD:
                uprintf("System call loaded at offset %d.\n", offset);
                break;

        case MOD_UNLOAD:
                uprintf("System call unloaded from offset %d.\n", offset);
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }

        return(error);
}

SYSCALL_MODULE(kmalloc, &offset, &kmalloc_sysent, load, NULL);

Listing 5-4: kmalloc.c

As you can see, this code simply ❶ calls the MALLOC macro to allocate uap->size amount of kernel memory, and then ❷ copies out the returned address to user space.

Listing 5-5 is the user space program designed to execute the system call above.

#include <stdio.h>
#include <sys/syscall.h>
#include <sys/types.h>
#include <sys/module.h>

int
main(int argc, char *argv[])
{
        int syscall_num;
        struct module_stat stat;

        unsigned long addr;

        if (argc != 2) {
                printf("Usage:\n%s <size>\n", argv[0]);
                exit(0);
        }

        stat.version = sizeof(stat);
        modstat(modfind("kmalloc"), &stat);
        syscall_num = stat.data.intval;
        syscall(syscall_num, (unsigned long)atoi(argv[1]), &addr);
        printf("Address of allocated kernel memory: 0x%x\n", addr);

        exit(0);
}

Listing 5-5: interface.c

This program uses the modstat/modfind approach (described in [Chapter 1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01.html)) to pass the first command-line argument to kmalloc; this argument should contain the amount of kernel memory to allocate. It then outputs the kernel virtual address where the recently allocated memory is located.

[[1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch05s04.html#CHP-5-FN-1)] 1 John Baldwin, personal communication, 2006–2007.