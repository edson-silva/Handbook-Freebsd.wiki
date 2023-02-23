Chapter 2. Installing FreeBSD and Adding Software

IN THIS CHAPTER

Installing FreeBSD

Getting software packages with pkg add

Using ports to get and install software

In the tradition of the first UNIX systems, FreeBSD offers a text-based installation facility that includes a utility called sysinstall. The installer is aimed at professionals, who are more interested in power and flexibility than fancy graphical screens and hand-holding. After initialization you can run sysinstall again, to add more software packages and configure some network settings.

Despite its simplicity, the installer offers many of the same powerful features that you can find in more refined Linux and UNIX installers. It can configure your hard disks and install from different local media (CD, DVD, or hard disk) or remote servers (FTP, HTTP or NFS servers). It also leads you through the initial configuration of users, mice, network services, and other important start-up features.

After installation, FreeBSD offers tools such as pkg_info, pkg_add, pkg_delete, and pkg_check to add and otherwise work with software packages in FreeBSD. You can also run the sysinstall utility again to install more packages after your initial FreeBSD install. To install packages from source code, FreeBSD offers the ports collection, along with tools such as portsnap and portupgrade.

This chapter highlights critical issues you need to know during the initial FreeBSD installation. It also provides detailed examples of commands just mentioned for managing software after installation.
Before Installing FreeBSD

You can get FreeBSD installation software from the Getting FreeBSD web page at www.freebsd.org/where.html. From that page, you can find where to purchase FreeBSD CDs or DVDs. For example, you can purchase a four-CD set or single DVD from the FreeBSD Mall (www.freebsdmall.com), with or without the FreeBSD handbook.

You can also learn where to download free ISO images for supported FreeBSD architectures from the Getting FreeBSD page. Supported architectures include: Intel i386, Alpha/AXP, AMD 64-bit (Athalon64, Athlon64-FX or Opteron), ia64, PowerPC, and Sparc64. For example, available downloads of several FreeBSD releases can be obtained from: ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-i386

From the http://FreeBSD.org/docs.html page, you can access FreeBSD documentation that can help you if you hit any snags during installation. For example, select the FAQ for installation tips, supported hardware, bootloaders, and other topics you need to get started.

To simply erase everything on your computer's hard disk to install FreeBSD, you don't have to prepare your hard disks in advance. If you want to keep any data from your hard disk, back up that data before proceeding. To keep existing data on your hard disk and add FreeBSD, you may need to resize existing disk partitions and repartition your disk. Refer to [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html) for information on disk resizing and partitioning commands.
Note

If you are booting multiple operating systems from the same computer, the order in which those systems are installed is important. If you want Windows on the machine, install it first, because it will overwrite your boot manager and make FreeBSD temporarily unbootable. Linux system installers usually ask whether or not you want to install a boot loader, and may even let you configure that boot loader to boot FreeBSD as well. If the boot manager is erased, access the FreeBSD file system and run bootinst.exe boot.bin from the tools directory on the CD to reinstall the FreeBSD boot manager.
Installing FreeBSD

The FreeBSD installation procedure described in this section uses the three-CD FreeBSD installation set. The computer described has an x86 architecture and an available Ethernet connection to the Internet (to add software that is not on the CDs). This procedure was tested on FreeBSD 7 and 6.3.
Booting the Install Disc

Insert the first install CD into your drive and reboot. When the following FreeBSD boot screen appears, follow the procedure below to install FreeBSD on your computer:

Welcome to FreeBSD!

1. Boot FreeBSD [default]
2. Boot FreeBSD with ACPI disabled
3. Boot FreeBSD in Safe Mode
4. Boot FreeBSD in single user mode
5. Boot FreeBSD with verbose logging
6. Escape to loader prompt
7. Reboot
     Select option, [Enter] for default
     or [Space] to pause timer

Press the spacebar (to pause the timer) or let the default install begin (by pressing Enter or letting the timer time out). If you want to view or change boot settings, type 6. When you see the OK prompt, type ? to view available commands. Here are some commands you can run from the boot prompt:

boot          Starts install process
show          List available boot variables
set xx=??     Set boot variables (for example, set acpi_load=NO to
                                     turn off ACPI during the install)
unset xx       Unset a selected boot variable
lsdev         List potential boot device names
lsmod         List modules that are loaded
ls            List files
load          Load a selected kernel or module
smap          View BIOS SMAP
more          Page through a file (for example, more README.txt)

