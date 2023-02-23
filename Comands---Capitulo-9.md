<div class="titlepage"><div><div><h1 class="title">Chapter 9. Checking and Managing Running Processes</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id8"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>View active processes with ps and top</strong></span></p><p><span class="strong"><strong>Finding and controlling processes</strong></span></p><p><span class="strong"><strong>Adjust CPU priority with nice and renice</strong></span></p><p><span class="strong"><strong>Move processes to background (bg) or foreground (fg)</strong></span></p><p><span class="strong"><strong>Killing and signaling processes with kill and killall</strong></span></p><p><span class="strong"><strong>Using at and batch to run commands</strong></span></p><p><span class="strong"><strong>Scheduling commands to run repeatedly with cron</strong></span></p></div><p>When
 an executable program starts up, it runs as a process that is under the
 management of your BSD system's process table. Every BSD system 
provides all the tools you need to view and change the processes running
 on your system.</p><p>The <code class="literal">ps</code> and <code class="literal">top</code> commands are great for viewing information on your running processes. There are literally dozens of options to <code class="literal">ps</code> and <code class="literal">top</code> to help you view process information exactly the way you want to. The <code class="literal">pgrep</code> command can further help find the process you want.</p><p>There are commands such as <code class="literal">nice</code> and <code class="literal">renice</code> for raising and lowering processor priority for a process. You can move processes to run in the background (<code class="literal">bg</code> command) or back to the foreground (<code class="literal">fg</code> command).</p><p>Sending signals to a process is a way of changing its behavior or killing it altogether. Using the <code class="literal">kill</code> and <code class="literal">killall</code>
 commands, you can send signals to processes by PID or name, 
respectively. You can also send other signals to processes to do such 
things as reread configuration files or continue on with a stopped 
process.</p><p>To run commands at scheduled times or so they are not tied to your shell session, you can use the <code class="literal">at</code> and <code class="literal">batch</code> commands. To run commands repetitively at set times, there are the cron and anacron facilities.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="listing_active_processes"></a>Listing Active Processes</h1></div></div></div><p>To see which processes are currently running on a system, most people use the <code class="literal">ps</code> and <code class="literal">top</code> commands. The <code class="literal">ps</code> command gives you a snapshot (in a simple list) of processes running at the moment. The <code class="literal">top</code>
 command offers a screen-oriented, constantly updated listing of running
 commands, sorted as you choose (by CPU use, I/O, UID, and so on).<a id="IDX-CHP-9-1123" class="indexterm"></a><a id="IDX-CHP-9-1124" class="indexterm"></a></p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>To
 see all the output shown in the following examples, you need to mount 
the proc file system. One way to do that is to add the following line to
 your</em></span> <code class="literal">/etc/fstab</code> <span class="emphasis"><em>file (as root user):</em></span><a id="IDX-CHP-9-1125" class="indexterm"></a></p><pre class="programlisting">proc  /proc  proofs rw  0 0</pre><p><span class="emphasis"><em>Then type the following command (as root user):</em></span></p><pre class="programlisting"># <strong class="userinput"><code>mount /proc</code></strong></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="viewing_active_processes_with_ps"></a>Viewing Active Processes with ps</h2></div></div></div><p>Every BSD system (as well as every system derived from UNIX, such as Linux, Mac OS X, and others) includes the <code class="literal">ps</code> command. Over the years, however, many slightly different versions of <code class="literal">ps</code> have appeared, offering slightly different options. Because <code class="literal">ps</code>
 dates back to the first UNIX systems, it also supports non-standard 
ways of entering some options (for example, allowing you to drop the 
dash before an option in some cases).<a id="IDX-CHP-9-1126" class="indexterm"></a><a id="IDX-CHP-9-1127" class="indexterm"></a><a id="IDX-CHP-9-1128" class="indexterm"></a><a id="IDX-CHP-9-1129" class="indexterm"></a><a id="IDX-CHP-9-1130" class="indexterm"></a><a id="IDX-CHP-9-1131" class="indexterm"></a></p><p>The different uses of <code class="literal">ps</code>
 shown in this chapter will work on FreeBSD, OpenBSD, NetBSD, and most 
