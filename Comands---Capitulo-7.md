<div class="titlepage"><div><div><h1 class="title">Chapter 7. Administering File Systems</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id6"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p>Understanding file system types</p><p>Partitioning disks with sysinstall, fdisk, and bsdlabel</p><p>Working with Linux file systems</p><p>Using swap with swapon, swapoff, and swapinfo</p><p>Mounting file systems</p><p>Unmounting file systems</p><p>Checking the systems</p><p>Checking disk space with du and df</p></div><p>File
 systems provide the structures in which files, directories, devices, 
and other elements of the system are accessed from your BSD system. 
FreeBSD primarily uses the UNIX File System (UFS), although it also 
supports many different types of file systems (ext3, msdos, cd9660, 
ntfs, and so on) to some extent. FreeBSD can also work with file systems
 on many different types of media (hard disks, CDs, USB flash drives, 
ZIP drives, and so on).<a id="IDX-CHP-7-0803" class="indexterm"></a></p><p>Creating
 and managing disk slices, partitions, and the file systems on 
partitions are among the most critical jobs in administering a BSD 
system. That's because if you mess up your file system, you might very 
well lose the critical data stored on your computer's hard disk or 
removable media.</p><p>This chapter contains commands for partitioning 
storage media, creating file systems, mounting and unmounting file 
systems, and checking file systems for errors and disk space.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="understanding_file_system_basics"></a>Understanding File System Basics</h1></div></div></div><p>Even
 though there are a lot of different file system types available for 
FreeBSD systems, there are not many that you need to set up a basic BSD 
system. If you are coming from a Linux or other UNIX system background, 
however, you should start by understanding how BSD systems divide up 
disks into <span class="emphasis"><em>slices</em></span> and <span class="emphasis"><em>partitions</em></span>.<a id="IDX-CHP-7-0804" class="indexterm"></a><a id="IDX-CHP-7-0805" class="indexterm"></a><a id="IDX-CHP-7-0806" class="indexterm"></a></p><p>In
 FreeBSD, the four primary parts into which you can divide a hard disk 
are called slices. Within each slice that's dedicated to FreeBSD, the 
disk space can be divided into what are referred to as partitions. You 
can have multiple partitions within a slice, each representing a 
different part of the total file system (such as <code class="literal">/usr</code>, <code class="literal">/var</code>, <code class="literal">/tmp</code>, and of course the root partition <code class="literal">/</code>).<a id="IDX-CHP-7-0807" class="indexterm"></a><a id="IDX-CHP-7-0808" class="indexterm"></a></p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>If
 you are coming from a Linux background, what BSD users call slices are 
what you refer to as partitions. The reason that Linux systems can have 
more than four partitions is that they can have extended partitions</em></span>.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="setting_up_the_disk_initially"></a>Setting Up the Disk Initially</h2></div></div></div><p>Assuming
 you are starting to set up FreeBSD with a disk you can erase 
completely, the FreeBSD installer provides you with the opportunity to 
format your disk. The quick install procedure in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch02.html" title="Chapter 2. Installing FreeBSD and Adding Software">Chapter 2</a> highlights the opportunities you have for setting up your disk for use with FreeBSD. That procedure lets you:<a id="IDX-CHP-7-0809" class="indexterm"></a><a id="IDX-CHP-7-0810" class="indexterm"></a><a id="IDX-CHP-7-0811" class="indexterm"></a><a id="IDX-CHP-7-0812" class="indexterm"></a><a id="IDX-CHP-7-0813" class="indexterm"></a><a id="IDX-CHP-7-0814" class="indexterm"></a><a id="IDX-CHP-7-0815" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><span class="strong"><strong>Create Slices</strong></span>: Using the <code class="literal">fdisk</code> utility, you can choose to dedicate the entire hard disk to either <span class="emphasis"><em>compatibility mode</em></span> (where you can add other operating systems later) or <span class="emphasis"><em>dedicated mode</em></span>
 (where only a single BSD system can boot from the disk). To install 
