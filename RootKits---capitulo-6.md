<div class="titlepage"><div><div><h1 class="title">Character Device Modules</h1></div></div></div><p><span class="emphasis"><em>Character device modules</em></span> are KLDs that create or install a character device. In FreeBSD, a <span class="emphasis"><em>character device</em></span>
 is the interface for accessing a specific device within the kernel. For
 example, data is read from and written to the system console via the 
character device /dev/console.<a id="IDX-CHP-1-0082" class="indexterm"></a><a id="IDX-CHP-1-0080" class="indexterm"></a><a id="IDX-CHP-1-0081" class="indexterm"></a></p><div class="note" title="Note"><h3 class="title">Note</h3><p>In <a class="xref" href="https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch04.html" title="Chapter 4. KERNEL OBJECT HOOKING">Chapter 4</a> you'll be writing rootkits that hack the existing character devices on the system. Thus, this section serves as a primer.</p></div><p>There are three items that are unique to each character device module: a <code class="literal">cdevsw</code> structure, the character device functions, and a device registration routine. We'll discuss each in turn below.<a id="IDX-CHP-1-0083" class="indexterm"></a><a id="IDX-CHP-1-0084" class="indexterm"></a></p><div class="sect2" title="The cdevsw Structure"><div class="titlepage"><div><div><h2 class="title"><a id="the_cdevsw_structure"></a>The cdevsw Structure</h2></div></div></div><p>A character device is defined by its entries in a character device switch table, <code class="literal">struct cdevsw</code>, which is defined in the <code class="literal">&lt;sys/conf.h&gt;</code> header as follows:</p><a id="I_programlisting1_d1e1491"></a><pre class="programlisting">struct cdevsw {
        int                     d_version;
        u_int                   d_flags;
        const char              *d_name;
        d_open_t                *d_open;
        d_fdopen_t              *d_fdopen;
        d_close_t               *d_close;
        d_read_t                *d_read;
        d_write_t               *d_write;
        d_ioctl_t               *d_ioctl;
        d_poll_t                *d_poll;
        d_mmap_t                *d_mmap;
        d_strategy_t            *d_strategy;
        dumper_t                *d_dump;
        d_kqfilter_t            *d_kqfilter;
        d_purge_t               *d_purge;
        d_spare2_t              *d_spare2;
        uid_t                   d_uid;
        gid_t                   d_gid;
        mode_t                  d_mode;
        const char              *d_kind;

        /* These fields should not be messed with by drivers */
        LIST_ENTRY(cdevsw)      d_list;
        LIST_HEAD(, cdev)       d_devs;
        int                     d_spare3;
        struct cdevsw           *d_gianttrick;
};
</pre><p><a class="xref" href="https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s06.html#entry_points_for_character_device_drivers" title="Table 1-1. Entry Points for Character Device Drivers">Table 1-1</a> provides a brief description of the most relevant entry points.</p><div class="table"><a id="entry_points_for_character_device_drivers"></a><p class="title">Table 1-1. Entry Points for Character Device Drivers</p><div class="table-contents">

Entry Point | Description
-- | --
d_open | Opens a device for I/O operations
d_close | Closes a device
d_read | Reads data from a device
d_write | Writes data to a device
d_ioctl | Performs an operation other than a read or a write
d_poll | Polls a device to see if there is data to be read or space available for writing

</div></div><p>Here is an example <code class="literal">cdevsw</code> structure for a simple read/write character device module:</p><a id="I_programlisting1_d1e1564"></a><pre class="programlisting">static struct cdevsw cd_example_cdevsw = {
        .d_version =    D_VERSION,
        .d_open =       open,
        .d_close =      close,
        .d_read =       read,
        .d_write =      write,
        .d_name =       "cd_example"
};
</pre><p>Notice that I do not define every entry point or fill out every
 attribute. This is perfectly okay. For every entry point left null, the
 operation is considered unsupported. For example, when creating a 