To disable or enable features in the kernel, add them to the kernel_options= variable. When you are ready to continue on to the install process, type boot.
Starting the Install Process

FreeBSD offers a text-/menu-based install procedure. Throughout the install procedure, use these keys: Space (select or toggle item) or Enter (to finish with an item). Also, use Up Arrow (previous item), Down Arrow (next item), Right Arrow (next item or group), or Left Arrow (previous item or group). To scroll text, select Page Up (scroll text boxes up one page), Page Down (scroll text boxes down one page), or F1 (display help text).

    Select Country. The default country is the United States. The sysinstall Main Menu appears, displaying a list of install types and other options.

    Select Install Type. To install, select Standard (recommended), Express (quick install for experts), or Custom (custom install for experts). This procedure describes the Standard install. If you are presented with a screen to partition your hard disk(s), proceed to the next step.

    Disk Partitioning. The installer provides you with a screen-oriented FDISK to partition your hard drive. (See [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html) for more details on partitioning with FDISK.) Here are your options:

    A = Entire Disk    G= set Drive Geometry  C= Create Slice  F = 'DD' Mode
    D = Delete Slice   Z= Toggle Size Units   S= Set Bootable  | = Wizard m.
    T = Change Type    U = Undo All Changes   Q= Finish

    Assuming you want to use the whole hard disk to install FreeBSD, use arrow keys to highlight any old slice and type D to delete it. Then you can select one of the following ways of partitioning the disk:

        A: Use the entire hard disk for FreeBSD. This selection leaves space at the beginning of the slice so you can add a boot manager in the future. If you want to be able to install and boot multiple operating systems from the local computer, adding a boot manager (such as LILO or GRUB) will let you do that. Use this on multi-boot and home PCs.

        F: To dedicate the computer completely to FreeBSD, select F and select No when asked if you want to keep the disk able to be compatible with other operating systems. This approach assigns the entire disk to FreeBSD (starting at absolute sector 0), so there is no space for a boot manager. The FreeBSD disk label is used as the disk's boot manager. Use this only on dedicated FreeBSD systems, in particular Internet servers.

        C: Highlight any unused space and type C to create a new slice. You can create several slices in this way.

    In most cases where you are using FreeBSD for the whole disk, select A (to have the most flexibility going forward). Then select Q to continue.
    Note

    If you are used to partitioning hard disks in Linux, the term slice may be new to you. In FreeBSD, you can assign part or all of a hard disk to a slice, then divide that slice into smaller areas (multiple file systems and swap areas) within that slice. You can do this using the Label Editor.

    Select Boot Manager. Select BootMgr (FreeBSD Boot Manager), Standard (install standard MBR without a boot manager), or None (to not change the MBR).

    Create BSD Partitions: Within the BSD slice you created with FDISK, you can use the FreeBSD Disklabel Editor to partition the parts of your FreeBSD system. If you are dedicating the whole disk to FreeBSD, you can select A (auto defaults) to have the editor divide up your disk automatically. Or you can create individual partitions by selecting C (Create). Here is the list of options:

    C = Create       D = Delete   M = Mount pt.
    N = Newfs Opts   Q = Finish   S = Toggle SoftUpdates  Z = Custom Newfs
    T = Toggle Newfs U = Undo     A = Auto Defaults       R = Delete+Merge

    Here are some tips for partitioning your disk:

        The UFS2 file system is the default for FreeBSD 5.1 and later.

        Root file system must be less than 1.5TB.

        Set Soft Updates policy to cause metadata and data blocks to be written asynchronously to disk (with extra state information).

    Here's what was automatically assigned for the 40GB hard disk dedicated to FreeBSD:

    Part      Mount      Size Newfs   Part
    ----      -----      ---- -----   ----
    ad0s1a    /         512MB UFS2    Y
    ad0s1b    swap      476MB SWAP
    ad0s1c    /var     1262MB UFS2+S  Y
    ad0s1d    /tmp      512MB UFS2+S  Y
    ad0s1e    /usr    36325MB UFS2+S  Y

    When you are done, type Q to finish.

    Choose distributions. FreeBSD calls pre-set groups of software distributions. You can choose the distributions that are most useful to you as the basis for the system you are installing (such as X-User for a desktop system or Minimal for a minimal installation). Or, you can choose Custom to select the exact software you want.

    FreeBSD Ports Collection. You are asked if you want to install the FreeBSD ports collection (except not with a minimal install). If you have the required 400MB of space available, say yes. It will help you add software in the future.

    Choose install media. Options include CD/DVD, FTP server, FTP Passive (server though a firewall), HTTP (FTP via an HTTP proxy), DOS partition, NFS (network file system), File System (local hard disk partition), Floppy (set of floppies), and Tape (SCSI or QIC).

    Confirm to start installing. This is the last chance to exit before your hard disk contents are overwritten.

    Configuration questions. When the FreeBSD system is installed, you are asked a set of questions about how you want your system configured. Here is a quick list of those questions and the default answers:

    Configure Ethernet or SLIP/PPP network devices? Yes

    If you answered yes, you can configure an Ethernet card, parallel Port IP, SLIP, or PPP connection. You can set your IP addresses manually or use DHCP. You can also configure IPv6 networking, if appropriate for your network.

    Machine a network gateway? No

    With at least two network interfaces, you can have your computer act as a network gateway. For example, your FreeBSD system could provide other computers on your LAN with Internet access.

    Configure inetd and network services it provides? No

    The inetd daemon provides access to a variety of services, particularly legacy UNIX services including finger and telnet. More modern equivalent services are now used more often.

    Would you like to enable SSH login? No

    The SSH daemon is the most common method for providing secure remote login and remote execution service to your computer. Most will choose Yes to enable this service if they plan to remotely administer their system.

    Anonymous FTP access? No

    Enabling anonymous FTP access allows users who don't have a valid login to your machine to access files from your machine that are configured in public FTP directories.

    Do you want to configure this machine as an NFS Server? No

    Enabling the system as an NFS server allows you to share local directories, so other computers on your network can mount them.

    NFS Client? Yes

    Enabling the system as an NFS client lets you mount shared directories from other computers on your network.

    Customize system console settings? No

    You can change system console settings, such as fonts, keymaps, and terminal type.

    Set timezone? Yes

    Set the timezone for the machine.

    Linux binary compatibility? Yes

    Allows you to run Linux software on FreeBSD by installing the components that Linux applications need to run.

    PS/2, serial or bus mouse? No

    Select Yes if your computer has a mouse and you want to enable it. You can then choose to test and run the mouse daemon, to make sure it is working.

    Browse software collection now? Yes

    Use arrow keys to highlight a package you want to install and press Enter. When you see the list of applications associated with each package, highlight each package you want (arrow keys) and press the space bar to mark each application for installation. Review the applications you have chosen and select OK.

    Add initial user accounts? Yes

    Add a regular user account for every day use of the system. You can also add new groups to the system.

    Add root user password

    Assign a password to the root user.

    Visit configuration menu for last options? No

    This takes you to the FreeBSD Configuration Menu where you can change settings (packages, partitioning, time zone, mouse, and so on) chosen during installation.

    Return to sysinstall screen (exit when done) No

    If you want to return to the sysinstall main menu, you can do so at this point. You can also run the sysinstall command at any time after you reboot the system, to make further changes to your configuration.

    Reboot? Yes

    Remove the installation media and reboot the system to run the newly installed system from hard disk.