other operating systems, as described later in this chapter, you need to
 select compatibility mode. (Note that the <code class="literal">fdisk</code> utility is different from the utility of the same name you find in DOS or Linux systems.<a id="IDX-CHP-7-0816" class="indexterm"></a><a id="IDX-CHP-7-0817" class="indexterm"></a></p></li><li class="listitem"><p><span class="strong"><strong>Create Partitions</strong></span>: Within FreeBSD slices, you can create partitions using the <code class="literal">bsdlabel</code> utility. Partitions can include the normal UFS file systems and swap space, however.</p></li></ul></div><p>In
 the process of creating slices and partitions, you will also install 
boot code in the master boot record and on the BSD slice itself. Details
 on using <code class="literal">fdisk</code> and <code class="literal">bsdlabel</code> to work with slices, partitions, and boot code are contained in this chapter.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="checking_your_disk_setup"></a>Checking Your Disk Setup</h2></div></div></div><p>If
 you took the default settings when you installed the FreeBSD system, 
you might have put the entire BSD system on slice one, consuming the 
entire hard disk. Within that slice, you might have multiple partitions.
 For example, the output of the <code class="literal">mount</code> command <span class="strong"><strong>shows how the disk space is divided among several partitions</strong></span> that are then mounted in different places in the file system:<a id="IDX-CHP-7-0818" class="indexterm"></a><a id="IDX-CHP-7-0819" class="indexterm"></a><a id="IDX-CHP-7-0820" class="indexterm"></a><a id="IDX-CHP-7-0821" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>mount</code></strong>        <em class="replaceable"><code>Display mounted disk partitions</code></em>
/dev/ad0s1a on / (ufs, local)
devfs on /dev (devfs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)</pre><p>Four disk 
partitions are mounted in the above example. The first partition (a) on 
the first slice (s1) on the first disk (ad0) accessible from <code class="literal">/dev/ad0s1a</code> is mounted on the root file system (/). Partition 4 (<code class="literal">/dev/ad0s1d</code>) is mounted on <code class="literal">/var</code>, partition 5 (<code class="literal">/dev/ad0s1e</code>) is on <code class="literal">/tmp</code>, and partition 6 is on <code class="literal">/usr</code>. The devfs file system is where the computer's devices can be accessed (<code class="literal">/dev</code> directory) and isn't used to store data. One partition not shown here is the swap partition. You can <span class="strong"><strong>see available swap partitions</strong></span> using the <code class="literal">swapinfo</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>swapinfo -h</code></strong>                <em class="replaceable"><code>Display information about swap partitions</code></em>
Device          1K-blocks       Used     Avail Capacity
/dev/ad0s1b        487880         0B      476M     0%</pre><p>There is 
one swap partition in the example above that has 476MB of space 
available. Next, to get a sense of how the disk space is distributed 
among the partitions on your hard disk, you can use the <code class="literal">df</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>df -h</code></strong>      <em class="replaceable"><code>Display disk space usage</code></em>
Filesystem   Size    Used   Avail Capacity  Mounted on
/dev/ad0s1a  496M     39M    417M     9%    /
devfs        1.0K    1.0K      0B   100%    /dev
/dev/ad0s1e  496M     32K    456M     0%    /tmp
/dev/ad0s1f   16G    1.7G     13G    11%    /usr
/dev/ad0s1d  1.2G     19M    1.1G     2%    /var</pre><p>In this example, we assigned 20GB of a 40GB hard drive to the BSD slice (slice 1). The output of <code class="literal">df</code> shows how that disk space was divided among the root partition <code class="literal">/</code> (496MB), <code class="literal">/tmp</code> (496MB), <code class="literal">/var</code> (1.2GB) and <code class="literal">/usr</code> (16G). This default install expects you to keep most of your applications and data in the <code class="literal">/usr</code> partition. In fact, your system's <code class="literal">/home</code> directory (where user data are stored) as well as <code class="literal">/compat</code> and <code class="literal">/sys</code> directories are links to permanent directories in the <code class="literal">/usr</code> partition.</p><p>The last thing to do for now is <span class="strong"><strong>show how the disk slices are configured</strong></span> using the <code class="literal">fdisk</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>fdisk ad0</code></strong>             <em class="replaceable"><code>Show slice information for the first hard disk</code></em>
******* Working on device /dev/ad0 *******
parameters extracted from in-core disklabel are:
cylinders=79428 heads=16 sectors/track=63 (1008 blks/cyl)
...
Media sector size is 512
Warning: BIOS sector numbering starts with sector 1
Information from DOS bootblock is:
The data for partition 1 is:
sysid 165 (0xa5),(FreeBSD/NetBSD/386BSD)
    start 63, size 40949622 (19994 Meg), flag 80 (active)
        beg: cyl 0/ head 1/ sector 1;
        end: cyl 1023/ head 254/ sector 63
The data for partition 2 is:
&lt;UNUSED&gt;
The data for partition 3 is:
&lt;UNUSED&gt;
The data for partition 4 is:
&lt;UNUSED&gt;</pre><p>You can see that only the first slice is defined 
(although they happen to call them partitions here), and it consumes 
about 20GB of space (19994 Meg). So the other slices are available to be
 configured later (if needed).</p><p>The disk configuration just shown is used for most of the examples in this chapter.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="understanding_file_system_types"></a>Understanding File System Types</h2></div></div></div><p>To
 use FreeBSD, you can get by with very few different file system types. 
The UNIX File System (UFS) is used for most disk storage needs. As noted
 earlier, you also should have at least one partition defined as a swap 
area. However, cases where you might want to use other file system types
 with FreeBSD include:<a id="IDX-CHP-7-0822" class="indexterm"></a><a id="IDX-CHP-7-0823" class="indexterm"></a><a id="IDX-CHP-7-0824" class="indexterm"></a><a id="IDX-CHP-7-0825" class="indexterm"></a><a id="IDX-CHP-7-0826" class="indexterm"></a><a id="IDX-CHP-7-0827" class="indexterm"></a><a id="IDX-CHP-7-0828" class="indexterm"></a><a id="IDX-CHP-7-0829" class="indexterm"></a><a id="IDX-CHP-7-0830" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><span class="strong"><strong>Other Local Operating Systems:</strong></span>
 If multiple operating systems (such as Windows or Linux) are installed 
on your hard disk, you might want to access the data from the partitions
 containing those systems (even if only to read the data).</p></li><li class="listitem"><p><span class="strong"><strong>Other Media:</strong></span>
 You may have a CD, DVD, backup tape, or other media that contains data 
formatted in other file system types. Even in cases where FreeBSD can't 
create file systems of a certain type, it may be able to mount and use 
those file systems.</p></li></ul></div><p>Most of the examples in this chapter use UFS file systems to illustrate how a file system is created and managed. However, <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#file_system_types_supported_in_freebsd" title="Table 7-1. File System Types Supported in FreeBSD">Table 7-1</a> lists different file system types and describes when you might want to use them.</p><div class="table"><a id="file_system_types_supported_in_freebsd"></a><p class="title"><strong>Table 7-1. File System Types Supported in FreeBSD</strong></p><div class="table-contents">

File System Type | Description
-- | --
ufs | Default file system type used with FreeBSD and other BSD systems.
ext2fs | Most  commonly used file system with Linux is ext3. It contains journaling  features for safer data and fast reboots after unintended shutdowns.The  ext2 file system is the predecessor of ext3, but doesn't contain  journaling. Either type can be mounted as an ext2fs in FreeBSD. However,  journaling will not be enabled if you mount an ext3 file system using mount_ext2fs.
cd9660 | File  system type used on most data CDs and DVDs. Evolved from the High  Sierra file system (which was the original standard used on CDROM). May  contain Rock Ridge extensions to allow cd9660 file systems to support  long filenames and other information (file permissions, ownership, and  links).
msdosfs | MS-DOS file system. Can be used to mount older MS-DOS file systems, such as those on old floppy disks.
ntfs | Microsoft  New Technology File System (NTFS). Useful when file systems need to  share files with most Windows systems (as with dual booting or removable  drives).
reiserfs | Journaling  file system that used to be the default on some SUSE, Slackware, and  other Linux systems. Reiserfs is not well-supported on many BSD systems.
swap | Used on swap partitions to hold data temporarily when RAM is not currently available.
unionfs | Often  used on live CDs to give the appearance of being able to write to  read-only file systems, while the actual saved data resides in a  writeable area (such as a ramdisk).

</div></div><p>You can create your own entries for any hard disk or removable media partitions you want in the <code class="literal">/etc/fstab</code> file. Remote file systems (NFS, Samba, and others) can also contain entries in the <code class="literal">/etc/fstab</code> file to automatically mount those file systems at boot time or later by hand.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="mounting_file_systems_with_the_mount_com"></a>Mounting File Systems with the mount Command</h2></div></div></div><p>The <code class="literal">mount</code>
 command is used to view mounted file systems, as well as to mount any 
local (hard disk, USB drive, CD, DVD, and so on) or remote (NFS, Samba, 
and so on) file systems. Here are examples of the <code class="literal">mount</code> command for <span class="strong"><strong>listing mounted file systems</strong></span>:<a id="IDX-CHP-7-0927" class="indexterm"></a><a id="IDX-CHP-7-0928" class="indexterm"></a><a id="IDX-CHP-7-0929" class="indexterm"></a><a id="IDX-CHP-7-0930" class="indexterm"></a><a id="IDX-CHP-7-0931" class="indexterm"></a><a id="IDX-CHP-7-0932" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>mount</code></strong>                       <em class="replaceable"><code>List mounted remote and local file systems</code></em>
/dev/ad0s1a on / (ufs, local)
devfs on /dev (devfs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)
/dev/ad0s2 on /mnt/debian (ext2fs, local)
$ <strong class="userinput"><code>mount -v</code></strong>                    <em class="replaceable"><code>List mounted file systems with file system ids</code></em>
/dev/ad0s1a on / (ufs, local, fsid 3abeb447a6961229)
devfs on /dev (devfs, local, fsid 00ff000505000000)
/dev/ad0s1e on /tmp (ufs, local, soft-updates, fsid 3abeb447c27d4dec)
/dev/ad0s1f on /usr (ufs, local, soft-updates, fsid 3abeb44746a302f2)
/dev/ad0s1d on /var (ufs, local, soft-updates, fsid 3bbeb44797al9385)
/dev/ad0s2 on /mnt/debian (ext2fs, local, fsid 4f00000008000000)</pre><p>Use the <code class="literal">-t</code> option to <span class="strong"><strong>list only mounts of a specific file system type</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>mount -t ufs</code></strong>                  <em class="replaceable"><code>List mounted ufs file systems</code></em>
/dev/ad0s1a on / (ufs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)
$ <strong class="userinput"><code>mount -t ext2fs</code></strong>               <em class="replaceable"><code>List mounted ext2 file systems</code></em>
/dev/ad0s2 on /mnt/debian (ext2fs, local)</pre><p>Here is a simple <code class="literal">mount</code> command to <span class="strong"><strong>mount a local file system</strong></span> (the <code class="literal">/dev/ad0s4</code> device) on an existing directory named <code class="literal">/mnt/music</code>.</p><pre class="programlisting"># <strong class="userinput"><code>mount /dev/ad0s4 /mnt/music</code></strong>        <em class="replaceable"><code>Mount a local file system</code></em>
# <strong class="userinput"><code>mount -v /dev/ad0s4 /mnt/music/</code></strong>    <em class="replaceable"><code>Mount file system, more verbose</code></em></pre><p>In the examples above, the <code class="literal">mount</code> command will either look for an entry for <code class="literal">/dev/sda1</code> in the <code class="literal">/etc/fstab</code> file or try to guess the type of file system.</p><p>Use <code class="literal">-t</code> to <span class="strong"><strong>explicitly indicate the type of file system to mount</strong></span>:</p><pre class="programlisting"># <strong class="userinput"><code>mount -v -t ext2fs /dev/ad0s4 /mnt/music/</code></strong>  <em class="replaceable"><code>Mount an ext2 file system</code></em>
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)</pre><p>If you're mounting something that is listed in your <code class="literal">fstab</code> file already, you only need to specify one item: mount point or device. For example, with the following <code class="literal">fstab</code> entry:</p><pre class="programlisting">/dev/ad0s4         /mnt/music        ext2fs   rw       2 2</pre><p>you can <span class="strong"><strong>mount the file system using only some of the options</strong></span>:</p><pre class="programlisting"># <strong class="userinput"><code>mount -v /dev/ad0s4</code></strong>    <em class="replaceable"><code>Mount file system with device name only</code></em>
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)
# <strong class="userinput"><code>mount -v /mnt/music</code></strong>    <em class="replaceable"><code>Mount file system with mount point only</code></em>
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)</pre><p>You can <span class="strong"><strong>specify mount options</strong></span> by adding <code class="literal">-o</code> and a comma-separated list of options. They are the same options you can add to field 4 of the <code class="literal">/etc/fstab</code> file. By default, partitions are mounted with read/write access. You can explicitly indicate to <span class="strong"><strong>mount a file system as read/write (rw) or read-only (ro)</strong></span>:<a id="IDX-CHP-7-0933" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>mount -v -t ext2fs -o rw /dev/ad0s4 /mnt/music</code></strong>  <em class="replaceable"><code>Mount read/write</code></em>
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)
# <strong class="userinput"><code>mount -v -t ext2fs -o ro /dev/ad0s4 /mnt/music</code></strong>  <em class="replaceable"><code>Mount read-only</code></em>
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)</pre><p>A few other useful <code class="literal">mount</code> options you can use include:</p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><code class="literal">noatime</code>: Does not update the access time on files. Good on file systems with a lot of I/O, such as mail spools and logs.<a id="IDX-CHP-7-0934" class="indexterm"></a></p></li><li class="listitem"><p><code class="literal">noexec</code>: Prevents execution of binaries located on this file system. Can be used to increase security, for example for <code class="literal">/tmp</code> in environments with untrusted users.</p></li></ul></div><p>Just as you can swap to a file, you can <span class="strong"><strong>create a file system in a file and then mount it</strong></span> so you can view its contents as you would any file system. Creating and mounting such a file is described in the "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#creating_a_memory_disk_file_system" title="Creating a Memory Disk File System">Creating a Memory Disk File System</a>" section earlier in this chapter. A common situation where you might want to <span class="strong"><strong>mount a file in loopback</strong></span>
 is after downloading a BSD install CD or LiveCD. By mounting that CD 
image, you can view its contents or copy files from that image to your 
hard disk.</p><pre class="programlisting"># <strong class="userinput"><code>mdconfig -a -t vnode -f /usr/images/FreeSBIE-2.O.l-RELEASE.iso -u 1</code></strong>
# <strong class="userinput"><code>mkdir /mnt/freesbie</code></strong>
# <strong class="userinput"><code>mount -t cd9660 /dev/mdl /mnt/freesbie</code></strong>
# <strong class="userinput"><code>Is /mnt/freesbie/</code></strong>
.cshrc     boot          etc         media          rescue      tmp
.profile   boot.catalog  home        mnt            root        usr
COPYRIGHT  dev           lib         pkg_info.txt   sbin        uzip
bin        dist          libexec     proc           sys         var</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="unmounting_file_systems_with_umount"></a>Unmounting File Systems with umount</h2></div></div></div><p>To <span class="strong"><strong>unmount a file system</strong></span>, use the <code class="literal">umount</code> command. You can <code class="literal">umount</code> the file system using the device name or the mount point. You're better off <code class="literal">umount</code>ing with the mount point, to avoid mistyping the device name (many of which are very similar).<a id="IDX-CHP-7-0935" class="indexterm"></a><a id="IDX-CHP-7-0936" class="indexterm"></a><a id="IDX-CHP-7-0937" class="indexterm"></a><a id="IDX-CHP-7-0938" class="indexterm"></a><a id="IDX-CHP-7-0939" class="indexterm"></a><a id="IDX-CHP-7-0940" class="indexterm"></a><a id="IDX-CHP-7-0941" class="indexterm"></a><a id="IDX-CHP-7-0942" class="indexterm"></a><a id="IDX-CHP-7-0943" class="indexterm"></a><a id="IDX-CHP-7-0944" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>umount -v /dev/ad0s4</code></strong>        <em class="replaceable"><code>Unmount by device name</code></em>
/dev/sda1 umounted
# <strong class="userinput"><code>umount -v /mnt/music</code></strong>        <em class="replaceable"><code>Unmount by mount point</code></em>
/tmp/diskboot.img umounted</pre><p>If the device is busy, the unmount 
will fail. A common reason for an unmount to fail is that you have a 
shell open with the current directory of a directory inside the mount:</p><pre class="programlisting"># <strong class="userinput"><code>umount -v /mnt/mymount/</code></strong>
umount: unmount of /mnt/music failed: Device busy</pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="checking_file_systems"></a>Checking File Systems</h1></div></div></div><p>File systems are traditionally checked when the system first boots up. Settings in the <code class="literal">/etc/fstab</code> file are used to determine which file systems are checked before they are mounted. The <code class="literal">fsck</code> command, which actually depends on a set of file system-specific <code class="literal">fsck</code>
 commands, not only can check for consistency problems in a file system,
 it can also interactively repair those problems when necessary.<a id="IDX-CHP-7-0945" class="indexterm"></a><a id="IDX-CHP-7-0946" class="indexterm"></a><a id="IDX-CHP-7-0947" class="indexterm"></a><a id="IDX-CHP-7-0948" class="indexterm"></a><a id="IDX-CHP-7-0949" class="indexterm"></a><a id="IDX-CHP-7-0950" class="indexterm"></a><a id="IDX-CHP-7-0951" class="indexterm"></a><a id="IDX-CHP-7-0952" class="indexterm"></a><a id="IDX-CHP-7-0953" class="indexterm"></a><a id="IDX-CHP-7-0954" class="indexterm"></a><a id="IDX-CHP-7-0955" class="indexterm"></a><a id="IDX-CHP-7-0956" class="indexterm"></a><a id="IDX-CHP-7-0957" class="indexterm"></a><a id="IDX-CHP-7-0958" class="indexterm"></a><a id="IDX-CHP-7-0959" class="indexterm"></a></p><p>After file systems are mounted and users are allowed to access the system, <code class="literal">fsck</code> can be run again with the <code class="literal">-B</code> flag to do background checking. You can run <code class="literal">fsck</code> at any time to check, and possibly repair, a file system.<a id="IDX-CHP-7-0960" class="indexterm"></a><a id="IDX-CHP-7-0961" class="indexterm"></a></p><p>Instead of having <code class="literal">fsck</code>
 try to figure out the file system type you are checking, you can run 
