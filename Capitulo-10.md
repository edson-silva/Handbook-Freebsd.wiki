Chapter 10. Managing the System

IN THIS CHAPTER

Checking memory use with top and vmstat

Viewing CPU usage with iostat, systat, and top

Monitoring storage devices with iostat, gstat, and lsof

Working with dates/time using date, cal, and NTP

Changing boot loader behavior

Switching to the GRUB boot loader

Shutting down the system with reboot, halt, and shutdown

Checking and changing kernel driver settings with kldstat, kldunload, and kldload

Watching hardware settings with lspci and dmidecode

Without careful management, the demands on your BSD system can sometimes exceed the resources you have available. Being able to monitor your system's activities (memory CPU, and device usage) over time can help you make sure that your machine has enough resources to do what you need it to. Likewise, managing other aspects of your system, such as the device drivers it uses and how the boot process works, can help avoid performance problems and system failures.

This chapter is divided into several sections that relate to ways of managing your FreeBSD or other BSD system. The first section can help you monitor the resources (processing power, devices, and memory) on your BSD system. The next section describes how to check and set your system clock. Descriptions of the boot process and subsequent run levels follow. The last sections describe how to work with the kernel and related device drivers, as well as how to view information about your computer's hardware components.
Monitoring Resources

FreeBSD, OpenBSD, NetBSD, and other UNIX-like systems do a wonderful job of keeping track of what they do. If you care to look, you can find lots of information about how your CPU, hard disks, virtual memory, and other computer resources are being used.

You can use commands to view information about how your computer's virtual memory, processor, storage devices, and network interfaces are being used on your system. There are commands that can monitor several different aspects of your system's resources. Because this book is not just a man page, however, we have divided up the following sections by topic (monitoring memory, CPU, storage devices) rather than by the commands that do them (top, vmstat, and iostat).
Note