write-only device, you would not declare the read entry point.</p><p>Still, there are two elements that must be defined in every <code class="literal">cdevsw</code> structure: <code class="literal">d_version</code>, which indicates the versions of FreeBSD that the driver supports, and <code class="literal">d_name</code>, which specifies the device's name.</p><div class="note" title="Note"><h3 class="title">Note</h3><p>The constant <em class="replaceable"><code>D_VERSION</code></em> is defined in the <em class="replaceable"><code>&lt;sys/conf.h&gt;</code></em> header, along with other version numbers.</p></div></div><div class="sect2" title="Character Device Functions"><div class="titlepage"><div><div><h2 class="title"><a id="character_device_functions"></a>Character Device Functions</h2></div></div></div><p>For every entry point defined in a character device module's <code class="literal">cdevsw</code> structure, you must implement a corresponding function. The function prototype for each entry point is defined in the <code class="literal">&lt;sys/conf.h&gt;</code> header.<a id="IDX-CHP-1-0085" class="indexterm"></a><a id="IDX-CHP-1-0086" class="indexterm"></a><a id="IDX-CHP-1-0087" class="indexterm"></a><a id="IDX-CHP-1-0088" class="indexterm"></a><a id="IDX-CHP-1-0089" class="indexterm"></a><a id="IDX-CHP-1-0090" class="indexterm"></a><a id="IDX-CHP-1-0091" class="indexterm"></a><a id="IDX-CHP-1-0092" class="indexterm"></a></p><p>Below is an example implementation for the write entry point.</p><a id="I_programlisting1_d1e1640"></a><pre class="programlisting">/* Function prototype. */
d_write_t       write;

int
write(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;
        error = copyinstr(uio-&gt;uio_iov-&gt;iov_base, &amp;buf, 512, &amp;len);
        if (error != 0)
                uprintf("Write to \"cd_example\" failed.\n");
        return(error);
}
</pre><p>As you can see, this function simply calls <code class="literal">copyinstr</code> to copy a string from user space and store it in a buffer, <code class="literal">buf</code>, in kernel space.</p><div class="note" title="Note"><h3 class="title">Note</h3><p>In <a class="xref" href="https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s06.html#example-id1" title="Example">Example</a> I'll show and explain some more entry-point implementations.</p></div></div><div class="sect2" title="The Device Registration Routine"><div class="titlepage"><div><div><h2 class="title"><a id="the_device_registration_routine"></a>The Device Registration Routine</h2></div></div></div><p>The
 device registration routine creates or installs the character device on
 /dev and registers it with the device file system (DEVFS). You can 
accomplish this by calling the <code class="literal">make_dev</code> function within the event handler function as follows:<a id="IDX-CHP-1-0093" class="indexterm"></a><a id="IDX-CHP-1-0094" class="indexterm"></a></p><a id="I_programlisting1_d1e1673"></a><pre class="programlisting">static struct cdev *sdev;

/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;
        switch (cmd) {

        case MOD_LOAD:
                sdev = make_dev(&amp;cd_example_cdevsw, 0, UID_ROOT, GID_WHEEL,
                    0600, "cd_example");
                uprintf("Character device loaded\n");
                break;

        case MOD_UNLOAD:
                destroy_dev(sdev);
                uprintf("Character device unloaded\n");
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }
        return(error);
}
</pre><p>This example function will register the character device, <code class="literal">cd_example</code>, when the module loads by calling the <code class="literal">make_dev</code> function, which will create a <code class="literal">cd_example</code> device node on /dev. Also, this function will unregister the character device when the module unloads by calling the <code class="literal">destroy_dev</code> function, which takes as its sole argument the <code class="literal">cdev</code> structure returned from a preceding <code class="literal">make_dev</code> call.<a id="IDX-CHP-1-0095" class="indexterm"></a></p></div><div class="sect2" title="Example"><div class="titlepage"><div><div><h2 class="title"><a id="example-id1"></a>Example</h2></div></div></div><p>Listing
 1-5 shows a complete character device module (based on Rajesh 
Vaidheeswarran's cdev.c) that installs a simple read/write character 
device. This device acts on an area of kernel memory, reading and 
writing a single character string from and to it.<a id="IDX-CHP-1-0097" class="indexterm"></a><a id="IDX-CHP-1-0096" class="indexterm"></a></p><a id="I_programlisting1_d1e1714"></a><pre class="programlisting">#include &lt;sys/param.h&gt;
#include &lt;sys/proc.h&gt;
#include &lt;sys/module.h&gt;
#include &lt;sys/kernel.h&gt;
#include &lt;sys/systm.h&gt;
#include &lt;sys/conf.h&gt;
#include &lt;sys/uio.h&gt;

/* Function prototypes. */
d_open_t        open;
d_close_t       close;
d_read_t        read;
d_write_t       write;

static struct cdevsw cd_example_cdevsw = {
        .d_version =    D_VERSION,
        .d_open =       open,
        .d_close =      close,
        .d_read =       read,
        .d_write =      write,
        .d_name =       "cd_example"
};

static char buf[512+1];
static size_t len;

int
open(struct cdev *dev, int flag, int otyp, struct thread *td)
{
        /* Initialize character buffer. */
        memset(&amp;buf, '\0', 513);
        len = 0;

        return(0);
}

int
close(struct cdev *dev, int flag, int otyp, struct thread *td)
{
        return(0);
}

int
write(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;

        /*
         * Take in a character string, saving it in buf.
         * Note: The proper way to transfer data between buffers and I/O
         * vectors that cross the user/kernel space boundary is with
         * uiomove(), but this way is shorter. For more on device driver I/O
         * routines, see the uio(9) manual page.
         */
        error = copyinstr(uio-&gt;uio_iov-&gt;iov_base, &amp;buf, 512, &amp;len);
        if (error != 0)
                uprintf("Write to \"cd_example\" failed.\n");

        return(error);
}

int
read(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;

        if (len &lt;= 0)
                error = −1;
        else
                /* Return the saved character string to userland. */
                copystr(&amp;buf, uio-&gt;uio_iov-&gt;iov_base, 513, &amp;len);

        return(error);
}

/* Reference to the device in DEVFS. */
static struct cdev *sdev;

/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;

        switch (cmd) {
        case MOD_LOAD:
                sdev = make_dev(&amp;cd_example_cdevsw, 0, UID_ROOT, GID_WHEEL,
                    0600, "cd_example");
                uprintf("Character device loaded.\n");
                break;

        case MOD_UNLOAD:
                destroy_dev(sdev);
                uprintf("Character device unloaded.\n");
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }

        return(error);
}
DEV_MODULE(cd_example, load, NULL);
</pre><p><span class="emphasis"><em>Listing 1-5: cd_example.c</em></span></p><p>The following is a breakdown of the above listing. First, at the beginning, we de</p></div>Character Device Modules