the file system-specific commands directly on your file systems. These 
commands include <code class="literal">fsck_ufs</code> and <code class="literal">fsck_msdosfs</code>.</p><p>The following example shows how to <span class="strong"><strong>check a UFS file system</strong></span> by simply adding the device name of the disk partition you want to check with the <code class="literal">fsck_ufs</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>fsck_ufs /dev/ad0s4</code></strong>            <em class="replaceable"><code>Check UFS file system of inconsistencies</code></em>
** /dev/ad0s4
** Last Mounted on /mnt/extra
** Phase 1 - Check Blocks and Sizes
** Phase 2 - Check Pathnames
** Phase 3 - Check Connectivity
** Phase 4 - Check Reference Counts
** Phase 5 - Check Cyl groups
377 files, 864 used, 373871 free (15 frags, 46732 blocks, 0.0% fragmentation)</pre><p>This
 example shows a file system check on slice four of IDE disk 1 
(/dev/ad0s4). The slice is not currently mounted, so if fixes needed to 
be done to the disk, they could be. Here are some other examples of 
options you can use when checking a file system with the <code class="literal">fsck_ufs</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>fsck_ufs -B /dev/ad0s1f</code></strong>        <em class="replaceable"><code>Run check in the background</code></em>
# <strong class="userinput"><code>fsck_ufs -B -f ad0s1f</code></strong>     <em class="replaceable"><code>Force file system check, even if marked clean</code></em></pre><pre class="programlisting">** /usr/.snap/fsck_snapshot
** Last Mounted on /usr
** Phase 1 - Check Blocks and Sizes
** Phase 2 - Check Pathnames
** Phase 3 - Check Connectivity
** Phase 4 - Check Reference Counts
** Phase 5 - Check Cyl groups
198317 files, 1814392 used, 6730360 free (25136 frags, 838153 blocks, 0.3%
fragmentation)
# <strong class="userinput"><code>fsck_ufs -d /dev/ad0s1a</code></strong>     <em class="replaceable"><code>Print commands without executing (debug mode)</code></em>
# <strong class="userinput"><code>fsck_ufs -y /dev/ad0s1c</code></strong>     <em class="replaceable"><code>Make fsck say yes to any questions (like repairs)</code></em></pre><p>If you want to <span class="strong"><strong>check a DOS file system</strong></span>, you can use the <code class="literal">fsck_msdos</code> command. In this example, the second partition on a USB memory stick (<code class="literal">/dev/da0s2</code>) contains a DOS file system. You can create that DOS partition originally using the <code class="literal">newfs_msdos</code> command. (Note that memory sticks and SCSI drives device names begin with da, as opposed to IDE disks which are named <code class="literal">ad</code>.)<a id="IDX-CHP-7-0962" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>newfs_msdos /dev/md2a</code></strong>        <em class="replaceable"><code>Create DOS file system on USB device 1, slice 2</code></em>
# <strong class="userinput"><code>fsck_msdosfs /dev/da0s2</code></strong>      <em class="replaceable"><code>Check DOS partition (on 2nd slice, 1st da device)</code></em>
** /dev/da0s2 (NO WRITE)
** Phase 1 - Read and Compare FATs
** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
** Phase 4 - Checking for Lost Files
2712 files, 610448 free (38153 clusters)
MARK FILE SYSTEM CLEAN? no

***** FILE SYSTEM IS LEFT MARKED AS DIRTY *****</pre><p>Note that the 
file system was listed as NO WRITE, because it was currently mounted. So
 it could not be marked as clean. The file system could be marked as 
clean after unmounting the file system and running <code class="literal">fsck_msdosfs</code> again:</p><pre class="programlisting"># <strong class="userinput"><code>umount /dev/da0s2</code></strong>
# <strong class="userinput"><code>fsck_msdosfs /dev/da0s2</code></strong>      <em class="replaceable"><code>Run check again after unmounting</code></em>
** /dev/da0s2
** Phase 1 - Read and Compare FATs
** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
** Phase 4 - Checking for Lost Files
2712 files, 610448 free (38153 clusters)</pre><p>If <code class="literal">fsck</code> encounters errors during the file system check (and you have not indicated <code class="literal">-y</code> to automatically respond yes and continue), you can <span class="strong"><strong>interactively say whether or not you want to fix the errors</strong></span>. Here is an example:</p><pre class="programlisting"># <strong class="userinput"><code>fsck_msdosfs /dev/da0s2</code></strong>          <em class="replaceable"><code>Check a file system that has errors</code></em>
** /dev/da0s2
** Phase 1 - Read and Compare FATs</pre><pre class="programlisting">** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
/hello.txt starts with free cluster
Truncate? [yn] <strong class="userinput"><code>y</code></strong>
** Phase 4 - Checking for Lost Files
2713 files, 610448 free (38153 clusters)
MARK FILE SYSTEM CLEAN? [yn] <strong class="userinput"><code>y</code></strong>
MARKING FILE SYSTEM CLEAN

***** FILE SYSTEM WAS MODIFIED *****</pre><p>In the example just shown, the file <code class="literal">hello.txt</code>
 was open in a text editor when the memory stick containing the file was
 unplugged. This subsequent file system check showed the error, and I 
was able to correct it by typing <span class="strong"><strong>y</strong></span>.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="finding_out_about_file_system_use"></a>Finding Out About File System Use</h1></div></div></div><p>Running
 out of disk space can be annoying on your desktop system and 
potentially a disaster on your servers. To determine how much disk space
 is available and how much is currently in use, you can use the df 
command. To check how much space particular files and directories are 
consuming, use the <code class="literal">du</code> command.<a id="IDX-CHP-7-0963" class="indexterm"></a><a id="IDX-CHP-7-0964" class="indexterm"></a><a id="IDX-CHP-7-0965" class="indexterm"></a><a id="IDX-CHP-7-0966" class="indexterm"></a><a id="IDX-CHP-7-0967" class="indexterm"></a><a id="IDX-CHP-7-0968" class="indexterm"></a><a id="IDX-CHP-7-0969" class="indexterm"></a><a id="IDX-CHP-7-0970" class="indexterm"></a><a id="IDX-CHP-7-0971" class="indexterm"></a><a id="IDX-CHP-7-0972" class="indexterm"></a><a id="IDX-CHP-7-0973" class="indexterm"></a><a id="IDX-CHP-7-0974" class="indexterm"></a><a id="IDX-CHP-7-0975" class="indexterm"></a><a id="IDX-CHP-7-0976" class="indexterm"></a><a id="IDX-CHP-7-0977" class="indexterm"></a><a id="IDX-CHP-7-0978" class="indexterm"></a><a id="IDX-CHP-7-0979" class="indexterm"></a></p><p>The <code class="literal">df</code> command provides <span class="strong"><strong>utilization summaries of your mounted file systems</strong></span>. Using the <code class="literal">-h</code>
 option, you can have the data (which is shown in bytes by default) 
converted to kilobytes (K), megabytes (M) and gigabytes (G), to make 
that output more human-readable:<a id="IDX-CHP-7-0980" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>df -h</code></strong>          <em class="replaceable"><code>Display space on file systems in human readable form</code></em>
Filesystem     Size    Used  Avail  Capacity  Mounted on
/dev/ad0s1a    496M     39M   417M      9%    /
devfs          1.0K    1.0K     0B    100%    /dev
/dev/ad0s1e    496M     32K   456M      0%    /tmp
/dev/ad0s1f     16G    3.5G    12G     23%    /usr
/dev/ad0s1d    1.2G     19M   1.1G      2%    /var
/dev/ad0s2     7.3G    593M   6.4G      8%    /mnt/debian
/dev/da0s1      48M    856K    45M      2%    /mnt/da0s1</pre><p>Every 
file that is physically saved to a file system is represented by an 
inode. If your file system has many small files, it's possible that you 
might run out of inodes. To have the df command <span class="strong"><strong>check inode utilization</strong></span> use the <code class="literal">-i</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>df -hi</code></strong>         <em class="replaceable"><code>Display how many inodes are available and used</code></em>
Filesystem     Size    Used   Avail Capacity iused   ifree %iused  Mounted on
/dev/ad0s1a    496M     39M    417M     9%    1117   64673    2%   /
devfs          1.0K    1.0K      0B   100%       0       0  100%   /dev
/dev/ad0s1e    496M     34K    456M     0%      17   65773    0%   /tmp
/dev/ad0s1f     16G    3.5G     12G    23%  198316 2015570    9%   /usr
/dev/ad0s1d    1.2G     19M    1.1G     2%    2523  162339    2%   /var</pre><p>If you have network mounts (such as Samba or NFS), these will show up, too, in your df output. To <span class="strong"><strong>limit df output to local file systems</strong></span>, use the <code class="literal">−1</code> (as in local) option:</p><pre class="programlisting">$ <strong class="userinput"><code>df -h1</code></strong>         <em class="replaceable"><code>Display disk space only for local file systems</code></em></pre><p>To <span class="strong"><strong>display output for a particular file system type</strong></span>, use the <code class="literal">-T</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>df -ht ufs</code></strong>     <em class="replaceable"><code>Only display ufs file system types</code></em>
Filesystem     Size    Used   Avail Capacity  Mounted on
/dev/ad0s1a    496M     39M    417M     9%    /
  ...</pre><p>To <span class="strong"><strong>check for disk space usage for particular files or directories in a file system</strong></span>, use the <code class="literal">du</code> command. The following command was run as the user named francois:</p><pre class="programlisting">$ <strong class="userinput"><code>du -h /home/</code></strong>          <em class="replaceable"><code>Show disk space usage for /home directory</code></em>
