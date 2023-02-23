<div class="titlepage"><div><div><h1 class="title">Chapter 3. Using the Shell</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id2"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Accessing the shell</strong></span></p><p><span class="strong"><strong>Using the shell</strong></span></p><p><span class="strong"><strong>Acquiring super-user powers</strong></span></p><p><span class="strong"><strong>Using environmental variables</strong></span></p><p><span class="strong"><strong>Creating simple shell scripts</strong></span></p></div><p>The
 use of a shell command interpreter (usually just called a shell) dates 
back to the early days of the first UNIX systems. Besides their obvious 
use of running commands, shells have many built-in features such as 
environment variables, aliases, and a variety of functions for 
programming.<a id="IDX-CHP-3-0211" class="indexterm"></a></p><p>There are several different shells to choose from on BSD systems. By default, the root user is assigned to use the C shell (<code class="literal">csh</code>) and a regular user is assigned the Bourne shell (<code class="literal">sh</code>). With Linux systems, most users use what is called the Bourne Again Shell (<code class="literal">bash</code>). There are other shells available as well (such as <code class="literal">zsh, ksh</code>, or <code class="literal">tcsh</code>).</p><p>This chapter offers information that will help you use BSD shells, in general, and the <code class="literal">bash</code> shell, in particular.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="terminal_windows_and_shell_access"></a>Terminal Windows and Shell Access</h1></div></div></div><p>The
 most common way to access a shell from a BSD graphical interface is 
using a Terminal window. From a graphical interface, you can often 
access virtual terminals to get to a shell. With no graphical interface,
 and a text-based login, you are typically dropped directly to a shell 
after login.<a id="IDX-CHP-3-0212" class="indexterm"></a><a id="IDX-CHP-3-0213" class="indexterm"></a><a id="IDX-CHP-3-0214" class="indexterm"></a><a id="IDX-CHP-3-0215" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_terminal_windows"></a>Using Terminal Windows</h2></div></div></div><p>To open a Terminal window from GNOME, select Accessories </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Using Terminal Windows" width="14" height="12"></div><div class="figure"><a id="type_shell_commands_into_a_gnome-termina"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/0301.png" alt="Type shell commands into a gnome-terminal window." height="266"></div></div><p class="title"><strong>Figure 3-1. Type shell commands into a gnome-terminal window.</strong></p></div><p>Commands shown in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#type_shell_commands_into_a_gnome-termina" title="Figure 3-1. Type shell commands into a gnome-terminal window.">Figure 3-1</a> illustrate that the <span class="emphasis"><em>current shell</em></span> is the <code class="literal">bash</code> shell (<code class="literal">/usr/local/bin/bash</code>); the <span class="emphasis"><em>current user</em></span> is the desktop user who launched the window (chris), and the <span class="emphasis"><em>current directory</em></span> is that user's home directory (<code class="literal">/home/chris</code>). The user name (chris) and hostname (localhost) appear in the title bar.</p><p>The
 gnome-terminal window not only lets you access a shell, it also has 
controls for managing your shells. For example, click File </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Type shell commands into a gnome-terminal window." width="14" height="12"></div><p>You can also use control key sequences to work with a Terminal window. Open a <span class="strong"><strong>shell on a new tab</strong></span> by typing Shift+Ctrl+t, <span class="strong"><strong>open a new Terminal window</strong></span> with Shift+Ctrl+n, <span class="strong"><strong>close a tab</strong></span> with Shift+Ctrl+w, and <span class="strong"><strong>close a Terminal window</strong></span> with Shift+Ctrl+q. Highlight text and copy it with Shift+Ctrl+c, then <span class="strong"><strong>paste it in the same or different window</strong></span> with Shift+Ctrl+v or by clicking the center button on your mouse.<a id="IDX-CHP-3-0220" class="indexterm"></a></p><p>Other key sequences for controlling Terminal windows include pressing F11 to show the window in <span class="emphasis"><em>full screen mode</em></span>. Type Ctrl+Shift++ to <span class="strong"><strong>zoom in</strong></span> (make text larger) or Ctrl+-(that's Ctrl and a minus sign) to <span class="strong"><strong>zoom out</strong></span> (make text smaller). <span class="strong"><strong>Switch among tabs</strong></span>
 using Ctrl+PageUp and Ctrl+PageDown (previous and next tab), or use 