When the system reboots, you can log in using the user name and password you set during installation.
Adding, Deleting, and Managing Software

After installing FreeBSD, you can install additional software using either Ports or Packages. The FreeBSD ports collection approach lets you install software from source code. The Packages approach lets you install applications that are pre-built into binaries. Experts tend to use the ports system to get the latest software. New users might be more comfortable with Packages provided that bugs have been worked out in the build process.

For installing binaries, the sysinstall utility lets you select where to install from (CD, DVD, FTP, and so on), then choose which packages to install. If a package is already on your computer, you can use commands such as pkg_add, pkg_delete, and pkg_info to work with that package. For building packages using the ports system, you use the make command.
Finding Software

At any time, you can find out what software is available with FreeBSD using the FreeBSD Ports Search page (www.freebsd.org/ports). If you know a component (command, system call, file format, and so on), but don't know what package it is in, you can search man pages from the FreeBSD site (www.freebsd.org/cgi/man.cgi). You can also use pkg_info to get information about software that is already installed.

To search the FreeBSD Ports system for a particular software package, go to the search page www.freebsd.org/ports. Type the term(s) to search for, the description area to search, and the particular category of software. You will see a listing of results by category and package name. The following searches everything for md5sum:

Search for: md5sum     All     All Sections      Submit
Category security
cfv-1.18.1
    Utility to both test and create .sfv, csv and md5sum files
    Long description : Sources : Changes : Download
    Maintained by: ports@FreeBSD.org
    Requires: py25-fchksum-1.7.1, python25-2.5.1_1