du: /home/chris: Permission denied
4.0K    /home/francois/Mail
52K     /home/francois
64K     /home/</pre><p>The output shows that access to another home directory's disk use (in this case <code class="literal">/home/chris</code>) was denied for security reasons. So the next examples will show how to <span class="strong"><strong>avoid permission issues and get totals that are correct by using the root user account</strong></span>. This is clearly visible when we use -s to summarize</p><pre class="programlisting">$ <strong class="userinput"><code>du -sh /home</code></strong>   <em class="replaceable"><code>Regular user is denied space totals to others' homes</code></em>
du: /home/chris: Permission denied
du: /home/horatio199: Permission denied
64K     /home
# <strong class="userinput"><code>du -sh /home</code></strong>    <em class="replaceable"><code>You can display summary disk use as root user</code></em>
1.6G    /home</pre><p>You can <span class="strong"><strong>specify multiple directories</strong></span> with the <code class="literal">-c</code> option and total them up:</p><pre class="programlisting"># <strong class="userinput"><code>du -sch /home /var</code></strong>     <em class="replaceable"><code>Show directory and total summaries</code></em>
1.6G    /home
111M    /var
1.7G    total</pre><p>You can combine <code class="literal">du</code> with the <code class="literal">find</code> command <span class="strong"><strong>to check out disk space in all directories beneath a point in your directory structure</strong></span>. Use the following command to view the disk space used in directories beneath the <code class="literal">/var</code> file system:</p><pre class="programlisting"># <strong class="userinput"><code>find /var -maxdepth 1 -type d -exec du -sh {} \;</code></strong>
44M     /var
2.0K    /var/account
8.0K    /var/at</pre><pre class="programlisting">2.0K    /var/audit
 ...
438K    /var/log
 86K    /var/mail
4.0K    /var/msgs
53K     /var/named
2.0K    /var/preserve</pre></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id6"></a>Summary</h1></div></div></div><p>Creating
 and managing file systems is a critical part of BSD system 
administration. Most BSD systems use the UNIX File System (UFS) as the 
primary file system type for storing data. However, most BSD systems can
 mount and use data from a variety of file system types, including ext2,
 ext3, ntfs, msdos, reiserfs, and unionfs. It can also work with network
 file systems, such as NFS, nwfs, and smbfs.</p><p>You can partition hard disks with commands such as <code class="literal">fdisk</code> and <code class="literal">bsdlabel</code>. Tools for working with file systems include those that create file systems (<code class="literal">newfs</code>), mount/unmount file systems (<code class="literal">mount</code> and <code class="literal">umount</code>), and check for problems (<code class="literal">fsck</code>). To see how much space has been used in file systems, use the <code class="literal">df</code> and <code class="literal">du</code> commands.</p></div>Chapter 7. Administering File Systems

IN THIS CHAPTER

Understanding file system types

Partitioning disks with sysinstall, fdisk, and bsdlabel

Working with Linux file systems

Using swap with swapon, swapoff, and swapinfo

Mounting file systems

Unmounting file systems

Checking the systems

Checking disk space with du and df

File systems provide the structures in which files, directories, devices, and other elements of the system are accessed from your BSD system. FreeBSD primarily uses the UNIX File System (UFS), although it also supports many different types of file systems (ext3, msdos, cd9660, ntfs, and so on) to some extent. FreeBSD can also work with file systems on many different types of media (hard disks, CDs, USB flash drives, ZIP drives, and so on).

Creating and managing disk slices, partitions, and the file systems on partitions are among the most critical jobs in administering a BSD system. That's because if you mess up your file system, you might very well lose the critical data stored on your computer's hard disk or removable media.

This chapter contains commands for partitioning storage media, creating file systems, mounting and unmounting file systems, and checking file systems for errors and disk space.
Understanding File System Basics

Even though there are a lot of different file system types available for FreeBSD systems, there are not many that you need to set up a basic BSD system. If you are coming from a Linux or other UNIX system background, however, you should start by understanding how BSD systems divide up disks into slices and partitions.

In FreeBSD, the four primary parts into which you can divide a hard disk are called slices. Within each slice that's dedicated to FreeBSD, the disk space can be divided into what are referred to as partitions. You can have multiple partitions within a slice, each representing a different part of the total file system (such as /usr, /var, /tmp, and of course the root partition /).
Note

If you are coming from a Linux background, what BSD users call slices are what you refer to as partitions. The reason that Linux systems can have more than four partitions is that they can have extended partitions.
Setting Up the Disk Initially