Character device modules are KLDs that create or install a character device. In FreeBSD, a character device is the interface for accessing a specific device within the kernel. For example, data is read from and written to the system console via the character device /dev/console.
Note

In [Chapter 4](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch04.html) you'll be writing rootkits that hack the existing character devices on the system. Thus, this section serves as a primer.

There are three items that are unique to each character device module: a cdevsw structure, the character device functions, and a device registration routine. We'll discuss each in turn below.
The cdevsw Structure

A character device is defined by its entries in a character device switch table, struct cdevsw, which is defined in the <sys/conf.h> header as follows:

struct cdevsw {
        int                     d_version;
        u_int                   d_flags;
        const char              *d_name;
        d_open_t                *d_open;
        d_fdopen_t              *d_fdopen;
        d_close_t               *d_close;
        d_read_t                *d_read;
        d_write_t               *d_write;
        d_ioctl_t               *d_ioctl;
        d_poll_t                *d_poll;
        d_mmap_t                *d_mmap;
        d_strategy_t            *d_strategy;
        dumper_t                *d_dump;
        d_kqfilter_t            *d_kqfilter;
        d_purge_t               *d_purge;
        d_spare2_t              *d_spare2;
        uid_t                   d_uid;
        gid_t                   d_gid;
        mode_t                  d_mode;
        const char              *d_kind;

        /* These fields should not be messed with by drivers */
        LIST_ENTRY(cdevsw)      d_list;
        LIST_HEAD(, cdev)       d_devs;
        int                     d_spare3;
        struct cdevsw           *d_gianttrick;
};