Alt+1, Alt+2, Alt+3 and so on to go to tab one, two, or three (and so 
on). Type Ctrl+D <span class="strong"><strong>to exit the shell</strong></span>, which closes the current tab or entire Terminal window (if it's the last tab).<a id="IDX-CHP-3-0221" class="indexterm"></a></p><p>The gnome-terminal window also supports profiles (select Edit </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Type shell commands into a gnome-terminal window." width="14" height="12"></div><p>If you launch gnome-terminal manually, you can add options. Here are some examples:</p><pre class="programlisting"># <strong class="userinput"><code>gnome-terminal -x alsamixer</code></strong>       <em class="replaceable"><code>Start terminal with alsamixer displayed</code></em>
# <strong class="userinput"><code>gnome-terminal --tab --tab --tab</code></strong>  <em class="replaceable"><code>Start a terminal with three open tabs</code></em>
# <strong class="userinput"><code>gnome-terminal --geometry 80×20</code></strong> <em class="replaceable"><code>Start terminal 80 characters by 20 lines</code></em>
# <strong class="userinput"><code>gnome-terminal --zoom=2</code></strong> <em class="replaceable"><code>Start terminal with larger font</code></em></pre><p>Besides gnome-terminal, <span class="strong"><strong>you can use many other Terminal windows</strong></span>. Here are some examples: <code class="literal">xterm</code> (basic terminal emulator that comes with X), <code class="literal">aterm</code> (terminal emulator modeled after Afterstep XVT VT102 emulator), and <code class="literal">konsole</code> (terminal emulator delivered with the KDE desktop). The Enlightenment desktop project offers the <code class="literal">eterm</code>
 terminal (which includes features such as message logs on the screen 
background). Each of the Terminal window commands just named can be 
obtained by installing the software package of the same name, except for
 konsole, which is in the kdebase package.<a id="IDX-CHP-3-0224" class="indexterm"></a><a id="IDX-CHP-3-0225" class="indexterm"></a><a id="IDX-CHP-3-0226" class="indexterm"></a><a id="IDX-CHP-3-0227" class="indexterm"></a></p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_virtual_terminals"></a>Using Virtual Terminals</h2></div></div></div><p>When
 FreeBSD boots in multi-user mode, eight virtual consoles (represented 
by a console message window and virtual terminals ttyv0 through ttyv7) 
are created with text-based logins. If an X Window System desktop is 
running, X is probably running in virtual console 8. Virtual console 1 
is where console messages are displayed. If X isn't running, chances are
 you're looking at virtual console 2.<a id="IDX-CHP-3-0228" class="indexterm"></a><a id="IDX-CHP-3-0229" class="indexterm"></a><a id="IDX-CHP-3-0230" class="indexterm"></a><a id="IDX-CHP-3-0231" class="indexterm"></a><a id="IDX-CHP-3-0232" class="indexterm"></a><a id="IDX-CHP-3-0233" class="indexterm"></a><a id="IDX-CHP-3-0234" class="indexterm"></a><a id="IDX-CHP-3-0235" class="indexterm"></a><a id="IDX-CHP-3-0236" class="indexterm"></a></p><p>From X, you can <span class="strong"><strong>switch to another virtual console</strong></span>
 with Ctrl+Alt+F1, Ctrl+Alt+F2, and so on up to F8. From a text virtual 
console, you can switch using Alt+F1, Alt+F2 and so on. Press Alt+F9 to 
return to the X GUI. Each console allows you to log in using different 
user accounts. Switching to look at another console doesn't affect 
running processes in any of them. When you switch to virtual terminal 
one through six, you see a login prompt similar to the following:</p><pre class="programlisting">FreeBSD/i386 (localhost) (ttyvl)
login:</pre><p>Separate <code class="literal">getty</code> processes manage each virtual terminal. If you are in a Terminal window, type this command to see what <code class="literal">getty</code> processes look like before you log in to any virtual terminals:</p><pre class="programlisting"># <strong class="userinput"><code>ps awx | grep -v grep | grep getty</code></strong>
 780 vl     Is+    000.01  /usr/libexec/getty Pc ttyv1
 781 v2     Is+    000.01  /usr/libexec/getty Pc ttyv2
 782 v3     Is+    000.01  /usr/libexec/getty Pc ttyv3
 783 v4     Is+    000.01  /usr/libexec/getty Pc ttyv4
 784 v5     Is+    000.01  /usr/libexec/getty Pc ttyv5
 785 v6     Is+    000.01  /usr/libexec/getty Pc ttyv6
 786 v7     Is+    000.01  /usr/libexec/getty Pc ttyv7</pre><p>After you log in on the first console, <code class="literal">getty</code> handles your login, and then fires up an <span class="emphasis"><em>sh</em></span> shell:<a id="IDX-CHP-3-0237" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>ps awx | grep -v grep | grep v0</code></strong>
 780  v0     Is    0:00.04 login [pam] (login)
 2300 v0     S     0:00.02 -sh (sh)</pre><p>Virtual consoles are configured in the <code class="literal">/etc/ttys</code>
 file. You can have fewer or more virtual terminals by adding or 
deleting getty lines from that file. (Look for the Virtual terminals 
section.) Type the following to see which <code class="literal">ttys</code> are configured:</p><pre class="programlisting"># <strong class="userinput"><code>grep ttyv /etc/ttys</code></strong>
ttyv0   "/usr/libexec/getty Pc"          cons25 on secure
...</pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_the_shell-id1"></a>Using the Shell</h1></div></div></div><p>After
 you open a shell (whether from a text-based login or Terminal window), 
the shell environment is set up based on the user who started the shell.
 Each user's default shell is assigned based on the user's entry in the <code class="literal">/etc/passwd</code> file. By default, the root user's password is set to csh (<code class="literal">/bin/csh</code>) and regular users are set to sh (<code class="literal">/bin/sh</code>). To use the <code class="literal">bash</code> shell, you can set the user's shell to <code class="literal">/usr/local/bin/bash</code>. Examples in this section use the <code class="literal">bash</code> shell.<a id="IDX-CHP-3-0238" class="indexterm"></a><a id="IDX-CHP-3-0239" class="indexterm"></a><a id="IDX-CHP-3-0240" class="indexterm"></a><a id="IDX-CHP-3-0241" class="indexterm"></a><a id="IDX-CHP-3-0242" class="indexterm"></a></p><p><code class="literal">Bash</code> shell settings for all users' shells are located in <code class="literal">/etc/profile</code>.
 User-specific shell settings are determined by commands executed from 
several dot files in the user's home directory (if they exist): <code class="literal">.bash_profile, .bash_login</code>, and <code class="literal">.profile</code>. When a shell is closed, any commands in the user's <code class="literal">~/.bash_logout</code>
 file are executed. Changing settings in these files permanently changes
 the user's shell settings but does not affect shells that are already 
running. (Other shells use different configuration files.)</p><p>There 
are a variety of ways in which you can list and change your shell 
environment. One of the biggest ways is to change which user you are; in
 particular, to become the super user (see the section "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#acquiring_super-user_power" title="Acquiring Super-User Power">Acquiring Super User Power</a>" later in this chapter).</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_bash_history"></a>Using Bash History</h2></div></div></div><p>The Bourne Again Shell (<code class="literal">bash</code>) is used by many UNIX-like systems. Built into <code class="literal">bash</code>, as with other shells, is a history feature that lets you review, change, and reuse commands that you have run in the past.<a id="IDX-CHP-3-0243" class="indexterm"></a><a id="IDX-CHP-3-0244" class="indexterm"></a><a id="IDX-CHP-3-0245" class="indexterm"></a><a id="IDX-CHP-3-0246" class="indexterm"></a><a id="IDX-CHP-3-0247" class="indexterm"></a><a id="IDX-CHP-3-0248" class="indexterm"></a><a id="IDX-CHP-3-0249" class="indexterm"></a><a id="IDX-CHP-3-0250" class="indexterm"></a><a id="IDX-CHP-3-0251" class="indexterm"></a></p><p>When <code class="literal">bash</code> starts, it reads the <code class="literal">~/.bash_history</code> file and loads it into memory. This file is set by the value of <code class="literal">$HISTFILE</code>. During a <code class="literal">bash</code> session, commands are added to history in memory. When <code class="literal">bash</code> exits, history in memory is written back to the <code class="literal">.bash_history</code> file. The <span class="strong"><strong>number of commands held in history during a bash session</strong></span> is set by <code class="literal">$HISTSIZE</code>, while the <span class="strong"><strong>number commands actually stored in the history file</strong></span> is set by <code class="literal">$HISTFILESIZE</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>echo $HISTFILE $HISTSIZE $HISTFILESIZE</code></strong>
/home/fcaen/.bash_history 500 500</pre><p>To <span class="strong"><strong>list the entire history</strong></span>, type <span class="strong"><strong>history</strong></span>. To <span class="strong"><strong>list a previous number of history commands</strong></span>, follow <code class="literal">history</code> with a number. This lists the previous five commands in your history:</p><pre class="programlisting">$ <strong class="userinput"><code>history 5</code></strong>
975  mkdir extras
976  mv *doc extras/
977  ls -CF
978  vi house.txt
979  history</pre><p>To <span class="strong"><strong>move among the commands</strong></span> in your history, use the up arrow and down arrow. When a command is displayed, you can use the keyboard to <span class="strong"><strong>edit the current command</strong></span>
 like any other command: left arrow, right arrow, Delete, Backspace, and
 so on. Here are some other ways to recall and run commands from your 
bash history:</p><pre class="programlisting">$ <strong class="userinput"><code>!!</code></strong>                   <em class="replaceable"><code>Run the previous command</code></em>
$ <strong class="userinput"><code>!997</code></strong>                 <em class="replaceable"><code>Run command number 997 from history</code></em>
ls -CF
$ <strong class="userinput"><code>!997 *doc</code></strong>            <em class="replaceable"><code>Append *doc to command 997 from history</code></em>
ls -CF *doc
$ <strong class="userinput"><code>!?CF?</code></strong>                <em class="replaceable"><code>Run previous command line containing the CF string</code></em>
ls -CF *doc
$ <strong class="userinput"><code>!ls</code></strong>                  <em class="replaceable"><code>Run the previous ls command</code></em>
ls -CF *doc
$ <strong class="userinput"><code>!ls:s/CF/l</code></strong>           <em class="replaceable"><code>Run previous ls command, replacing CF with l</code></em>
ls −1 *doc</pre><p>Another way to <span class="strong"><strong>edit the command history</strong></span> is using the <code class="literal">fc</code> command. With <code class="literal">fc</code>,
 you open the chosen command from history using the vi editor. The 
edited command runs when you exit the editor. Change to a different 
editor by setting the <code class="literal">FCEDIT</code> variable (for example, <code class="literal">FCEDIT=gedit</code>) or on the <code class="literal">fc</code> command line. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>fc 978</code></strong>                          <em class="replaceable"><code>Edit command number 978, then run it</code></em>
$ <strong class="userinput"><code>fc</code></strong>                              <em class="replaceable"><code>Edit the previous command, then run it</code></em>
$ <strong class="userinput"><code>fc -e /usr/local/bin/nano 989</code></strong>   <em class="replaceable"><code>Use nano to edit command 989</code></em></pre><p>(Use <code class="literal">pkg_add -r</code> to install the text editor you want, such as nano, if it is not already installed. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html" title="Chapter 5. Manipulating Text">Chapter 5</a> describes several text editors and the packages they are in.)</p><p>Use Ctrl+r to <span class="strong"><strong>search for a string in history</strong></span>. For example, typing Ctrl+r followed by the string <code class="literal">ss</code> resulted in the following:</p><pre class="programlisting"># &lt;Ctrl+r&gt;
(reverse-i-search)'<strong class="userinput"><code>ss</code></strong>': sudo /usr/bin/less /var/log/messages</pre><p>Press Ctrl+r repeatedly to <span class="strong"><strong>search backward through your history list</strong></span> for other occurrences of the ss string.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>By
 default, bash command history editing uses emacs-style commands. If you
 prefer the vi editor, you can use vi-style editing of your history by 
using the</em></span> <code class="literal">set</code> <span class="emphasis"><em>command to set your editor to vi. To do that, type the following:</em></span> <code class="literal">set -o vi</code>.</p></div></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_command_line_completion"></a>Using Command Line Completion</h2></div></div></div><p>You
 can use the Tab key to complete different types of information on the 
command line. Here are some examples where you type a partial name, 
followed by the Tab key, to <span class="strong"><strong>have bash try to complete the information you want</strong></span> on your command line:<a id="IDX-CHP-3-0252" class="indexterm"></a><a id="IDX-CHP-3-0253" class="indexterm"></a><a id="IDX-CHP-3-0254" class="indexterm"></a><a id="IDX-CHP-3-0255" class="indexterm"></a><a id="IDX-CHP-3-0256" class="indexterm"></a><a id="IDX-CHP-3-0257" class="indexterm"></a><a id="IDX-CHP-3-0258" class="indexterm"></a><a id="IDX-CHP-3-0259" class="indexterm"></a><a id="IDX-CHP-3-0260" class="indexterm"></a><a id="IDX-CHP-3-0261" class="indexterm"></a><a id="IDX-CHP-3-0262" class="indexterm"></a><a id="IDX-CHP-3-0263" class="indexterm"></a><a id="IDX-CHP-3-0264" class="indexterm"></a><a id="IDX-CHP-3-0265" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>tracer</code></strong>&lt;Tab&gt;         <em class="replaceable"><code>Command completion: Completes to traceroute command</code></em>
$ <strong class="userinput"><code>cd /home/ch</code></strong>&lt;Tab&gt;    <em class="replaceable"><code>File completion: Completes to /home/chris directory</code></em>
$ <strong class="userinput"><code>cd ~jo</code></strong>&lt;Tab&gt;         <em class="replaceable"><code>User homedir completion: Completes to /home/john</code></em>
$ <strong class="userinput"><code>echo $PA</code></strong>&lt;Tab&gt;       <em class="replaceable"><code>Env variable completion: Completes to $PATH</code></em>
$ <strong class="userinput"><code>ping @</code></strong>&lt;Tab&gt;         <em class="replaceable"><code>Host completion: Show hosts from /etc/hosts</code></em>
@davinci.example.com  @ritchie.example.com  @thompson.example.com
@localhost            @zooey</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="redirecting_stdin_and_stdout"></a>Redirecting stdin and stdout</h2></div></div></div><p>Typing
 a command in a shell makes it run interactively. The resulting process 
has two output streams: stdout for normal command output and stderr for 
error output. In the following example, when <code class="literal">/tmpp</code> isn't found, an error message goes to stderr but output from listing <code class="literal">/tmp</code> (which is found) goes to stdout:<a id="IDX-CHP-3-0266" class="indexterm"></a><a id="IDX-CHP-3-0267" class="indexterm"></a><a id="IDX-CHP-3-0268" class="indexterm"></a><a id="IDX-CHP-3-0269" class="indexterm"></a><a id="IDX-CHP-3-0270" class="indexterm"></a><a id="IDX-CHP-3-0271" class="indexterm"></a><a id="IDX-CHP-3-0272" class="indexterm"></a><a id="IDX-CHP-3-0273" class="indexterm"></a><a id="IDX-CHP-3-0274" class="indexterm"></a><a id="IDX-CHP-3-0275" class="indexterm"></a><a id="IDX-CHP-3-0276" class="indexterm"></a><a id="IDX-CHP-3-0277" class="indexterm"></a><a id="IDX-CHP-3-0278" class="indexterm"></a><a id="IDX-CHP-3-0279" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ls /tmp /tmpp</code></strong>
ls: /tmpp: No such file or directory
/tmp/:
gconfd-fcaen  keyring-b41WuB  keyring-ItEWbz  mapping-fcaen  orbit-fcaen</pre><p>By default, all output is directed to the screen. Use the greater-than sign (&gt;) to <span class="strong"><strong>direct output to a file</strong></span>.
 More specifically, you can direct the standard output stream (using 
&gt;) or standard error stream (using 2&gt;) to a file. Here are 
examples:</p><pre class="programlisting">$ <strong class="userinput"><code>ls /tmp /tmmp &gt; output.txt</code></strong>
ls: /tmpp: No such file or directory
$ <strong class="userinput"><code>ls /tmp /tmmp 2&gt; errors.txt</code></strong>
/tmp/:
gconfd-fcaen  keyring-b41WuB  keyring-ItEWbz  mapping-fcaen  orbit-fcaen</pre><pre class="programlisting">$ <strong class="userinput"><code>ls /tmp /tmmp 2&gt; errors.txt &gt; output.txt</code></strong>

$ <strong class="userinput"><code>ls /tmp /tmmp &gt; everything.txt 2&gt;&amp;1</code></strong></pre><p>In the first example, stdout is redirected to the file <code class="literal">output.txt</code>, while stderr is still directed to the screen. In the second example, stderr (stream 2) is directed to <code class="literal">errors.txt</code>
 while stdout goes to the screen. In the third example, the first two 
examples are combined. The last example directs both streams to the <code class="literal">everything.txt</code> file. <span class="strong"><strong>To append to a file</strong></span> instead of overwriting it, use two greater-than signs:</p><pre class="programlisting">$ <strong class="userinput"><code>ls /tmp &gt;&gt; output.txt</code></strong></pre><p>If you don't ever want to see an output stream, you can simply <span class="strong"><strong>direct the output stream to a special bit bucket file</strong></span> (<code class="literal">/dev/null</code>):</p><pre class="programlisting"># <strong class="userinput"><code>ls /tmp 2&gt; /dev/null</code></strong></pre><div class="tip" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Tip</h3><p><span class="emphasis"><em>Another
 time you may want to redirect stderr is when you run jobs with crontab.
 You could redirect stderr to a mail message that goes to the crontab's 
owner. That way, any error messages can be sent to the person running 
the job</em></span>.</p></div><p>Just as you can direct standard output 
from a command, you can also direct standard input to a command. For 
example, the following command e-mails the <code class="literal">/etc/hosts</code> file to the user named chris on the local system:</p><pre class="programlisting">$ <strong class="userinput"><code>mail chris &lt; /etc/hosts</code></strong></pre><p>Using pipes, you can <span class="strong"><strong>redirect output from one process to another process</strong></span> rather than just files. Here is an example where the output of the <code class="literal">ls</code> command is piped to the <code class="literal">sort</code> command to have the output sorted:</p><pre class="programlisting"># <strong class="userinput"><code>ls /tmp | sort</code></strong></pre><p>In the next example, a <span class="strong"><strong>pipe and redirection are combined</strong></span> (the stdout of the <code class="literal">ls</code> command is sorted and stderr is dumped to the bit bucket):</p><pre class="programlisting"># <strong class="userinput"><code>ls /tmp/ /tmmp 2&gt; /dev/null | sort</code></strong></pre><p>Pipes can be used for tons of things:</p><pre class="programlisting"># <strong class="userinput"><code>pkg_info | grep -i gnome | wc -l</code></strong>
# <strong class="userinput"><code>ps auwx | grep firefox</code></strong>
# <strong class="userinput"><code>ps auwx | less</code></strong>
# <strong class="userinput"><code>whereis -m pkg_add | awk '{print $2}'</code></strong></pre><p>The
 first command line in the preceding code lists all installed packages, 
grabs those packages that have gnome in them (regardless of case), and 
does a count of how many lines are left (effectively counting packages 
with gnome in the name). The second command line displays Firefox 
processes taken from the long process list (assuming the Firefox web 
browser is running). The third command line lets you page through the 
process list. The last line displays the word <span class="emphasis"><em>pkg_add:</em></span> followed by the path to the pkg_add man page, and then displays only the path to the man page (the second element on the line).</p><p>Using backticks, you can <span class="strong"><strong>execute one section of a command line first and feed the output of that command to the rest of the command line</strong></span>. Here are examples:</p><pre class="programlisting"># <strong class="userinput"><code>pkg_info -W 'which mkisofs'</code></strong>
/usr/local/bin/mkisofs was installed by package cdrtools-2.01_6
# <strong class="userinput"><code>ls -l 'which traceroute'</code></strong>
<strong class="userinput"><code>-r-sr-xr-x  1 root  wheel  19836 Jan 15 18:33 /usr/sbin/traceroute</code></strong></pre><p>The first command line in the preceding example finds the full path of the <code class="literal">mkisofs</code> command and finds the package that contains that command. The second command line finds the full path to <code class="literal">traceroute</code> and does a long list (<code class="literal">ls -l</code>) of that command.</p><p>A more advanced and powerful way to <span class="strong"><strong>take the output of one command and pass it as a parameter to</strong></span> another is with the <code class="literal">xargs</code> command. For example, after installing the cdrtools package, I ran the following command:</p><pre class="programlisting"># <strong class="userinput"><code>find /usr/local/bin | grep iso | xargs ls</code></strong>
/usr/local/bin/growisofs      /usr/local/bin/isodump
/usr/local/bin/iso-info       /usr/local/bin/isoinfo
/usr/local/bin/iso-read       /usr/local/bin/isovfy
/usr/local/bin/isodebug       /usr/local/bin/mkisofs</pre><p>To display the command <code class="literal">xargs</code> is going to run, use the <code class="literal">-t</code> option as follows:</p><pre class="programlisting"># <strong class="userinput"><code>cd /usr/local/bin</code></strong>
# <strong class="userinput"><code>echo iso* | xargs -t ls</code></strong>
ls iso-info iso-read isodebug isodump isoinfo isovfy
iso-info       isodebug       isoinfo
iso-read       isodump        isovfy</pre><p>In the above example, the entire output of <code class="literal">echo</code> is passed to <code class="literal">pkg_info</code>. Using the <code class="literal">-t</code> option to <code class="literal">xargs</code>, a verbose output of the command line appears before the command is executed. Now have <code class="literal">xargs</code> pass each output string from <code class="literal">ls</code> as input to individual <code class="literal">pkg_add</code> commands. Use the <code class="literal">-I</code> option to define <code class="literal">{}</code> as the placeholder for the string:</p><pre class="programlisting"># <strong class="userinput"><code>ls /usr/local/bin/mk* | xargs -t -I {} pkg_info -W {}</code></strong>
pkg_info -W /usr/local/bin/mkbundle
/usr/local/bin/mkbundle was installed by package mono-1.2.5.1
pkg_info -W /usr/local/bin/mkisofs
/usr/local/bin/mkisofs was installed by package cdrtools-2.01_6</pre><p>As you can see from the output, separate <code class="literal">pkg_info</code> commands are run for each option passed by <code class="literal">ls</code>.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_aliases"></a>Using aliases</h2></div></div></div><p>Use the <code class="literal">alias</code> command to <span class="strong"><strong>set and list aliases</strong></span>. Some aliases are already set in each user's <code class="literal">~/.cshrc</code> file, if a user uses the <code class="literal">csh</code> shell. Here's how to <span class="strong"><strong>list the aliases that are currently set for that shell:</strong></span><a id="IDX-CHP-3-0280" class="indexterm"></a><a id="IDX-CHP-3-0281" class="indexterm"></a><a id="IDX-CHP-3-0282" class="indexterm"></a><a id="IDX-CHP-3-0283" class="indexterm"></a><a id="IDX-CHP-3-0284" class="indexterm"></a><a id="IDX-CHP-3-0285" class="indexterm"></a><a id="IDX-CHP-3-0286" class="indexterm"></a><a id="IDX-CHP-3-0287" class="indexterm"></a><a id="IDX-CHP-3-0288" class="indexterm"></a><a id="IDX-CHP-3-0289" class="indexterm"></a><a id="IDX-CHP-3-0290" class="indexterm"></a><a id="IDX-CHP-3-0291" class="indexterm"></a><a id="IDX-CHP-3-0292" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>alias</code></strong>
h        (history 25)
j        (jobs -l)
la       (ls -a)
lf       (ls -FA)
ll       (ls -lA)</pre><p>Aliases can also be set simply as a way of adding options to the default behavior of a command (such as <code class="literal">alias mv mv -i</code>, so that the user is always prompted before moving a file). To <span class="strong"><strong>define other aliases for the csh shell</strong></span>, use the alias command, followed by the alias name and command to run. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>alias fi "find . | grep $*"</code></strong></pre><p>Using the alias just shown, typing <code class="literal">fi string</code>
 causes the current directory and its subdirectories to be searched for 
any file names containing the string you entered. You can <span class="strong"><strong>define your own aliases for the current bash session</strong></span> as follows:</p><pre class="programlisting"># <strong class="userinput"><code>alias la='ls -la'</code></strong></pre><p>Add that line to your <code class="literal">~/.bashrc</code> file for the definition to occur for each new <code class="literal">bash</code> session. <span class="strong"><strong>Remove an alias from the current bash session</strong></span> using the <code class="literal">unalias</code> command, as follows:</p><pre class="programlisting"># <strong class="userinput"><code>unalias la</code></strong>              <em class="replaceable"><code>Unalias the previously aliased la command</code></em>
# <strong class="userinput"><code>unalias -a</code></strong>              <em class="replaceable"><code>Unalias all aliased commands</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="tailing_files"></a>Tailing Files</h2></div></div></div><p>To watch the contents of a plain text file grow over time, you can use the <code class="literal">tail</code> command. For example, you can watch as messages are added to the <code class="literal">/var/log/cron</code> file as follows:</p><pre class="programlisting"># <strong class="userinput"><code>tail -f /var/log/cron</code></strong></pre><p>Press Ctrl+C to exit the tail command.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="acquiring_super-user_power"></a>Acquiring Super-User Power</h1></div></div></div><p>When
 you open a shell, you are able to run commands and access files and 
directories based on your user/group ID and the permissions set for 
those components. Many system features are restricted to the <span class="emphasis"><em>root user</em></span>, also referred to as the <span class="emphasis"><em>super user</em></span>.</p><p>Because
 BSD distributions have a reputation for extraordinary security, access 
to the root user account is discouraged except in very specific 
situations. By default, root access is only allowed from terminals 
listed in <code class="literal">/etc/ttys</code> as <code class="literal">secure.</code> That includes only virtual terminals accessible from the console.</p><p>So
 if you need to use the root account, the only way to do that, as 
FreeBSD is delivered, is to log in directly as root from the computer's 
console terminal. To be able to become root user, while logged in as 
another user, you need to change some security settings and use either 
the <code class="literal">su</code> or <code class="literal">sudoers</code> command as described below.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_the_su_command"></a>Using the su Command</h2></div></div></div><p>Non-root users are prevented from becoming root users based on settings in the <code class="literal">/etc/pam.d/su</code> file. Those settings only allow the root user or members of the wheel group access to the root user account via the <code class="literal">su</code> command. If you change the <code class="literal">/etc/pam.d/su</code> file to allow a user to use the <code class="literal">su</code> command, you can run the <code class="literal">su</code> (super user) command to <span class="strong"><strong>become the root user</strong></span>. However, simply using <code class="literal">su</code>, as in the following code, doesn't give you a login shell with the root user's environment:<a id="IDX-CHP-3-0293" class="indexterm"></a><a id="IDX-CHP-3-0294" class="indexterm"></a><a id="IDX-CHP-3-0295" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>su</code></strong>
Password:*****
# <strong class="userinput"><code>echo $MAIL</code></strong>
/var/mail/fcaen</pre><p>After running <span class="strong"><strong>su</strong></span>, the user still has fcaen's MAIL folder. To <span class="strong"><strong>enable the root user's environment</strong></span>, use the <code class="literal">su</code> command with the dash option (<code class="literal">-</code>), as follows:</p><pre class="programlisting"># <strong class="userinput"><code>exit</code></strong>
$ <strong class="userinput"><code>su -</code></strong>
Password: *****
# <strong class="userinput"><code>echo $MAIL</code></strong>
/var/mail/root</pre><p>In most cases, use <code class="literal">SU –</code>, unless you have a very specific reason not to. If no user is specified, <code class="literal">su</code> defaults to the root user. However, <code class="literal">su</code> can also be used <span class="strong"><strong>to become other users</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>su - cnegus</code></strong></pre><p>The <code class="literal">su</code> command can also be used to <span class="strong"><strong>execute a single command as a particular user</strong></span> provided that the user has been given permission to use <code class="literal">su</code> at all:</p><pre class="programlisting">$ <strong class="userinput"><code>su -c whoami</code></strong>
Password: ******
root
# <strong class="userinput"><code>su -c 'less /var/log/messages'</code></strong></pre><p>Although in the second example you are logged in as a regular user, when you run whoami with <code class="literal">su -c</code>, it shows that you are the root user. In the directly preceding example, the quotes are required around the <code class="literal">less</code> command line to identify <code class="literal">/var/log/messages</code> as an option to <code class="literal">less</code>. As seen above, <code class="literal">whoami</code> can be useful to <span class="strong"><strong>determine which user you're currently running a command as</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>whoami</code></strong>
fcaen</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="delegating_power_with_sudo"></a>Delegating Power with sudo</h2></div></div></div><p>The <code class="literal">sudo</code>
 command allows very granular delegation of power to users other than 
the root user. The sudo facility is a great tool, when you have multiple
 users, for granting specific escalated privileges and logging 
everything the users do with those privileges. Unless otherwise 
specified, <code class="literal">sudo</code> runs as root. To use the <code class="literal">sudo</code> command, you must install the sudo package.<a id="IDX-CHP-3-0296" class="indexterm"></a><a id="IDX-CHP-3-0297" class="indexterm"></a><a id="IDX-CHP-3-0298" class="indexterm"></a><a id="IDX-CHP-3-0299" class="indexterm"></a></p><p>The <code class="literal">sudo</code> command is configured in <code class="literal">/usr/local/etc/sudoers</code>.</p><div class="warning" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Warning</h3><p><span class="emphasis"><em>Never edit this file with your normal text editor. Instead, always use the</em></span> <code class="literal">visudo</code> <span class="emphasis"><em>command</em></span>.<a id="IDX-CHP-3-0300" class="indexterm"></a></p></div><p>If you look at the <code class="literal">sudoers</code> file that shipped with your distribution, you'll see different empty sections delimited by comments and one active statement:</p><pre class="programlisting">root     ALL=(ALL) ALL</pre><p>This
 means that the user root is allowed on any hosts to run any command as 
any user. Now add the following line setting the first field to a user 
account on your system:</p><pre class="programlisting">fcaen ALL= /usr/bin/less /var/log/messages</pre><p>Now fcaen (or whichever user you've added) can do the following:</p><pre class="programlisting">$ <strong class="userinput"><code>sudo /usr/bin/less /var/log/messages</code></strong>
Password:</pre><p>After fcaen types his own password, he can page through the <code class="literal">/var/log/messages</code>
 file. A timestamp is set at that time as well. For the next five 
minutes (by default), that user can type the command line above and have
 it work without being prompted for the password.</p><p>Every use of sudo gets logged in <code class="literal">/var/log/messages</code>:</p><pre class="programlisting">Feb 24 21:58:57 localhost sudo: fcaen : user NOT in sudoers ; TTY=ttyv3 ;
PWD=/home/fcaen ; USER=root ; COMMAND=/usr/bin/less /var/log/messages</pre><p>Next add this line to <code class="literal">/etc/sudoers</code>:</p><pre class="programlisting">fcaen         server1=(chris)    /bin/ls /home/chris</pre><p>Now fcaen can do the following:</p><pre class="programlisting">$ <strong class="userinput"><code>sudo -u chris /bin/ls /home/chris</code></strong></pre><p>The <code class="literal">sudo</code> command just shown runs as chris and will work only on the host server1. In some organizations, the <code class="literal">sudoers</code> file is centrally managed and deployed to all the hosts, so it can be useful to specify <code class="literal">sudo</code> permissions on specific hosts.</p><p>Sudo also allows the definition of aliases, or predefined groups of users, commands, and hosts. Check the <code class="literal">sudoers</code> man page and the <code class="literal">/usr/local/etc/sudoers</code> file on your BSD system for examples of those features.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_environment_variables"></a>Using Environment Variables</h1></div></div></div><p>Small chunks of information that are useful to your shell environment are stored in what are referred to as <span class="emphasis"><em>environment variables</em></span>. By convention, environment variable names are all uppercase (although that convention is not enforced). If you use the <code class="literal">bash</code> shell, some environment variables might be set for you from various <code class="literal">bash</code> start scripts: <code class="literal">/etc/profile</code> and <code class="literal">~/.bash_profile</code> (if it exists).<a id="IDX-CHP-3-0301" class="indexterm"></a><a id="IDX-CHP-3-0302" class="indexterm"></a><a id="IDX-CHP-3-0303" class="indexterm"></a><a id="IDX-CHP-3-0304" class="indexterm"></a><a id="IDX-CHP-3-0305" class="indexterm"></a><a id="IDX-CHP-3-0306" class="indexterm"></a><a id="IDX-CHP-3-0307" class="indexterm"></a></p><p>To <span class="strong"><strong>display all of the environment variables</strong></span>, in alphabetical order, that are already set for your shell, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>set | less</code></strong>
BASH=/usr/local/bin/bash
BASH_VERSION='3.2.25(0)-release
BLOCKSIZE=K
COLUMNS=80
HISTSIZE=500
HOME=/home/fcaen
HOSTNAME=einstein
...</pre><p>The output just shown contains only a few examples of the environment variables you will see. You can also <span class="strong"><strong>set, or reset, any variables yourself</strong></span>. For example, to assign the value 123 to the variable <code class="literal">ABC</code> (then display the contents of <code class="literal">ABC</code>), type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>ABC=123</code></strong>
$ <strong class="userinput"><code>echo $ABC</code></strong>
123</pre><p>The variable <code class="literal">ABC</code> exists only in the shell it was created in. If you launch a command from that shell (<code class="literal">ls, cat, firefox</code>, and so on), that new process will not see the variable. Start a new <code class="literal">bash</code> process and test this:</p><pre class="programlisting">$ <strong class="userinput"><code>bash</code></strong>
$ <strong class="userinput"><code>echo $ABC</code></strong>

$</pre><p>You can <span class="strong"><strong>make variables part of the environment and inheritable by children processes</strong></span> by exporting them:</p><pre class="programlisting">$ <strong class="userinput"><code>export ABC=123</code></strong>
$ <strong class="userinput"><code>c</code></strong>
$ <strong class="userinput"><code>echo $ABC</code></strong>
123</pre><p>Also, you can <span class="strong"><strong>concatenate a string to an existing variable</strong></span>:</p><pre class="programlisting"># <strong class="userinput"><code>export PATH=$PATH:/home/fcaen</code></strong></pre><p>To list your bash's environment variables use:</p><pre class="programlisting"># <strong class="userinput"><code>env</code></strong></pre><p>When
 you go to create your own environment variables, avoid using names that
 are already commonly used by the system for environment variables. See <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html" title="Appendix B. Shell Special Characters and Variables">Appendix B</a> for a list of shell environment variables.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="creating_simple_shell_scripts"></a>Creating Simple Shell Scripts</h1></div></div></div><p>Shell scripts are good for automating repetitive shell tasks. <code class="literal">Bash</code>
 and other shells include the basic constructs found in various 
programming languages, such as loops, tests, case statements, and so on.
 The main difference is that there is only one type of variable: 
strings.<a id="IDX-CHP-3-0308" class="indexterm"></a><a id="IDX-CHP-3-0309" class="indexterm"></a><a id="IDX-CHP-3-0310" class="indexterm"></a><a id="IDX-CHP-3-0311" class="indexterm"></a><a id="IDX-CHP-3-0312" class="indexterm"></a><a id="IDX-CHP-3-0313" class="indexterm"></a><a id="IDX-CHP-3-0314" class="indexterm"></a><a id="IDX-CHP-3-0315" class="indexterm"></a><a id="IDX-CHP-3-0316" class="indexterm"></a><a id="IDX-CHP-3-0317" class="indexterm"></a><a id="IDX-CHP-3-0318" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="editing_and_running_a_script"></a>Editing and Running a Script</h2></div></div></div><p>Shell
 scripts are simple text files. You can create them using your favorite 
text editor (such as vi). To run, the shell script file must be 
executable. For example, if you created a shell script with a file name 
of <code class="literal">myscript.sh</code>, you could <span class="strong"><strong>make it executable</strong></span> as follows:<a id="IDX-CHP-3-0319" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>chmod u+x myscript.sh</code></strong></pre><p>Or, instead of making it executable, you could precede the script with the <code class="literal">bash</code> command to run it (<code class="literal">bash myscript.sh</code>). Also, the first line of your <code class="literal">bash</code> scripts should always be the following:<a id="IDX-CHP-3-0320" class="indexterm"></a></p><pre class="programlisting">#!/usr/local/bin/bash</pre><p>As
 with any command, besides being executable the shell script you create 
must also either be in your PATH or be identified by its full or 
relative path when you run it. In other words, if you just try to run 
your script, you may get the following result:</p><pre class="programlisting">$ <strong class="userinput"><code>myscript.sh</code></strong>
bash: myscript.sh: command not found</pre><p>In this example, the directory containing <code class="literal">myscript.sh</code>
 is not included in your PATH. To correct this problem, you can edit 
your path, copy the script to a directory in your PATH, or enter the 
full or relative path to your script as shown here:</p><pre class="programlisting">$ <strong class="userinput"><code>mkdir ~/bin ; cp myscript.sh ~/bin/ ; PATH=$PATH:~/bin</code></strong>
$ <strong class="userinput"><code>cp myscript.sh /usr/local/bin</code></strong>
$ <strong class="userinput"><code>./myscript.sh</code></strong>
$ <strong class="userinput"><code>/tmp/myscript.sh</code></strong></pre><p>Avoid putting a dot (<code class="literal">.</code>)
 into the PATH to indicate that commands can be run from the current 
directory. This is a technique that could result in commands that have 
the same file name as important, well-known commands (such as <code class="literal">ls</code> or <code class="literal">cat</code>). The proper file could end up being overridden, if a command of the same name exists in the current directory.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="adding_content_to_your_script"></a>Adding Content to Your Script</h2></div></div></div><p>Although
 a shell script can be a simple sequence of commands, shell scripts can 
also be used as you would any programming language. For example, a 
script can produce different results based on giving it different input.
 This section describes how to use compound commands, such as <code class="literal">if/then</code> statements, <code class="literal">case</code> statements, and <code class="literal">for/while</code> loops in your shell scripts.<a id="IDX-CHP-3-0321" class="indexterm"></a><a id="IDX-CHP-3-0322" class="indexterm"></a><a id="IDX-CHP-3-0323" class="indexterm"></a><a id="IDX-CHP-3-0324" class="indexterm"></a><a id="IDX-CHP-3-0325" class="indexterm"></a><a id="IDX-CHP-3-0326" class="indexterm"></a><a id="IDX-CHP-3-0327" class="indexterm"></a><a id="IDX-CHP-3-0328" class="indexterm"></a><a id="IDX-CHP-3-0329" class="indexterm"></a><a id="IDX-CHP-3-0330" class="indexterm"></a><a id="IDX-CHP-3-0331" class="indexterm"></a></p><p>The following example code assigns the string <code class="literal">abc</code> to the variable <code class="literal">MYSTRING</code>. It then tests the input to see if it equals <code class="literal">abc</code> and acts based on the outcome of the test. The test is the section that takes place between the brackets ( [ ] ):</p><pre class="programlisting">MYSTRING=abc
if [ $MYSTRING = abc ] ; then
echo "The variable is abc"
fi</pre><p>To <span class="strong"><strong>negate the test</strong></span>, use <code class="literal">!</code>= instead of = as shown in the following:</p><pre class="programlisting">if [ $MYSTRING != abc ] ; then
echo "$MYSTRING is not abc";
fi</pre><p>The following are examples of <span class="strong"><strong>testing for numbers</strong></span>:</p><pre class="programlisting">MYNUMBER=1
if [ $MYNUMBER -eq 1 ] ; then echo "MYNUMBER equals 1"; fi
if [ $MYNUMBER -lt 2 ] ; then echo "MYNUMBER &lt;2"; fi
if [ $MYNUMBER -le 1 ] ; then echo "MYNUMBER &lt;=1"; fi
if [ $MYNUMBER -qt 0 ] ; then echo "MYNUMBER &gt;0"; fi
if [ $MYNUMBER -qe 1 ] ; then echo "MYNUMBER &gt;=1"; fi</pre><p>Let's look at some tests on file names. In this example, you can check whether a file exists (<code class="literal">-e</code>), whether it's a regular file (<code class="literal">-f</code>), or whether it is a directory (<code class="literal">-d</code>). These checks are done with <code class="literal">if/then</code> statements. If there is no match, then the <code class="literal">else</code> statement is used to produce the result.</p><pre class="programlisting">filename="$HOME"
if [ -e $filename ] ; then echo "$filename exists"; fi
if [ -f "$filename" ] ; then
   echo "$filename is a regular file"
elif [ -d "$filename" ] ; then
   echo "$filename is a directory"
else
   echo "I have no idea what $filename is"
fi</pre><p><a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#operators_for_test_expressions" title="Table 3-1. Operators for Test Expressions">Table 3-1</a> shows examples of tests you can perform on files, strings, and variables.</p><div class="table"><a id="operators_for_test_expressions"></a><p class="title"><strong>Table 3-1. Operators for Test Expressions</strong></p><div class="table-contents">

Operator | Test being performed
-- | --
-a file | Check that the file exists (same as –e).
-b file | Check whether file is a special block device.
-c file | Check whether file is a character special (such as serial device).
-d file | Check whether file is a directory.
-e file | Check whether file exists (same as –a).
-f file | Check whether file exists and is a regular file (for example, not a directory, socket, pipe, link, or device file).
-g file | Check whether file has the set-group-id bit set.
-h file | Check whether file is a symbolic link (same as –L).
-k file | Check whether file has the sticky bit set.
-L file | Check whether file is a symbolic link (same as –h).
-n string | Check whether the string length is greater than 0 bytes.
-O file | Check whether you own the file.
-p file | Check whether the file is a named pipe.
-r file | Check whether the file is readable by you.
-s file | Check whether the file exists and is it larger than 0 bytes.
-S file | Check whether the file exists and is a socket.
-t fd | Check whether the file descriptor is connected to a terminal.
-u file | Check whether the file has the set-user-id bit set.
-w file | Check whether the file is writable by you.
-x file | Check whether the file is executable by you.
-z string | Check whether the length of the string is 0 (zero) bytes.
expr1 -a expr2 | Check whether both the first and the second expressions are true.
expr1 -o expr2 | Check whether either of the two expressions is true.
file1 -nt file2 | Check whether the first file is newer than the second file (using the modification timestamp).
file1 -ot file2 | Check whether the first file is older than the second file (using the modification timestamp).
file1 -ef file2 | Check whether the two files are associated by a link (a hard link or a symbolic link).
var1 = var2 | Check whether the first variable is equal to the second variable.
var1 -eq var2 | Check whether the first variable is equal to the second variable.
var1 -ge var2. | Check whether the first variable is greater than or equal to the second variable.
var1 -gt var2. | Check whether the first variable is greater than the second variable.
var1 -le var2 | Check whether the first variable is less than or equal to the second.
var1 -lt var2. | Check whether the first variable is less than the second variable.
var1 != var2 var1 -ne var2 | Check whether the first variable is not equal to the second variable.

</div></div><p>Another frequently used construct is the <code class="literal">case</code> command. Using the <code class="literal">case</code> statement, you can test for different cases and take an action based on the result. Similar to a <code class="literal">switch</code> statement in programming languages, <code class="literal">case</code> statements can take the place of several nested <code class="literal">if</code> statements.</p><pre class="programlisting">case "$VAR" in
   string1)
      { actionl };;
   string2)
      { action2 };;
   *)
      { default action } ;;
esac</pre><p>You can find examples of case usage in the system start-up scripts found in the <code class="literal">/etc/rc.d/</code>
 directory. Each initscript takes actions based on what parameter was 
passed to it and the selection is done via a large case construct.</p><p>The <code class="literal">bash</code> shell also offers <span class="strong"><strong>standard loop constructs</strong></span>, illustrated by a few examples that follow. In the first example, all the values of the <code class="literal">NUMBER</code> variable (0 through 9) appear on the <code class="literal">for</code> line:</p><pre class="programlisting">for NUMBER in 0 1 2 3 4 5 6 7 8 9
do
   echo The number is $NUMBER
done</pre><p>In the following examples, the output from the <code class="literal">ls</code> command (a list of files) provides the variables that the <code class="literal">for</code> statement acts on:</p><pre class="programlisting">for FILE in '/bin/ls'; do echo $FILE; done</pre><p>Instead of feeding the whole list of values to a <code class="literal">for</code> statement, you can increment a value and <span class="strong"><strong>continue through a while loop until a condition is met</strong></span>. In the following example, VAR begins as 0 and the <code class="literal">while</code> loop continues to increment until the value of <code class="literal">VAR</code> becomes 3:</p><pre class="programlisting">VAR=0
while [ $VAR -lt 3 ]; do
   echo $VAR
   VAR=$[$VAR+1]
Done</pre><p>Another way to get the same result as the <code class="literal">while</code> statement just shown is to use the <code class="literal">until</code> statement, as shown in the following example:</p><pre class="programlisting">VAR=0
until [ $VAR -eq 3 ]; do echo $VAR; VAR=$[$VAR+1]; done</pre><p>If you are just starting with shell programming, refer to the Bash Guide for Beginners (<code class="systemitem">http://tldp.org/LDP/Bash-Beginners-Guide/html/index.html</code>). Use that guide, along with reference material such as the <code class="literal">bash</code> man page, to step through many examples of shell scripting techniques. If you use the C shell (<code class="literal">csh</code>) see Introduction to the C shell (<code class="systemitem">http://docs.freebsd.org/44doc/usd/04.csh/paper.html</code>) for further information.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id2"></a>Summary</h1></div></div></div><p>Despite
 improvements in graphical user interfaces, the shell is still the most 
common method for power users to work with BSD systems. The <code class="literal">csh</code> and <code class="literal">sh</code>
 shells are used by default for the root user and regular users, 
respectively. These days, many people also use the Bourne Again Shell (<code class="literal">bash</code>)
 with BSD and other UNIX-like systems. It includes many helpful features
 for recalling commands (history), completing commands, assigning 
aliases, and redirecting output from and input to commands. You can make
 powerful commands of your own using simple shell scripting techniques.</p></div>Chapter 3. Using the Shell

IN THIS CHAPTER

Accessing the shell

Using the shell

Acquiring super-user powers

Using environmental variables

Creating simple shell scripts

The use of a shell command interpreter (usually just called a shell) dates back to the early days of the first UNIX systems. Besides their obvious use of running commands, shells have many built-in features such as environment variables, aliases, and a variety of functions for programming.

There are several different shells to choose from on BSD systems. By default, the root user is assigned to use the C shell (csh) and a regular user is assigned the Bourne shell (sh). With Linux systems, most users use what is called the Bourne Again Shell (bash). There are other shells available as well (such as zsh, ksh, or tcsh).

This chapter offers information that will help you use BSD shells, in general, and the bash shell, in particular.
Terminal Windows and Shell Access

The most common way to access a shell from a BSD graphical interface is using a Terminal window. From a graphical interface, you can often access virtual terminals to get to a shell. With no graphical interface, and a text-based login, you are typically dropped directly to a shell after login.
Using Terminal Windows

To open a Terminal window from GNOME, select Accessories
Using Terminal Windows
Type shell commands into a gnome-terminal window.

Figure 3-1. Type shell commands into a gnome-terminal window.

Commands shown in [Figure 3-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#type_shell_commands_into_a_gnome-termina) illustrate that the current shell is the bash shell (/usr/local/bin/bash); the current user is the desktop user who launched the window (chris), and the current directory is that user's home directory (/home/chris). The user name (chris) and hostname (localhost) appear in the title bar.

The gnome-terminal window not only lets you access a shell, it also has controls for managing your shells. For example, click File
Type shell commands into a gnome-terminal window.

You can also use control key sequences to work with a Terminal window. Open a shell on a new tab by typing Shift+Ctrl+t, open a new Terminal window with Shift+Ctrl+n, close a tab with Shift+Ctrl+w, and close a Terminal window with Shift+Ctrl+q. Highlight text and copy it with Shift+Ctrl+c, then paste it in the same or different window with Shift+Ctrl+v or by clicking the center button on your mouse.

Other key sequences for controlling Terminal windows include pressing F11 to show the window in full screen mode. Type Ctrl+Shift++ to zoom in (make text larger) or Ctrl+-(that's Ctrl and a minus sign) to zoom out (make text smaller). Switch among tabs using Ctrl+PageUp and Ctrl+PageDown (previous and next tab), or use Alt+1, Alt+2, Alt+3 and so on to go to tab one, two, or three (and so on). Type Ctrl+D to exit the shell, which closes the current tab or entire Terminal window (if it's the last tab).

The gnome-terminal window also supports profiles (select Edit
Type shell commands into a gnome-terminal window.

If you launch gnome-terminal manually, you can add options. Here are some examples:

# gnome-terminal -x alsamixer       Start terminal with alsamixer displayed
# gnome-terminal --tab --tab --tab  Start a terminal with three open tabs
# gnome-terminal --geometry 80×20 Start terminal 80 characters by 20 lines
# gnome-terminal --zoom=2 Start terminal with larger font

Besides gnome-terminal, you can use many other Terminal windows. Here are some examples: xterm (basic terminal emulator that comes with X), aterm (terminal emulator modeled after Afterstep XVT VT102 emulator), and konsole (terminal emulator delivered with the KDE desktop). The Enlightenment desktop project offers the eterm terminal (which includes features such as message logs on the screen background). Each of the Terminal window commands just named can be obtained by installing the software package of the same name, except for konsole, which is in the kdebase package.
Using Virtual Terminals

When FreeBSD boots in multi-user mode, eight virtual consoles (represented by a console message window and virtual terminals ttyv0 through ttyv7) are created with text-based logins. If an X Window System desktop is running, X is probably running in virtual console 8. Virtual console 1 is where console messages are displayed. If X isn't running, chances are you're looking at virtual console 2.

From X, you can switch to another virtual console with Ctrl+Alt+F1, Ctrl+Alt+F2, and so on up to F8. From a text virtual console, you can switch using Alt+F1, Alt+F2 and so on. Press Alt+F9 to return to the X GUI. Each console allows you to log in using different user accounts. Switching to look at another console doesn't affect running processes in any of them. When you switch to virtual terminal one through six, you see a login prompt similar to the following:

FreeBSD/i386 (localhost) (ttyvl)
login:

Separate getty processes manage each virtual terminal. If you are in a Terminal window, type this command to see what getty processes look like before you log in to any virtual terminals:

# ps awx | grep -v grep | grep getty
 780 vl     Is+    000.01  /usr/libexec/getty Pc ttyv1
 781 v2     Is+    000.01  /usr/libexec/getty Pc ttyv2
 782 v3     Is+    000.01  /usr/libexec/getty Pc ttyv3
 783 v4     Is+    000.01  /usr/libexec/getty Pc ttyv4
 784 v5     Is+    000.01  /usr/libexec/getty Pc ttyv5
 785 v6     Is+    000.01  /usr/libexec/getty Pc ttyv6
 786 v7     Is+    000.01  /usr/libexec/getty Pc ttyv7

After you log in on the first console, getty handles your login, and then fires up an sh shell:

# ps awx | grep -v grep | grep v0
 780  v0     Is    0:00.04 login [pam] (login)
 2300 v0     S     0:00.02 -sh (sh)

Virtual consoles are configured in the /etc/ttys file. You can have fewer or more virtual terminals by adding or deleting getty lines from that file. (Look for the Virtual terminals section.) Type the following to see which ttys are configured:

# grep ttyv /etc/ttys
ttyv0   "/usr/libexec/getty Pc"          cons25 on secure
...

Using the Shell

After you open a shell (whether from a text-based login or Terminal window), the shell environment is set up based on the user who started the shell. Each user's default shell is assigned based on the user's entry in the /etc/passwd file. By default, the root user's password is set to csh (/bin/csh) and regular users are set to sh (/bin/sh). To use the bash shell, you can set the user's shell to /usr/local/bin/bash. Examples in this section use the bash shell.

Bash shell settings for all users' shells are located in /etc/profile. User-specific shell settings are determined by commands executed from several dot files in the user's home directory (if they exist): .bash_profile, .bash_login, and .profile. When a shell is closed, any commands in the user's ~/.bash_logout file are executed. Changing settings in these files permanently changes the user's shell settings but does not affect shells that are already running. (Other shells use different configuration files.)

There are a variety of ways in which you can list and change your shell environment. One of the biggest ways is to change which user you are; in particular, to become the super user (see the section "[Acquiring Super User Power](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#acquiring_super-user_power)" later in this chapter).
Using Bash History

The Bourne Again Shell (bash) is used by many UNIX-like systems. Built into bash, as with other shells, is a history feature that lets you review, change, and reuse commands that you have run in the past.

When bash starts, it reads the ~/.bash_history file and loads it into memory. This file is set by the value of $HISTFILE. During a bash session, commands are added to history in memory. When bash exits, history in memory is written back to the .bash_history file. The number of commands held in history during a bash session is set by $HISTSIZE, while the number commands actually stored in the history file is set by $HISTFILESIZE:

$ echo $HISTFILE $HISTSIZE $HISTFILESIZE
/home/fcaen/.bash_history 500 500

To list the entire history, type history. To list a previous number of history commands, follow history with a number. This lists the previous five commands in your history:

$ history 5
975  mkdir extras
976  mv *doc extras/
977  ls -CF
978  vi house.txt
979  history

To move among the commands in your history, use the up arrow and down arrow. When a command is displayed, you can use the keyboard to edit the current command like any other command: left arrow, right arrow, Delete, Backspace, and so on. Here are some other ways to recall and run commands from your bash history:

$ !!                   Run the previous command
$ !997                 Run command number 997 from history
ls -CF
$ !997 *doc            Append *doc to command 997 from history
ls -CF *doc
$ !?CF?                Run previous command line containing the CF string
ls -CF *doc
$ !ls                  Run the previous ls command
ls -CF *doc
$ !ls:s/CF/l           Run previous ls command, replacing CF with l
ls −1 *doc

Another way to edit the command history is using the fc command. With fc, you open the chosen command from history using the vi editor. The edited command runs when you exit the editor. Change to a different editor by setting the FCEDIT variable (for example, FCEDIT=gedit) or on the fc command line. For example:

$ fc 978                          Edit command number 978, then run it
$ fc                              Edit the previous command, then run it
$ fc -e /usr/local/bin/nano 989   Use nano to edit command 989

(Use pkg_add -r to install the text editor you want, such as nano, if it is not already installed. [Chapter 5](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html) describes several text editors and the packages they are in.)

Use Ctrl+r to search for a string in history. For example, typing Ctrl+r followed by the string ss resulted in the following:

# <Ctrl+r>
(reverse-i-search)'ss': sudo /usr/bin/less /var/log/messages

Press Ctrl+r repeatedly to search backward through your history list for other occurrences of the ss string.
Note

By default, bash command history editing uses emacs-style commands. If you prefer the vi editor, you can use vi-style editing of your history by using the set command to set your editor to vi. To do that, type the following: set -o vi.
Using Command Line Completion

You can use the Tab key to complete different types of information on the command line. Here are some examples where you type a partial name, followed by the Tab key, to have bash try to complete the information you want on your command line:

$ tracer<Tab>         Command completion: Completes to traceroute command
$ cd /home/ch<Tab>    File completion: Completes to /home/chris directory
$ cd ~jo<Tab>         User homedir completion: Completes to /home/john
$ echo $PA<Tab>       Env variable completion: Completes to $PATH
$ ping @<Tab>         Host completion: Show hosts from /etc/hosts
@davinci.example.com  @ritchie.example.com  @thompson.example.com
@localhost            @zooey

Redirecting stdin and stdout

Typing a command in a shell makes it run interactively. The resulting process has two output streams: stdout for normal command output and stderr for error output. In the following example, when /tmpp isn't found, an error message goes to stderr but output from listing /tmp (which is found) goes to stdout:

$ ls /tmp /tmpp
ls: /tmpp: No such file or directory
/tmp/:
gconfd-fcaen  keyring-b41WuB  keyring-ItEWbz  mapping-fcaen  orbit-fcaen

By default, all output is directed to the screen. Use the greater-than sign (>) to direct output to a file. More specifically, you can direct the standard output stream (using >) or standard error stream (using 2>) to a file. Here are examples:

$ ls /tmp /tmmp > output.txt
ls: /tmpp: No such file or directory
$ ls /tmp /tmmp 2> errors.txt
/tmp/:
gconfd-fcaen  keyring-b41WuB  keyring-ItEWbz  mapping-fcaen  orbit-fcaen

$ ls /tmp /tmmp 2> errors.txt > output.txt

$ ls /tmp /tmmp > everything.txt 2>&1

In the first example, stdout is redirected to the file output.txt, while stderr is still directed to the screen. In the second example, stderr (stream 2) is directed to errors.txt while stdout goes to the screen. In the third example, the first two examples are combined. The last example directs both streams to the everything.txt file. To append to a file instead of overwriting it, use two greater-than signs:

$ ls /tmp >> output.txt

If you don't ever want to see an output stream, you can simply direct the output stream to a special bit bucket file (/dev/null):

# ls /tmp 2> /dev/null

Tip

Another time you may want to redirect stderr is when you run jobs with crontab. You could redirect stderr to a mail message that goes to the crontab's owner. That way, any error messages can be sent to the person running the job.

Just as you can direct standard output from a command, you can also direct standard input to a command. For example, the following command e-mails the /etc/hosts file to the user named chris on the local system:

$ mail chris < /etc/hosts

Using pipes, you can redirect output from one process to another process rather than just files. Here is an example where the output of the ls command is piped to the sort command to have the output sorted:

# ls /tmp | sort

In the next example, a pipe and redirection are combined (the stdout of the ls command is sorted and stderr is dumped to the bit bucket):

# ls /tmp/ /tmmp 2> /dev/null | sort

Pipes can be used for tons of things:

# pkg_info | grep -i gnome | wc -l
# ps auwx | grep firefox
# ps auwx | less
# whereis -m pkg_add | awk '{print $2}'

The first command line in the preceding code lists all installed packages, grabs those packages that have gnome in them (regardless of case), and does a count of how many lines are left (effectively counting packages with gnome in the name). The second command line displays Firefox processes taken from the long process list (assuming the Firefox web browser is running). The third command line lets you page through the process list. The last line displays the word pkg_add: followed by the path to the pkg_add man page, and then displays only the path to the man page (the second element on the line).

Using backticks, you can execute one section of a command line first and feed the output of that command to the rest of the command line. Here are examples:

# pkg_info -W 'which mkisofs'
/usr/local/bin/mkisofs was installed by package cdrtools-2.01_6
# ls -l 'which traceroute'
-r-sr-xr-x  1 root  wheel  19836 Jan 15 18:33 /usr/sbin/traceroute

The first command line in the preceding example finds the full path of the mkisofs command and finds the package that contains that command. The second command line finds the full path to traceroute and does a long list (ls -l) of that command.

A more advanced and powerful way to take the output of one command and pass it as a parameter to another is with the xargs command. For example, after installing the cdrtools package, I ran the following command:

# find /usr/local/bin | grep iso | xargs ls
/usr/local/bin/growisofs      /usr/local/bin/isodump
/usr/local/bin/iso-info       /usr/local/bin/isoinfo
/usr/local/bin/iso-read       /usr/local/bin/isovfy
/usr/local/bin/isodebug       /usr/local/bin/mkisofs

To display the command xargs is going to run, use the -t option as follows:

# cd /usr/local/bin
# echo iso* | xargs -t ls
ls iso-info iso-read isodebug isodump isoinfo isovfy
iso-info       isodebug       isoinfo
iso-read       isodump        isovfy

In the above example, the entire output of echo is passed to pkg_info. Using the -t option to xargs, a verbose output of the command line appears before the command is executed. Now have xargs pass each output string from ls as input to individual pkg_add commands. Use the -I option to define {} as the placeholder for the string:

# ls /usr/local/bin/mk* | xargs -t -I {} pkg_info -W {}
pkg_info -W /usr/local/bin/mkbundle
/usr/local/bin/mkbundle was installed by package mono-1.2.5.1
pkg_info -W /usr/local/bin/mkisofs
/usr/local/bin/mkisofs was installed by package cdrtools-2.01_6

As you can see from the output, separate pkg_info commands are run for each option passed by ls.
Using aliases

Use the alias command to set and list aliases. Some aliases are already set in each user's ~/.cshrc file, if a user uses the csh shell. Here's how to list the aliases that are currently set for that shell:

# alias
h        (history 25)
j        (jobs -l)
la       (ls -a)
lf       (ls -FA)
ll       (ls -lA)

Aliases can also be set simply as a way of adding options to the default behavior of a command (such as alias mv mv -i, so that the user is always prompted before moving a file). To define other aliases for the csh shell, use the alias command, followed by the alias name and command to run. For example:

$ alias fi "find . | grep $*"

Using the alias just shown, typing fi string causes the current directory and its subdirectories to be searched for any file names containing the string you entered. You can define your own aliases for the current bash session as follows:

# alias la='ls -la'

Add that line to your ~/.bashrc file for the definition to occur for each new bash session. Remove an alias from the current bash session using the unalias command, as follows:

# unalias la              Unalias the previously aliased la command
# unalias -a              Unalias all aliased commands

Tailing Files

To watch the contents of a plain text file grow over time, you can use the tail command. For example, you can watch as messages are added to the /var/log/cron file as follows:

# tail -f /var/log/cron

Press Ctrl+C to exit the tail command.
Acquiring Super-User Power

When you open a shell, you are able to run commands and access files and directories based on your user/group ID and the permissions set for those components. Many system features are restricted to the root user, also referred to as the super user.

Because BSD distributions have a reputation for extraordinary security, access to the root user account is discouraged except in very specific situations. By default, root access is only allowed from terminals listed in /etc/ttys as secure. That includes only virtual terminals accessible from the console.

So if you need to use the root account, the only way to do that, as FreeBSD is delivered, is to log in directly as root from the computer's console terminal. To be able to become root user, while logged in as another user, you need to change some security settings and use either the su or sudoers command as described below.
Using the su Command

Non-root users are prevented from becoming root users based on settings in the /etc/pam.d/su file. Those settings only allow the root user or members of the wheel group access to the root user account via the su command. If you change the /etc/pam.d/su file to allow a user to use the su command, you can run the su (super user) command to become the root user. However, simply using su, as in the following code, doesn't give you a login shell with the root user's environment:

$ su
Password:*****
# echo $MAIL
/var/mail/fcaen

After running su, the user still has fcaen's MAIL folder. To enable the root user's environment, use the su command with the dash option (-), as follows:

# exit
$ su -
Password: *****
# echo $MAIL
/var/mail/root

In most cases, use SU –, unless you have a very specific reason not to. If no user is specified, su defaults to the root user. However, su can also be used to become other users:

$ su - cnegus

The su command can also be used to execute a single command as a particular user provided that the user has been given permission to use su at all:

$ su -c whoami
Password: ******
root
# su -c 'less /var/log/messages'

Although in the second example you are logged in as a regular user, when you run whoami with su -c, it shows that you are the root user. In the directly preceding example, the quotes are required around the less command line to identify /var/log/messages as an option to less. As seen above, whoami can be useful to determine which user you're currently running a command as:

$ whoami
fcaen

Delegating Power with sudo

The sudo command allows very granular delegation of power to users other than the root user. The sudo facility is a great tool, when you have multiple users, for granting specific escalated privileges and logging everything the users do with those privileges. Unless otherwise specified, sudo runs as root. To use the sudo command, you must install the sudo package.

The sudo command is configured in /usr/local/etc/sudoers.
Warning

Never edit this file with your normal text editor. Instead, always use the visudo command.

If you look at the sudoers file that shipped with your distribution, you'll see different empty sections delimited by comments and one active statement:

root     ALL=(ALL) ALL

This means that the user root is allowed on any hosts to run any command as any user. Now add the following line setting the first field to a user account on your system:

fcaen ALL= /usr/bin/less /var/log/messages

Now fcaen (or whichever user you've added) can do the following:

$ sudo /usr/bin/less /var/log/messages
Password:

After fcaen types his own password, he can page through the /var/log/messages file. A timestamp is set at that time as well. For the next five minutes (by default), that user can type the command line above and have it work without being prompted for the password.

Every use of sudo gets logged in /var/log/messages:

Feb 24 21:58:57 localhost sudo: fcaen : user NOT in sudoers ; TTY=ttyv3 ;
PWD=/home/fcaen ; USER=root ; COMMAND=/usr/bin/less /var/log/messages

Next add this line to /etc/sudoers:

fcaen         server1=(chris)    /bin/ls /home/chris

Now fcaen can do the following:

$ sudo -u chris /bin/ls /home/chris

The sudo command just shown runs as chris and will work only on the host server1. In some organizations, the sudoers file is centrally managed and deployed to all the hosts, so it can be useful to specify sudo permissions on specific hosts.

Sudo also allows the definition of aliases, or predefined groups of users, commands, and hosts. Check the sudoers man page and the /usr/local/etc/sudoers file on your BSD system for examples of those features.
Using Environment Variables

Small chunks of information that are useful to your shell environment are stored in what are referred to as environment variables. By convention, environment variable names are all uppercase (although that convention is not enforced). If you use the bash shell, some environment variables might be set for you from various bash start scripts: /etc/profile and ~/.bash_profile (if it exists).

To display all of the environment variables, in alphabetical order, that are already set for your shell, type the following:

$ set | less
BASH=/usr/local/bin/bash
BASH_VERSION='3.2.25(0)-release
BLOCKSIZE=K
COLUMNS=80
HISTSIZE=500
HOME=/home/fcaen
HOSTNAME=einstein
...

The output just shown contains only a few examples of the environment variables you will see. You can also set, or reset, any variables yourself. For example, to assign the value 123 to the variable ABC (then display the contents of ABC), type the following:

$ ABC=123
$ echo $ABC
123

The variable ABC exists only in the shell it was created in. If you launch a command from that shell (ls, cat, firefox, and so on), that new process will not see the variable. Start a new bash process and test this:

$ bash
$ echo $ABC

$

You can make variables part of the environment and inheritable by children processes by exporting them:

$ export ABC=123
$ c
$ echo $ABC
123

Also, you can concatenate a string to an existing variable:

# export PATH=$PATH:/home/fcaen

To list your bash's environment variables use:

# env

When you go to create your own environment variables, avoid using names that are already commonly used by the system for environment variables. See [Appendix B](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html) for a list of shell environment variables.
Creating Simple Shell Scripts

Shell scripts are good for automating repetitive shell tasks. Bash and other shells include the basic constructs found in various programming languages, such as loops, tests, case statements, and so on. The main difference is that there is only one type of variable: strings.
Editing and Running a Script

Shell scripts are simple text files. You can create them using your favorite text editor (such as vi). To run, the shell script file must be executable. For example, if you created a shell script with a file name of myscript.sh, you could make it executable as follows:

$ chmod u+x myscript.sh

Or, instead of making it executable, you could precede the script with the bash command to run it (bash myscript.sh). Also, the first line of your bash scripts should always be the following:

#!/usr/local/bin/bash

As with any command, besides being executable the shell script you create must also either be in your PATH or be identified by its full or relative path when you run it. In other words, if you just try to run your script, you may get the following result:

$ myscript.sh
bash: myscript.sh: command not found

In this example, the directory containing myscript.sh is not included in your PATH. To correct this problem, you can edit your path, copy the script to a directory in your PATH, or enter the full or relative path to your script as shown here:

$ mkdir ~/bin ; cp myscript.sh ~/bin/ ; PATH=$PATH:~/bin
$ cp myscript.sh /usr/local/bin
$ ./myscript.sh
$ /tmp/myscript.sh

Avoid putting a dot (.) into the PATH to indicate that commands can be run from the current directory. This is a technique that could result in commands that have the same file name as important, well-known commands (such as ls or cat). The proper file could end up being overridden, if a command of the same name exists in the current directory.
Adding Content to Your Script

Although a shell script can be a simple sequence of commands, shell scripts can also be used as you would any programming language. For example, a script can produce different results based on giving it different input. This section describes how to use compound commands, such as if/then statements, case statements, and for/while loops in your shell scripts.

The following example code assigns the string abc to the variable MYSTRING. It then tests the input to see if it equals abc and acts based on the outcome of the test. The test is the section that takes place between the brackets ( [ ] ):

MYSTRING=abc
if [ $MYSTRING = abc ] ; then
echo "The variable is abc"
fi

To negate the test, use != instead of = as shown in the following:

if [ $MYSTRING != abc ] ; then
echo "$MYSTRING is not abc";
fi

The following are examples of testing for numbers:

MYNUMBER=1
if [ $MYNUMBER -eq 1 ] ; then echo "MYNUMBER equals 1"; fi
if [ $MYNUMBER -lt 2 ] ; then echo "MYNUMBER <2"; fi
if [ $MYNUMBER -le 1 ] ; then echo "MYNUMBER <=1"; fi
if [ $MYNUMBER -qt 0 ] ; then echo "MYNUMBER >0"; fi
if [ $MYNUMBER -qe 1 ] ; then echo "MYNUMBER >=1"; fi

Let's look at some tests on file names. In this example, you can check whether a file exists (-e), whether it's a regular file (-f), or whether it is a directory (-d). These checks are done with if/then statements. If there is no match, then the else statement is used to produce the result.

filename="$HOME"
if [ -e $filename ] ; then echo "$filename exists"; fi
if [ -f "$filename" ] ; then
   echo "$filename is a regular file"
elif [ -d "$filename" ] ; then
   echo "$filename is a directory"
else
   echo "I have no idea what $filename is"
fi

[Table 3-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html#operators_for_test_expressions) shows examples of tests you can perform on files, strings, and variables.

Table 3-1. Operators for Test Expressions

Operator
	

Test being performed

-a file
	

Check that the file exists (same as –e).

-b file
	

Check whether file is a special block device.

-c file
	

Check whether file is a character special (such as serial device).

-d file
	

Check whether file is a directory.

-e file
	

Check whether file exists (same as –a).

-f file
	

Check whether file exists and is a regular file (for example, not a directory, socket, pipe, link, or device file).

-g file
	

Check whether file has the set-group-id bit set.

-h file
	

Check whether file is a symbolic link (same as –L).

-k file
	

Check whether file has the sticky bit set.

-L file
	

Check whether file is a symbolic link (same as –h).

-n string
	

Check whether the string length is greater than 0 bytes.

-O file
	

Check whether you own the file.

-p file
	

Check whether the file is a named pipe.

-r file
	

Check whether the file is readable by you.

-s file
	

Check whether the file exists and is it larger than 0 bytes.

-S file
	

Check whether the file exists and is a socket.

-t fd
	

Check whether the file descriptor is connected to a terminal.

-u file
	

Check whether the file has the set-user-id bit set.

-w file
	

Check whether the file is writable by you.

-x file
	

Check whether the file is executable by you.

-z string
	

Check whether the length of the string is 0 (zero) bytes.

expr1 -a expr2
	

Check whether both the first and the second expressions are true.

expr1 -o expr2
	

Check whether either of the two expressions is true.

file1 -nt file2
	

Check whether the first file is newer than the second file (using the modification timestamp).

file1 -ot file2
	

Check whether the first file is older than the second file (using the modification timestamp).

file1 -ef file2
	

Check whether the two files are associated by a link (a hard link or a symbolic link).

var1 = var2
	

Check whether the first variable is equal to the second variable.

var1 -eq var2
	

Check whether the first variable is equal to the second variable.

var1 -ge var2.
	

Check whether the first variable is greater than or equal to the second variable.

var1 -gt var2.
	

Check whether the first variable is greater than the second variable.

var1 -le var2
	

Check whether the first variable is less than or equal to the second.

var1 -lt var2.
	

Check whether the first variable is less than the second variable.

var1 != var2 var1 -ne var2
	

Check whether the first variable is not equal to the second variable.

Another frequently used construct is the case command. Using the case statement, you can test for different cases and take an action based on the result. Similar to a switch statement in programming languages, case statements can take the place of several nested if statements.

case "$VAR" in
   string1)
      { actionl };;
   string2)
      { action2 };;
   *)
      { default action } ;;
esac

You can find examples of case usage in the system start-up scripts found in the /etc/rc.d/ directory. Each initscript takes actions based on what parameter was passed to it and the selection is done via a large case construct.

The bash shell also offers standard loop constructs, illustrated by a few examples that follow. In the first example, all the values of the NUMBER variable (0 through 9) appear on the for line:

for NUMBER in 0 1 2 3 4 5 6 7 8 9
do
   echo The number is $NUMBER
done

In the following examples, the output from the ls command (a list of files) provides the variables that the for statement acts on:

for FILE in '/bin/ls'; do echo $FILE; done

Instead of feeding the whole list of values to a for statement, you can increment a value and continue through a while loop until a condition is met. In the following example, VAR begins as 0 and the while loop continues to increment until the value of VAR becomes 3:

VAR=0
while [ $VAR -lt 3 ]; do
   echo $VAR
   VAR=$[$VAR+1]
Done

Another way to get the same result as the while statement just shown is to use the until statement, as shown in the following example:

VAR=0
until [ $VAR -eq 3 ]; do echo $VAR; VAR=$[$VAR+1]; done

If you are just starting with shell programming, refer to the Bash Guide for Beginners (http://tldp.org/LDP/Bash-Beginners-Guide/html/index.html). Use that guide, along with reference material such as the bash man page, to step through many examples of shell scripting techniques. If you use the C shell (csh) see Introduction to the C shell (http://docs.freebsd.org/44doc/usd/04.csh/paper.html) for further information.
Summary

Despite improvements in graphical user interfaces, the shell is still the most common method for power users to work with BSD systems. The csh and sh shells are used by default for the root user and regular users, respectively. These days, many people also use the Bourne Again Shell (bash) with BSD and other UNIX-like systems. It includes many helpful features for recalling commands (history), completing commands, assigning aliases, and redirecting output from and input to commands. You can make powerful commands of your own using simple shell scripting techniques.