Assuming you are starting to set up FreeBSD with a disk you can erase completely, the FreeBSD installer provides you with the opportunity to format your disk. The quick install procedure in [Chapter 2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch02.html) highlights the opportunities you have for setting up your disk for use with FreeBSD. That procedure lets you:

    Create Slices: Using the fdisk utility, you can choose to dedicate the entire hard disk to either compatibility mode (where you can add other operating systems later) or dedicated mode (where only a single BSD system can boot from the disk). To install other operating systems, as described later in this chapter, you need to select compatibility mode. (Note that the fdisk utility is different from the utility of the same name you find in DOS or Linux systems.

    Create Partitions: Within FreeBSD slices, you can create partitions using the bsdlabel utility. Partitions can include the normal UFS file systems and swap space, however.

In the process of creating slices and partitions, you will also install boot code in the master boot record and on the BSD slice itself. Details on using fdisk and bsdlabel to work with slices, partitions, and boot code are contained in this chapter.
Checking Your Disk Setup

If you took the default settings when you installed the FreeBSD system, you might have put the entire BSD system on slice one, consuming the entire hard disk. Within that slice, you might have multiple partitions. For example, the output of the mount command shows how the disk space is divided among several partitions that are then mounted in different places in the file system:

$ mount        Display mounted disk partitions
/dev/ad0s1a on / (ufs, local)
devfs on /dev (devfs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)

Four disk partitions are mounted in the above example. The first partition (a) on the first slice (s1) on the first disk (ad0) accessible from /dev/ad0s1a is mounted on the root file system (/). Partition 4 (/dev/ad0s1d) is mounted on /var, partition 5 (/dev/ad0s1e) is on /tmp, and partition 6 is on /usr. The devfs file system is where the computer's devices can be accessed (/dev directory) and isn't used to store data. One partition not shown here is the swap partition. You can see available swap partitions using the swapinfo command:

$ swapinfo -h                Display information about swap partitions
Device          1K-blocks       Used     Avail Capacity
/dev/ad0s1b        487880         0B      476M     0%

There is one swap partition in the example above that has 476MB of space available. Next, to get a sense of how the disk space is distributed among the partitions on your hard disk, you can use the df command as follows:

$ df -h      Display disk space usage
Filesystem   Size    Used   Avail Capacity  Mounted on
/dev/ad0s1a  496M     39M    417M     9%    /
devfs        1.0K    1.0K      0B   100%    /dev
/dev/ad0s1e  496M     32K    456M     0%    /tmp
/dev/ad0s1f   16G    1.7G     13G    11%    /usr
/dev/ad0s1d  1.2G     19M    1.1G     2%    /var

In this example, we assigned 20GB of a 40GB hard drive to the BSD slice (slice 1). The output of df shows how that disk space was divided among the root partition / (496MB), /tmp (496MB), /var (1.2GB) and /usr (16G). This default install expects you to keep most of your applications and data in the /usr partition. In fact, your system's /home directory (where user data are stored) as well as /compat and /sys directories are links to permanent directories in the /usr partition.

The last thing to do for now is show how the disk slices are configured using the fdisk command:

# fdisk ad0             Show slice information for the first hard disk
******* Working on device /dev/ad0 *******
parameters extracted from in-core disklabel are:
cylinders=79428 heads=16 sectors/track=63 (1008 blks/cyl)
...
Media sector size is 512
Warning: BIOS sector numbering starts with sector 1
Information from DOS bootblock is:
The data for partition 1 is:
sysid 165 (0xa5),(FreeBSD/NetBSD/386BSD)
    start 63, size 40949622 (19994 Meg), flag 80 (active)
        beg: cyl 0/ head 1/ sector 1;
        end: cyl 1023/ head 254/ sector 63
The data for partition 2 is:
<UNUSED>
The data for partition 3 is:
<UNUSED>
The data for partition 4 is:
<UNUSED>

You can see that only the first slice is defined (although they happen to call them partitions here), and it consumes about 20GB of space (19994 Meg). So the other slices are available to be configured later (if needed).

The disk configuration just shown is used for most of the examples in this chapter.
Understanding File System Types

To use FreeBSD, you can get by with very few different file system types. The UNIX File System (UFS) is used for most disk storage needs. As noted earlier, you also should have at least one partition defined as a swap area. However, cases where you might want to use other file system types with FreeBSD include:

    Other Local Operating Systems: If multiple operating systems (such as Windows or Linux) are installed on your hard disk, you might want to access the data from the partitions containing those systems (even if only to read the data).

    Other Media: You may have a CD, DVD, backup tape, or other media that contains data formatted in other file system types. Even in cases where FreeBSD can't create file systems of a certain type, it may be able to mount and use those file systems.

Most of the examples in this chapter use UFS file systems to illustrate how a file system is created and managed. However, [Table 7-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#file_system_types_supported_in_freebsd) lists different file system types and describes when you might want to use them.

Table 7-1. File System Types Supported in FreeBSD

File System Type
	

Description

ufs
	

Default file system type used with FreeBSD and other BSD systems.

ext2fs
	

Most commonly used file system with Linux is ext3. It contains journaling features for safer data and fast reboots after unintended shutdowns.The ext2 file system is the predecessor of ext3, but doesn't contain journaling. Either type can be mounted as an ext2fs in FreeBSD. However, journaling will not be enabled if you mount an ext3 file system using mount_ext2fs.

cd9660
	

File system type used on most data CDs and DVDs. Evolved from the High Sierra file system (which was the original standard used on CDROM). May contain Rock Ridge extensions to allow cd9660 file systems to support long filenames and other information (file permissions, ownership, and links).

msdosfs
	

MS-DOS file system. Can be used to mount older MS-DOS file systems, such as those on old floppy disks.

ntfs
	

Microsoft New Technology File System (NTFS). Useful when file systems need to share files with most Windows systems (as with dual booting or removable drives).

reiserfs
	

Journaling file system that used to be the default on some SUSE, Slackware, and other Linux systems. Reiserfs is not well-supported on many BSD systems.

swap
	

Used on swap partitions to hold data temporarily when RAM is not currently available.

unionfs
	

Often used on live CDs to give the appearance of being able to write to read-only file systems, while the actual saved data resides in a writeable area (such as a ramdisk).

Besides those file system types listed, there are also what are referred to as network shared file systems. Locally, a network shared file system may be a ufs, ntfs, or other normal file system type. However, all or part of those file systems can be shared with network protocols such as Samba (smbfs file system type), NFS (nfs), and NetWare (nwfs).

You can use procedures in the following sections to create, manage, mount, and otherwise use the file system types just described.
Creating and Managing File Systems

FreeBSD gives you the option of either having the installer create a default partitioning and file system scheme or letting you set that all up manually when you first install FreeBSD. It does this by running the sysinstall utility which in turn uses tools such as bsdlabel and fdisk to actually change your disk slices and partitions.

After your BSD system is installed, you can use sysinstall again to create or change partitions and slices. Or, you can use command-line utilities directly to change and work with your disk partitions and the file systems created on those partitions.
Slicing and Partitioning Hard Disks

Historically PC hard drives have used a 32-bit PC-BIOS partition table with a Master Boot Record (MBR). This limits the sizes of partitions (referred to as slices in BSD systems) to 2TB and only allows four primary partitions per drive. The use of extended partitions is a way to overcome the four-primary-partition limit. In order to overcome the 2TB limit, PC-BIOS partition tables are being replaced with GPT (GUID Partition Tables).

FreeBSD uses the fdisk utility to create and manage slices. It uses the bsdlabel utility to work with the partitions within each slice. Both have simplified interfaces available through the sysinstall utility.
Note

If you prefer to use graphical tools for partitioning, resizing, and otherwise manipulating your hard disk, you can try gparted or qtparted partitioning tools. The command names and package names are the same for those two tools.

Changing Disk Slices with sysinstall

To work with your hard disk slices and partitions in various ways, you can run the sysinstall utility. This provides a screen-oriented interface to the fdisk and bsdlabel commands. After starting sysinstall as root user, select the following to work with your disk slices:

Configure 
Slicing and Partitioning Hard Disks
 Fdisk     The Disk Slice (PC-style partition) Editor

Here is an example of the sysinstall Fdisk screen:

Disk name:     ad0                                    FDISK Partition Editor
DISK Geometry: 4983 cyls/255 heads/63 sectors = 80051895 sectors (39087MB)

Offset        Size(ST)        End     Name  PType       Desc  Subtype    Flags
0          63         62        -     12     unused        0
        63    40949622   40949684    ad0s1      8    freebsd      165
  40949685    15631245   56580929    ad0s2      4     ext2fs      131
  56580930     1558305   58139234    ad0s3      4 linux_swap      130
  58139235    21924189   80063423        -     12     unused        0

The following commands are supported (in upper or lower case):
A = Use Entire Disk   G = set Drive Geometry   C = Create Slice   F = 'DD' mode
D = Delete Slice      Z = Toggle Size Units    S = Set Bootable   | = Wizard m.
T = Change Type       U = Undo All Changes     W = Write Changes

Use F1 or ? to get more help, arrow keys to select.

The following are some selections you can make from the Fdisk screen to change your BSD slices (PC partitions). Keep in mind that your PC partition table will not change until you write the changes to disk (by pressing w). Also, note that at any time before a write you can undo your changes by typing the following key:

U     Undo any changes made since previous write

To change or delete an existing slice, use the arrow keys to highlight the slice you want to change or delete. Then type one of the following to change it:

D    Deletes the highlighted slice
T    Change the slice type (PC partition types)
                            Use 165 (FreeBSD), 6 (DOS FAT16), 7 (NTFS), 130 (Linux swap), 131 (Linux)
S   Set the current slice as bootable

To create a new slice, use the arrow keys to highlight the unused space entry. Then type the following to start creating the slice:

C   Create a new slice from unused space

You are asked to enter the size of the new slice (such as, 10G, 10705M, or 10962094K). Next enter the slice (PC partition) type as 165 for FreeBSD, 6 for DOS, 7 for NTFS, 130 for Linux swap, or 131 for Linux.

Here are some other things to do with the sysinstall FDISK Partition Editor:

A     Assigns the entire disk to the first slice (only do this at first install)
Z     Steps through display of slice sizes (standard, KB, MB, and GB)
G     Change the geometry of the drive

When you are done, type the following to write all changes to the partition table:

W     Write changes to partition table

To exit without saving changes, type q. At this point, sysinstall also gives you the option of installing a boot manager on the drive. If your system is running, you probably don't want to mess with the boot manager at this point (so select None).

Changing Disk Slices with fdisk

The fdisk command is a useful BSD tool for listing and changing disk slices. Keep in mind that modifying or deleting slices can cause valuable data to be removed, so be sure of your changes before writing them to disk. To use the fdisk command to list information about the slices on your hard disk, type the following commands as root user:

# fdisk -p ad0          Display slice table information in config file format
# /dev/ad0
g c79428 h16 s63
p 1 0xa5 63 40949622
p 2 0x83 40949685 15631245
a 2
p 3 0x82 56580930 1558305
# fdisk -s ad0        Display slice table summary information
/dev/ad0: 79428 cyl 16 hd 63 sec
Part        Start        Size Type Flags
   1:          63    40949622 0xa5 0x00
   2:    40949685    15631245 0x83 0x80
   3:    56580930     1558305 0x82 0x00
# fdisk ad0          Long list of disk slices for the first IDE hard disk (ad0)
   ...
The data for partition 1 is:
sysid 165 (0xa5),(FreeBSD/NetBSD/386BSD)
    start 63, size 40949622 (19994 Meg), flag 80 (active)
        beg: cyl 0/ head 1/ sector 1;
        end: cyl 1023/ head 254/ sector 63
The data for partition 2 is:
sysid 131 (0x83),(Linux native)
    start 40949685, size 15631245 (7632 Meg), flag 0
        beg: cyl 1023/ head 254/ sector 63;
        end: cyl 1023/ head 254/ sector 63
The data for partition 3 is:
sysid 130 (0x82),(Linux swap or Solaris x86)

start 56580930, size 1558305 (760 Meg), flag 0
        beg: cyl 1023/ head 254/ sector 63;
        end: cyl 1023/ head 254/ sector 63
The data for partition 4 is:
<UNUSED>

The output just displayed shows three configured partitions and one that is unused. FreeBSD is assigned to the first slice (it contains all BSD partitions, which are described later). The second is a native Linux slice (an entire Debian root file system happens to be installed there). The third slice contains the Linux swap area.

There are several ways you can change existing slices using the fdisk command:
Warning

Here is where you can do real damage to your existing file systems. Be sure to have backup copies of important data. If you are uncomfortable changing partition tables, try to find an expert to help.

# fdisk -a ad0    Change active slice, to boot from different slice by default
Partition 1 is marked as active
Do you want to change the active partition? [n] y
Supply a decimal value for "active partition" [1] 2     Change slice 2 to active
Are you happy with this choice [n] y
...
2: sysid 131 (0x83), (Linux native)
    start 40949685, size 15631245 (7632 Meg), flag 80 (active)
    ...
Should we write new partition table? [n] y           Write changes to table

# fdisk -i ad0       Interactively change slice table
******* Working on device /dev/ad0 *******
parameters extracted from in-core disklabel are:
cylinders=79428 heads=16 sectors/track=63 (1008 blks/cyl)
   ...
Do you want to change our idea of what BIOS thinks?[n] n  No to change disk geom
   ...
Data for partition 1 is:
sysid 165 (0xa5),(FreeBSD/NetBSD/386BSD)
    start 63, size 40949622 (19994 Meg), flag 80 (active)
        beg: cyl 0/ head 1/ sector 1;
        end: cyl 1023/ head 254/ sector 63
Do you want to change it? [n] y
Supply a decimal value for "sysid (165=FreeBSD)" [165] 165
Supply a decimal value for "start" [63] 63
Supply a decimal value for "size" [80063361] 80063361
Explicitly specify beg/end address ? [n] y
   ...
Do you want to change the active partition? [n] n
   ...
Should we write new partition table?[n] y   Danger! y writes changes, n doesn't

The previous procedure stepped through changing the settings associated with an existing slice (the first slice on your first hard disk). To create a new slice, run the same command, stepping past all defined slices, until you get to a slice marked <UNUSED>. Then type y and proceed as follows:

# fdisk -i ad0
   ...
The data for partition 4 is:
<UNUSED>
Do you want to change it? [n] y
Supply a decimal value for "sysid (165=FreeBSD)" [165] 165
Supply a decimal value for "start" [58139235] 58139235
Supply a decimal value for "size" [1558305] 1558305
Explicitly specify beg/end address ? [n] n
sysid 165 (0xa5),(FreeBSD/NetBSD/386BSD)
    start 58139235, size 1558305 (760 Meg), flag 0
        beg: cyl 333/ head 13/ sector 1;
        end: cyl 855/ head 11/ sector 63
Are we happy with this entry? [n] y
Partition 2 is marked active
Do you want to change the active partition? [n] n

We haven't changed the partition table yet. This is your last chance.
    ...
Should we write new partition table? [n] y

The example just shown started at the first available point after the third slice. The file system type was specified as FreeBSD (165). With the new slice created you can go on to partition that slice into smaller sections.

Changing Partitions with sysinstall

BSD systems refer to the separate disk areas within a slice as partitions. Creating separate partitions allows an administrator to assign separate disk space to different parts of the file system. Using the sysinstall or bsdlabel utilities, you can list, configure, and change the partitions within your BSD slice.
Note

Your BSD system is probably not configured to allow you to change disk partitions by default. To open permissions to modify your partitions, type the following command as the root user: sysctl kern.geom.debugflags=16. Everything you do after this point should be done with great consideration, since you can very easily make the data on your disk inaccessible.

Type sysinstall as root user. Then select the following to open the FreeBSD Disklabel Editor:

Configure 
Slicing and Partitioning Hard Disks
 Label    The disk Label editor

The following example of the FreeBSD Disklabel Editor displays all BSD slices on the local hard disk:

FreeBSD Disklabel Editor

Disk: ad0       Partition name: ad0s1   Free: 0 blocks (0MB)
Disk: ad0       Partition name: ad0s4   Free: 1558305 blocks (760MB)

Part      Mount           Size Newfs   Part      Mount          Size Newfs
----      -----           ---- -----   ----      -----          ---- -----
ad0s1a    <none>         512MB *
ad0s1b    swap           476MB SWAP
ad0s1d    <none>        1262MB *
ad0s1e    <none>         512MB *
ad0s1f    <none>        7232MB *

The following commands are valid here (upper or lower case):
C = Create        D = Delete   M = Mount pt.            W = Write
N = Newfs Opts    Q = Finish   S = Toggle SoftUpdates   Z = Custom Newfs
T = Toggle Newfs  U = Undo     A = Auto Defaults        R = Delete+Merge
Use F1 or ? to get more help, arrow keys to select.

The previous example shows the first IDE hard disk (ad0) containing two slices (ad0s1 and ad0s4) that are configured as FreeBSD slices. The first slice is where the entire operating system is installed. The second slice contains 760MB of disk space, all of which is currently free.

To create partitions on a slice using available disk space, highlight the slice you want (in this case, ad0s4) and press c. You are prompted for the following information:

    Partition size: Identify how much space should be assigned to the partition in blocks, gigabytes (G), or megagytes (M) up to the maximum amount available on the disk.

    File system or swap: Indicate whether the disk will contain a file system or swap space.

    Mount point: If it's a file system, specify the point in the file system where the partition will be mounted (for example, /mnt/music). You should create this mount point before creating the partition (as root, type mkdir /mnt/music).

The new partition is created. In this example, here is what the new partition looked like:

ad0s4a    /mnt/music   100MB UFS2+S Y

You can also change existing partitions in different ways. For example, with the partition just created highlighted, here are some ways of changing that partition:

U     Undo any changes made since previous write
N     Add additional UFS newfs options while creating this file system

M     Change the mount point to a different place in the file system
D     Deletes the highlighted partition

When you are done making changes, type the following to write all changes to the disk label:

W     Write changes to partition table

If you want to just exit without saving changes, simply type Q.

Changing Partitions with bsdlabel

The bsdlabel provides a command-line alternative to sysinstall for changing the partitions you have on a BSD slice. To view partition information on a particular BSD slice, type the following:

# bsdlabel ad0s1      Display partition information from a BSD slice
  # /dev/ad0s1:
  8 partitions:
  #        size    offset    fstype   [fsize bsize bps/cpg]
    a:  1048576         0    4.2BSD        0     0     0
    b:   975760   1048576      swap
    c: 40949622         0    unused        0     0      # "raw" part, don't edit
    d:  2584576   2024336    4.2BSD        0     0     0
    e:  1048576   4608912    4.2BSD        0     0     0
    f: 35292134   5657488    4.2BSD        0     0     0

There are several ways you can create or change labels for an existing slice (don't do this on slices that have data you want to keep):

# bsdlabel -n -w ad0s4   Show results of writing a label, but not writing
# bsdlabel -w ad0s4      Writing a standard label to disk 1, slice 4 (ad0s4)
# bsdlabel -e ad0s4      Opens the label for ad0s4 in an editor

With the -w option, a standard label is added to the slice. The standard label assigned the entire slice as a single partition. By editing the label (-e), which opens the label in the vi editor, you can identify the file system type as 4.2BSD. Next, you need to create a file system on the new partition.

Creating a UFS File System on a Partition

To create a UFS file system on an empty partition, you can use the newfs command. In the example above, because you made the entire label a single partition, you can identify the entire slice as containing the new file system. Here is an example:

# newfs -N /dev/ad0s4   Show results of adding UFS files system, but not writing
/dev/ad0s4: 760.9MB (1558304 sectors) block size 16384, fragment size 2048
        using 5 cylinder groups of 183.77MB, 11761 blks, 23552 inodes.
super-block backups (for fsck -b #) at:
 160, 376512, 752864, 1129216, 1505568
# newfs /dev/ad0s4      Write the UFS file system to disk 1, slice 4

At this point, your file system should be ready to use. Later, we describe more about how to use the mount command to mount file systems. For the moment, you could try the following to quickly check that the new file system can be mounted:

# mkdir /mnt/music              Create the mount point directory
# mount /dev/ad0s4 /mnt/music   Mount filesystem on disk 1,slice 4 to /mnt/music

Working with Linux-Compatible File Systems

Having Linux compatibility software included with FreeBSD makes it possible to have Linux-compatible file systems, such as ext2 and ext3 file systems. Besides including tools (such as mkfs.ext2 and mkfs.ext3) for creating Linux file systems, there are also tools for checking (fsck.ext2 and fsck.ext3) and adjusting parameters (tune2fs) of a Linux file system. (You need to add Linux Compatibility during installation to get these features.)

The device examples below create and use the ext2 file system on the third slice of the first IDE hard disk (/dev/ad0a1). If instead of working with an IDE drive you are using a SCSI or USB memory stick, the first such disk would be identified as a da drive. When you go to create a Linux-compatible file system, you can do so by either creating it to the entire drive (da0) or a slice on that drive (da0s1).

Creating Linux-Compatible File Systems

To create a Linux-compatible file system in FreeBSD, you can start by creating a slice dedicated to Linux. Refer to the "Changing Disk Slices with sysinstall" section earlier in this chapter for information on creating a slice. Then assign that slice to a partition type of 131 (Linux ext2fs). You are now ready to make an ext2 or ext3 file system on that partition.
Note

If procedures in this chapter don't work, make sure that you have the Linux compatibility feature installed and the Linux driver loaded (kldload linux). Keep in mind that ext2 and ext3 support is not particularly stable. For production machines we recommend using the UFS file system in most cases.

Here are some examples using the mkfs.ext2 and mkfs.ext3 commands to create an ext2 or ext3 file system on a Linux (ext2fs) slice:

# cd /usr/compat/linux/sbin    Change to Linux sbin (or add to your $PATH)
# ./mkfs.ext2 -v /dev/ad0s4    Create ext2 file system on disk 1/slice 4 (ad0s4)
mke2fs 1.38 (30-Jun-2005)
/dev/ad0s4 is not a block special device.
Proceed anyway? (y,n) y
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
97536 inodes, 194788 blocks

9739 blocks (5.00%) reserved for the super user
First data block=0
Maximum filesystem blocks=201326592
6 block groups
32768 blocks per group, 32768 fragments per group
16256 inodes per group
Superblock backups stored on blocks:
        32768, 98304, 163840
  ...
# ./mkfs.ext2 -v -c /dev/ad0s4      Verbose and scan for bad blocks
    ...
/dev/ad0s4 is not a block special device.
Proceed anyway? (y,n) y
    ...
Running command: badblocks -b 4096 -s /dev/ad0s4 194788
Checking for bad blocks (read-only test): done 788
    ...
# ./mkfs.ext3 -v -c /dev/ad0s4    Same a previous, but creates ext3 file system

Viewing and Changing Linux File System Attributes

Using the tune2fs or dumpe2fs commands you can view attributes of ext2 and ext3 file systems. The tune2fs command can also be used to change file system attributes. Here are examples (both commands produce the same output):

# cd /usr/compat/linux/sbin          Change to Linux sbin directory
# ./tune2fs −1 /dev/ad0s4 | less      View tunable file system attributes
# ./dumpe2fs -h /dev/ad0s4 | less     Same as tune2fs output
Filesystem volume name:   mypartition
Last mounted on:          <not available>
Filesystem UUID:          86d67872-3c9c-456a-986b-25c802d060c9
Filesystem magic number:  0xEF53
Filesystem revision #:    1 (dynamic)
Filesystem features:      has_journal resize_inode filetype sparse_super
large_file
Default mount options:    (none)
Filesystem state:         clean
Errors behavior:          Continue
Filesystem OS type:       Linux
Inode count:              97536
Block count:              194788
Reserved block count:     9739
Free blocks:              187424
Free inodes:              97525
First block:              0
Block size:               4096
Fragment size:            4096
Reserved GDT blocks:      47
Blocks per group:         32768
Fragments per group:      32768
Inodes per group:         16256
Inode blocks per group:   508
Filesystem created:       Tue Feb 19 00:41:23 2008

Last mount time:          n/a
Last write time:          Tue Feb 19 00:41:25 2008
Mount count:              0
Maximum mount count:      36
Last checked:             Tue Feb 19 00:41:23 2008
Check interval:           15552000 (6 months)
Next check after:         Sun Aug 17 01:41:23 2008
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group wheel)

The output shows a lot of information about the file system. For example, if you have a file system that needs to create many small files (such as a news server), you can check that you don't run out of inodes. Setting the Maximum mount count ensures that the file system is checked for errors after it has been mounted the selected number of times. You can also find dates and times for when a file system was created, last mounted, and last written to.

To change settings on an existing ext2 or ext3 file system, you can use the tune2fs command. The following command changes the number of mounts before a forced file system check:

# tune2fs -c 31 /dev/ad0s4     Sets # of mounts before check is forced
tune2fs 1.38 (30-Jun-2005)
Setting maximal mount count to 31

If you'd like to switch to forced file system checks based on time interval rather than number of mounts, disable mount count checking by setting it to negative 1 (-1):

# tune2fs -c −1 /dev/ad0s4
tune2fs 1.38 (30-Jun-2005)
Setting maximal mount count to −1

Use the -i option to enable time-dependent checking. Here are some examples:

# tune2fs -i 10 /dev/ad0s4        Check after 10 days
# tune2fs -i Id /dev/ad0s4        Check after 1 day
# tune2fs -i 3w /dev/ad0s4        Check after 3 weeks
# tune2fs -i 6m /dev/ad0s4        Check after 6 months
# tune2fs -i 0 /dev/ad0s4         Disable time-dependent checking

Be sure you always have either mount count- or time-dependent checking turned on.
Creating a Memory Disk File System

If you want to make a file system that is more portable (in other words, not tied to a physical disk), you can create a memory disk file system. A memory disk file system is one that sits within a file on an existing file system. You can format it as a file system, mount and unmount it, and even move it around and use it from different computers.

Memory disk file systems are useful for such things as backing up data, creating live CDs, or running dedicated virtual operating systems. In the example that follows, you create a blank 1GB disk image file, format it as a file system, and then mount it to access data on the file system:

# dd if=/dev/zero of=mydisk count=2048000    Create zero-filled 1GB file
2048000+0 records in
2048000+0 records out
1048576000 bytes transferred in 56.519717 secs (18552393 bytes/sec)
# du -sh mydisk                           Check memory disk file size
1.0G   mydisk
# mdconfig -a -t vnode -f mydisk -u 2     Identifies mydisk as memory disk file
# bsdlabel -w md2 auto                    Adds BSD label to file
# newfs md2a                              Creates UFS file system
/dev/md2a: 1000.0MB (2047984 sectors) block size 16384, fragment size 2048
        using 6 cylinder groups of 183.77MB, 11761 blks, 23552 inodes.
super-block backups (for fsck -b #) at:
 160, 376512, 752864, 1129216, 1505568, 1881920
# mkdir /mnt/mydisk                       Creates mount point
# mount /dev/md2a /mnt/mydisk             Mounts memory disk

In this procedure, the dd command creates an empty disk image file of 2048000 blocks (about 1 GB). The mdconfig command identifies the mydisk file as the storage area for the memory disk. The bsdlabel command adds the BSD label to the file image. The newfs command creates a UFS file system on that image.

When the virtual file system is mounted, you can access it as you would any file system. When you are done with the file system, leave it and unmount it:

# cd /mnt/mydisk           Change to the mount point
# mkdir test               Create a directory on the file system
# cp /etc/hosts .          Copy a file to the file system
# cd                       Leave the file system
# umount /mnt/mydisk       Unmount the file system

With the virtual file system unmounted, you could move it to another system or burn it to a CD to use a file system in another location. If you don't want the file system any more, simply delete the file.
Creating and Using Swap Partitions

Swap partitions are needed in BSD systems to hold data that overflows from your system's RAM. If you didn't create a swap partition when you installed BSD, you can create it later manually. You can create your swap area either on a regular disk partition (identify a new partition as swap when you create partitions as described earlier) or in a file formatted as a swap partition.

If you don't have a spare partition, you can create a swap area within a file as follows:

# dd if=/dev/zero of=/tmp/swapfile00 count=65536
65536+0 records in
65536+0 records out
33554432 bytes transferred in 1.541522 secs (21767079 bytes/sec)

# chmod 600 /tmp/swapfile00
# mdconfig -a -t vnode -f /tmp/swapfile00 -u −0
# swapon /dev/md0

The dd command above creates a 32MB file named swapfile00. The chmod command locks down the permissions on the file. The mdconfig command configures the swap file as an md device.

After you have created a swap partition or swap file, you need to tell the system to use the swap area you made using the swapon command. This is similar to what happens at boot time. Here are examples:

# swapon /dev/md0                Turn swap on for /dev/md0 partition

You can use the swapinfo command to see a list of your swap files and partitions:

# swapinfo            View all swap files and partitions that are on
Filename                   1K-blocks   Used     Avail  Capacity
/dev/ad0s1b                   487880     0     487880      0%
/dev/md0                       32768     0      32768      0%
Total                         520648     0     520648      0%
# swapinfo -h         View all swap files and partitions in megabytes
Device         1K-blocks     Used    Avail Capacity
/dev/ad0s1b       487880       0B     476M     0%
/dev/md0           32768       0B      32M     0%
Total             520648       0B     508M     0%
# swapinfo -k         View all swap files and partitions in kilobytes

To turn off a swap area, you can use the swapoff command. Only do this if you are sure your swap area is not being used, because it may crash the system:

# swapoff /dev/md0      Turn off swap file
# swapoff /dev/ad0s1b   Turn off swap partition
# swapoff -a            Turn off all swap partitions

Mounting and Unmounting File Systems

Before you can use a regular, non-swap file system, you need to attach it to a directory in your computer's file system tree by mounting it. Your root file system (/) and other file systems you use on an ongoing basis are typically mounted automatically based on entries in your /etc/fstab file. Other file systems can be mounted manually as they are needed, using the mount command.
Mounting File Systems from the fstab File

When you first install FreeBSD, the /etc/fstab file is usually set up automatically to contain information about your root partition and other partitions. Those partitions can then be set to mount at boot time or be ready to mount manually (with mount points and other options ready to use when a manual mount is done).

Here is an example of a /etc/fstab file:

# Device        Mountpoint    FStype    Options      Dump  Pass#
/dev/ad0s1b     none          swap      sw           0     0
/dev/ad0s1a     /             ufs       rw           1     1
/dev/ad0s1e     /tmp          ufs       rw           2     2
/dev/ad0s1f     /usr          ufs       rw           2     2
/dev/ad0s1d     /var          ufs       rw           2     2
/dev/acd0       /cdrom        cd9660    ro,noauto    0     0
/dev/ad0s2      /mnt/debian   ext2fs    rw           0     0

All the file systems are mounted automatically, except for the CD drive at /dev/acd0 (as indicated by the noauto option). The root (\), /tmp, /usr, and /var partitions are regular UFS file systems and are mounted read/write (rw). The /dev/ads2 slice (disk slice 2) was added manually in this example to mount the Debian GNU/Linux partition located on that device.

[Table 7-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#fields_in_solidus_etc_solidus_fstab_file) describes each field in the /etc/fstab file.

Table 7-2. Fields in /etc/fstab File

Field
	

Description

1
	

The device name representing the file system. This is the device name of the partition to mount (such as /dev/ad0s1a). It can also contain the device name representing a slice (as in /dev/ad0s2 for slice 2) if the entire slice is dedicated to a single file system.

2
	

The mount point in the file system. The file system contains all data from the mount point down the directory tree structure, unless another file system is mounted at some point beneath it.

3
	

The file system type. See [Table 7-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#file_system_types_supported_in_freebsd) for a list of many common file system types.

4
	

mount command options. Examples of mount options include noauto (to prevent the file system from mounting at boot time) or ro (to mount the file system read-only). Commas must separate options. See the mount command manual page (under the -o option) for information on other supported options.

5
	

Dump file system? This field is only significant if you run backups with dump. Positive numbers signify that the file system should be dumped. A number 1 means that the file system needs to be dumped first (this is used for the root file system). A number 2 assumes that the file system can be dumped at any point after the root file system is checked.

6
	

File system check? The number in this field indicates whether or not the file system needs to be checked with fsck. A zero indicates that the file system should not be checked. As with the dump indicators, number 1 means that the file system needs to be checked first (this is used for the root file system). A number 2 assumes that the file system can be checked at any point after the root file system is checked.

You can create your own entries for any hard disk or removable media partitions you want in the /etc/fstab file. Remote file systems (NFS, Samba, and others) can also contain entries in the /etc/fstab file to automatically mount those file systems at boot time or later by hand.
Mounting File Systems with the mount Command

The mount command is used to view mounted file systems, as well as to mount any local (hard disk, USB drive, CD, DVD, and so on) or remote (NFS, Samba, and so on) file systems. Here are examples of the mount command for listing mounted file systems:

$ mount                       List mounted remote and local file systems
/dev/ad0s1a on / (ufs, local)
devfs on /dev (devfs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)
/dev/ad0s2 on /mnt/debian (ext2fs, local)
$ mount -v                    List mounted file systems with file system ids
/dev/ad0s1a on / (ufs, local, fsid 3abeb447a6961229)
devfs on /dev (devfs, local, fsid 00ff000505000000)
/dev/ad0s1e on /tmp (ufs, local, soft-updates, fsid 3abeb447c27d4dec)
/dev/ad0s1f on /usr (ufs, local, soft-updates, fsid 3abeb44746a302f2)
/dev/ad0s1d on /var (ufs, local, soft-updates, fsid 3bbeb44797al9385)
/dev/ad0s2 on /mnt/debian (ext2fs, local, fsid 4f00000008000000)

Use the -t option to list only mounts of a specific file system type:

$ mount -t ufs                  List mounted ufs file systems
/dev/ad0s1a on / (ufs, local)
/dev/ad0s1e on /tmp (ufs, local, soft-updates)
/dev/ad0s1f on /usr (ufs, local, soft-updates)
/dev/ad0s1d on /var (ufs, local, soft-updates)
$ mount -t ext2fs               List mounted ext2 file systems
/dev/ad0s2 on /mnt/debian (ext2fs, local)

Here is a simple mount command to mount a local file system (the /dev/ad0s4 device) on an existing directory named /mnt/music.

# mount /dev/ad0s4 /mnt/music        Mount a local file system
# mount -v /dev/ad0s4 /mnt/music/    Mount file system, more verbose

In the examples above, the mount command will either look for an entry for /dev/sda1 in the /etc/fstab file or try to guess the type of file system.

Use -t to explicitly indicate the type of file system to mount:

# mount -v -t ext2fs /dev/ad0s4 /mnt/music/  Mount an ext2 file system
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)

If you're mounting something that is listed in your fstab file already, you only need to specify one item: mount point or device. For example, with the following fstab entry:

/dev/ad0s4         /mnt/music        ext2fs   rw       2 2

you can mount the file system using only some of the options:

# mount -v /dev/ad0s4    Mount file system with device name only
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)
# mount -v /mnt/music    Mount file system with mount point only
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)

You can specify mount options by adding -o and a comma-separated list of options. They are the same options you can add to field 4 of the /etc/fstab file. By default, partitions are mounted with read/write access. You can explicitly indicate to mount a file system as read/write (rw) or read-only (ro):

# mount -v -t ext2fs -o rw /dev/ad0s4 /mnt/music  Mount read/write
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)
# mount -v -t ext2fs -o ro /dev/ad0s4 /mnt/music  Mount read-only
/dev/ad0s4 on /mnt/music (ext2fs, local, fsid 5e00000008000000)

A few other useful mount options you can use include:

    noatime: Does not update the access time on files. Good on file systems with a lot of I/O, such as mail spools and logs.

    noexec: Prevents execution of binaries located on this file system. Can be used to increase security, for example for /tmp in environments with untrusted users.

Just as you can swap to a file, you can create a file system in a file and then mount it so you can view its contents as you would any file system. Creating and mounting such a file is described in the "[Creating a Memory Disk File System](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html#creating_a_memory_disk_file_system)" section earlier in this chapter. A common situation where you might want to mount a file in loopback is after downloading a BSD install CD or LiveCD. By mounting that CD image, you can view its contents or copy files from that image to your hard disk.

# mdconfig -a -t vnode -f /usr/images/FreeSBIE-2.O.l-RELEASE.iso -u 1
# mkdir /mnt/freesbie
# mount -t cd9660 /dev/mdl /mnt/freesbie
# Is /mnt/freesbie/
.cshrc     boot          etc         media          rescue      tmp
.profile   boot.catalog  home        mnt            root        usr
COPYRIGHT  dev           lib         pkg_info.txt   sbin        uzip
bin        dist          libexec     proc           sys         var

Unmounting File Systems with umount

To unmount a file system, use the umount command. You can umount the file system using the device name or the mount point. You're better off umounting with the mount point, to avoid mistyping the device name (many of which are very similar).

# umount -v /dev/ad0s4        Unmount by device name
/dev/sda1 umounted
# umount -v /mnt/music        Unmount by mount point
/tmp/diskboot.img umounted

If the device is busy, the unmount will fail. A common reason for an unmount to fail is that you have a shell open with the current directory of a directory inside the mount:

# umount -v /mnt/mymount/
umount: unmount of /mnt/music failed: Device busy

Checking File Systems

File systems are traditionally checked when the system first boots up. Settings in the /etc/fstab file are used to determine which file systems are checked before they are mounted. The fsck command, which actually depends on a set of file system-specific fsck commands, not only can check for consistency problems in a file system, it can also interactively repair those problems when necessary.

After file systems are mounted and users are allowed to access the system, fsck can be run again with the -B flag to do background checking. You can run fsck at any time to check, and possibly repair, a file system.

Instead of having fsck try to figure out the file system type you are checking, you can run the file system-specific commands directly on your file systems. These commands include fsck_ufs and fsck_msdosfs.

The following example shows how to check a UFS file system by simply adding the device name of the disk partition you want to check with the fsck_ufs command:

# fsck_ufs /dev/ad0s4            Check UFS file system of inconsistencies
** /dev/ad0s4
** Last Mounted on /mnt/extra
** Phase 1 - Check Blocks and Sizes
** Phase 2 - Check Pathnames
** Phase 3 - Check Connectivity
** Phase 4 - Check Reference Counts
** Phase 5 - Check Cyl groups
377 files, 864 used, 373871 free (15 frags, 46732 blocks, 0.0% fragmentation)

This example shows a file system check on slice four of IDE disk 1 (/dev/ad0s4). The slice is not currently mounted, so if fixes needed to be done to the disk, they could be. Here are some other examples of options you can use when checking a file system with the fsck_ufs command:

# fsck_ufs -B /dev/ad0s1f        Run check in the background
# fsck_ufs -B -f ad0s1f     Force file system check, even if marked clean

** /usr/.snap/fsck_snapshot
** Last Mounted on /usr
** Phase 1 - Check Blocks and Sizes
** Phase 2 - Check Pathnames
** Phase 3 - Check Connectivity
** Phase 4 - Check Reference Counts
** Phase 5 - Check Cyl groups
198317 files, 1814392 used, 6730360 free (25136 frags, 838153 blocks, 0.3%
fragmentation)
# fsck_ufs -d /dev/ad0s1a     Print commands without executing (debug mode)
# fsck_ufs -y /dev/ad0s1c     Make fsck say yes to any questions (like repairs)

If you want to check a DOS file system, you can use the fsck_msdos command. In this example, the second partition on a USB memory stick (/dev/da0s2) contains a DOS file system. You can create that DOS partition originally using the newfs_msdos command. (Note that memory sticks and SCSI drives device names begin with da, as opposed to IDE disks which are named ad.)

# newfs_msdos /dev/md2a        Create DOS file system on USB device 1, slice 2
# fsck_msdosfs /dev/da0s2      Check DOS partition (on 2nd slice, 1st da device)
** /dev/da0s2 (NO WRITE)
** Phase 1 - Read and Compare FATs
** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
** Phase 4 - Checking for Lost Files
2712 files, 610448 free (38153 clusters)
MARK FILE SYSTEM CLEAN? no

***** FILE SYSTEM IS LEFT MARKED AS DIRTY *****

Note that the file system was listed as NO WRITE, because it was currently mounted. So it could not be marked as clean. The file system could be marked as clean after unmounting the file system and running fsck_msdosfs again:

# umount /dev/da0s2
# fsck_msdosfs /dev/da0s2      Run check again after unmounting
** /dev/da0s2
** Phase 1 - Read and Compare FATs
** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
** Phase 4 - Checking for Lost Files
2712 files, 610448 free (38153 clusters)

If fsck encounters errors during the file system check (and you have not indicated -y to automatically respond yes and continue), you can interactively say whether or not you want to fix the errors. Here is an example:

# fsck_msdosfs /dev/da0s2          Check a file system that has errors
** /dev/da0s2
** Phase 1 - Read and Compare FATs

** Phase 2 - Check Cluster Chains
** Phase 3 - Checking Directories
/hello.txt starts with free cluster
Truncate? [yn] y
** Phase 4 - Checking for Lost Files
2713 files, 610448 free (38153 clusters)
MARK FILE SYSTEM CLEAN? [yn] y
MARKING FILE SYSTEM CLEAN

***** FILE SYSTEM WAS MODIFIED *****

In the example just shown, the file hello.txt was open in a text editor when the memory stick containing the file was unplugged. This subsequent file system check showed the error, and I was able to correct it by typing y.
Finding Out About File System Use

Running out of disk space can be annoying on your desktop system and potentially a disaster on your servers. To determine how much disk space is available and how much is currently in use, you can use the df command. To check how much space particular files and directories are consuming, use the du command.

The df command provides utilization summaries of your mounted file systems. Using the -h option, you can have the data (which is shown in bytes by default) converted to kilobytes (K), megabytes (M) and gigabytes (G), to make that output more human-readable:

$ df -h          Display space on file systems in human readable form
Filesystem     Size    Used  Avail  Capacity  Mounted on
/dev/ad0s1a    496M     39M   417M      9%    /
devfs          1.0K    1.0K     0B    100%    /dev
/dev/ad0s1e    496M     32K   456M      0%    /tmp
/dev/ad0s1f     16G    3.5G    12G     23%    /usr
/dev/ad0s1d    1.2G     19M   1.1G      2%    /var
/dev/ad0s2     7.3G    593M   6.4G      8%    /mnt/debian
/dev/da0s1      48M    856K    45M      2%    /mnt/da0s1

Every file that is physically saved to a file system is represented by an inode. If your file system has many small files, it's possible that you might run out of inodes. To have the df command check inode utilization use the -i option:

$ df -hi         Display how many inodes are available and used
Filesystem     Size    Used   Avail Capacity iused   ifree %iused  Mounted on
/dev/ad0s1a    496M     39M    417M     9%    1117   64673    2%   /
devfs          1.0K    1.0K      0B   100%       0       0  100%   /dev
/dev/ad0s1e    496M     34K    456M     0%      17   65773    0%   /tmp
/dev/ad0s1f     16G    3.5G     12G    23%  198316 2015570    9%   /usr
/dev/ad0s1d    1.2G     19M    1.1G     2%    2523  162339    2%   /var

If you have network mounts (such as Samba or NFS), these will show up, too, in your df output. To limit df output to local file systems, use the −1 (as in local) option:

$ df -h1         Display disk space only for local file systems

To display output for a particular file system type, use the -T option:

$ df -ht ufs     Only display ufs file system types
Filesystem     Size    Used   Avail Capacity  Mounted on
/dev/ad0s1a    496M     39M    417M     9%    /
  ...

To check for disk space usage for particular files or directories in a file system, use the du command. The following command was run as the user named francois:

$ du -h /home/          Show disk space usage for /home directory
du: /home/chris: Permission denied
4.0K    /home/francois/Mail
52K     /home/francois
64K     /home/

The output shows that access to another home directory's disk use (in this case /home/chris) was denied for security reasons. So the next examples will show how to avoid permission issues and get totals that are correct by using the root user account. This is clearly visible when we use -s to summarize

$ du -sh /home   Regular user is denied space totals to others' homes
du: /home/chris: Permission denied
du: /home/horatio199: Permission denied
64K     /home
# du -sh /home    You can display summary disk use as root user
1.6G    /home

You can specify multiple directories with the -c option and total them up:

# du -sch /home /var     Show directory and total summaries
1.6G    /home
111M    /var
1.7G    total

You can combine du with the find command to check out disk space in all directories beneath a point in your directory structure. Use the following command to view the disk space used in directories beneath the /var file system:

# find /var -maxdepth 1 -type d -exec du -sh {} \;
44M     /var
2.0K    /var/account
8.0K    /var/at

2.0K    /var/audit
 ...
438K    /var/log
 86K    /var/mail
4.0K    /var/msgs
53K     /var/named
2.0K    /var/preserve

Summary

Creating and managing file systems is a critical part of BSD system administration. Most BSD systems use the UNIX File System (UFS) as the primary file system type for storing data. However, most BSD systems can mount and use data from a variety of file system types, including ext2, ext3, ntfs, msdos, reiserfs, and unionfs. It can also work with network file systems, such as NFS, nwfs, and smbfs.

You can partition hard disks with commands such as fdisk and bsdlabel. Tools for working with file systems include those that create file systems (newfs), mount/unmount file systems (mount and umount), and check for problems (fsck). To see how much space has been used in file systems, use the df and du commands.