[Table 1-1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s06.html#entry_points_for_character_device_drivers) provides a brief description of the most relevant entry points.

Table 1-1. Entry Points for Character Device Drivers

Entry Point
	

Description

d_open
	

Opens a device for I/O operations

d_close
	

Closes a device

d_read
	

Reads data from a device

d_write
	

Writes data to a device

d_ioctl
	

Performs an operation other than a read or a write

d_poll
	

Polls a device to see if there is data to be read or space available for writing

Here is an example cdevsw structure for a simple read/write character device module:

static struct cdevsw cd_example_cdevsw = {
        .d_version =    D_VERSION,
        .d_open =       open,
        .d_close =      close,
        .d_read =       read,
        .d_write =      write,
        .d_name =       "cd_example"
};

Notice that I do not define every entry point or fill out every attribute. This is perfectly okay. For every entry point left null, the operation is considered unsupported. For example, when creating a write-only device, you would not declare the read entry point.

Still, there are two elements that must be defined in every cdevsw structure: d_version, which indicates the versions of FreeBSD that the driver supports, and d_name, which specifies the device's name.
Note

The constant D_VERSION is defined in the <sys/conf.h> header, along with other version numbers.
Character Device Functions

For every entry point defined in a character device module's cdevsw structure, you must implement a corresponding function. The function prototype for each entry point is defined in the <sys/conf.h> header.

Below is an example implementation for the write entry point.

/* Function prototype. */
d_write_t       write;

int
write(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;
        error = copyinstr(uio->uio_iov->iov_base, &buf, 512, &len);
        if (error != 0)
                uprintf("Write to \"cd_example\" failed.\n");
        return(error);
}

As you can see, this function simply calls copyinstr to copy a string from user space and store it in a buffer, buf, in kernel space.
Note

In [Example](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch01s06.html#example-id1) I'll show and explain some more entry-point implementations.
The Device Registration Routine

The device registration routine creates or installs the character device on /dev and registers it with the device file system (DEVFS). You can accomplish this by calling the make_dev function within the event handler function as follows:

static struct cdev *sdev;

/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;
        switch (cmd) {

        case MOD_LOAD:
                sdev = make_dev(&cd_example_cdevsw, 0, UID_ROOT, GID_WHEEL,
                    0600, "cd_example");
                uprintf("Character device loaded\n");
                break;

        case MOD_UNLOAD:
                destroy_dev(sdev);
                uprintf("Character device unloaded\n");
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }
        return(error);
}

This example function will register the character device, cd_example, when the module loads by calling the make_dev function, which will create a cd_example device node on /dev. Also, this function will unregister the character device when the module unloads by calling the destroy_dev function, which takes as its sole argument the cdev structure returned from a preceding make_dev call.
Example

Listing 1-5 shows a complete character device module (based on Rajesh Vaidheeswarran's cdev.c) that installs a simple read/write character device. This device acts on an area of kernel memory, reading and writing a single character string from and to it.

#include <sys/param.h>
#include <sys/proc.h>
#include <sys/module.h>
#include <sys/kernel.h>
#include <sys/systm.h>
#include <sys/conf.h>
#include <sys/uio.h>

/* Function prototypes. */
d_open_t        open;
d_close_t       close;
d_read_t        read;
d_write_t       write;

static struct cdevsw cd_example_cdevsw = {
        .d_version =    D_VERSION,
        .d_open =       open,
        .d_close =      close,
        .d_read =       read,
        .d_write =      write,
        .d_name =       "cd_example"
};

static char buf[512+1];
static size_t len;

int
open(struct cdev *dev, int flag, int otyp, struct thread *td)
{
        /* Initialize character buffer. */
        memset(&buf, '\0', 513);
        len = 0;

        return(0);
}

int
close(struct cdev *dev, int flag, int otyp, struct thread *td)
{
        return(0);
}

int
write(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;

        /*
         * Take in a character string, saving it in buf.
         * Note: The proper way to transfer data between buffers and I/O
         * vectors that cross the user/kernel space boundary is with
         * uiomove(), but this way is shorter. For more on device driver I/O
         * routines, see the uio(9) manual page.
         */
        error = copyinstr(uio->uio_iov->iov_base, &buf, 512, &len);
        if (error != 0)
                uprintf("Write to \"cd_example\" failed.\n");

        return(error);
}

int
read(struct cdev *dev, struct uio *uio, int ioflag)
{
        int error = 0;

        if (len <= 0)
                error = −1;
        else
                /* Return the saved character string to userland. */
                copystr(&buf, uio->uio_iov->iov_base, 513, &len);

        return(error);
}

/* Reference to the device in DEVFS. */
static struct cdev *sdev;

/* The function called at load/unload. */
static int
load(struct module *module, int cmd, void *arg)
{
        int error = 0;

        switch (cmd) {
        case MOD_LOAD:
                sdev = make_dev(&cd_example_cdevsw, 0, UID_ROOT, GID_WHEEL,
                    0600, "cd_example");
                uprintf("Character device loaded.\n");
                break;

        case MOD_UNLOAD:
                destroy_dev(sdev);
                uprintf("Character device unloaded.\n");
                break;

        default:
                error = EOPNOTSUPP;
                break;
        }

        return(error);
}
DEV_MODULE(cd_example, load, NULL);

Listing 1-5: cd_example.c

The following is a breakdown of the above listing. First, at the beginning, we de