Many of the applications described in this section are installed by default in FreeBSD. To use commands that collect a history of system activity, such as sar (http://pagesperso-orange.fr/sebastien.godard/), however, you need to install the bsdsar package or compile bsdsar from source.
Monitoring Memory Use

Few things will kill system performance faster than running out of memory. Commands such as top let you see basic information about how your RAM and swap are being used. The vmstat command gives detailed information about memory use and can run continuously.

The top command provides a means of watching the currently running processes, with those processes sorted by CPU usage or memory (see [Chapter 9](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html) for a description of top for watching running processes). However, you can also use top to watch your memory usage in a screen-oriented way. Here is an example:

$ top
last pid:  1619;  load averages:  0.61,  0.85,  0.62  up 0+02:23:09  17:23:49
85 processes:  2 running, 83 sleeping
CPU states: 37.5% user,  0.0% nice, 15.4% system, 0.8% interrupt, 46.3% idle
Mem: 76M Active, 31M Inact, 79M Wired, 2476K Cache, 34M Buf, 53M Free
Swap: 484M Total, 25M Used, 459M Free, 5% Inuse

  PID USERNAME    THR PRI NICE   SIZE    RES STATE    TIME  WCPU  COMMAND
 1618 chris         3 117    0 51964K 35352K RUN      0:07  7.96% totem
 1462 chris         1  96    0 85016K 15968K select   0:33  5.66% Xorg
 1491 chris         1  98    0 12812K  8008K select   0:05  1.03% metacity
 1494 chris         1  96    0 27880K 12088K select   0:08  0.44% gnome-panel

To exit top, press q. The top command shows the total memory usage for RAM (Mem:) and swap space (Swap:). However, because top is screen oriented and provides on-going monitoring, you can watch memory usage change every two seconds (by default). The most useful column to analyze a process' memory usage is RES, which shows the process' actual physical RAM usage, also known as resident size.Run top -ores and running processes will be displayed in resident memory use order (to sort by the RES column):

$ top -ores
      ...
  PID USERNAME  THR PRI NICE   SIZE    RES STATE  TIME   WCPU COMMAND
 1673 chris       3 112    0 56288K 38660K RUN    0:22  0.00% totem
 1615 chris       1  96    0 27060K 15428K select 0:03  0.00% kview
 1462 chris        1 100    0 84900K 13388K select 1:51 10.60% Xorg
 1496 chris        3  20    0 33072K 10928K kserel 0:05  0.00% nautilus

To see the total size of memory consumed by a process (including text, data, and stack), you can sort by the SIZE column. To do that, type top -osize:

$ top -osize
       ...
  PID USERNAME  THR PRI NICE   SIZE    RES STATE  TIME  WCPU COMMAND
 1462 chris       1 100    0 85036K 12528K RUN    3:41 10.94% Xorg
 1764 chris       3 114    0 56124K 38712K RUN    0:31  0.00% totem
 1496 chris       3  20    0 33072K  8100K kserel 0:05  0.00% nautilus
 1494 chris       1  96    0 27880K  9384K select 0:10  0.00% gnome-panel

For a more detailed view of your virtual memory statistics, use the vmstat command. With vmstat you can view memory use over a given time period, for example, since the previous reboot or using a sample period. The following example shows vmstat redisplaying statistics every three seconds:

$ vmstat 3
procs      memory      page                  disks       faults      cpu
r b w     avm    fre flt  re pi  po  fr     sr ad0 da0   in   sy    cs us sy id
5 2 3  259816  12604 258   1  0   0 183    107   0   0 1482  795  1154 23  5 72
12 2 0 265996  14592 540  28 33  11 404   1014  46   0 1596 8713  2204 59 41  0
5 2 0  277480  16672 695  25 12  11 602   3228  39   0 1621 10092 2071 71 29  0
7 2 0  314596  13460 763 115 48  11 1043 13440  66   0 1661  8582 1741 79 21  0
3 2 0  351960  11916 428 132 56  32 542   5951 109   0 1520 39546 1665 76 21  3
5 2 0  356944   9032 387 112 31  32 499   5395  73   0 1481 20600 1248 66 34  0
6 2 0  359284   9312 164  20 11  22 315   3501 100   0 1645 39330 1544 60 40  0
4 84 0 361076   8884 284  15 18  11 276   1773  43   0 1646 22994 1602 84 16  0

To exit vmstat, press Ctrl+C. The vmstat example shows a 30-second time period where a handful of applications are started. Because the swap area resides on the hard disk, you can see that activity on the disk device (ad0) increases as the amount of paging increases. You can see the amount of free pages of space going down under the fre column.

Here are some other options for using vmstat:

$ vmstat -c 5           Display output five times, then exit
$ vmstat -z             Display memory in kernel zone allocator (by zone)

The previous example shows several options associated with the vmstat command. The -c option displays a set number of output lines before exiting (five in this case). The -z option lets you see kernel zone allocator memory use.

With commands such as ps and top, you can see how much memory each application is consuming on your system. The kernel itself, however, has its own memory cache to keep track of its resources called the kernel slab. You can use the vmstat to display kernel slab memory cache statistics as follows:

$ vmstat -m | less      Page through kernel slab memory cache
      Type    InUse MemUse HighUse Requests Size(s)

DEVFS1   105   27K      -      105  256
      DEVFS    12    1K      -       13  16,128
  pfs_nodes    20    3K      -       20  128
pfs_vncache     2    1K      -       33  32
       GEOM    90   10K      -      480  16,32,64,128,256,512,1024,2048,4096
     isadev    19    2K      -       19  64
       cdev    32    4K      -       32  128

The slab memory cache information shows each cache type, the number of objects active for that cache type, amount of memory used, the number of requests to the cache, and the size of the cache.
Monitoring CPU Usage

An overburdened CPU is another obvious place to look for performance problems on your system. The vmstat command, as shown earlier, can produce basic statistics relating to CPU usage (user activity system activity idle time, I/O wait time, and time stolen from a virtual machine). The iostat command, however, can generate more detailed reports of CPU utilization. If you want a more interactive way of watching CPU usage, you can use the systat utility. The top command can be used to view which processes are consuming the most processing time.

Here are two examples of using iostat to display a CPU utilization report:

$ iostat -w 3       CPU stats every 3 seconds (starting apps)
      tty             ad0              da0            pass0             cpu
 tin tout  KB/t tps  MB/s   KB/t tps  MB/s   KB/t tps  MB/s  us ni sy in id
   8   70 12.42   3  0.04   0.11   0  0.00   0.00   0  0.00  35  0 10  1 54
 384   77  0.00   0  0.00   0.00   0  0.00   0.00   0  0.00  20  0  5  1 74
 405   26 17.63  49  0.84   0.00   0  0.00   0.00   0  0.00  42  0 13  2 43
 333   26 14.03  76  1.04   0.00   0  0.00   0.00   0  0.00  67  0 28  4  1
 232   26 15.76  41  0.63   0.00   0  0.00   0.00   0  0.00  71  0 28  1  0
 291   26 11.14  26  0.28   0.00   0  0.00   0.00   0  0.00  65  0 34  2  0
$ iostat -w 3       CPU stats every 3 seconds (copying files)
      tty               ad0              da0            pass0             cpu
 tin tout  KB/t  tps   MB/s   KB/t tps   MB/s  KB/t tps  MB/s  us ni sy in id
   7   53 19.67    3   0.06   0.11   0   0.00  0.00   0  0.00  48  0  9  1 42
   0   77 127.56  85  10.54   0.00   0   0.00  0.00   0  0.00   3  0 22  2 72
   0   26 123.48  90  10.81   0.00   0   0.00  0.00   0  0.00   4  0 20  2 73
   0   26 128.00  91  11.37   0.00   0   0.00  0.00   0  0.00   5  0 18  1 75
   0   26 125.10  81   9.89   0.00   0   0.00  0.00   0  0.00   4  0 19  2 74
   0   26 125.76  95  11.62   0.00   0   0.00  0.00   0  0.00   5  0 21  2 72
   0   26 126.75 102  12.66   0.00   0   0.00  0.00   0  0.00   6  0 26  2 67

The first iostat example above starts with a quiet system, then several applications started up. You can see that most of the processing to start the applications is being done in user space. The second iostat example shows a case where several large files are copied from one hard disk to another. The result is a high percentage of time being spent at the system level, also known as kernel space (in this case, reading from and writing to disk partitions). Note that the file copies also result in a higher amount of time in idle mode waiting for I/O requests to complete (id column).

Here is an example of using iostat to print CPU utilization reports for a set number of instances:

$ iostat -w 2 -C 10      Repeat every 2 seconds for 10 times

The systat command provides a screen-oriented interface for viewing information about your CPU usage (as well as other performance-related items). One advantage of systat over other tools is that CPU usage and disk activity are visually represented by bars of Xs that go across the screen. Here is an example of systat for displaying CPU and disk information:

$ systat -iostat       View CPU usage continuously (copy large files)
                    /0   /1   /2   /3   /4   /5   /6   /7   /8   /9    /10
     Load Average
          /0   /10  /20  /30  /40  /50  /60  /70  /80  /90  /100
cpu  user|XX
     nice|
   system|XXXXXXXXXXX
interrupt|X
     idle|XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

          /0   /10  /20  /30  /40  /50  /60  /70  /80  /90  /100
ad0   MB/sXXXXX
      tps|XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
 ...
$ systat -iostat       View CPU usage continuously (busy desktop)
                    /0   /1   /2   /3   /4   /5   /6   /7   /8   /9   /10
     Load Average   ||||
          /0   /10  /20  /30  /40  /50  /60  /70  /80  /90  /100
cpu  user|XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
     nice|
   system|XXXXXXX
interrupt|X
     idle|XXXXXXXX

          /0   /10  /20  /30  /40  /50  /60  /70  /80  /90  /100
ad0   MB/s
      tps|
   ...

The first systat -iostat example above shows CPU and disk activity while large files are being copied from one file system to another, illustrated as bar graphs of Xs. Most of the CPU time is spent in system mode, with a fair amount of idle time (waiting for disk I/O). The disk (adO) information is displayed in megabytes per second and transactions per second.

The second systat -iostat example above shows CPU and disk activity while windows are being moved around on an X desktop. There is less idle time, since there is little or no disk activity (as you can see by the ad0 line below). Most of the processing is happening in user mode.

If you want to find out specifically which processes are consuming the most processing time, you can use the top -mcpu command. Type top, then press C to toggle between CPU usage and weighted CPU usage:

$ top -mcpu                Display running processes and sort by CPU usage
last pid:  3803;  load averages:  0.88,  0.39,  0.20
up 0+12:02:11  03:02:51
119 processes: 3 running, 110 sleeping, 0 zombie
CPU states: 67.9% user,  0.0% nice, 24.2% system,  3.0% interrupt,  5.0% idle
Mem: 130M Active, 17M Inact, 82M Wired, 12M Cache, 34M Buf, 648K Free
Swap: 484M Total, 59M Used, 426M Free, 12% Inuse, 52K In

  PID USERNAME    THR PRI NICE   SIZE    RES STATE    TIME   WCPU COMMAND
 3803 chris         1 109    0 28388K 15728K RUN      0:02 39.03% epiphany
 1462 chris         1  98    0 92452K 20200K select 201:28 11.96% Xorg
 1509 chris         1  96    0 26260K  8960K select  17:16  1.12% wnck-applet
 1491 chris         1  96    0 13228K  7464K select   0:50  0.63% metacity
 3777 chris         6  20    0 47540K 25936K kserel   0:13  0.10% evolution-2.8

The full output would show many more processes, all sorted by current weighted CPU usage (WCPU column). In this example, the Epiphany web browser (39.03%) and the Xorg display server (11.96%) are consuming most of the CPU. If you decided you wanted to kill the Epiphany process, you could type k and the process ID of Epiphany (3803) to kill the process (if for some reason you couldn't just close the Epiphany window normally).

If you want information about the processor itself, you can view the output from the dmesg command and step through the output until you find the CPU information. Here is an example:

$ dmesg | less      View CPU information
 ...
CPU: Intel Pentium III (648.03-MHz 686-class CPU)
  Origin = "Genuinelntel"  Id = 0x683  Stepping = 3
Features=0x387f9ff<FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,SEP,MTRR,PGE,
    MCA,CMOV,PAT,PSE36,PN,MMX,FXSR,SSE>

Despite being an older processor (Intel Pentium III, 650MHz), the machine actually runs FreeBSD quite well. Interesting things to note about your CPU are the flags that represent features that it supports. Some features in FreeBSD require particular CPU extensions, associated with those flags, be on for the FreeBSD feature to work. For example, using large amounts of RAM may require that the pae flag be set.
Monitoring Storage Devices

Basic information about storage space available to your BSD file systems can be seen using commands such as du and df (as described in [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html)). If you want details about how your storage devices are performing, however, commands such as gstat and iostat can be useful.

Some of the same kind of output from the iostat command shown earlier can be used to tell if bottlenecks occur while doing disk reads and writes. Here's an example:

$ iostat -x          Show disk statistics by disk
                       extended device statistics
device    r/s   w/s    kr/s    kw/s wait svc_t  %b
ad0       1.5   1.1    42.3    39.4    0  18.4   1
 ...

The output of iostat shown above reflects processing that occurs when a large amount of data is copied from one partition to another on the hard disk (ad0). The columns show reads per second (r/s), writes per second (w/s), kilobytes read per second (kr/s), kilobytes written per second (kw/s), and length of the transactions queue (wait). They also show the duration of transactions, on average, in milliseconds (svc_t) and percentage of time the device had one or more transactions outstanding (%b).

To watch statistics about disk activity in real time, you can use the gstat command. Here is an example:

dT: 0.503s  w: 0.500s
 L(q)  ops/s    r/s   kBps   ms/r    w/s   kBps   ms/w   %busy Name
    2     95     42   5346   19.9     54   5616   26.3   98.0| ad0
    2     95     42   5346   20.0     54   5616   26.4   98.0| ad0s1
    0      0      0      0    0.0      0      0    0.0    0.0| da0
    0      0      0      0    0.0      0      0    0.0    0.0| ad0s1a
    0      0      0      0    0.0      0      0    0.0    0.0| ad0s1b
    0      0      0      0    0.0      0      0    0.0    0.0| ad0s1c
    1     54      0      0    0.0     54   5616   26.8  101.9| ad0s1d
    0      0      0      0    0.0      0      0    0.0    0.0| ad0s1e
    1     42     42   5346   20.3      0      0    0.0   84.6| ad0s1f
    0      0      0      0    0.0      0      0    0.0    0.0| da0s1
    0      0      0      0    0.0      0      0    0.0    0.0| da0s2
    0      0      0      0    0.0      0      0    0.0    0.0| acd0

In the gstat example just shown, the display you see is updated every half-second (0.500s). A large amount of data is being written from one partition (ad0s1f) to another (ad0sd). Total activity on the disk is displayed on the ad0 line, while total activity on the disk slice (there is only one) is shown on the ad0s1 line. It's easy to tell when bottlenecks occur because numbers in the %busy column go from green (0–59% activity), to purple (60–79% activity) to red (80–100% activity).

Here are a few other examples of gstat command lines:

# gstat -a             Only show disk devices with some activity
dT: 0.502s  w: 0.500s
 L(q)  ops/s    r/s   kBps  ms/r    w/s   kBps   ms/w   %busy Name
    1    100     52   6184  16.7     48   6120    4.3   91.6| ad0

1    100     52   6184  16.7     48   6120    4.4   91.6| ad0s1
    0     48      0      0   0.0     48   6120    4.5   21.5| ad0s1d
    1     52     52   6184  16.9      0      0    0.0   87.7| ad0s1f
# gstat  -I 4s         Update display every 4 seconds

If you want to find out what files and directories are currently open on your storage devices, you can use the lsof command. This command can be particularly useful if you are trying to unmount a file system that keeps telling you it is busy. You can check what open file is preventing the unmount and decide if you want to kill the process holding that file open and force an unmount of the file system. Here is an example of lsof:

# lsof | less     List processes holding files and directories open
COMMAND    PID   USER   FD     TYPE     DEVICE   SIZE/OFF    NODE NAME
init         1   root  cwd     VDIR       0,87        512       2 /
init         1   root  rtd     VDIR       0,87        512       2 /
init         1   root  txt     VREG       0,87     514792   49395 /sbin/init
adjkerntz  123   root  cwd     VDIR       0,87        512       2 /
adjkerntz  123   root  rtd     VDIR       0,87        512       2 /
  ...
sh        1443   chris cwd     VDIR       0,92       2536 2775585 /home/chris

The first files shown as being open are those held open by the init process (the first running process on the system). The adjkerntz process runs next, to adjust local time. Files held open by other system processes (such as devd) and daemons (such as sshd and syslogd) follow after init. Eventually, you will see files held open by individual users (which are probably the ones you are interested in if you are unable to unmount a disk partition).

When you are looking at the lsof output, you want to see the name of the file or directory that is open (NAME), the command that has it open (COMMAND) and the process ID of that running command (PID). As is often the case when a file system you want to unmount is being held open, the /home file system is being held open by a sh shell (in the example above, /home/chris is the sh shell's current working directory). In fact, instead of piping lsof output to less or grep, here are a few other ways you can find what you are looking for from lsof output:

# lsof -c csh          List files open by C shell (csh) shells
# lsof -d cwd          List directories open as current working directory
# lsof -u chris        List files and directories open by user chris
# lsof /var            List anything open on /var file system
# lsof +d /var/log     List anything open under /var/log directory

Mastering Time

Keeping correct time on your BSD system is critical to the system's proper functioning. You can have the time set on your BSD system in several different ways. System time can be viewed and set manually (with the date command) or automatically (with ntpdate or the ntpd service). Another time-related command is uptime, which lets you see how long your system has been up.
Changing Time Zone

Your BSD system's time zone is set based on the contents of the /etc/localtime file. You can set a new time zone immediately by copying the file representing your time zone from a subdirectory of /usr/share/zoneinfo. For example, to change the current time zone to that of America/Chicago, you could do the following:

# cp /usr/share/zoneinfo/America/Chicago /etc/localtime

This can also be accomplished by creating a symlink:

# ln -s /usr/share/zoneinfo/America/Chicago /etc/localtime

In FreeBSD, there is also tool called tzsetup that lets you select your local time zone.
Displaying and Setting Your Time and Date

The date command is the primary command-based interface for viewing and changing date and time settings, if you are not having that done automatically with NTP. Here are examples of date commands for displaying dates and times in different ways:

$ date                          Display current date, time and time zone
Tue Aug 12 01:26:50 CDT 2008
$ date '+%A %B %d %G'           Display day, month, day of month, year
Tuesday August 12 2008
$ date '+The date today is %F.' Add words to the date output
The date today is 2008-08-12.
$ date "+TIME: %H:%M:%S%nDATE: %Y-%m-%d" Display TIME and DATE on separate lines
TIME: 06:29:10
DATE: 2008-12-18
$ date -v1d -v+1m -v −1d -v-mon          Display the last Monday in the month
Mon Dec 29 09:18:32 CST 2008
$ date -u                       Display Coordinated Universal Time (UTC)
Mon Dec 29 15:19:12 UTC 2008

Although our primary interest in this section is time, since we are on the subject of dates as well, the cal command is a quick way to display dates by month. Here are examples:

$ cal                Show current month calendar (today is highlighted)
    October 2008
Su Mo Tu We Th Fr Sa
          1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29 30 31

$ cal 2008            Show whole year's calendar
                             2008

      January               February               March
Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa
       1  2  3  4  5                  1  2                     1
 6  7  8  9 10 11 12   3  4  5  6  7  8  9   2  3  4  5  6  7  8
13 14 15 16 17 18 19  10 11 12 13 14 15 16   9 10 11 12 13 14 15
20 21 22 23 24 25 26  17 18 19 20 21 22 23  16 17 18 19 20 21 22
27 28 29 30 31        24 25 26 27 28 29     23 24 25 26 27 28 29
                                            30 31

...
$ cal -j              Show Julian calendar (numbered from January 1)
       October 2008
 Su  Mo  Tu  We  Th  Fr  Sa
            275 276 277 278
279 280 281 282 283 284 285
286 287 288 289 290 291 292
293 294 295 296 297 298 299
300 301 302 303 304 305

The date command can also be used to change the system date and time. (Be careful, however, because randomly changing the date could crash your system.) Here are examples:

# date 0812152100            Set date/time to Aug, 12, 2:21PM, 2008
Mon Dec 15 21:00:00 CST 2008
# date -v +2H                  Adjust time to 2 hours later
Sun Aug 12 11:42:33 CDT 2008
# date -v +3m                  Adjust date/time to one month earlier
Wed Nov 12 11:42:38 CDT 2008

The next time you boot FreeBSD, the system time will be reset based on the value of your hardware clock (or your NTP server, if NTP service is enabled). And the next time you shut down, the hardware clock will be reset to the system time, in order to preserve that time while the machine is powered off. One way to make sure that you always get the correct time set for your system is to use the Network Time Protocol (NTP).
Using Network Time Protocol to Set Date/Time

When you install FreeBSD, you are given the opportunity to set your time zone and whether your system clock reflects local or UTC time. Your system will display the date and time based on your hardware clock and time zone. As noted earlier, one way to make sure that your system's time doesn't drift is to use Network Time Protocol (NTP).

The ntpd daemon is installed with the FreeBSD system. To have your FreeBSD system synchronize time with a time server on the network, all you need to do is create a configuration file and enable the ntpd service. Edit the /etc/ntp.conf file to create at least a server and driftfile entry. For example:

server pool.ntp.org
driftfile /var/db/ntpd.drift
restrict default ignore

To enable the Network Time Protocol service (ntpd daemon), you can add the following lines to your /etc/rc.conf file:

ntpd_enable="YES"               # Run ntpd Network Time Protocol (or NO).
ntpd_program="/usr/sbin/ntpd"   # path to ntpd, if you want a different one.
ntpd_config="/etc/ntp.conf"     # ntpd(8) configuration file
ntpd_sync_on_start="YES"        # Sync time on ntpd startup,
                                #   even if offset is high
ntpd_flags="-p /var/run/ntpd.pid -f /var/db/ntpd.drift"   # Options to ntpd

Actually, all you need to do is add the ntpd_enable and ntpd_sync_on_start lines and make sure they are set to YES. The other ntpd lines are set by default (in the /etc/defaults/rc.conf file) and are just shown here for your information. The next time your system starts, your system time will be set based on information gathered from the NTP server and your local time zone settings. If you prefer to start the ntpd daemon manually, you could type the following:

# /usr/sbin/ntpd -p /var/run/ntpd.pid -f /var/db/ntpd.drift -c /etc/ntp.conf

When the ntpd service is set up to run, the resulting setup turns your machine into a time server, listening on UDP port 123. Unless you have very specific needs (and your own GPS or atomic clock), running ntpd on your machine can be both a waste of resources and a security risk. For that reason, some system administrators prefer using ntpdate (often in a daily cronjob) to set their system time via NTP:

# ntpdate pool.ntp.org         Set date/time immediately from pool.ntp.org
15 Aug 00:37:12 ntpdate[9706]:
adjust time server 66.92.68.11 offset 0.009204 sec

If you try running ntpdate while ntpd is running, you will get the following error:

# ntpdate pool.ntp.org
15 Aug 00:37:00 ntpdate[9695]: the NTP socket is in use, exiting

Note that the ntpdate command has been marked as deprecated and will disappear in the future. It has been replaced by the following options of ntpd:

# ntpd -qg

The -q option tells ntpd to exit after setting the clock (as opposed to keep running as a daemon). The -g option prevents ntpd from panicking if the system clock is off by more than 1000 seconds.
Note

You can set your computer's hardware clock in the BIOS. How your BSD system interprets your hardware clock depends on several things. If the /etc/wall_cmos_clock file exists, BSD assumes that the hardware clock should be interpreted as local time. If not, the time is interpreted as UTC time. Based on your hardware clock and time zone, the running adjkerntz process adjusts the kernel clock and stores that information. Type sysctl machdep.adjkerntz to see that offset.
Checking Uptime

A matter of pride among BSD and other Linux and UNIX enthusiasts is how long they can keep their systems running without having to reboot. BSD systems have been known to run for years without having to reboot. The time that a BSD system has been running since the previous reboot is referred to as uptime. You can check your system's uptime as follows:

$ uptime            Check how long your system has been running
  6:53pm up 196 days, 14:25,  3 users,  load average: 1.66, 0.88, 0.35

The output of uptime shows the current time, how many days and hours the system has been up and how many users are currently logged in. After that, uptime shows the system load over the past 1-, 5-, and 15-minute time periods.
Managing the Boot Process

When a PC (x86) first starts up, the basic input/output system (BIOS) looks to its boot order settings to determine where to find the operating system to boot. Typically, if a bootable medium has not been inserted into a removable drive (CD, DVD, floppy disk, and so on), the BIOS looks to the master boot record (MBR) on the first bootable hard disk. At this point, for most BSD systems, control of the boot process is handed to the boot loader.

FreeBSD and other BSD and UNIX systems have a choice of boot loaders. By default, however, FreeBSD uses the boot0 boot loader. By configuring boot0, you not only can have your computer boot FreeBSD exactly as you would like, but you can also configure it to boot other operating systems installed on your computer. Or you can choose to use a different boot loader (such as GRUB, described later) to direct the boot process.

A BSD system boots up in several stages. The first is actually the stage where the BIOS starts to initialize the hardware and find the master boot record, usually on hard disk, where the boot0 boot loader takes over. Next, boot1 starts and uses bsdlabel to find boot2. Next boot2 starts, which passes control to the boot loader or directly to the kernel. At the end of that, with FreeBSD you should see a boot prompt that is similar to the following:

F1 FreeBSD
Default: F1

When a BSD system is selected to boot from the boot loader, the boot loader goes to the partition you asked to boot and either boots a secondary boot loader or loads the kernel. In the final stage of the bootstrapping process in FreeBSD, the kernel is booted, the rc scripts start up system services, and you are presented with a prompt or display manager screen to login.

The following sections describe commands for modifying the boot loader and start-up scripts associated with your BSD system.
Using the boot0 Boot Loader

The /boot/boot0 file contains the default boot image used by FreeBSD. If you want to replace your boot image with one that you compile yourself, you can do that with the boot0cfg command. However, the boot0cfg command can also be used to view or change settings related to the current boot loader.
Note

When referring to disks in the following examples, IDE disks begin with ad and SCSI disks begin with da. So the first IDE disk is ad0, the second is ad1, and so on. Likewise with SCSI disks named da0, da1, and so on. The first slice on IDE disk 1 is ad0s1.

Here are some examples using the bootOcfg command to check and change your boot image:

# boot0cfg -v ad0         Display information about boot0 loader on IDE disk 1
#    flag      start chs   type       end chs       offset         size
1    0x80       0:  1: 1   0xa5   1023:254:63           63     40949622

version=1.0    drive=0x80  mask=0xf  ticks=182
options=packet,update,nosetdrv
default_selection=F1 (Slice 1)

The output from boot0cfg -v shows you information about how boot0 is set up on the selected disk (in this case, the first disk, ad0). In this case, only one slice (1) on the first disk (0x80) is bootable. The slice starts at cylinder 0, head 0, and sector 0. It ends at cylinder 1023, head 254, and sector 63. The type of the slice is 0Xa5 (used with FreeBSD, NetBSD, and 386BSD).

After the version number (1.0), the output shows that the BIOS will be told to boot the first hard disk (0x80), that four disk slices are enabled (0xf), and that the boot prompt timeout is set to 182 ticks (about 10 seconds). The three options say to use the disk packet (BIOS INT 0x13 extension) interface for disk I/O (packet), allow the master boot record to be updated by the boot manager (update), and don't force the drive containing the disk referenced by -d option to be used.

Now that you see the settings, here is how you can make changes to the boot0 boot loader.
Warning

If you mess up your boot loader, your computer could become temporarily unbootable. I recommend that you have a rescue CD available to correct the problem if your system becomes unbootable.

# boot0cfg -B ad0              Install /boot/boot0, no slice table change
# boot0cfg -b /root/boot0 ad0  Install specific boot0 boot manager file
# boot0cfg -t 364 ad0          Change timeout to 20 seconds (364 ticks)

So far, the examples show a case where there is a single 40GB hard drive with 20GB assigned to FreeBSD on a single slice. However, there may be cases where you have multiple bootable operating systems on the same or multiple hard disks.

For example, here are a few tips for installing multiple operating systems on the same computer:

    Windows — If possible, always try to install Windows first. At least some versions of Windows are a bit antisocial, thinking they own your machine, and will probably overwrite your master boot record (without making your BSD system bootable). With Windows installed first, that system can easily be added to your BSD boot loader so any OS can boot.

    Linux — Most Linux systems will happily coexist with FreeBSD or other BSD systems. When you install Linux, just tell the installer to put the Linux boot loader (probably GRUB) on the partition containing the /boot directory (often just the / partition). You can then tell the installer not to overwrite the master boot record (which I presume contains your BSD boot0 boot loader).

To illustrate a computer that dual boots with FreeBSD and Debian GNU/Linux, we installed FreeBSD first (slice 1). Then we installed Debian, putting the operating system on slice 2 and making a separate slice containing a swap partition for Linux. We installed the GRUB boot loader during the Debian installation on slice 2, which GRUB referred to as hd0, 1. (for disk 1, partition 2).
Note

Before things get more confused here, we need to clear up some terminology. In BSD, you can divide the disk into up to four parts referred to as slices. Within a BSD slice, you can further divide the disk into what are called partitions. In Linux, what BSD refers to as slices are called partitions. You can have more than the four primary partitions in Linux because it allows what are called extended partitions. For clarity, and because this is a BSD book, we are trying to use the BSD slice, partition terminology.

Anyway, with FreeBSD and Debian Linux installed, here's what output from the boot loader with two bootable operating systems looks like:

# boot0cfg -v ad0          Display information about boot0 loader (mutiple OS)
#   flag     start chs    type        end chs      offset         size

1   0x80      0:  1: 1    0xa5   1023:254:63           63    40949622
2   0x00   1023:254:63    0x83   1023:254:63     40949685    15631245
3   0x00   1023:254:63    0x82   1023:254:63     56580930     1558305

version=1.0  drive=0x80   mask=0xf  ticks=182
options=packet,update,nosetdrv
default_selection=F1 (Slice 1)

You can see from the output that there are two more slices assigned. Slice 2 is a Linux partition type (0x83) and slice 3 is a swap type (0x82). Slice 2 is bootable.

You can use the fdisk command to see more details about the types and sizes of each slice:

# fdisk ad0             Display disk slice information
******* Working on device /dev/ad0 *******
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

The fdisk output helps to see more details about each slice. Here are some ways that you can work with those slices. To change the default slice to boot to slice 2, type this:

# boot0cfg -v -s 2 ad0        Set slice 2 as default slice
  ...
default_selection=F2 (Slice2)

If you have multiple hard disks, you can also tell the computer's BIOS to look for the boot loader on a hard disk other than the first hard disk (0x80). For example, type this to have the computer's BIOS look for a boot loader on the second hard disk (0x81):

# boot0cfg -v -d 0x81 ad0        Look for boot loader on second drive (0x81)
   ...
version=l.0  drive=0x81  mask=0xf  ticks=182

Using bsdlabel to Check Out Partitions

When you first installed FreeBSD, the sysinstall installer created partitions on your BSD disk slice. To display and work with those partitions within a particular BSD disk slice, you can use the bsdlabel command. Assuming that the first slice of your disk contains your BSD slice, type the following command to see the partitions on the slice:

# bsdlabel ad0s1        Display partitions on BSD disk 0,  slice 1
  # /dev/ad0s1:
  8 partitions:
  #        size   offset    fstype   [fsize bsize bps/cpg]
    a:  1048576        0    4.2BSD     2048 16384     8
    b:   975760  1048576      swap
    c: 40949622        0    unused        0     0     # "raw" part, don't edit
    d:  2584576  2024336    4.2BSD     2048 16384 28552
    e:  1048576  4608912    4.2BSD     2048 16384     8
    f: 35292134  5657488    4.2BSD     2048 16384 28552

The output from BSD label shows the different BSD partitions within the first slice of the first IDE hard drive (ad0s1). You can better see how these partitions relate to how you use your file system by running the df command to display mounted partitions:

# df -h        Display mounted partitions
Filesystem      Size    Used   Avail Capacity  Mounted on
/dev/ad0s1a     496M     39M    418M     8%    /
devfs           1.0K    1.0K      0B   100%    /dev
/dev/ad0s1e     496M     16K    456M     0%    /tmp
/dev/ad0s1f      16G    1.7G     13G    11%    /usr
/dev/ad0s1d     1.2G     19M    1.1G     2%    /var

As you can see, of the eight partitions, partition a, d, e, and f are mounted on the root (/), /var, /tmp, and /usr directories, respectively. Partition b is the swap partition. Partition c is the "raw" part and should not be modified. (The devfs file system, /dev, provides access to the computer's hardware devices.)

Because the discussion in this chapter relates to the boot process, refer to [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html) for information on other uses of the bsdlabel and fdisk commands for creating and modifying disk slices and partitions.
Changing to the GRUB boot loader

There is no reason you have to use the boot0 boot loader to boot your BSD system. In fact, these days, many people use the Grand Unified Boot Loader (GRUB), especially in situations where they are booting multiple operating systems, such as Linux. GRUB has some fancy features, such as splash screens and menus for selecting and editing boot options.

There is a grub package available with FreeBSD. Or you can configure GRUB from one of the other systems installed on your computer, if they have it. To install GRUB in FreeBSD, type the following:

# pkg_add -r grub      Install the grub package

Next, set up your GRUB files by creating /boot/grub directory and copying the GRUB files you need there.

# mkdir /boot/grub       Create the /boot/grub directory
# cp -Rf /usr/local/share/grub/i386-freebsd/ /boot/grub Copy files to /boot/grub

Next you need to create a menu.lst file, using any text editor, to tell GRUB what to boot and how. In this example, the FreeBSD system and the Debian GNU/Linux system described earlier are set up to boot from the GRUB boot screen.

default=0
timeout 15

title FreeBSD
rootnoverify (hd0,0)
makeactive
chainloader +1

title Debian GNU/Linux
root (hd0,1)
chainloader +1

The default operating system to boot is the first one (default=0), FreeBSD. GRUB will pause for 15 seconds (timeout 15) before booting the default operating system. Because boot loaders are installed on both the FreeBSD and Debian partitions, an easy way to configure the two systems to boot is with chainloader. That will let you see a secondary boot screen for each of those two systems.

Now you need to overwrite the hard disk's master boot record. Because you will probably be unable to write to your hard disk's MBR by default, run the following sysctl command to make it possible to overwrite the MBR:

# sysctl kern.geom.debugflags=16

Once you have the menu.list file created and are able to write to the master boot record, you can install it to the master boot record using the grub-install command. Type the following to install GRUB to the master boot record on disk ad0:
Warning

You are about to overwrite your computer's master boot record. If you did something wrong in your menu.lst file, grub-install will probably fail. However, if the write completed with information that you think won't work, you can always put the old boot0 loader back by typing boot0cfg -B ad0.

# grub-install /dev/ad0
Installation finished. No error reported.
This is the contents of the device map /boot/grub/device.map.
Check if this is correct or not. If any of the lines is incorrect,
fix it and re-run the script 'grub-install'.

(fd0)   /dev/fd0
(hd0)   /dev/ad0
root (hd0,1)
chainloader +1

At this point you should be able to reboot your computer and see the GRUB screen after control is passed off from the BIOS.

Instead of using chainloader, you can be more specific about the next stage of the boot process. For BSD systems, you can call the loader program directly. For Linux systems, you can identify the location of the kernel to boot. Here are examples:

title FreeBSD
root (hd0,0,a)
kernel /boot/loader

title     Debian GNU/Linux,  kernel 2.6.18-4-686
root      (hd0,1)
kernel    /boot/vmlinuz-2.6.18-4-686 root=/dev/hda2 ro
initrd    /boot/initrd.img-2.6.18-4-686

In the example just shown, selecting the FreeBSD title from the GRUB boot screen will run /boot/loader from hard disk (disk 0, slice 0, and partition a). The Debian title will boot the selected kernel directly to the selected kernel (vmlinuz) and initial RAM disk (initrd.img).

You can do other things with GRUB as well. For example, you can use an image as a splash screen for when GRUB boots. Create a 16-color, 640 × 480 image, save it to XPM format. Do this in the GNU Image Manipulation Program (The GIMP) by selecting Image
Changing to the GRUB boot loader

splashimage=(hd0,0,a)/boot/grub/splash.xpm.gz

Controlling System Services

Many BSD administrators leave the basic start-up features alone and focus on configuring and enabling system services. Most of the optional services are represented by start-up scripts in the /etc/rc.d directory. The service is actually turned on and configured in the /etc/rc.conf file.

Some services are turned on in /etc/rc.conf based on selections you made when you ran sysinstall to install FreeBSD. For example, here is how my /etc/rc.conf file looked just after installation:

hostname="myhost.localdomain"
ifconfig_fxp0="DHCP"
linux_enable="YES"
local_startup="/usr/local/etc/rc.d"
sshd_enable="YES"

As you can see, the hostname is set, the Ethernet interface is started using DHCP, and Linux compatibility is enabled. Additional rc.d scripts are enabled from the /usr/local/etc/rc.d directory and the Secure Shell service is started, so people can log in to the machine over the LAN.

Many of the services you can enable are network services and are described in some detail in [Chapter 14](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch14.html). At this point, however, I would recommend you go through the default rc.conf file (/etc/defaults/rc.conf) and look at the services and features you can enable in there. Copy the lines representing the features you want to the /etc/rc.conf file. Features you change from NO to YES will start and run as you configure them.
Starting and Stopping Your System

Although you can use the init command to start and stop your BSD system, including init 0 (shut down) and init 6 (reboot), there are also specific commands for stopping BSD. The advantages of commands such as halt, reboot, or shutdown are that they include options to let you stop some features before shutdown occurs. For example:
Warning

Don't try the following commands if you don't intend to actually turn off your system, especially on a remote system.

# reboot               Reboot the computer
# halt -n              Don't run sync to sync hard drives before shutdown
# halt -p              The system will power down, if possible
# shutdown +10         Shutdown in ten minutes after warning the users
# shutdown -r 06:08    Reboot at 6:08 am
# shutdown +10 'Bye!'  Send custom message to users before shutdown

Besides the reboot or init 6 commands, you can also use the old PC keystrokes Ctrl+Alt+Del to reboot your computer.
Straight to the Kernel

In general, when the kernel starts up on your BSD system, you shouldn't have to do too much with it. However, there are tools for checking the kernel that is in use and for seeing information about how the kernel started up. Also, if something goes wrong or if there is some extra support you need to add to the kernel, there are tools to do those things.

To find out what version of BSD you are running, type the following:

$ uname -r         Display name of current release
6.3-RELEASE
$ uname -a         Display all name and release information
FreeBSD myhost.localdomain 6.3-RELEASE FreeBSD 6.3-RELEASE #0: Wed Aug 16
   04:18:52 UTC 2008  root@dessler.cse.buffalo.edu:/usr/obj/usr/src/sys/GENERIC
   i386

When the kernel starts, messages about what occurs are placed in the system message buffer. You can display the contents of the system message buffer using the dmesg command:

$ dmesg |less
Copyright (c) 1992-2008 The FreeBSD Project.
Copyright (c) 1979, 1980, 1983, 1986, 1988, 1989, 1991, 1992, 1993, 1994
        The Regents of the University of California. All rights reserved.
FreeBSD is a registered trademark of The FreeBSD Foundation.
FreeBSD 6.3-RELEASE #0: Wed Jan 16 04:18:52 UTC 2008
    root@dessler.cse.buffalo.edu:/usr/obj/usr/src/sys/GENERIC
Timecounter "i8254" frequency 1193182 Hz quality 0
CPU: Intel Pentium III (648.03-MHz 686-class CPU)
  Origin = "GenuineIntel"  Id = 0x683  Stepping = 3

Features=0x387f9ff<FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,SEP,MTRR,PGE,MCA,CMOV,PAT,
PSE36,PN,MMX,FXSR,SSE>
real memory  = 267124736 (254 MB)
avail memory = 251854848 (240 MB)
kbd1 at kbdmux0
ath_hal: 0.9.20.3 (AR5210, AR5211, AR5212, RF5111, RF5112, RF2413, RF5413)
hptrr: HPT RocketRAID controller driver v1.1 (Jan 16 2008 04:16:19)
acpi0: <CAYMAN 8C1A100A> on motherboard
acpi0: Power Button (fixed)
Timecounter "ACPI-fast" frequency 3579545 Hz quality 1000
acpi_timer0: <24-bit timer at 3.579545MHz> port 0x408-0x40b on acpi0
  ...

If that buffer fills up, it may no longer contain the beginning of the recorded information. In that case, you can use less /var/log/dmesg.

Other information of interest about kernel processing can be found in the /var/log files, in particular, the messages file. You can page through those files as follows:

# less /var/log/messages*       Page through /var/log/messages
Aug 14 23:27:11 thompson newsyslog[557]: logfile first created
Aug 14 23:27:11 thompson syslogd: kernel boot file is /boot/kernel/kernel
   ...
Aug 14 23:27:11 thompson kernel: kbd1 at kbdmux0

Aug 14 23:27:11 thompson kernel: acpi0: <CAYMAN 8C1A100A> on motherboard
Aug 14 23:27:11 thompson kernel: acpi0: Power Button (fixed)
Aug 14 23:27:11 thompson kernel: Timecounter "ACPI-fast"
       frequency 3579545 Hz quality 1000
Aug 14 23:27:11 thompson kernel: cpu0: <ACPI CPU> on acpi0
Aug 14 23:27:11 thompson kernel: pcib0: <ACPI Host-PCI bridge> port 0xcf8-0xcff
on acpi0
Aug 14 23:27:11 thompson kernel: fxp0: <Intel 82559 Pro/100 Ethernet>
       port 0xde80-0xdebf mem 0xff8fd000-0 xff8fdfff, 0xff700000-0xff7fffff
       irq 11 at device 1.0 on pci1

In the best circumstances, all the hardware connected to your computer should be detected and configured with the proper drivers. In some cases, however, either the wrong driver is detected or the necessary driver may not be available on your system. For those cases, FreeBSD offers ways of listing loadable modules and adding new ones to your system.

The kldstat command lets you view the names of the loaded modules, their address, size, and reference Id. Here is an example:

# kldstat
Id Refs Address     Size    Name
 1    7 0xc0400000  7a05b0  kernel
 2    1 0xc0ba1000  5c304   acpi.ko
 3    1 0xc0400000  7a05b0  linux.ko

If you want to find out more information about a particular module, you can use the kldstat command. Here's an example:

# kldstat -n acpi.ko      List status of a particular module
2    1 0xc0ba1000  5c304    acpi.ko
# kldstat -v -n acpi.ko   Show more verbose information about module
Id Refs Address    Size      Name
2     1 0xc0ba1000 5c304     acpi.ko
        Contains modules:
                Id Name
                 1 nexus/acpi
                 2 acpi/acpi_button
                 3 acpi/acpi_isab
                 4 pcib/acpi_pci
                 5 acpi/acpi_pcib
                 6 pci/acpi_pcib
                 7 acpi/acpi_sysresource
    ...
# kldstat -v -i 3        List status of a particular module by Id
Id Refs Address    Size     Name
 3    1 0xc0400000  7a05b0  linux.ko
Contains modules:
                Id Name
               391  linuxelf
               392  linuxaout

If you decide that you need to add a loadable module to get some hardware item on your system working properly you can use the kldload command.

# cd /boot/kernel        Change to directory containing modules
# kldload smbfs.ko       Load module for Samba filesystem
# kldload -v vesa.ko     Load vesa module and be more verbose
Loaded vesa.ko, id=7

To remove a loadable module that is currently loaded, you can use the kldunload command:

# kldunload smbfs.ko         Unload module for Samba filesystem
# kldunload -v vesa.ko       Unload vesa module and be more verbose
Unoaded vesa.ko, id=7

You can control kernel parameters with the system running using the sysctl command. You can also add parameters permanently to the /etc/sysctl.conf file, so they can load as a group or at each reboot. Here are some examples:

# sysctl -a | less            List all kernel parameters
kernel.ostype: FreeBSD
kernel.osrelease: 6.3-RELEASE
kern.osrevision: 199506
 ...
# sysctl kern.hostname             List value of particular parameter
kern.hostname: mycomputer.localdomain
# sysctl kern.geom.debugflags=16  Set value of kernel.geom.debugflags to 16

As noted earlier, if you want to change any of your kernel parameters permanently you should add them to the /etc/sysctl.conf file. Parameter settings in that file are in the form parameter = value.
Poking at the Hardware

If you just generally want to find out more about your computer's hardware, there are a few commands you can try. First install pciutils (pkg_add -r pciutils). The lspci command from that package lists information about PCI devices on your computer:

# lspci                              List PCI hardware items
00:00.0 Host bridge: Intel Corporation 82810E DC-133 GMCH
   [Graphics Memory Controller Hub] ((rev 03)
00:01.0 VGA compatible controller: Intel Corporation 82810E DC-133 CGC
   [Chipset Graphics Controller] ((rev 03)
00:1e.0 PCI bridge: Intel Corporation 82801AA PCI Bridge (rev 02)
00:1f.0 ISA bridge: Intel Corporation 82801AA ISA Bridge (LPC) (rev 02)
00:1f.1 IDE interface: Intel Corporation 82801AA IDE Controller (rev 02)
00:1f.2 USB Controller: Intel Corporation 82801AA USB Controller (rev 02)
00:1f.3 SMBus: Intel Corporation 82801AA SMBus Controller (rev 02)
01:01.0 Ethernet controller: Intel Corporation 82557/8/9 [Ethernet Pro 100]

01:07.0 Multimedia audio controller: Ensoniq ES1371 [AudioPCI-97] (rev 06)
01:09.0 Network controller: Broadcom Corporation BCM4306 802.11b/g
   Wireless LAN Controller (rev 03)
 ...
# lspci -v                   List PCI hardware items with more details
# lspci -vv                  List PCI hardware items with even more details

Using the dmidecode command, you can display information about your computer's hardware components, including information about what features are supported in the BIOS (pkg_add -r dmiencode). Here is an example:

# dmidecode | less               List hardware components
# dmidecode 2.7
SMBIOS 2.3 present.
55 structures occupying 2021 bytes.
Table at 0x000F0EF0.

Handle 0x0000, DMI type 0, 20 bytes.
BIOS Information
 Vendor: Intel Corp.
 Version: CA8120A.86.0008.P04.0003290002
  ...

Summary

FreeBSD, OpenBSD, NetBSD, and other BSD systems make it easy for you to watch and modify many aspects of your running system to make sure it is operating at peak performance. Commands such as top, vmstat, and iostat, let you see how your system is using its memory, CPU, and storage devices. Using commands such as date and cal, as well as services such as NTP, you can watch and manage your system's date and time settings.

To manage the features that are set and services that come up when you boot your system, you can modify features associated with your boot0 boot loader. Or you can change your boot loader to a different one, such as GRUB. Commands such as reboot, halt, and shutdown let you safely stop or reboot your computer.

When it comes to managing your computer's hardware, commands such as kldstat, kldload, and kldunload let you work with loadable modules. You can view information about your hardware with such commands as lspci and dmidecode.