other UNIX and Linux systems. Here are some examples you can run to <span class="strong"><strong>show processes running for the current user</strong></span> (<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html#selecting_and_viewing_ps_column_output" title="Table 9-1. Selecting and Viewing ps Column Output">Table 9-1</a> contains column descriptions of <code class="literal">ps</code> output):</p><pre class="programlisting">$ <strong class="userinput"><code>ps</code></strong>                   <em class="replaceable"><code>List processes of current user at current shell</code></em>
 PID TT  STAT    TIME COMMAND
 810 v0  I+   0.00.09 -sh (sh)
1117 v2  S    0.00.02 -sh (sh)
1125 v2  R+   0.00.00 ps
$ <strong class="userinput"><code>ps -U chris</code></strong>         <em class="replaceable"><code>Show all chris' running processes (simple output)</code></em>
 PID TT  STAT   TIME  COMMAND
1132 ??  S   0:00.01  sshd: chris@ttypO (sshd)
 810 v0  I+  0.00.09  -sh (sh)
1117 v2  S   0.00.02  -sh (sh)
1125 v2  R+  0.00.00  ps -U chris
1133 p0  Ss+ 0.00.00  -sh (sh)
  ...
$ <strong class="userinput"><code>ps -U chris -u</code></strong>       <em class="replaceable"><code>Show all chris' running processes (with CPU/MEM)</code></em>
USER    PID %CPU %MEM  VSZ   RSS  TT  STAT STARTED     TIME COMMAND
chris  1132  0.0  1.3 6252  3312  ??  S     4:52PM  0:00.03 sshd: chris@ttyp0
chris   810  0.0  0.6 1756  1400  v0  I+    3:30PM  0:00.09 -sh (sh)
chris  1117  0.0  0.6 1752  1396  v2  I+    4:45PM  0:00.05 -sh (sh)
chris  1133  0.0  0.6 1756  1396  p0  Ss    4:52PM  0:00.03 -sh (sh)
chris  1204  0.0  0.4 1460 1036   p0  R+    5:07PM  0:00.00 ps -U chris -u
  ...</pre><pre class="programlisting">$ <strong class="userinput"><code>ps -fU chris</code></strong>       <em class="replaceable"><code>Show all chris' running processes (with PID)</code></em>
  PID TT   STAT     TIME  COMMAND
 1132 ??   S     0:00.06  sshd: chris@ttyp0 (sshd)
  810 v0   I+    0:00.09  -sh (sh)
 1117 v2   I+    0:00.05  -sh (sh)
 1133 p0   Ss    0:00.03  -sh (sh)
 1211 p0   R+    0:00.00  ps -fU chris
  ...
$ <strong class="userinput"><code>ps -vU chris</code></strong>       <em class="replaceable"><code>Show all chris' running processes (with SL and RE)</code></em>
  PID STAT     TIME  SL  RE PAGEIN  VSZ  RSS LIM TSIZ %CPU %MEM COMMAND
 1132 S     0:00.16   0 127      0 6252 3312   -  168  0.0  1.3 sshd: chris
  810 I+    0:00.09 127 127      2 1756 1400   -  100  0.0  0.6 -sh (sh)
 1133 Ss    0:00.08   0 127      0 1756 1400   -  100  0.0  0.6 -sh (sh)
 1244 I+    0:00.02  47 110      0 1752 1392   -  100  0.0  0.6 -sh (sh)
 1264 R+    0:00.01   0   0      0 1460 1044   -   24  0.0  0.4 ps -vU
  ...</pre><p>These examples illustrate some of the processes from a user logged in locally and remotely (over <code class="literal">sshd</code>). The first example above shows <code class="literal">ps</code>
 alone being run from a Terminal window, so you only see the processes 
for the current shell running in that window. Other examples let you 
display different information for each process. The SL and RE columns 
show how many seconds the process has been sleeping and how long it has 
been in core memory, respectively (127 means forever).</p><p>Here are <code class="literal">ps</code> examples showing output for <span class="strong"><strong>every process currently running on the system</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ps -x | less</code></strong>      <em class="replaceable"><code>Show running processes, even without controlling terminals</code></em>
  PID  TT  STAT      TIME COMMAND
    0  ??  WLs    0:00.00 [swapper]
    1  ??  ILs    0:00.01 /sbin/init --
    2  ??  DL     0:00.49 [g_event]
  ...
$ <strong class="userinput"><code>ps -xl | less</code></strong>     <em class="replaceable"><code>Show long listing of processes</code></em>
  UID   PID  PPID CPU PRI NI   VSZ   RSS MWCHAN STAT TT      TIME COMMAND
    0     0     0   1  96  0     0     0 -      WLs  ??   0:00.00 [swapper]
    0     1     0   0   8  0   772   388 wait   ILs  ??   0:00.01 /sbin/init
    0     2     0   0  −8  0     0     8 -      DL   ??   0:00.49 [g_event]
   ...
$ <strong class="userinput"><code>ps-xj |less</code></strong>    <em class="replaceable"><code>Show running process, with user name/process group</code></em>
USER  PID PPID PGID   SID JOBC STAT  TT       TIME COMMAND
root    0    0    0     0    0 WLs   ??    0:00.00 [swapper]
root    1    0    1     1    0 ILs   ??    0:00.01 /sbin/init --
root    2    0    0     0    0 DL    ??    0:00.56 [g_event]
   ...
$ <strong class="userinput"><code>ps -aux | less</code></strong>   <em class="replaceable"><code>Show running process, long BSD style</code></em>
USER    PID %CPU %MEM   VSZ   RSS  TT  STAT STARTED     TIME COMMAND
root     10 99.0 0.0      0     8  ??  RL    3:30PM 209:34.30 [idle]
root      0  0.0 0.0      0     0  ??  WLs   3:30PM   0:00.00 [swapper]
root      1  0.0 0.2    772   388  ??  ILs   3:30PM   0:00.01 /sbin/init --
  ...
$ <strong class="userinput"><code>ps auwx</code></strong>       <em class="replaceable"><code>Show every running process, long BSD style, wide format</code></em>
$ <strong class="userinput"><code>ps auwwx</code></strong>      <em class="replaceable"><code>Show every running process, long BSD style, unlimited width</code></em></pre><p>The previous two commands are useful if you want to see the entire output of <code class="literal">ps</code> entries. If output goes beyond your column width, it will wrap instead of truncating.</p><p>Some
 processes start up other processes. For example, a web server (httpd 
daemon) will spin off multiple httpd daemons to wait for requests to 
your web server. You can <span class="strong"><strong>view the hierarchy of processes (in a tree view)</strong></span> using the <code class="literal">pstree</code> command (as root, type <code class="literal">pkg_add -r pstree</code> to install it):</p><pre class="programlisting">$ <strong class="userinput"><code>pstree</code></strong>           <em class="replaceable"><code>Show processes alphabetically in tree format</code></em>
-+= 00000 root [swapper]
 |-+= 00001 root /sbin/init --
 | |--= 00121 root adjkerntz -i
   ...
 | |-+= 00739 root /usr/sbin/sshd
 | | \-+= 01129 root sshd: chris [priv] (sshd)
 | |   \-+- 01132 chris sshd: chrisSttypO (sshd)
 | |     \-+= 01133 chris -sh (sh)
 | |       \-+= 01999 chris pstree
 | |         \-+- 02000 chris sh -c ps -axwwo user,pid,ppid,pgid,command
 | |           \--- 02001 chris ps -axwwo user,pid,ppid,pgid,command
   ...</pre><p>The "tree" example just shown illustrates a different way of displaying the hierarchy of processes. The <code class="literal">sshd</code> processes show a running Secure Shell Daemon with a user logging in over the network, resulting in a <code class="literal">bash</code> shell (and eventually a <code class="literal">ps</code> command) starting.</p><p>If you prefer personalized views of <code class="literal">ps</code> output, you can select exactly which columns of data to display with <code class="literal">ps</code> using the <code class="literal">-o</code> option. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html#selecting_and_viewing_ps_column_output" title="Table 9-1. Selecting and Viewing ps Column Output">Table 9-1</a> shows available column output and the options to add to <code class="literal">-o</code> to have each column print with <code class="literal">ps</code>.</p><div class="table"><a id="selecting_and_viewing_ps_column_output"></a><p class="title"><strong>Table 9-1. Selecting and Viewing ps Column Output</strong></p><div class="table-contents">

Option | Column Head | Description
-- | -- | --
%cpu | %CPU | Percentage of CPU use
%mem | %MEM | Percentage memory use
acflag | ACFLG | Accounting flag
args | COMMAND | Command and arguments
comm | COMMAND | Command only
command | COMMAND | Command and arguments (same as args)
cpu | CPU | Short-term CPU usage factor (for scheduling)
etime | ELAPSED | Elapsed runtime
flags | F | Process flags, in hexadecimal (same as f)
inblk | INBLK | Total blocks read (same as inblock)
jid | JID | Jail ID
jobc | JOBC | Job control count
ktrace | KTRACE | Tracing flags
label | LABEL | MAC label
lim | LIM | Memory use limit
lockname | LOCK | Lock currently blocked on (as a symbolic name)
logname | LOGIN | Login name of user who started the session
lstart | STARTED | Time started
majflt | MAJFLT | Total page faults
minflt | MINFLT | Total page reclaimsms
msgrcv | MSGRCV | Total messages received (pipes/sockets reads)
msgsnd | MSGSND | Total messages sent (pipes/sockets writes)
mwchan | MWCHAN | Wait channel or lock currently blocked on
nice | NI | Nice value (same as ni)
nivcsw | NIVCSW | Total involuntary context switches
nsigs | NSIGS | Total signals taken (same as nsignals)
nswap | NSWAP | Total swaps in and out
nvcsw | NVCSW | Total voluntary context switches
nwchan | NWCHAN | Wait channel (as an address)
oublk | OUBLK | Total blocks written (same as oublock)
paddr | PADDR | Swap address
pagein | PAGEIN | Pageins (same as majflt)
pgid | PGID | Process group number
pid | PID | Process ID
ppid | PPID | Parent process ID
pri | PRI | Scheduling priority
re | RE | Core residency time in seconds (127 means infinity)
rgid | RGID | Real group ID
rgroup | RGROUP | Group name (associated with real group ID)
rss | RSS | Resident set size
rtprio | RTPRIO | Real-time priority (101 means it's not a realtime process)
ruid | RUID | Real user ID
ruser | RUSER | User name (associated with real user ID)
sid | SID | Session ID
sig | PENDING | Pending signals (same as pending)
sigcatch | CAUGHT | Caught signals (same as caught)
sigignore | IGNORED | Ignored signals (same ignored)
sigmask | BLOCKED | Blocked signals (same as blocked)
sl | SL | Sleep time in seconds (127 means infinity)
start | STARTED | Time started
state | STAT | Symbolic process state (same as stat)
svgid | SVGID | Saved gid from a setgid executable
svuid | SVUID | Saved UID from a setuid executable
tdev | TDEV | Control terminal device number
time | TIME | Accumulated CPU time, user + system (same as cputime)
tsid | TSID | Control terminal session ID
tsiz | TSIZ | Text size in Kbytes
tt | TT | Control terminal name, two letter abbreviation
tty | TTY | Full name of control terminal
uprocp | UPROCP | Process pointer
ucomm | UCOMM | Name to be used for accounting
uid | UID | Effective user ID
upr | UPR | Scheduling priority from system call (same as usrpri)
user | USER | User name (from user ID)
vsz | VSZ | Virtual size in Kbytes (same as vsize)
wchan | WCHAN | Wait channel as a symbolic name
xstat | XSTAT | Exit or stop status (stopped or zombie processes only)

</div></div><p>The <code class="literal">kill</code> command can send signals to processes by process ID or job number while the <code class="literal">killall</code> command can signal processes by command name. Here are some examples:</p><pre class="programlisting">$ <strong class="userinput"><code>kill 28665</code></strong>               <em class="replaceable"><code>Send SIGTERM to process with PID 28665</code></em>
$ <strong class="userinput"><code>kill −9 4895</code></strong>             Send SIGKILL to process with PID 4895
$ <strong class="userinput"><code>kill -SIGCONT 5254</code></strong>       <em class="replaceable"><code>Continue a stopped process (pid 5254)</code></em>
$ <strong class="userinput"><code>kill %3</code></strong>                  <em class="replaceable"><code>Kill the process represented by job %3</code></em>
$ <strong class="userinput"><code>killall spamd</code></strong>            <em class="replaceable"><code>Kill all spamd daemons currently running</code></em>
$ <strong class="userinput"><code>killall -SIGHUP sendmail</code></strong> <em class="replaceable"><code>Have sendmail processes reread config files</code></em></pre><p>The <code class="literal">SIGKILL</code>
 (9) signal, used generously by trigger-happy novice administrators, 
should be reserved as a last resort. It does not allow the targeted 
process to exit cleanly but forces it to end abruptly. This can 
potentially result in loss or corruption of data handled by that 
process. The <code class="literal">SIGHUP</code> signal was originally 
used on UNIX systems to indicate that a terminal was being disconnected 
from a mainframe (such as from a hang-up of a dial-in modem). However, 
daemon processes, such as <code class="literal">sendmail</code> and <code class="literal">httpd</code>, were implemented to catch <code class="literal">SIGHUP</code> signals as an indication that those processes should reread configuration files.</p><p><span class="strong"><strong>Running Processes Away from Current Shell</strong></span></p><p>If
 you want a process to continue to run, even if you disconnect from the 
current shell session, there are several ways to go about doing that. 
You can use the <code class="literal">nohup</code> command to <span class="strong"><strong>run a process in a way that it is impervious to a hang-up signal</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>nohup mylongscript.sh &amp;</code></strong>     <em class="replaceable"><code>Run mylongscript.sh with no ability to interrupt</code></em>
# <strong class="userinput"><code>nohup nice −9 gcc hello.c &amp;</code></strong> <em class="replaceable"><code>Run gcc uninterrupted and higher priority</code></em></pre><p>Using <code class="literal">nohup</code> is different than running the command with an ampersand alone because with <code class="literal">nohup</code> the command will keep running, even if you exit the shell that launched the command.</p><p>The <code class="literal">nohup</code>
 command was commonly used in the days of slow processors and dial-up 
connections (so you didn't have to stay logged into an expensive 
connection while a long compile completed). Also, today using tools such
 as <code class="literal">screen</code> (described in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html" title="Chapter 13. Doing Remote System Administration">Chapter 13</a>) you can keep a shell session active, even after you disconnect your network connection to that shell.</p><p><span class="strong"><strong>Scheduling Processes to Run</strong></span></p><p>Commands
 associated with the cron facility can be used to set a command to run 
at a specific time (including now) so that it is not connected to the 
current shell. The <code class="literal">at</code> command <span class="strong"><strong>runs a command at the time you set</strong></span>. Enter the <code class="literal">at</code> command, type the commands you want to run at the later time, and press Ctrl-D to queue the job:</p><pre class="programlisting"># <strong class="userinput"><code>at now +1 minute</code></strong>         <em class="replaceable"><code>Start command running in one minute</code></em>
at&gt; <strong class="userinput"><code>ls -R /usr/ports &gt; /tmp/portlist.txt</code></strong>
at&gt; &lt;<strong class="userinput"><code>Ctrl+D</code></strong>&gt;&lt;EOT&gt;
job 5 at Thu Mar 20 20:37:00 2008
# <strong class="userinput"><code>at teatime</code></strong>               <em class="replaceable"><code>Start command at 4pm today</code></em></pre><pre class="programlisting"># <strong class="userinput"><code>at now +5 days</code></strong>        <em class="replaceable"><code>Start a command in five days</code></em>
# <strong class="userinput"><code>at 06/25/08</code></strong>           <em class="replaceable"><code>Start a command at current time on June 25, 2008\</code></em></pre><p>Another way to run a command that's not connected with the current shell is with the <code class="literal">batch</code> command. With <code class="literal">batch</code>, you can <span class="strong"><strong>set a command to start as soon as the processor is ready</strong></span> (load average below .8):</p><pre class="programlisting"># <strong class="userinput"><code>batch</code></strong>             <em class="replaceable"><code>Start command running immediately</code></em>
at&gt; <strong class="userinput"><code>find /mnt/isos | grep jpg$ &gt; /tmp/mypics</code></strong>
at&gt; <strong class="userinput"><code>&lt;Ctrl+D&gt;</code></strong> &lt;EOT&gt;</pre><p>Note that after the <code class="literal">at</code> or <code class="literal">batch</code> commands you see a secondary <code class="literal">at&gt;</code>
 prompt. Type the command you want to run at that prompt and press 
Enter. After that, you can continue to enter commands. When you are 
done, press Ctrl+D on a line by itself to queue the commands you entered
 to run.</p><p>When the commands are entered, you can <span class="strong"><strong>check the queue of at and batch jobs that are set</strong></span> to run by typing the <code class="literal">atq</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>atq</code></strong>
Date                          Owner Queue  Job#
Tue Dec 29 16:00:00 CST 2008  root  c      4
Sat Aug  2 19:24:00 CST 2008  root  c      5</pre><p>Regular users can't view queued jobs. The root user can see everyone's queued <code class="literal">at</code> jobs. If you want to <span class="strong"><strong>delete an at job from the queue</strong></span>, use the <code class="literal">atrm</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>atrm 5</code></strong>     <em class="replaceable"><code>Delete at job number 5</code></em></pre><p>The <code class="literal">at</code> and <code class="literal">batch</code> commands are for queuing up a command to run as a one-shot deal. You can use the cron facility to <span class="strong"><strong>set up commands to run repeatedly</strong></span>. These commands are scripted into cron jobs, which are scheduled in crontab files. There is one system crontab file (<code class="literal">/etc/crontab</code>). Also, each user can create a personal crontab file that can launch commands at times that the user chooses. To <span class="strong"><strong>create a personal crontab file</strong></span>, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>crontab -e</code></strong>   <em class="replaceable"><code>Create a personal crontab file</code></em></pre><p>The <code class="literal">crontab -e</code> command opens your crontab file (or creates a new one) using the <code class="literal">vi</code> text editor. Here are examples of several entries you could add to a crontab file:</p><pre class="programlisting">15 8 * * Mon,Tue,Wed,Thu,Fri mail chris &lt; /var/project/stats.txt
* * 1 1,4,7,10 * find /doc | grep .doc$ &gt; /var/sales/documents.txt</pre><p>The first crontab example shown sends a mail message to the user named <code class="literal">chris</code> by directing the contents of <code class="literal">/var/project/stats.txt</code>
 into that message. That mail command is run Monday through Friday at 
8:15 am. In the second example, on the first day of January, April, 
July, and October the <code class="literal">find</code> command runs to look for every <code class="literal">.doc</code> file in <code class="literal">/doc</code> and sends the resulting list of files to <code class="literal">/var/sales/documents.txt</code>.</p><p>The
 last part of each crontab entry is the command that is run. The first 
five fields represent the time and date the command is run. The fields 
from left to right are: minute (0 to 59), hour (0 to 23), day of the 
month (0 to 31), month (0 to 12 or Jan, Feb, Mar, Apr, May, Jun, Jul, 
Aug, Sep, Oct, Nov, or Dec), and day of the week (0 to 7 or Sun, Mon, 
Tue, Wed, Thu, Fri, or Sat). An asterisk (*) in a field means to match 
any value for that field.</p><p>Here are some <span class="strong"><strong>other options with the crontab command</strong></span>:</p><pre class="programlisting"># <strong class="userinput"><code>crontab -eu chris</code></strong>                <em class="replaceable"><code>Edit another user's crontab (root only)</code></em>
$ <strong class="userinput"><code>crontab −1</code></strong>                 <em class="replaceable"><code>List contents of your crontab file</code></em>
15 8 * * Mon,Tue,Wed,Thu,Fri mail chris &lt; /var/project/stats.txt
* * 1 1,4,7,10 * find / | grep .doc$ &gt; /var/sales/documents.txt
$ <strong class="userinput"><code>crontab -r</code></strong>                 <em class="replaceable"><code>Delete your crontab file</code></em></pre><p>An alternative to the cron facility is the anacron facility (<code class="literal">pkg_add -r anacron</code>).
 With anacron, as with cron, you can configure commands to run 
periodically. However, anacron is most appropriate for machines that are
 not on all the time. If a command is not run because the computer was 
off during the scheduled time, the next time the computer is on, the 
anacron facility makes sure that the commands that were missed during 
the down time are run after the system resumes.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id8"></a>Summary</h1></div></div></div><p>Watching
 and working with the processes that run on your BSD system are 
important activities to make sure that your system is operating 
efficiently. Using commands such as <code class="literal">ps</code> and <code class="literal">top</code>, you can view the processes running on your system. You can also use <code class="literal">pgrep</code> to search for and list particular processes.<a id="IDX-CHP-9-1180" class="indexterm"></a><a id="IDX-CHP-9-1181" class="indexterm"></a><a id="IDX-CHP-9-1182" class="indexterm"></a></p><p>With commands such as <code class="literal">nice</code> and <code class="literal">renice</code>,
 you can adjust the recommended priorities at which selected processes 
run. When a process is running, you can change how it is running or kill
 the process by sending it a signal from the <code class="literal">kill</code> or <code class="literal">killall</code> commands.</p><p>After launching a command from the current shell, you can set that command's process to run in the background (<code class="literal">bg</code>) or foreground (<code class="literal">fg</code>). You can also stop and restart the process using different control codes.</p><p>To schedule a command to run at a later time, you can use the <code class="literal">at</code> or <code class="literal">batch</code> commands. To set up a command to run repeatedly at set intervals, you can use the cron or anacron facilities.</p></div>Chapter 9. Checking and Managing Running Processes

IN THIS CHAPTER

View active processes with ps and top

Finding and controlling processes

Adjust CPU priority with nice and renice

Move processes to background (bg) or foreground (fg)

Killing and signaling processes with kill and killall

Using at and batch to run commands

Scheduling commands to run repeatedly with cron

When an executable program starts up, it runs as a process that is under the management of your BSD system's process table. Every BSD system provides all the tools you need to view and change the processes running on your system.

The ps and top commands are great for viewing information on your running processes. There are literally dozens of options to ps and top to help you view process information exactly the way you want to. The pgrep command can further help find the process you want.

There are commands such as nice and renice for raising and lowering processor priority for a process. You can move processes to run in the background (bg command) or back to the foreground (fg command).

Sending signals to a process is a way of changing its behavior or killing it altogether. Using the kill and killall commands, you can send signals to processes by PID or name, respectively. You can also send other signals to processes to do such things as reread configuration files or continue on with a stopped process.

To run commands at scheduled times or so they are not tied to your shell session, you can use the at and batch commands. To run commands repetitively at set times, there are the cron and anacron facilities.
Listing Active Processes

To see which processes are currently running on a system, most people use the ps and top commands. The ps command gives you a snapshot (in a simple list) of processes running at the moment. The top command offers a screen-oriented, constantly updated listing of running commands, sorted as you choose (by CPU use, I/O, UID, and so on).
Note

To see all the output shown in the following examples, you need to mount the proc file system. One way to do that is to add the following line to your /etc/fstab file (as root user):

proc  /proc  proofs rw  0 0

Then type the following command (as root user):

# mount /proc

Viewing Active Processes with ps

Every BSD system (as well as every system derived from UNIX, such as Linux, Mac OS X, and others) includes the ps command. Over the years, however, many slightly different versions of ps have appeared, offering slightly different options. Because ps dates back to the first UNIX systems, it also supports non-standard ways of entering some options (for example, allowing you to drop the dash before an option in some cases).

The different uses of ps shown in this chapter will work on FreeBSD, OpenBSD, NetBSD, and most other UNIX and Linux systems. Here are some examples you can run to show processes running for the current user ([Table 9-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html#selecting_and_viewing_ps_column_output) contains column descriptions of ps output):

$ ps                   List processes of current user at current shell
 PID TT  STAT    TIME COMMAND
 810 v0  I+   0.00.09 -sh (sh)
1117 v2  S    0.00.02 -sh (sh)
1125 v2  R+   0.00.00 ps
$ ps -U chris         Show all chris' running processes (simple output)
 PID TT  STAT   TIME  COMMAND
1132 ??  S   0:00.01  sshd: chris@ttypO (sshd)
 810 v0  I+  0.00.09  -sh (sh)
1117 v2  S   0.00.02  -sh (sh)
1125 v2  R+  0.00.00  ps -U chris
1133 p0  Ss+ 0.00.00  -sh (sh)
  ...
$ ps -U chris -u       Show all chris' running processes (with CPU/MEM)
USER    PID %CPU %MEM  VSZ   RSS  TT  STAT STARTED     TIME COMMAND
chris  1132  0.0  1.3 6252  3312  ??  S     4:52PM  0:00.03 sshd: chris@ttyp0
chris   810  0.0  0.6 1756  1400  v0  I+    3:30PM  0:00.09 -sh (sh)
chris  1117  0.0  0.6 1752  1396  v2  I+    4:45PM  0:00.05 -sh (sh)
chris  1133  0.0  0.6 1756  1396  p0  Ss    4:52PM  0:00.03 -sh (sh)
chris  1204  0.0  0.4 1460 1036   p0  R+    5:07PM  0:00.00 ps -U chris -u
  ...

$ ps -fU chris       Show all chris' running processes (with PID)
  PID TT   STAT     TIME  COMMAND
 1132 ??   S     0:00.06  sshd: chris@ttyp0 (sshd)
  810 v0   I+    0:00.09  -sh (sh)
 1117 v2   I+    0:00.05  -sh (sh)
 1133 p0   Ss    0:00.03  -sh (sh)
 1211 p0   R+    0:00.00  ps -fU chris
  ...
$ ps -vU chris       Show all chris' running processes (with SL and RE)
  PID STAT     TIME  SL  RE PAGEIN  VSZ  RSS LIM TSIZ %CPU %MEM COMMAND
 1132 S     0:00.16   0 127      0 6252 3312   -  168  0.0  1.3 sshd: chris
  810 I+    0:00.09 127 127      2 1756 1400   -  100  0.0  0.6 -sh (sh)
 1133 Ss    0:00.08   0 127      0 1756 1400   -  100  0.0  0.6 -sh (sh)
 1244 I+    0:00.02  47 110      0 1752 1392   -  100  0.0  0.6 -sh (sh)
 1264 R+    0:00.01   0   0      0 1460 1044   -   24  0.0  0.4 ps -vU
  ...

These examples illustrate some of the processes from a user logged in locally and remotely (over sshd). The first example above shows ps alone being run from a Terminal window, so you only see the processes for the current shell running in that window. Other examples let you display different information for each process. The SL and RE columns show how many seconds the process has been sleeping and how long it has been in core memory, respectively (127 means forever).

Here are ps examples showing output for every process currently running on the system:

$ ps -x | less      Show running processes, even without controlling terminals
  PID  TT  STAT      TIME COMMAND
    0  ??  WLs    0:00.00 [swapper]
    1  ??  ILs    0:00.01 /sbin/init --
    2  ??  DL     0:00.49 [g_event]
  ...
$ ps -xl | less     Show long listing of processes
  UID   PID  PPID CPU PRI NI   VSZ   RSS MWCHAN STAT TT      TIME COMMAND
    0     0     0   1  96  0     0     0 -      WLs  ??   0:00.00 [swapper]
    0     1     0   0   8  0   772   388 wait   ILs  ??   0:00.01 /sbin/init
    0     2     0   0  −8  0     0     8 -      DL   ??   0:00.49 [g_event]
   ...
$ ps-xj |less    Show running process, with user name/process group
USER  PID PPID PGID   SID JOBC STAT  TT       TIME COMMAND
root    0    0    0     0    0 WLs   ??    0:00.00 [swapper]
root    1    0    1     1    0 ILs   ??    0:00.01 /sbin/init --
root    2    0    0     0    0 DL    ??    0:00.56 [g_event]
   ...
$ ps -aux | less   Show running process, long BSD style
USER    PID %CPU %MEM   VSZ   RSS  TT  STAT STARTED     TIME COMMAND
root     10 99.0 0.0      0     8  ??  RL    3:30PM 209:34.30 [idle]
root      0  0.0 0.0      0     0  ??  WLs   3:30PM   0:00.00 [swapper]
root      1  0.0 0.2    772   388  ??  ILs   3:30PM   0:00.01 /sbin/init --
  ...
$ ps auwx       Show every running process, long BSD style, wide format
$ ps auwwx      Show every running process, long BSD style, unlimited width

The previous two commands are useful if you want to see the entire output of ps entries. If output goes beyond your column width, it will wrap instead of truncating.

Some processes start up other processes. For example, a web server (httpd daemon) will spin off multiple httpd daemons to wait for requests to your web server. You can view the hierarchy of processes (in a tree view) using the pstree command (as root, type pkg_add -r pstree to install it):

$ pstree           Show processes alphabetically in tree format
-+= 00000 root [swapper]
 |-+= 00001 root /sbin/init --
 | |--= 00121 root adjkerntz -i
   ...
 | |-+= 00739 root /usr/sbin/sshd
 | | \-+= 01129 root sshd: chris [priv] (sshd)
 | |   \-+- 01132 chris sshd: chrisSttypO (sshd)
 | |     \-+= 01133 chris -sh (sh)
 | |       \-+= 01999 chris pstree
 | |         \-+- 02000 chris sh -c ps -axwwo user,pid,ppid,pgid,command
 | |           \--- 02001 chris ps -axwwo user,pid,ppid,pgid,command
   ...

The "tree" example just shown illustrates a different way of displaying the hierarchy of processes. The sshd processes show a running Secure Shell Daemon with a user logging in over the network, resulting in a bash shell (and eventually a ps command) starting.

If you prefer personalized views of ps output, you can select exactly which columns of data to display with ps using the -o option. [Table 9-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html#selecting_and_viewing_ps_column_output) shows available column output and the options to add to -o to have each column print with ps.

Table 9-1. Selecting and Viewing ps Column Output

Option
	

Column Head
	

Description

%cpu
	

%CPU
	

Percentage of CPU use

%mem
	

%MEM
	

Percentage memory use

acflag
	

ACFLG
	

Accounting flag

args
	

COMMAND
	

Command and arguments

comm
	

COMMAND
	

Command only

command
	

COMMAND
	

Command and arguments (same as args)

cpu
	

CPU
	

Short-term CPU usage factor (for scheduling)

etime
	

ELAPSED
	

Elapsed runtime

flags
	

F
	

Process flags, in hexadecimal (same as f)

inblk
	

INBLK
	

Total blocks read (same as inblock)

jid
	

JID
	

Jail ID

jobc
	

JOBC
	

Job control count

ktrace
	

KTRACE
	

Tracing flags

label
	

LABEL
	

MAC label

lim
	

LIM
	

Memory use limit

lockname
	

LOCK
	

Lock currently blocked on (as a symbolic name)

logname
	

LOGIN
	

Login name of user who started the session

lstart
	

STARTED
	

Time started

majflt
	

MAJFLT
	

Total page faults

minflt
	

MINFLT
	

Total page reclaimsms

msgrcv
	

MSGRCV
	

Total messages received (pipes/sockets reads)

msgsnd
	

MSGSND
	

Total messages sent (pipes/sockets writes)

mwchan
	

MWCHAN
	

Wait channel or lock currently blocked on

nice
	

NI
	

Nice value (same as ni)

nivcsw
	

NIVCSW
	

Total involuntary context switches

nsigs
	

NSIGS
	

Total signals taken (same as nsignals)

nswap
	

NSWAP
	

Total swaps in and out

nvcsw
	

NVCSW
	

Total voluntary context switches

nwchan
	

NWCHAN
	

Wait channel (as an address)

oublk
	

OUBLK
	

Total blocks written (same as oublock)

paddr
	

PADDR
	

Swap address

pagein
	

PAGEIN
	

Pageins (same as majflt)

pgid
	

PGID
	

Process group number

pid
	

PID
	

Process ID

ppid
	

PPID
	

Parent process ID

pri
	

PRI
	

Scheduling priority

re
	

RE
	

Core residency time in seconds (127 means infinity)

rgid
	

RGID
	

Real group ID

rgroup
	

RGROUP
	

Group name (associated with real group ID)

rss
	

RSS
	

Resident set size

rtprio
	

RTPRIO
	

Real-time priority (101 means it's not a realtime process)

ruid
	

RUID
	

Real user ID

ruser
	

RUSER
	

User name (associated with real user ID)

sid
	

SID
	

Session ID

sig
	

PENDING
	

Pending signals (same as pending)

sigcatch
	

CAUGHT
	

Caught signals (same as caught)

sigignore
	

IGNORED
	

Ignored signals (same ignored)

sigmask
	

BLOCKED
	

Blocked signals (same as blocked)

sl
	

SL
	

Sleep time in seconds (127 means infinity)

start
	

STARTED
	

Time started

state
	

STAT
	

Symbolic process state (same as stat)

svgid
	

SVGID
	

Saved gid from a setgid executable

svuid
	

SVUID
	

Saved UID from a setuid executable

tdev
	

TDEV
	

Control terminal device number

time
	

TIME
	

Accumulated CPU time, user + system (same as cputime)

tsid
	

TSID
	

Control terminal session ID

tsiz
	

TSIZ
	

Text size in Kbytes

tt
	

TT
	

Control terminal name, two letter abbreviation

tty
	

TTY
	

Full name of control terminal

uprocp
	

UPROCP
	

Process pointer

ucomm
	

UCOMM
	

Name to be used for accounting

uid
	

UID
	

Effective user ID

upr
	

UPR
	

Scheduling priority from system call (same as usrpri)

user
	

USER
	

User name (from user ID)

vsz
	

VSZ
	

Virtual size in Kbytes (same as vsize)

wchan
	

WCHAN
	

Wait channel as a symbolic name

xstat
	

XSTAT
	

Exit or stop status (stopped or zombie processes only)

Note that some values that are meant to print user names may still print numbers (UIDs) instead, if the name is too long to fit in the given space. To see the values, use ps -L:

$ ps -L        List column options for ps output
%cpu %mem acflag acflg args blocked caught comm command cpu cputime emul etime f
flags ignored inblk inblock jid jobc ktrace label lim lockname login logname
lstart lwp majflt minflt msgrcv msgsnd mwchan ni nice nivcsw nlwp nsignals nsigs
nswap nvcsw nwchan oublk oublock paddr pagein pcpu pending pgid pid pmem ppid
pri re rgid rgroup rss rtprio ruid ruser sid sig sigcatch sigignore sigmask sl
start stat state svgid svuid tdev time tpgid tsid tsiz tt tty ucomm uid upr
uprocp user usrpri vsize vsz wchan xstat

Using a comma-separated list of column options, you can produce your custom output. Here are some examples of custom views of running processes:

$ ps -xo ppid,user,%mem,tsiz,vsz,comm    Display process ID, user, memory, etc.
 PPID USER  %MEM TSIZ   VSZ COMMAND
 1129 chris  1.3  168  6252 sshd
$ ps -xo ppid,User,start,time,%cpu,args  Display PID, user, start, time, etc.
 PPID USER  STARTED      TIME %CPU COMMAND
 1129 chris  4:52PM   0:00.82  0.0 sshd: chris@ttyp0 (sshd)

$ ps -xo ppid,user,nice,cputime,args     Display PID, user, nice, CPU time, etc.
 PPID USER  NI      TIME COMMAND
 1129 chris  0   0:00.84 sshd: chris@ttyp0 (sshd)
$ ps -xo ppid,user,stat,tty,sid,etime,args   Display PID, user, tty, sid, etc.
 PPID USER  STAT TTY        SID      ELAPSED COMMAND
 1129 chris S    ??        1129     06:39:23 sshd: chrisSttypO (sshd)

Here are a few other extraneous examples of the ps command:

$ ps -aux -r | less                               Sort by CPU usage
USER    PID %CPU %MEM  VSZ  RSS  TT  STAT STARTED      TIME COMMAND
root     10 87.4  0.0    0    8  ??  RL    3:30PM 503:12.85 [idle]
root   2551  7.8  0.4 1384  916  v3  R    11:55PM   0:02.50 find .
root      4  1.0  0.0    0    8  ??  DL    3:30PM   0:08.73 [g_down]
$ ps -m | less                                    Sort by memory usage
USER    PID %CPU %MEM  VSZ  RSS  TT  STAT STARTED      TIME COMMAND
root   1307  0.0  1.2 4928 3004  v3  I     5:31PM   0:00.58 -csh (csh)
root    745  0.0  1.1 3504 2804  ??  Ss    3:30PM   0:01.04 sendmail:
$ ps -t ttyp0                                     Show ttyp0 processes
  PID  TT  STAT        TIME COMMAND
 1133  p0  Ss    0:00.38 -sh (sh)
 2595  p0  R+    0:00.00 ps -t ttyp0
$ ps -p 1129 -o pid,ppid,time,args                Display info for PID 1129
  PID  PPID      TIME COMMAND
 1129   739   0:08.08 sshd: chris priv] (sshd)
$ ps -U chris,francois -o pid,ruser,tty,stat,args See info for two users
PID RUSER     TTY      STAT COMMAND
 1132 chris    ??       S    sshd: chris@ttyp0 (sshd)
 2480 francois ??       S    sshd: francois@ttyp1 (sshd)

Watching Active Processes with top

If you want to see the processes running on your system on an on-going basis, you can use the top command. The top command runs a screen-oriented view of your running processes that is updated continuously. If you start the top command with no options, it displays your system's uptime, tasks, CPU usage, and memory usage, followed by a list of your running processes, sorted by CPU usage. Here's an example:

$ top
last pid: 2697; load averages: 0.04, 0.03, 0.00            up 0+08:44:46
00:14:17
58 processes: 1 running, 57 sleeping
CPU states:  0.0% user,  0.0% nice,  0.8% system,  0.0% interrupt,  99.2% idle
Mem: 58M Active, 97M Inact, 73M Wired, 12M Cache, 34M Buf, 1508K Free
Swap: 484M Total, 484M Free

  PID USERNAME    THR PRI NICE   SIZE    RES STATE  TIME  WCPU COMMAND
 2696 chris         1  96    0 25352K 15520K select 0:03 2.05% gtali
 2618 chris         1  96    0 80392K 14300K select 0:03 0.05% Xorg
 2652 chris         3  20    0 34244K 21356K kserel 0:07 0.00% nautilus
 2650 chris         1  96    0 26564K 16688K select 0:04 0.00% gnome-panel

Here are examples of other options you can use to start top to continuously display running processes:

$ top -s 5          Change update delay to 5 seconds (from default 3)
$ top -U francois   Only see processes of effective user name francois
$ top -S            Display system processes, as well as other processes
$ top -d 10         Refresh the screen 10 times before quitting
$ top -b            Run in non-interative non-screen-oriented batch mode

This last example (top -b) formats the output of top in a way that is suitable for output to a file, as opposed to redrawing the same screen for interactive viewing. This can be used to create a log of processes, for example, when hunting down that runaway process that eats up all your resources in the middle of the night. Here's how to run top and log the output for 10 hours:

$ top -b -d 12000 > myprocesslog &

When top is running, you can update and sort the process list in different ways. To immediately update the process list, press Space. Press C to sort by CPU and weighted CPU time. Press I to have idle processes displayed or not displayed. Or, press m to toggle between CPU and IO modes. While in IO mode, press o to select the order in which data is sorted.

There are several ways to change the behavior of top as it's running. Press s and type a number representing seconds to change the delay between refreshes. Press u and enter a user name to display only processes for the selected user. To view only a select number of processes, type n and type the number you want to see. Press Ctrl-L at any point to redraw the screen.

You can act on any of the running processes in different ways. To signal (kill) a running process, type k followed by the PID of the process you want to send the signal to. This sends the default 15 signal (TERM), which allows the process to close in an orderly way. To give a process higher or lower run priority, type r and then add a negative number (to increase priority) or a positive number (to reduce priority), followed by the process ID of the process you want to change.

If you want to find more information about how to use top, type ? during a top session. The man page also has a lot of information about how to use top:

$ man top     View the top man page

When you are done using top, type q to exit.
Finding and Controlling Processes

Changing a running process first means finding the process you want to change, then modifying the processing priority or sending the process a signal to change its behavior. If you are looking for a particular process, you might find it tough to locate it in a large list of processes output by ps or top. The pgrep command offers ways of searching through your active processes for the ones you are looking for. The renice command lets you change the processing priority of running processes. The kill, pkill, and killall commands let you send signals to running processes (including signals to end those processes).
Using pgrep to Find Processes

In its most basic form, you can use pgrep to search for a command name (or part of one) and produce the process ID of any process that includes that name. For example:

$ pgrep init       Show PID for any process including 'init' string
2617
1

Because we know there is only one init command running, we next use the −1 option to see each process's command name (to learn why two processes showed up):

$ pgrep −1 init      Show PID and name for any process including 'init' string
2617 xinit
1 init

You can also search for processes that are associated with a particular user:

$ pgrep -lu chris    List all processes owned by user chris
2803 vim
2552 bash
2551 sshd

Probably the most useful way to use pgrep is to have it find the process IDs of the running processes and pipe those PIDs to another command to produce the output. Here are some examples (look for other commands if metacity or firefox isn't running):

$ ps -p 'pgrep metacity'       Search for metacity and run ps (short)
  PID TT    STAT      TIME COMMAND
 2617 ??    Is    00:07.02 /usr/local/bin/metacity --sm-client-id=default0
$ ps -fp 'pgrep xinit'         Search for xinit and run ps (full)
  PID  TT  STAT      TIME COMMAND
 2617  v2  1+     0:00.01 /usr/X11R6/bin/xinit /home/chris/.xinitrc
# renice −5 'pgrep firefox'    Search for firefox, improve its priority
20522: old priority 0, new priority −5
20557: old priority 0, new priority −5

Any command that can take a process ID as input can be combined with pgrep in these ways. As the previous example of pgrep illustrates, you can use commands such as renice to change how a process behaves while it is running.
Using fuser to Find Processes

Another way to locate a particular process is by what the process is accessing. The fuser command (as root, type pkg_add -r fuser) can be used to find which processes have a file or a socket open at the moment. After the processes are found, fuser can be used to send signals to those processes. The fuser command is most useful for finding out if files are being held open by processes on mounted file systems (such as local hard disks or Samba shares). Finding those processes allows you to close them properly (or just kill them if you must) so the file system can be unmounted cleanly.

Here are some examples of the fuser command for listing processes that have files open on a selected file system:

# fuser -cu /home       Output of processes with /home open (with user name)
/home:   575x(root)   649x(root)   656x(root)   739x(root)   745x(root)
749x(smmsp)   755x(root)   802cx(root)   805x(root)   806x(root)   807x(root)
808x(root)   809x(root)   810c(chris)  1122x(root)  1129x(root)  1132x(chris)
1133c(chris)  1537cx(root)  2629x(chris)  2632x(chris)  2639x(chris)
2660x(chris)  3300x(root)  3316x(root)  3320x(root)

The example just shown displays the process ID for running processes associated with /home. Each may have a file open, a shell open, or be a child process of a shell with the current directory in /home or its subdirectories. The -c causes /home to be treated as the mount point (so anything below that point is matched) and -u causes the owner of each process to be listed.

Letters between the process IDs and user names indicate how the files being held open are being used. In these examples, an x indicates that the file is the executable text of the process, and a c says that the file is the current working directory of the process. Other possible letters include r (file is in the process's root directory), j (file is the jail root of the process), t (file is the kernel tracing file of the process), y (the process uses the file as its controlling tty), m (file is mmapped), w (the file is open for writing), a (file is open as append only), s (file has a shared lock), and e (file has an exclusive lock).

Here are other examples using fuser to show processes with files open:

# fuser -c -m /boot  Show PIDs/symbols for processes opening /boot
# fuser -u /boot     Show PIDs/symbols/user of /boot, not subdirectories

After you know which processes have files open, you can close those processes manually or kill them. Close processes manually if at all possible, since simply killing processes can leave files in an unclean state! Here are examples of using fuser to kill or send other signals to all processes with files open to a file system:

# fuser -k /tmp/my.txt  Kill processes with /tmp/my.txt open (SIGKILL)

Even after a process is running, you can change its behavior in different ways. With the renice command, shown earlier, you can adjust a running process's priority in your system's scheduler. With the nice command, you can determine the default priority and also set a higher or lower priority at the time you launch a process.

Another way you can change how a running process behaves is to send a signal to that process. The kill and killall commands can be used to send signals to running processes. Likewise, the pkill command can send a signal to a process.

Adjusting Processor Priority with nice

Every running process has a nice value that can be used to tell the BSD process scheduler what priority should be given to that process. Positive values of niceness actually give your process a lower priority. The concept came about during the days of large, multi-user UNIX systems where you could be "nice" by running a non-urgent process at lower priority so other users had a shot at the CPU.

Niceness doesn't enforce scheduling priority, but is merely a suggestion to the scheduler.

The default nice value is 0. You can use the nice command to run a process at a higher or lower priority than the default. The priority number can range from −35 (most favorable scheduling priority) to 19 (least favorable scheduling priority). Although the root user can raise or lower any user's nice value, a regular user can only lower the priorities of a process (setting a higher nice value).
Warning

Proceed with caution when assigning negative nice values to processes. This can possibly crash your machine if critical system processes lose their high priority.

Here are a few examples of starting a command with nice to change a command's nice value:

$ nice -n 12 nroff -man a.roff | less  Format man pages at low priority
# nice -n −10 designer                 Launch QT Designer at higher priority

When a process is already running, you can change the process's nice value using the renice command. Here are some examples of the renice command:

$ renice +2 -u francois              Renice francois' processes +2
$ renice +5 4737                     Renice PID 4737 by +5
# renice −3 'pgrep -u chris spamd'   Renice chris' spamd processes −3
9688: old priority −1, new priority −3
20279: old priority −1, new priority −3
20282: old priority −1, new priority −3

The backticks are use used in the previous command line to indicate that the output of the pgrep command (presumably PIDs of spamd daemons run by chris) be fed to the renice command.

The niceness settings for your processes are displayed by default when you run top. You can also see niceness settings using -o nice when you produce custom output from the ps command.

Running Processes in the Background and Foreground

When you run a process from a shell, it is run in the foreground by default. That means that you can't type another command until the first one is done. By adding an ampersand (&) to the end of a command line, you can run that command line in the background. Using the fg, bg, and jobs commands, along with various control codes, you can move commands between background and foreground.

In the following sequence of commands, we start the GIMP image program from a Terminal window. After that is a series of control keys and commands to stop and start the process and move it between foreground and background:

$ gimp                 Run gimp in the foreground
<Ctrl+Z>               Stop process and place in background
[1]+  Stopped   gimp
$ bg 1                 Start process running again in background (bash)
$ bg %1                Start process running again in background (sh)
$ fg 1                 Continue running process in foreground (bash)
$ fg %1                Continue running process in foreground (sh)
gimp
<Ctrl+C>               Kill process

Note that processes placed in the background are given a job ID number (in this case, 1). By placing a percentage sign in front of the number (for example, %l), you can identify a particular background process to the bg and fg commands or with the bash shell; simply type the number with the command (as in fg 1). With one or more background jobs running at the current shell, you can use the jobs command to manage your background jobs:

$ jobs               Display background jobs for current shell
[1]    Running           gimp &
[2]    Running           xmms &
[3]-   Running           gedit &
[4]+   Stopped           gtali
$ jobs −1            Display PID with each job's information
[1]  31676 Running       gimp &
[2]  31677 Running       xmms &
[3]- 31683 Running       gedit &
[4]+ 31688 Stopped       gtali
$ jobs −1 %2               Display information only for job %2
[2]  31677 Running       xmms &

The processes running in the jobs examples might have been done while you were logged in (using ssh) to a remote system, but wanted to run remote GUI applications on your local desktop. By running those processes in the background, you can have multiple applications running at once, while still having those applications associated with your current shell.
Note

With fg or bg, if you don't indicate which process to act on, the current job is used. The current job has a plus sign (+) next to it.

The fg and bg commands manipulate running processes by moving those processes to the foreground or background. Another way to manipulate running commands is to send signals directly to those processes. A common way to send signals to running processes is with the kill and killall commands.

Killing and Signaling Processes

You can stop or change running processes by sending signals to those processes. Commands such as kill and killall can send signals you select to running processes, which as their names imply, is often a signal to kill the process.

Signals are represented by numbers (9, 15, and so on) and strings (SIGKILL, SIGTERM, and so on). [Table 9-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html#standard_signals_to_send_to_processes) shows standard signals you can send to processes in BSD systems.

Table 9-2. Standard Signals to Send to Processes

Signal Number
	

Signal Name
	

Description

1
	

SIGHUP
	

Hang up from terminal or controlling process died

2
	

SIGINT
	

Interrupt program

3
	

SIGQUIT
	

Quit program

4
	

SIGILL
	

Illegal instruction

5
	

SIGTRAP
	

Trace trap

6
	

SIGABRT
	

Abort sent from abort function

7
	

SIGEMT
	

Emulate instruction executed

8
	

SIGFPE
	

Floating point exception

9
	

SIGKILL
	

Kill signal

10
	

SIGBUS
	

Bus error

11
	

SIGSEGV
	

Segmentation violation

12
	

SIGSYS
	

Non-existent system call invoked

13
	

SIGPIPE
	

Pipe broken (nothing to read write to pipe)

14
	

SIGALRM
	

Timer signal from alarm system call

15
	

SIGTERM
	

Termination signal

16
	

SIGURG
	

Discard signal

17
	

SIGSTOP
	

Stop the process

18
	

SIGTSTP
	

Stop typed at terminal

19
	

SIGCONT
	

Continue if process is stopped

20
	

SIGCHLD
	

Child status changed

21
	

SIGTTIN
	

Terminal tries to read background process

22
	

SIGTTOU
	

Terminal tries to write to background process

The kill command can send signals to processes by process ID or job number while the killall command can signal processes by command name. Here are some examples:

$ kill 28665               Send SIGTERM to process with PID 28665
$ kill −9 4895             Send SIGKILL to process with PID 4895
$ kill -SIGCONT 5254       Continue a stopped process (pid 5254)
$ kill %3                  Kill the process represented by job %3
$ killall spamd            Kill all spamd daemons currently running
$ killall -SIGHUP sendmail Have sendmail processes reread config files

The SIGKILL (9) signal, used generously by trigger-happy novice administrators, should be reserved as a last resort. It does not allow the targeted process to exit cleanly but forces it to end abruptly. This can potentially result in loss or corruption of data handled by that process. The SIGHUP signal was originally used on UNIX systems to indicate that a terminal was being disconnected from a mainframe (such as from a hang-up of a dial-in modem). However, daemon processes, such as sendmail and httpd, were implemented to catch SIGHUP signals as an indication that those processes should reread configuration files.

Running Processes Away from Current Shell

If you want a process to continue to run, even if you disconnect from the current shell session, there are several ways to go about doing that. You can use the nohup command to run a process in a way that it is impervious to a hang-up signal:

$ nohup mylongscript.sh &     Run mylongscript.sh with no ability to interrupt
# nohup nice −9 gcc hello.c & Run gcc uninterrupted and higher priority

Using nohup is different than running the command with an ampersand alone because with nohup the command will keep running, even if you exit the shell that launched the command.

The nohup command was commonly used in the days of slow processors and dial-up connections (so you didn't have to stay logged into an expensive connection while a long compile completed). Also, today using tools such as screen (described in [Chapter 13](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html)) you can keep a shell session active, even after you disconnect your network connection to that shell.

Scheduling Processes to Run

Commands associated with the cron facility can be used to set a command to run at a specific time (including now) so that it is not connected to the current shell. The at command runs a command at the time you set. Enter the at command, type the commands you want to run at the later time, and press Ctrl-D to queue the job:

# at now +1 minute         Start command running in one minute
at> ls -R /usr/ports > /tmp/portlist.txt
at> <Ctrl+D><EOT>
job 5 at Thu Mar 20 20:37:00 2008
# at teatime               Start command at 4pm today

# at now +5 days        Start a command in five days
# at 06/25/08           Start a command at current time on June 25, 2008\

Another way to run a command that's not connected with the current shell is with the batch command. With batch, you can set a command to start as soon as the processor is ready (load average below .8):

# batch             Start command running immediately
at> find /mnt/isos | grep jpg$ > /tmp/mypics
at> <Ctrl+D> <EOT>

Note that after the at or batch commands you see a secondary at> prompt. Type the command you want to run at that prompt and press Enter. After that, you can continue to enter commands. When you are done, press Ctrl+D on a line by itself to queue the commands you entered to run.

When the commands are entered, you can check the queue of at and batch jobs that are set to run by typing the atq command:

$ atq
Date                          Owner Queue  Job#
Tue Dec 29 16:00:00 CST 2008  root  c      4
Sat Aug  2 19:24:00 CST 2008  root  c      5

Regular users can't view queued jobs. The root user can see everyone's queued at jobs. If you want to delete an at job from the queue, use the atrm command:

# atrm 5     Delete at job number 5

The at and batch commands are for queuing up a command to run as a one-shot deal. You can use the cron facility to set up commands to run repeatedly. These commands are scripted into cron jobs, which are scheduled in crontab files. There is one system crontab file (/etc/crontab). Also, each user can create a personal crontab file that can launch commands at times that the user chooses. To create a personal crontab file, type the following:

$ crontab -e   Create a personal crontab file

The crontab -e command opens your crontab file (or creates a new one) using the vi text editor. Here are examples of several entries you could add to a crontab file:

15 8 * * Mon,Tue,Wed,Thu,Fri mail chris < /var/project/stats.txt
* * 1 1,4,7,10 * find /doc | grep .doc$ > /var/sales/documents.txt

The first crontab example shown sends a mail message to the user named chris by directing the contents of /var/project/stats.txt into that message. That mail command is run Monday through Friday at 8:15 am. In the second example, on the first day of January, April, July, and October the find command runs to look for every .doc file in /doc and sends the resulting list of files to /var/sales/documents.txt.

The last part of each crontab entry is the command that is run. The first five fields represent the time and date the command is run. The fields from left to right are: minute (0 to 59), hour (0 to 23), day of the month (0 to 31), month (0 to 12 or Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, or Dec), and day of the week (0 to 7 or Sun, Mon, Tue, Wed, Thu, Fri, or Sat). An asterisk (*) in a field means to match any value for that field.

Here are some other options with the crontab command:

# crontab -eu chris                Edit another user's crontab (root only)
$ crontab −1                 List contents of your crontab file
15 8 * * Mon,Tue,Wed,Thu,Fri mail chris < /var/project/stats.txt
* * 1 1,4,7,10 * find / | grep .doc$ > /var/sales/documents.txt
$ crontab -r                 Delete your crontab file

An alternative to the cron facility is the anacron facility (pkg_add -r anacron). With anacron, as with cron, you can configure commands to run periodically. However, anacron is most appropriate for machines that are not on all the time. If a command is not run because the computer was off during the scheduled time, the next time the computer is on, the anacron facility makes sure that the commands that were missed during the down time are run after the system resumes.
Summary

Watching and working with the processes that run on your BSD system are important activities to make sure that your system is operating efficiently. Using commands such as ps and top, you can view the processes running on your system. You can also use pgrep to search for and list particular processes.

With commands such as nice and renice, you can adjust the recommended priorities at which selected processes run. When a process is running, you can change how it is running or kill the process by sending it a signal from the kill or killall commands.

After launching a command from the current shell, you can set that command's process to run in the background (bg) or foreground (fg). You can also stop and restart the process using different control codes.

To schedule a command to run at a later time, you can use the at or batch commands. To set up a command to run repeatedly at set intervals, you can use the cron or anacron facilities.