To read about available commands, file formats and other things before you install them, use the FreeBSD Hypertext Man Pages page (www.freebsd.org/cgi/man.cgi). Search by man page name or keyword. This example searches for the pkg_info man page:

Man Page or Keyword Search:   pkg_info      | Submit |   | Reset |
?  Man   | All Sections |   | FreeBSD Ports |
o  Apropos Keyword Search (all sections) | html | Output format
home | help

PKG_INFO(1)     FreeBSD General Commands Manual   PKG_INFO(1)

NAME
   pkg_info -- a utility for displaying information on software packages

You can check whether a package is already installed and list information about installed packages using the pkg_info command. (Depending on your shell, you may need to wrap wildcard characters in quotes, as in: pkginfo "cdrtools*".) Here are examples:

# pkg_info | less                   Show name/index line for all packages
# pkg_info -I gnome* | less         Show name/index line for matching packages
# pkg_info cdrtools* | less         Show info for installed package cdrtools
# pkg_info -d cdrtools* | less      Show long description of package
# pkg_info -c cdrtools* | less      Show comment line of package
# pkg_info -f cdrtools* | less      Show list of files in package
# pkg_info -L cdrtools* | less      Show list of full paths to files in package
# pkg_info -i gnome-games* | less   Show install script for package (if any)
# pkg_info -k kdebase* | less       Show de-install script for package (if any)

You can find out about package dependencies using the pkg_info command. Here are examples:

# pkg_info -R cdrtools* | less     Show packages required by installed package
# pkg_info -r cdrtools* | less     Show packages requested package depends on

Before you install the packages that interest you, there are other ways to get information about packages and categories as well. If you installed the ports database, you could simply search the /usr/ports directory, since packages are organized by directories named after each category and package name. For example:

# find /usr/ports -type d | grep quake | less  Show ports with quake in the name

If you want to search your entire system for any sign of a particular package, command or file, you can use the locate command to search the entire file system. That is, provided that you configured the locate database to include the entire contents of your file system. [Chapter 4](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html) contains information on how to create a locate database.

Perhaps the most obvious way to browse through available groups and packages is to view the packages in the sysinstall utility, as described in the next section.
Installing Software Packages (binary)

You can install precompiled, binary packages that are that are ready to run using either a menu interface (sysinstall) or a command-line interface (pkg_add). Both sysinstall and pkg_add will try to get and install the packages you request, along with any dependent packages your selected packages need to run.

After you have installed FreeBSD, you can run the sysinstall utility again to add more software packages. As root user, type /usr/sbin/sysinstall to display the sysinstall Main Menu. Then select Configure
Installing Software Packages (binary)
Install software packages using the sysinstall utility.

Figure 2-1. Install software packages using the sysinstall utility.

Use keystrokes described during installation to move among the categories and packages to select what you want to install. If any of the packages you select are dependent on other packages that are not already installed, those dependent packages will be marked with a D and automatically installed with your selections. After you have made your selections, tab to the OK button, then select Install to begin installing the packages.

If you prefer the command line to a menu interface, you can use the pkg_add command to add packages to your BSD system. The packages you request can be either in a local directory or in a BSD software repository. Here are examples:

# pkg_add bsdtris-l.l_7.tbz     Install bsdtris from local directory

# pkg_add -r freebsd-games     Download/install freebsd-games from network
# pkg_add -r -K xmines         Download/install xmines, save pkg to local dir
# pkg_add -v lsof-4.79D.tbz    Install lsof in verbose mode
Requested space: 455200 bytes, free space: 1155635200 bytes
    in /var/tmp/instmp.09jSIz
extract: Package name is lsof-4.79D
extract: CWD to /usr/local
extract /usr/local/sbin/lsof
     ...

To verify the contents of a package before installing it, you can use the -M (Master) option to pkg_add. With -M, instead of installing a package, the contents of the package are copied to a subdirectory of /var/tmp, where you can inspect them before installing. For example, with memdump-1.01.tbz in the local directory, type this:

# pkg_add -M memdump-1.01.tbz       Put package contents in /var/tmp to check

With the package extracted to the /var/tmp directory, you can now examine the contents of the package. Look for directories with names such as instmp. ??????, where each ? is replaced by a letter or number. The -M option can be used in conjunction with the -S (Slave) mode.
Removing Software Packages (binary)

To remove previously installed software packages, you can use the pkg_delete command. Here are some examples of pkg_delete for deleting a package:

# pkg_delete -n dbus-0.93_3    Check what would happen before deleting package
pkg_delete: package 'dbus-0.93_3' is required by these other packages
and may not be deinstalled:
dbus-glib-0.71
avahi-0.6.14
policykit-0.1.20060514_2
hal-0.5.8.20060917_2
 ...
pkg_delete: 1 package deletion(s) failed

The -n option to pkg_delete shows you what would happen when you run the pkg_delete live, without actually running it. Running pkg_delete -n before actually deleting the package is a good idea. This will tell you dependencies on the package, if there are any, but not actually delete the package. If there are no dependencies, it will show you the exact files that would be deleted, so you can see if there's anything you would miss.

Here are some other useful options for deleting packages with pkg_delete:

# pkg_delete xmines*       Delete package, using wildcard
# pkg_delete -i akode*     Delete set of packages, confirming each
delete akode-2.0.1,1? y
  ...
# pkg_delete -v xmines*    Delete with verbose output
pkg_delete: no such package 'xmines*' installed
pkg_delete: 1 package deletion(s) failed

Think hard before you use any of the following options with pkg_delete. The first example below forces the named package to be deleted, even if other packages are dependent on it. In the second example, all installed packages are deleted, which I presume brings the system down to just the base system (I'm not going to try this myself, but mention it because the option is there):

# pkg_delete -f metacity* Forcibly remove package (no dependency checks)
# pkg_delete -a      Danger, Danger! This will remove all installed packages

Another option that's a bit dangerous, but potentially useful is the -r option. Use this option if you want to remove a package, plus all packages that depend on it. Before you use this option, it is probably a good idea to do some non-destructive trials. For example:

# pkg_delete -n -r gstreamer* | less Non-destructive results of recursive delete
# pkg_delete -r gstreamer*   Danger! Recursively delete package and dependencies

Installing Software Using Ports (source code)

The BSD ports collection contains sets of make files, patches, and descriptive information needed to get, compile and install thousands of applications that have been ported to FreeBSD. When you install the ports collection, it is stored in the /usr/ports directory. From there, you can run a few simple commands to build selected applications from source code and install them on your system.

In general, installing packages from the ports collection is generally preferred by more expert users. That's because building from source code offers opportunities for checking the code, modifying it to work efficiently for your uses, and incorporating the latest patches.

When you first installed FreeBSD, you were given the opportunity to install the ports collection. If you chose not to do that at the time, you can install the ports collection later, as described in the following section.
Getting the Ports Collection

There are several ways to get the ports collection for your FreeBSD system after the system is installed. Choices include sysinstall, portsnap, or cvsup. Of the three, the sysinstall method is probably the most intuitive, but each is pretty easy to use. This first procedure either installs or updates your ports collection using portsnap:

    Create the ports directory (if it doesn't already exist):

    # mkdir /usr/ports

    If it is not already installed, install portsnap:

    # pkg_add -r portsnap

    Download ports collection to /var/db/portsnap:

    # portsnap fetch

    Do one of the following to either install a new /usr/ports or update an existing /usr/ports collection, respectively:

    # portsnap extract              Install a new ports collection

    or

    # portsnap update              Update an existing ports collection

To use sysinstall to install the ports collection, run the sysinstall command as root user. Then select Configure
Getting the Ports Collection

To use cvsup to install the ports collection, do the following:

    Create the ports directory:

    # mkdir /usr/ports

    Install cvsup:

    # pkg_add -r cvsup-without-gui

    Run the cvsup command, replacing cvsup.FreeBSD.org with a FreeBSD mirror site nearer to your location and optionally copying and modifying the ports-supfile:

    # cvsup -L 2 -h cvsup.FreeBSD.org /usr/share/examples/cvsup/ports-supfile

Regardless of which of the three procedures you used to get your FreeBSD ports collection, the next section provides instructions for using the ports collection to install applications on your FreeBSD system.
Getting and Installing Applications with Ports

Applications in the ports collection are available via port skeletons. A port skeleton is represented by a directory in the /usr/ports directory structure that contains components needed to get the source code, compile it, and install the components.

Basically, the skeleton contains all the information needed to build an application from source code, without containing the source code itself. The source code itself is contained in a tarball referred to as a distfile. During the build process you get the distfile from a FreeBSD mirror site on the Internet or from a local disk.

Here's how to see the port skeleton for the ftpcopy application:

# cd /usr/ports/ftp/ftpcopy     Change to the ftpcopy directory in ports
# ls -CF                        Lists the contents of the ftpcopy directory
Makefile     distinfo     files/    pkg-descr      pkg-plist

The Makefile file is used by the make command to describe how the application is to be compiled. The distinfo file contains the md5 and sha256 checksums needed to check the download files used to build the port. The files directory contains any patch files to the application, such as those needed to get the application to run in FreeBSD or to fix a security problem.

The pkg-descr file contains a description of the package and usually a web site for the project that created the software. The pkg-plist file identifies the files installed from the application and the locations in the local file system where to install them. Besides the executable commands (for example, ftpcp, ftpcopy, and ftpls), the file might also contain libraries, images, or documentation (such as ChangeLog, README or other documents).

Doing a Quick Build

For the most basic type of application installation with ports, all you need to do is run a few make commands. Continuing with the example of the ftpcopy application, here's how you can install an application using a ports collection:

# cd /usr/ports/ftp/ftpcopy     Change to the ftpcopy directory in ports
# make build                    Download and build ftpcopy application
=> ftpcopy-0.6.7.tar.gz doesn't seem to exist in /usr/ports/distfiles/.
=> Attempting to fetch from http://www.ohse.de/uwe/ftpcopy/.
===> Extracting for ftpcopy-0.6.7
=> MD5 Checksum OK for ftpcopy-0.6.7.tar.gz.
=> SHA256 Checksum OK for ftpcopy-0.6.7.tar.gz.
===>   ftpcopy-0.6.7 depends on file: /usr/local/bin/perl5.8.8 - found
===>   Patching for ftpcopy-0.6.7
===>    ftpcopy-0.6.7 depends on file: /usr/local/bin/perl5.8.8 - found

===>  Applying FreeBSD patches for ftpcopy-0.6.7
===>   ftpcopy-0.6.7 depends on file: /usr/local/bin/perl5.8.8 - found
===>  Configuring for ftpcopy-0.6.7
===>  Building for ftpcopy-0.6.7
      ...
# make install                  Install ftpcopy binaries and documents
===> Installing for ftpcopy-0.6.7
===>  Generating temporary packing list
===> Checking if ftp/ftpcopy already installed
cd /usr/ports/ftp/ftpcopy/work/web/ftpcopy-0.6.7/compile &&  install  -s -o root
-g wheel -m 555 ftpcopy ftpls /usr/local/bin &&  install  -o root -g wheel -m
444 ftpcopy.1 ftpcp.1 ftpls.1 /usr/local/man/man1 &&  install  -o root -g wheel
-m 555 ftpcp /usr/local/bin
/bin/mkdir -p /usr/local/share/doc/ftpcopy &&  cd
/usr/ports/ftp/ftpcopy/work/web/ftpcopy-0.6.7/compile &&  install  -o root -g
wheel -m 444 ChangeLog NEWS  README THANKS ftpcopy.html ftpls.html
/usr/local/share/doc/ftpcopy
===>   Compressing manual pages for ftpcopy-0.6.7
===>   Registering installation for ftpcopy-0.6.7
# make clean                    Clean up files left behind from build
===>   Cleaning for perl-5.8.8
===>   Cleaning for ftpcopy-0.6.7
# pkg_info ftpcopy*              Check that ftpcopy package was installed
ftpcopy-0.6.7    Command line ftp tools for listing and mirroring

# pkg_info -L ftpcopy*           List files from ftpcopy package

Information for ftpcopy-0.6.7:
Files:
/usr/local/man/man1/ftpcopy.1.gz
/usr/local/man/man1/ftpcp.1.gz
/usr/local/man/man1/ftpls.1.gz
/usr/local/bin/ftpcp
/usr/local/bin/ftpcopy
/usr/local/bin/ftpls
/usr/local/share/doc/ftpcopy/ChangeLog
/usr/local/share/doc/ftpcopy/NEWS
  ...

After changing to the directory representing the application you want to install, you run three make commands. The make build command downloads the software package (source code distfile), runs checksums to check its validity applies patches, fulfills dependencies, and builds the binaries (commands).

The make install command puts the application's files where they need to go in the file system, compresses man pages, and registers the package as installed. The make clean command cleans up temporary files left behind.

After a package is installed, you can use the pkg_info command to verify that the package is installed. Then run pkg_info again with -L to list the contents of the package.

Using Other make Options

There are other options you can run with the make commands that let you do portions of what was done in the previous procedure separately Remember that all these commands should be run from the directory associated with the port. To run checksums on the application's distfile, type the following:

# make checksum                  Run checksums on the application's distfile
=> MD5 Checksum OK for ftpcopy-0.6.7.tar.gz.
=> SHA256 Checksum OK for ftpcopy-0.6.7.tar.gz.

To do the build up to the configure portion, run the following:

# make configure                      To the make up to the configuration

To remove the package, type the following:

# make deinstall                    Remove the package

If you have made changes to the source code, documents or other components of the package, you might want to repackage those changes into a new distfile. The following result is that the package is installed and a new distfile tarball is created:

# make package                Create a new distfile tarball of application
===>  Installing for ftpcopy-0.6.7
...
Creating package /usr/ports/ftp/ftpcopy/ftpcopy-0.6.7.tbz
Registering depends:.
Creating bzip'd tar ball in '/usr/ports/ftp/ftpcopy/ftpcopy-0.6.7.tbz'

To just download the application's distfile to the /usr/ports/distfiles directory, type the following:

# make fetch                  Download the distfile but don't install it
=> ftpcopy-0.6.7.tar.gz doesn't seem to exist in /usr/ports/distfiles/.
=> Attempting to fetch from http://www.ohse.de/uwe/ftpcopy/.
ftpcopy-0.6.7.tar.gz                 100% of   131 kB  44kBps

To download the selected distfile, plus any dependent distfiles, as follows:

# make fetch-recursive         Download the distfile, plus dependencies

While we are on the subject of using make to make cool stuff, here is something useful if you are interested in README files. By running the following commands, in the /usr/ports directory, you can create a README.html file for every package and consolidate those files in a /usr/ports/README.html file. Here's an example:

# cd /usr/ports
# make readmes            Create lots of README.html files in /usr/ports

Checking Packages and Ports

FreeBSD comes with a lot of tools for making sure that the software you install is both safe and up-to-date. There are also tools for comparing installed packages to see if they match what is in the latest ports and to update your ports collection to the latest versions. This section contains examples of commands for checking your installed packages.
Checking Installed Packages Against Ports

You can use the pkg_version command to find out if one or more installed packages is up-to-date with the latest version available from the ports collection. For example, to check if packages with a given string in their name is up-to-date, try using the -s option as follows:

# pkg_version -v               Check if all packages are up-to-date (verbose)
# pkg_version -v -s ftp        Check if ftp packages are up-to-date with ports
ftpcopy-0.6.7                                   = up-to-date with port
lftp-3.5.4_1                                    = up-to-date with port

The ports collection index file is stored in /usr/ports/INDEX-6, by default. When you run the pkg_version command, packages are checked against that file. To check against a different INDEX file, for example one from an earlier or later release, add the name of that INDEX file (either locally or on the Internet) to the end of the command line as follows:

# pkg_version /tmp/INDEX               Check packages against local INDEX file

Upgrading Ports

To keep your ports collection up-to-date, you can use the portupgrade command. Once portupgrade is installed, you can use it to either update ports individual packages or update the entire ports collection. Here's an example of updating an individual package in the ports collection:

# pkg_add -r portupgrade
# portupgrade -R konqueror     Update Konqueror software, if it's installed
[Rebuilding the pkgdb <format:bdb_btree> in /usr/ports ...
       15918 port entries found.....................................

Another tool for upgrading installed ports is portmanager. After installing portmanager, you can upgrade port skeletons for whatever ports you choose. Here are some examples:

# cd /usr/ports/ports-mgmt/portmanager

# make install clean           Compile and install portmanager.
# portmanager -u               Upgrade all ports
# portmanager math/gnumeric    Upgrade selected ports

Auditing Installed Packages

The portaudit command (pkg_add -r portaudit) lets you check your installed packages for known security vulnerabilities. Regardless of whether or not your FreeBSD system is using the latest ports collection, you can use portaudit to check your installed packages against a database of security advisories.

The portaudit database is kept in the /usr/local/etc/periodic/security directory. The portaudit package contains a script in that directory for updating the security advisories as they become available. Those advisories are updated by the FreeBSD security team, as well as by those who commit ports to the ports collection.

You can run portaudit to get the latest ports security database:

# portaudit -Fda           Download the ports security database
auditfile.tbz                                  100% of   47 kB   26 kBps
New database installed.

Next you can check all installed packages against the ports security database by typing the following:

# portaudit -a               Check all installed packages against security database
Affected package: libxine-1.1.2_2
Type of problem: libxine -- buffer overflow vulnerability.
Reference:
<http://www.FreeBSD.org/ports/portaudit/6ecd0b42-ce77-11dc-89b1-000e35248ad7.html>

Affected package: xorg-server-6.9.0_5
Type of problem: xorg -- multiple vulnerabilities.
Reference:
<http://www.FreeBSD.org/ports/portaudit/fe2b6597-c9a4-11dc-8da8-0008a18a9961.html>
  ...
44 problem(s) in your installed packages found.
You are advised to update or deinstall the affected pacakge(s) immediately.

Instead of waiting for packages to be installed, you can check a single package for vulnerabilities before it is installed using the -f option:

# portaudit -f /usr/ports/distfiles/ftpcopy*  Check a package for
vulnerabilities
0 problem(s) found.

In the information produced by portaudit, security vulnerabilities are accompanied by links to descriptions of the vulnerabilities found. Then you can decide whether or not you want to update, patch, or remove the vulnerable software package.
Cleaning Up the Ports Collection

After each time you install a package from the ports system, it is usually best to run the make clean command to get rid of the temporary files created during the builds. If you forget to do that some time, a lot of unneeded files can fill your disk space. You can clean out groups of unneeded files in your ports collection at once using the portsclean command (portsclean is in the portupgrade package: pkg_add -r portupgrade).

Although work files are cleaned out when you run the make clean command, the distfiles (source code tarballs) that are downloaded to /usr/ports/distfiles are not cleaned out. Depending on how many ports you install, this directory can grow quite large. You can use the -D option to portsclean to remove ports that not are referenced by any ports any longer:

# portsclean -D         Remove unreferenced distfiles
Detecting unreferenced distfiles...

Likewise, you can have portsclean check all distfiles and remove any distfiles that are not referenced by a port that is installed currently:

# portsclean -DD          Remove unreferenced distfiles of uninstalled ports
Detecting unreferenced distfiles...
[Updating the pkgdb <format:bdb_btree> in /var/db/pkg ...
     - 440 packages found (-0 +2) .. done]
Delete /usr/ports/distfiles/LPRng-3.8.28.tgz

You clean out all your ports work files at once using the -c option:

# portsclean -C         Remove ports work files
Cleaning out /usr/ports/*/*/work...
Delete /usr/ports/ftp/ftpcopy/work
Delete /usr/ports/net/samba-nmblookup/work
  ...

Packages that are not referenced by other packages (called leaf packages) can be cut interactively using the pkg_cutleaves command (as root user, type this: pkg_add -r pkg_cutleaves). To list unreferenced packages, type the following:

#  pkg_cutleaves -lc         List unreferenced packages
3dm-2.04.00.018,1 - 3ware RAID controller monitoring daemon and web server
  ...

You can cut unreferenced packages as follows:

# pkg_cutleaves       Step through unreferenced packages list (keep or delete)
package 1 of 147
3dm-2.04.00.018,1 - 3ware RAID controller monitoring daemon and web server
3dm-2.04.00.018,l - [keep]/(d)elete/(f)lush marked pkgs/(a)bort? d
3dm-2.04.00.018,1 - 3ware RAID controller monitoring daemon and web server

Package 2 of 147:
44bsd-more-20000521 - The pager installed with FreeBSD before less(1) was
imported
44bsd-more-20000521 - [keep]/(d)elete/(f)lush marked pkgs/(a)bort? f

Deleting 3dm-2.04.00.018,1 (package 1 of 1).
Go on with new leaf packages ((y)es/[no])? no
** Deinstalled packages:
3dm-2.04.00.018,1
** Number of deinstalled packages: 1

As each unreferenced package is displayed, you can mark it to keep (press Enter) or delete (d). After you have marked some packages, you can flush them by typing f. You can quit at any time by typing a to abort.
Summary

Despite not having a graphical installer, FreeBSD offers some sophisticated tools for installing and working with software packages. Initial installation is done using the sysinstall utility. After the system is installed, you have the choice of installing additional software packages from binary packages or source code.

For working with binary packages, you can use pkg_add, pkg_delete, and pkg_info. For building packages from source code, you can use the make command, with a variety of options.

There are many tools available to manage your computer's ports collection. You can use portupgrade to update some or all of the ports in the collection. If you have security concerns about your computer, the portaudit command can download a database of security issues. Then it can scan all of your installed packages and report on potential security holes contained in the software.

Because files can build up over time in temporary directories when you install a lot of applications from ports, you can use commands such as portsclean and pkg_cutleaves to clean up unneeded files. With portsclean you can clean out work directories of files left behind. With pkg_cutleaves, you can remove packages that are not referenced by any other package.