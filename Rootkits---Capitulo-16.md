Chapter 3. DIRECT KERNEL OBJECT MANIPULATION

All operating systems store internal record-keeping data within main memory, usually as objects—that is, structures, queues, and the like. Whenever you ask the kernel for a list of running processes, open ports, and so on, this data is parsed and returned. Because this data is stored in main memory, it can be manipulated directly; there is no need to install a call hook to redirect control flow. This technique is commonly referred to as Direct Kernel Object Manipulation (DKOM) (Hoglund and Butler, 2005).

Before I get into this topic, however, let's look at how kernel data is stored in a FreeBSD system.
Kernel Queue Data Structures

In general, a lot of interesting information is stored as a queue data structure (also known as a list) inside the kernel. One example is the list of loaded linker files; another is the list of loaded kernel modules.

The header file <sys/queue.h> defines four different types of queue data structures: singly-linked lists, singly-linked tail queues, doubly-linked lists, and doubly-linked tail queues. This file also contains 61 macros for declaring and operating on these structures.

The following five macros are the basis for DKOM with doubly-linked lists.
Note

The macros for manipulating singly-linked lists, singly-linked tail queues, and doubly-linked tail queues are not discussed because they are in effect identical to the ones shown below. For details on the use of these macros, see the queue(3) manual page.
The LIST_HEAD Macro

A doubly-linked list is headed by a structure defined by the LIST_HEAD macro. This structure contains a single pointer to the first element on the list. The elements are doubly-linked so that an arbitrary element can be removed without traversing the list. New elements can be added to the list before an existing element, after an existing element, or at the head of the list.

The following is the LIST_HEAD macro definition:

#define LIST_HEAD(name, type)                                           \
struct name {                                                           \
        struct type *lh_first;  /* first element */                     \
}

In this definition, name is the name of the structure to be defined, and type specifies the types of elements to be linked into the list.

If a LIST_HEAD structure is declared as follows:

LIST_HEAD(HEADNAME, TYPE) head;

then a pointer to the head of the list can later be declared as:

struct HEADNAME *headp;

The LIST_HEAD_INITIALIZER Macro

The head of a doubly-linked list is initialized by the LIST_HEAD_INITIALIZER macro.

#define LIST_HEAD_INITIALIZER(head)                                     \
        { NULL }

The LIST_ENTRY Macro

The LIST_ENTRY macro declares a structure that connects the elements in a doubly-linked list.

#define LIST_ENTRY(type)                                                \
struct {                                                                \
        struct type *le_next;   /* next element */                      \
        struct type **le_prev;  /* address of previous element */       \
}

This structure is referenced during insertion, removal, and traversal of the list.
The LIST_FOREACH Macro

A doubly-linked list is traversed with the LIST_FOREACH macro.

#define LIST_FOREACH(var, head, field)                                  \
        for ((var) = LIST_FIRST((head));                                \
            (var);                                                      \
            (var) = LIST_NEXT((var), field))

This macro traverses the list referenced by head in the forward direction, assigning each element in turn to var. The field argument contains the structure declared with the LIST_ENTRY macro.
The LIST_REMOVE Macro

An element on a doubly-linked list is decoupled with the LIST_REMOVE macro.

#define LIST_REMOVE(elm, field) do {                                    \
        if (LIST_NEXT((elm), field) != NULL)                            \
                LIST_NEXT((elm), field)->field.le_prev =             \
                    (elm)->field.le_prev;                            \
        *(elm)->field.le_prev = LIST_NEXT((elm), field);             \
} while (0)

Here, elm is the element to be removed, and field contains the structure declared with the LIST_ENTRY macro.