<div class="titlepage"><div><div><h1 class="title"></h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id3"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Setting permissions</strong></span></p><p><span class="strong"><strong>Traversing the file system</strong></span></p><p><span class="strong"><strong>Creating and copying files</strong></span><a id="IDX-CHP-4-0334" class="indexterm"></a></p><p><span class="strong"><strong>Using hard/symbolic links</strong></span></p><p><span class="strong"><strong>Changing file attributes</strong></span></p><p><span class="strong"><strong>Searching for files</strong></span></p><p><span class="strong"><strong>Listing and verifying files</strong></span></p></div><p>Everything
 in a BSD file system can be viewed as a file. This includes data files,
 directories, devices, named pipes, links, and other types of files. 
Associated with each file is a set of information that determines who 
can access the file and how they can access it. This chapter covers many
 commands for exploring and working with files.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="understanding_file_types"></a>Understanding File Types</h1></div></div></div><p>Directories
 and regular files are by far the file types you will use most often. 
However, there are several other types of files you will encounter as 
you use BSD. From the command line, there are many ways you can create, 
find, and list different types of files.<a id="IDX-CHP-4-0335" class="indexterm"></a><a id="IDX-CHP-4-0336" class="indexterm"></a><a id="IDX-CHP-4-0337" class="indexterm"></a><a id="IDX-CHP-4-0338" class="indexterm"></a><a id="IDX-CHP-4-0339" class="indexterm"></a></p><p>Files that provide access to the hardware components on your computer are referred to as <span class="emphasis"><em>device files</em></span>. There are character and block devices. There are <span class="emphasis"><em>hard links</em></span> and <span class="emphasis"><em>soft links</em></span> you can use to make the same file accessible from different locations. Less often used directly by regular users are <span class="emphasis"><em>named pipes</em></span> and <span class="emphasis"><em>sockets</em></span>, which provide access points for processes to communicate with each other.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_regular_files"></a>Using Regular Files</h2></div></div></div><p>Regular
 files consist of data files (documents, music, images, archives, and so
 on) and commands (binaries and scripts). You can determine the type of a
 file using the file command. In the following example, you change to 
the directory containing bash shell documentation and <span class="strong"><strong>use file to view some of the file types</strong></span> in that directory:</p><pre class="programlisting">$ <strong class="userinput"><code>cd /usr/local/share/doc/libogg</code></strong>
$ <strong class="userinput"><code>file *</code></strong>
framing.html:       HTML document text
ogg:                directory</pre><pre class="programlisting">rfc3533.txt:        ASCII English text
stream.png:         PNG image data, 592 × 37, 8-bit colormap, non-interlaced
   ...</pre><p>The <code class="literal">file</code> command that was 
run shows document and image files of different formats, related to 
libogg. It can look inside the files and determine that a file contains 
text with HTML markup (used in web pages), plain text, or an image. 
There is even a subdirectory shown (<code class="literal">ogg</code>).</p><p>Creating regular files can be done by any application that can save its data. If you just want to <span class="strong"><strong>create some blank files to start with</strong></span>, there are many ways to do that. Here are two examples:</p><pre class="programlisting">$ <strong class="userinput"><code>touch /tmp/newfile.txt</code></strong>                           <em class="replaceable"><code>Create a blank file</code></em>
$ <strong class="userinput"><code>cat /dev/null</code></strong> &gt; /tmp/newfile2.txt                <em class="replaceable"><code>Create an empty file</code></em></pre><p>Doing <span class="strong"><strong>a long list on a file is another way to determine its file type</strong></span>. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -l /tmp/newfile2.txt</code></strong>       <em class="replaceable"><code>List a file to see its type</code></em>
-rw-rw-r--  1 chris chris 0 Sep 5 14:19 newfile2</pre><p>A dash in the first character of the 10-character permission information (<code class="literal">-rw-rw-r--</code>) indicates that the item is a regular file. (Permissions are explained in the "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#setting_file_and_directory_permissions" title="Setting File and Directory Permissions">Setting File and Directory Permissions</a>" section later in this chapter.) Commands are also regular files, but are usually saved as executables. Here are some examples:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -l /usr/bin/apropos</code></strong>
-r-xr-xr-x  1 root wheel 2248 Jan 12 2007 /usr/bin/apropos
$ <strong class="userinput"><code>file /usr/bin/apropos</code></strong>
/usr/bin/apropos: Bourne shell script text executable
$ <strong class="userinput"><code>file /bin/ls</code></strong>
/bin/ls: ELF 32-bit LSB executable, Intel 80386, version 1 (FreeBSD), for
FreeBSD 6.3, dynamically linked (uses shared libs), stripped</pre><p>You can see that the <code class="literal">apropos</code> command is executable by the <code class="literal">x</code> settings for owner, group, and others. By running <code class="literal">file</code> on <code class="literal">apropos</code>, you can see that it is a shell script. That's opposed to a binary executable, such as the <code class="literal">ls</code> command indicated above.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_directories"></a>Using Directories</h2></div></div></div><p>A <span class="emphasis"><em>directory</em></span>
 is a container for files and subdirectories. Directories are set up in a
 hierarchy from the root (/) down to multiple subdirectories, each 
separated by a slash (/). Directories are called <span class="emphasis"><em>folders</em></span> when you access them from graphical file managers.<a id="IDX-CHP-4-0340" class="indexterm"></a><a id="IDX-CHP-4-0341" class="indexterm"></a><a id="IDX-CHP-4-0342" class="indexterm"></a><a id="IDX-CHP-4-0343" class="indexterm"></a><a id="IDX-CHP-4-0344" class="indexterm"></a><a id="IDX-CHP-4-0345" class="indexterm"></a><a id="IDX-CHP-4-0346" class="indexterm"></a><a id="IDX-CHP-4-0347" class="indexterm"></a><a id="IDX-CHP-4-0348" class="indexterm"></a><a id="IDX-CHP-4-0349" class="indexterm"></a><a id="IDX-CHP-4-0350" class="indexterm"></a><a id="IDX-CHP-4-0351" class="indexterm"></a></p><p>To create new directories for storing your data, you can use the <code class="literal">mkdir</code> command. Here are examples of using <code class="literal">mkdir</code> to <span class="strong"><strong>create directories in different ways</strong></span>:<a id="IDX-CHP-4-0352" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>mkdir /tmp/new</code></strong>          <em class="replaceable"><code>Create "new" directory in /tmp</code></em>
$ <strong class="userinput"><code>mkdir -p /tmp/a/b/c/new</code></strong> <em class="replaceable"><code>Create parent directories as needed for "new"</code></em>
$ <strong class="userinput"><code>mkdir -m 700 /tmp/new2</code></strong>  <em class="replaceable"><code>Create new2 with drwx------ permissions</code></em></pre><p>The first <code class="literal">mkdir</code> command simply adds the <code class="literal">new</code> directory to the existing <code class="literal">/tmp</code> directory. The second example creates directories as needed (subdirectories <code class="literal">a</code>, <code class="literal">b</code>, and <code class="literal">c</code>) to create the resulting <code class="literal">new</code> directory. The last command adds the <code class="literal">-m</code> option to set directory permissions as well.</p><p>You can <span class="strong"><strong>identify the file as a directory</strong></span> because the first character in the 10-character permission string for a directory is a <code class="literal">d</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>file /tmp/new</code></strong>
/tmp/new: directory
$ <strong class="userinput"><code>ls -ld /tmp/new</code></strong>
drwxr-xr-x  2 chris chris 4096 Sep  5 14:53  /tmp/new</pre><p>Note also that the execute bits (x) must be on, if you want people to be able to use the directory as their current directories.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_symbolic_and_hard_links"></a>Using Symbolic and Hard Links</h2></div></div></div><p>Instead
 of copying files and directories to different parts of the file system,
 links can be set up to access that same file from multiple locations. 
BSD supports both <span class="emphasis"><em>soft links</em></span> (usually called <span class="emphasis"><em>symbolic links</em></span>) and <span class="emphasis"><em>hard links</em></span>.<a id="IDX-CHP-4-0353" class="indexterm"></a><a id="IDX-CHP-4-0354" class="indexterm"></a><a id="IDX-CHP-4-0355" class="indexterm"></a><a id="IDX-CHP-4-0356" class="indexterm"></a><a id="IDX-CHP-4-0357" class="indexterm"></a><a id="IDX-CHP-4-0358" class="indexterm"></a><a id="IDX-CHP-4-0359" class="indexterm"></a><a id="IDX-CHP-4-0360" class="indexterm"></a><a id="IDX-CHP-4-0361" class="indexterm"></a><a id="IDX-CHP-4-0362" class="indexterm"></a><a id="IDX-CHP-4-0363" class="indexterm"></a><a id="IDX-CHP-4-0364" class="indexterm"></a><a id="IDX-CHP-4-0365" class="indexterm"></a></p><p>When you try to open a <span class="emphasis"><em>symbolic link</em></span>
 that points to a file or change to one that points to a directory, the 
command you run acts on the file or directory that is the target of that
 link. The target has its own set of permissions and ownership that you 
cannot see from the symbolic link. The symbolic link can exist on a 
different disk partition than the target. In fact, the symbolic link can
 exist, even if the target doesn't.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>When you use commands such as</em></span> <code class="literal">tar</code> <span class="emphasis"><em>to
 backup files that include symbolic links, there are ways of choosing 
whether or not the actual file the symbolic link points to is archived. 
If you do back up the actual file, restoring the file can cause the link
 to be overwritten (which may not be what you want). See the</em></span> <code class="literal">tar</code> <span class="emphasis"><em>man page for details on different ways of backing up symbolic links</em></span>.</p></div><p>A
 hard link can only be used on files (not directories) and is basically a
 way of giving multiple names to the same physical file. Every physical 
file has at least one hard link, which is commonly thought of as the 
file itself. Any additional names (hard links) that point to that single
 physical file must be on the same partition as the original target file
 (in fact, one way to tell that files are hard links is that they all 
have the same inode number). Changing permission, ownership, 
date/timestamp, or content of any hard link to a file results in all 
others being changed as well. However, deleting one link will not remove
 the file; it will continue to exist until the last link, or technically
 the last inode, to the file is deleted.</p><p>Here are some examples of using the <code class="literal">ln</code> command to <span class="strong"><strong>create hard and symbolic links</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>touch myfile</code></strong>
$ <strong class="userinput"><code>ln myfile myfile-hardlink</code></strong>
$ <strong class="userinput"><code>ln -s myfile myfile-symlink</code></strong></pre><pre class="programlisting">$ <strong class="userinput"><code>ls -li myfile*</code></strong>
292007 -rw-rw-r--  3 francois francois 0 Mar 25 00:07 myfile
292007 -rw-rw-r--  3 francois francois 0 Mar 25 00:07 myfile-hardlink
292008 lrwxr-xr-x  2 francois francois 6 Mar 25 00:09 myfile-symlink -&gt; myfile</pre><p>Note that after creating the hard and symbolic link files, we used the <span class="strong"><strong>ls -li</strong></span> command to list the results. The <code class="literal">-li</code> option shows the inodes associated with each file. You can see that <code class="literal">myfile</code> and <code class="literal">myfile-hardlink</code> both have the inode number of 292007 (signifying the exact same file on the hard disk). The <code class="literal">myfile-symlink</code>
 symbolic link has a different inode number. And although the hard link 
simply appears as a file (-), the symbolic link is identified as a link (<code class="literal">l</code>)
 with wide-open permissions. You won't know if you can access the file 
the symbolic link points to until you try it or list the link target.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_device_files"></a>Using Device Files</h2></div></div></div><p>When applications need to communicate with your computer's hardware, they direct data to <span class="emphasis"><em>device files</em></span>. By convention, device files are stored in the <code class="literal">/dev</code>
 directory. Historically, devices were generally divided into block 
devices (such as storage media) and character devices (such as serial 
ports and terminal devices). FreeBSD, however, uses only character 
devices to communicate with the hardware.<a id="IDX-CHP-4-0366" class="indexterm"></a><a id="IDX-CHP-4-0367" class="indexterm"></a><a id="IDX-CHP-4-0368" class="indexterm"></a><a id="IDX-CHP-4-0369" class="indexterm"></a><a id="IDX-CHP-4-0370" class="indexterm"></a><a id="IDX-CHP-4-0371" class="indexterm"></a><a id="IDX-CHP-4-0372" class="indexterm"></a><a id="IDX-CHP-4-0373" class="indexterm"></a><a id="IDX-CHP-4-0374" class="indexterm"></a><a id="IDX-CHP-4-0375" class="indexterm"></a><a id="IDX-CHP-4-0376" class="indexterm"></a><a id="IDX-CHP-4-0377" class="indexterm"></a><a id="IDX-CHP-4-0378" class="indexterm"></a><a id="IDX-CHP-4-0379" class="indexterm"></a></p><p>Here are <span class="strong"><strong>examples of device files</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -l /dev/*</code></strong>              <em class="replaceable"><code>List devices</code></em>
crw-r----- 1 root  operator  0,  94 Jan 29 19:12 acdO    <em class="replaceable"><code>CD drive</code></em>
crw-r----- 1 root  operator  0,  85 Jan 29 19:12 adO     <em class="replaceable"><code>Hard Drive</code></em>
crw--w---- 1 chris tty       0, 100 Jan 31 06:07 ttypO   <em class="replaceable"><code>Remote login terminal</code></em>
crw------- 1 chris tty       0,  60 Jan 30 07:18 ttyvO   <em class="replaceable"><code>First virtual terminal</code></em>
crw------- 1 root  wheel     0,  61 Jan 29 19:12 ttyv1   <em class="replaceable"><code>Second virtual terminal</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_named_pipes_and_sockets"></a>Using Named Pipes and Sockets</h2></div></div></div><p>When you want to allow one process to send information to another process, you can simply pipe (<code class="literal">|</code>)
 the output from one to the input of the other. However, to provide a 
presence in the file system from which a process can communicate with 
other processes, you can create <span class="emphasis"><em>named pipes</em></span> or <span class="emphasis"><em>sockets</em></span>.
 Named pipes are typically used for interprocess communication on the 
local system while sockets can be used for processes to communicate over
 a network.</p><p>Named pipes and sockets are often set up by applications in the <code class="literal">/tmp</code> directory. Here are some <span class="strong"><strong>examples of named pipes and sockets</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -l /tmp/.TV-chris/tvtimefifo-local /tmp/.X11-unix/X0</code></strong>
prw-------  1 chris chris 0 Sep 26  2007 /tmp/.TV-chris/tvtimefifo-local
srwx------  1 chris wheel 0 Sep  4 01:30 /tmp/fam-chris/fam-</pre><p>The first listing is a named pipe set up by a TV card player (note the <code class="literal">p</code> at the beginning indicating a named pipe). The second listing is a socket set up for interprocess communications.</p><p>To <span class="strong"><strong>create your own named pipe</strong></span>, use the <code class="literal">mkfifo</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>mkfifo mypipe</code></strong>
$ <strong class="userinput"><code>ls -l mypipe</code></strong>
prw-r--r--  1 chris chris 0 Sep 26 00:57 mypipe</pre><p>To find out what sockets are currently active on your system, use the <code class="literal">sockstat</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>sockstat</code></strong>
USER     COMMAND    PID   FD PROTO LOCAL ADDRESS     FOREIGN ADDRESS
chris    gnome-term 6514  3  stream -&gt; /tmp/.X11-unix/X0
chris    gnome-term 6514  10 stream -&gt; /tmp/.ICE-unix/2373
root     syslogd    557   4  dgram  /var/run/log
root     syslogd    557   5  dgram  /var/run/logpriv
root     devd       501   4  stream /var/run/devd.pipe</pre><p>Unless 
you are developing applications, you probably won't need to create named
 pipes or sockets. Another way to find where named pipes and sockets 
exist on your system is to use the <code class="literal">-type</code> option to the <code class="literal">find</code> command, as described later in this chapter.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="setting_file_and_directory_permissions"></a>Setting File and Directory Permissions</h1></div></div></div><p>The
 ability to access files, run commands, and change to a directory can be
 restricted with permission settings for user, group, and other users. 
When you do a long list (<code class="literal">ls -l</code>) of files 
and directories, the beginning 10 characters shown indicate what the 
item is (file, directory, character device, and so on) along with 
whether or not the item can be read, written, or executed. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#read_comma_write_comma_and_execute_permi" title="Figure 4-1. Read, write, and execute permissions are set for files and directories.">Figure 4-1</a> illustrates the meaning of those 10 characters.<a id="IDX-CHP-4-0380" class="indexterm"></a><a id="IDX-CHP-4-0381" class="indexterm"></a><a id="IDX-CHP-4-0382" class="indexterm"></a><a id="IDX-CHP-4-0383" class="indexterm"></a><a id="IDX-CHP-4-0384" class="indexterm"></a></p><div class="figure"><a id="read_comma_write_comma_and_execute_permi"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/0401.png" alt="Read, write, and execute permissions are set for files and directories." height="130"></div></div><p class="title"><strong>Figure 4-1. Read, write, and execute permissions are set for files and directories.</strong></p></div><p>To follow along with examples in this section, create a directory called <code class="literal">/tmp/test</code> and a file called <code class="literal">/tmp/test/hello.txt</code>. Then do a long listing of those two items, as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>mkdir /tmp/test</code></strong>
$ <strong class="userinput"><code>echo "some text" &gt; /tmp/test/hello.txt</code></strong>
$ <strong class="userinput"><code>ls -ld /tmp/test/ /tmp/test/hello.txt</code></strong>
drwxrwxr-x  2 francois wheel 4096 Mar 21 13:11 /tmp/test
-rw-r--r--  2 francois wheel   10 Mar 21 13:11 /tmp/test/hello.txt</pre><p>After creating the directory and file, the first character of the long listing shows <code class="literal">/tmp/test</code> as a directory (<code class="literal">d</code>) and <code class="literal">hello.txt</code> as a file (<code class="literal">-</code>). Other types of files available in BSD that would appear as the first character include character devices (<code class="literal">c</code>), block devices (<code class="literal">b</code>) or symbolic links (<code class="literal">l</code>), named pipes (<code class="literal">p</code>), and sockets (<code class="literal">s</code>).</p><p>The next nine characters represent the permissions set on the file and directory. The first rwx indicates that the owner (<code class="literal">francois</code>) has read, write, and execute permissions on the directory. Likewise, the group wheel has the same permission (<code class="literal">rwx</code>). Then all other users have only read and execute permission (<code class="literal">r-x</code>); the dash indicates the missing write permission. For the <code class="literal">hello.txt</code> file, the user and group have read permission (<code class="literal">r--</code>) and others have read permission (r--).<a id="IDX-CHP-4-0385" class="indexterm"></a></p><p>When you set out to change permissions, each permission can be represented by an octal number (where read is <code class="literal">4</code>, write is <code class="literal">2</code>, and execute is <code class="literal">1</code>) or a letter (<code class="literal">rwx</code>).
 Generally speaking, read permission lets you view the contents of the 
directory, write lets you change (add or modify) the contents of the 
directory, and execute lets you change to (in other words, access) the 
directory.</p><p>If you don't like the permissions you see on files or directories you own, you can change those permissions using the <code class="literal">chmod</code> command.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="changing_permissions_with_chmod"></a>Changing Permissions with chmod</h2></div></div></div><p>The <code class="literal">chmod</code> command lets you <span class="strong"><strong>change the access permissions of files and directories</strong></span>. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#changing_directory_and_file_access_permi" title="Table 4-1. Changing Directory and File Access Permission">Table 4-1</a> shows several <code class="literal">chmod</code> command lines and how access to the directory or file changes.<a id="IDX-CHP-4-0386" class="indexterm"></a><a id="IDX-CHP-4-0387" class="indexterm"></a><a id="IDX-CHP-4-0388" class="indexterm"></a><a id="IDX-CHP-4-0389" class="indexterm"></a><a id="IDX-CHP-4-0390" class="indexterm"></a><a id="IDX-CHP-4-0391" class="indexterm"></a><a id="IDX-CHP-4-0392" class="indexterm"></a><a id="IDX-CHP-4-0393" class="indexterm"></a><a id="IDX-CHP-4-0394" class="indexterm"></a><a id="IDX-CHP-4-0395" class="indexterm"></a></p><div class="table"><a id="changing_directory_and_file_access_permi"></a><p class="title"><strong>Table 4-1. Changing Directory and File Access Permission</strong></p><div class="table-contents">

chmod command (octal or letters) | Original Permission | New Permission | Description
-- | -- | -- | --
chmod 0700 | any | drwx------ | The  directory's owner can read or write files in that directory as well as  change to it. All other users (except root) have no access.
chmod 0711 | any | drwx--x--x | Same  for owner. All others can change to directory, but not view or change  files in the directory. This can be useful for server hardening, where  you prevent someone from listing directory contents, but allow access to  a file in the directory if someone already knows it's there.
chmod go+r chmod 0777 | drwx------ | drwxr--r-- | Adding  read permission to a directory may not give desired results. Without  execute on, others can't view the contents of any files in that  directory.
chmod a=rwx chmod 0000 | any | drwxrwxrwx | All permissions are wide open.
chmod a-rwx | any | d--------- | All  permissions are closed. Good to protect a directory from errant  changes. However, backup programs that run as non-root may fail to back  up the directory's contents.
chmod 666 | any | -rw-rw-rw- | Open read/write permissions completely on a file.
chmod go-rw | -rw-rw-rw- | -rw------- | Don't let anyone except owner view, change, or delete the file.
chmod 644 | any | -rw-r--r-- | Only the owner can change or delete the file, but all can view it.

</div></div><p>The
 first 0 in the mode line can usually be dropped (so you can use 777 
instead of 0777). That placeholder has special meaning. It is an octal 
digit that can be used on commands (executables) to indicate that the 
command can run as a set-UID program (4), run as a set-GID program (2), 
or become a <span class="emphasis"><em>sticky</em></span> program (1). 
With set-UID and set-GID, the command runs with the assigned user or 
group permissions (instead of running with permission of the user or 
group that launched the command).</p><div class="warning" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Warning</h3><p><span class="emphasis"><em>SUID
 should not be used on shell scripts. A shell script that is owned by 
the root user is vulnerable to being exploited, resulting in an attacker
 gaining access to a shell with root user permissions</em></span>.</p></div><p>Having the sticky bit on for a directory keeps users from removing or renaming files from that directory that they don't own (<code class="literal">/tmp</code>
 is an example). Given the right permission settings, however, users can
 change the contents of files they don't own in a sticky bit directory. 
The final permission character is <code class="literal">t</code> instead of <code class="literal">x</code>
 on a sticky directory. A command with sticky bit on used to cause the 
command to stay in memory, even while not being used. This is an old 
UNIX feature that is not supported in most modern BSD, UNIX, and Linux 
systems.</p><p>The <code class="literal">-R</code> option is a handy feature of the <code class="literal">chmod</code> command. With <code class="literal">-R</code>, you can <span class="strong"><strong>recursively change permissions of all files and directories starting from a point in the file system</strong></span>. Here are some examples:<a id="IDX-CHP-4-0396" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>chmod -R 700 /tmp/test</code></strong>   <em class="replaceable"><code>Open permission only to owner below /tmp/test</code></em>
# <strong class="userinput"><code>chmod -R 000 /tmp/test</code></strong>   <em class="replaceable"><code>Close all permissions below /tmp/test</code></em>
# <strong class="userinput"><code>chmod -R a+rwx /tmp/test</code></strong> <em class="replaceable"><code>Open all permissions to all below /tmp/test</code></em></pre><p>Note that the <code class="literal">-R</code> option is inclusive of the directory you indicate. So the permissions above, for example, would change for the <code class="literal">/tmp/test</code> directory itself, and not just for the files and directories below that directory.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="setting_the_umask"></a>Setting the umask</h2></div></div></div><p>Permissions
 given to a file or directory are assigned originally at the time that 
item is created. How those permissions are set is based on the user's 
current <span class="emphasis"><em>umask</em></span> value. Using the umask command, you can <span class="strong"><strong>set the permissions given to files and directories</strong></span> when you create them.<a id="IDX-CHP-4-0397" class="indexterm"></a><a id="IDX-CHP-4-0398" class="indexterm"></a><a id="IDX-CHP-4-0399" class="indexterm"></a><a id="IDX-CHP-4-0400" class="indexterm"></a><a id="IDX-CHP-4-0401" class="indexterm"></a><a id="IDX-CHP-4-0402" class="indexterm"></a><a id="IDX-CHP-4-0403" class="indexterm"></a><a id="IDX-CHP-4-0404" class="indexterm"></a><a id="IDX-CHP-4-0405" class="indexterm"></a><a id="IDX-CHP-4-0406" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>umask 0066</code></strong>    <em class="replaceable"><code>Make directories drwx--x--x and files -rw-------</code></em>
$ <strong class="userinput"><code>umask 0077</code></strong>    <em class="replaceable"><code>Make directories drwx------ and files -rw-------</code></em>
$ <strong class="userinput"><code>umask 0022</code></strong>    <em class="replaceable"><code>Make directories drwxr-xr-x and files -rw-r--r--</code></em>
$ <strong class="userinput"><code>umask 0777</code></strong>    <em class="replaceable"><code>Make directories d--------- and files ----------</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="changing_ownership"></a>Changing Ownership</h2></div></div></div><p>When
 you create a file or directory, your user account is assigned to that 
file or directory. So is your primary group. As root user, you can <span class="strong"><strong>change the ownership (user) and group assigned to a file to a different user or group</strong></span> using the <code class="literal">chown</code> and <code class="literal">chgrp</code> commands. Here are some examples:</p><pre class="programlisting"># <strong class="userinput"><code>chown chris test/</code></strong>          <em class="replaceable"><code>Change owner to chris</code></em>
# <strong class="userinput"><code>chown chris:market test/</code></strong>   <em class="replaceable"><code>Change owner to chris and group to market</code></em>
# <strong class="userinput"><code>chgrp market test/</code></strong>         <em class="replaceable"><code>Change group to market</code></em>
# <strong class="userinput"><code>chown -R chris test/</code></strong>       <em class="replaceable"><code>Change all files below test/ to owner chris</code></em></pre><p>The recursive option to chown (<code class="literal">-R</code>) just shown is useful if you need to change the ownership of an entire directory structure. As with <code class="literal">chmod</code>, using <code class="literal">chown</code> recursively changes permissions for the directory named, along with its contents. You might use <code class="literal">chown</code> recursively when a person leaves a company or stops using your web service. You can use <code class="literal">chown -R</code> to reassign their entire <code class="literal">/home</code> directory to a different user.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="traversing_the_file_system"></a>Traversing the File System</h1></div></div></div><p>Basic commands for changing directories (<code class="literal">cd</code>), checking the current directory (<code class="literal">pwd</code>) and listing directory content (<code class="literal">ls</code>)
 are well known to even casual shell users. So this section focuses on 
some less-common options to those commands, as well as other 
lesser-known features for moving around the file system. Here are some 
quick examples of <code class="literal">cd</code> for <span class="strong"><strong>moving around the file system</strong></span>:<a id="IDX-CHP-4-0407" class="indexterm"></a><a id="IDX-CHP-4-0408" class="indexterm"></a><a id="IDX-CHP-4-0409" class="indexterm"></a><a id="IDX-CHP-4-0410" class="indexterm"></a><a id="IDX-CHP-4-0411" class="indexterm"></a><a id="IDX-CHP-4-0412" class="indexterm"></a><a id="IDX-CHP-4-0413" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>cd</code></strong>                      <em class="replaceable"><code>Change to your home directory</code></em>
$ <strong class="userinput"><code>cd $HOME</code></strong>                <em class="replaceable"><code>Change to your home directory</code></em>
$ <strong class="userinput"><code>cd ~</code></strong>                    <em class="replaceable"><code>Change to your home directory</code></em>
$ <strong class="userinput"><code>cd ~francois</code></strong>            <em class="replaceable"><code>Change to francois' home directory</code></em>
$ <strong class="userinput"><code>cd -</code></strong>                    <em class="replaceable"><code>Change to previous working directory</code></em>
$ <strong class="userinput"><code>cd $OLDPWD</code></strong>              <em class="replaceable"><code>Change to previous working directory (bash shell)</code></em>
$ <strong class="userinput"><code>cd ~/public_html</code></strong>        <em class="replaceable"><code>Change to public_html in your home directory (if it</code></em>
<em class="replaceable"><code>exists)</code></em>
$ <strong class="userinput"><code>cd ..</code></strong>                   <em class="replaceable"><code>Change to parent of current directory</code></em>
$ <strong class="userinput"><code>cd /usr/bin</code></strong>             <em class="replaceable"><code>Change to usr/bin from root directory</code></em>
$ <strong class="userinput"><code>cd usr/bin</code></strong>              <em class="replaceable"><code>Change to usr/bin beneath current directory</code></em></pre><p>If you want to <span class="strong"><strong>find out what your current directory is</strong></span>, use <code class="literal">pwd</code> (print working directory):<a id="IDX-CHP-4-0414" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>pwd</code></strong>
/home/francois</pre><p>Creating <span class="emphasis"><em>symbolic links</em></span> is a way to access a file from other parts of the file system (see the section "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#using_symbolic_and_hard_links" title="Using Symbolic and Hard Links">Using Symbolic and Hard Links</a>"
 earlier in this chapter for more information on symbolic and hard 
links). However, symbolic links can cause some confusion about how 
parent directories are viewed. The following commands <span class="strong"><strong>create a symbolic link</strong></span> to the <code class="literal">/tmp</code> directory from your home directory and show how to tell where you are related to a linked directory:</p><pre class="programlisting">$ <strong class="userinput"><code>cd $HOME</code></strong>
$ <strong class="userinput"><code>ln -s /tmp tmp-link</code></strong>
$ <strong class="userinput"><code>ls -l tmp-link</code></strong>
lrwxrwxrwx 1 francois francois 13 Mar 24 12:41 tmp-link -&gt; /tmp
$ <strong class="userinput"><code>cd tmp-link/</code></strong>
$ <strong class="userinput"><code>pwd</code></strong>
/home/francois/tmp-link
$ <strong class="userinput"><code>pwd -P</code></strong>                  <em class="replaceable"><code>Show the permanent location</code></em>
/tmp
$ <strong class="userinput"><code>pwd -L</code></strong>                  <em class="replaceable"><code>Show the link location</code></em>
/home/francois/tmp-link
$ <strong class="userinput"><code>cd -L ..</code></strong>                <em class="replaceable"><code>Go to the parent of the link location</code></em>
$ <strong class="userinput"><code>pwd</code></strong>
/home/francois
$ <strong class="userinput"><code>cd tmp-link</code></strong>
$ <strong class="userinput"><code>cd -P ..</code></strong>                <em class="replaceable"><code>Go to the parent of the permanent location</code></em>
$ <strong class="userinput"><code>pwd</code></strong>
/</pre><p>Using the <code class="literal">-P</code> and <code class="literal">-L</code> options to <code class="literal">pwd</code> and <code class="literal">cd</code>, you can <span class="strong"><strong>work with symbolically linked directories in their permanent or link locations</strong></span>, respectively. For example, <code class="literal">cd -L ..</code> takes you up one level to your home directory whereas <code class="literal">cd -P ..</code> takes you up one level above the permanent directory (<code class="literal">/</code>). Likewise, the <code class="literal">-P</code> and <code class="literal">-L</code> options to <code class="literal">pwd</code> show permanent and link locations.<a id="IDX-CHP-4-0415" class="indexterm"></a></p><p>If you use the csh or <code class="literal">bash</code>
 shells, they can remember a list of working directories for you. Such a
 list can be useful if you want to return to previously visited 
directories. That list is organized in the form of a stack. Use <code class="literal">pushd</code> and <code class="literal">popd</code> to <span class="strong"><strong>add and remove directories</strong></span>.</p><pre class="programlisting">$ <strong class="userinput"><code>pwd</code></strong>
/home/francois
$ <strong class="userinput"><code>pushd /usr/share/man/</code></strong>
/usr/share/man ~
$ <strong class="userinput"><code>pushd /var/log/</code></strong>
/var/log /usr/share/man ~
$ <strong class="userinput"><code>dirs</code></strong>
/var/log /usr/share/man ~
$ <strong class="userinput"><code>dirs -v</code></strong>
 0  /var/log
 1  /usr/share/man
 2  ~
$ <strong class="userinput"><code>popd</code></strong>
/usr/share/man ~
$ <strong class="userinput"><code>pwd</code></strong>
/usr/share/man
$ <strong class="userinput"><code>popd</code></strong>
~
$ <strong class="userinput"><code>pwd</code></strong>
/home/francois</pre><p>The <code class="literal">dirs</code>, <code class="literal">pushd</code>, and <code class="literal">popd</code> commands can also be used to manipulate the order of directories on the stack. For example, <code class="literal">pushd −0</code> pushes the last directory on the stack to the top of the stack (making it the current directory). The <code class="literal">pushd −2</code> command pushes the third directory from the bottom of the stack to the top.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="copying_files"></a>Copying Files</h1></div></div></div><p>Provided
 you have write permission to the target directory, copying files and 
directories can be done with some fairly simple commands. The standard <code class="literal">cp</code> command will <span class="strong"><strong>copy a file to a new name or the same name in a new directory</strong></span>, with a new timestamp associated with the new file. Other options to <code class="literal">cp</code> let you retain date/timestamps, copy recursively, and prompt before overwriting. Here are some examples:<a id="IDX-CHP-4-0416" class="indexterm"></a><a id="IDX-CHP-4-0417" class="indexterm"></a><a id="IDX-CHP-4-0418" class="indexterm"></a><a id="IDX-CHP-4-0419" class="indexterm"></a><a id="IDX-CHP-4-0420" class="indexterm"></a><a id="IDX-CHP-4-0421" class="indexterm"></a><a id="IDX-CHP-4-0422" class="indexterm"></a><a id="IDX-CHP-4-0423" class="indexterm"></a><a id="IDX-CHP-4-0424" class="indexterm"></a><a id="IDX-CHP-4-0425" class="indexterm"></a><a id="IDX-CHP-4-0426" class="indexterm"></a><a id="IDX-CHP-4-0427" class="indexterm"></a><a id="IDX-CHP-4-0428" class="indexterm"></a><a id="IDX-CHP-4-0429" class="indexterm"></a><a id="IDX-CHP-4-0430" class="indexterm"></a><a id="IDX-CHP-4-0431" class="indexterm"></a><a id="IDX-CHP-4-0432" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>cd ; mkdir public_html ; touch index.html</code></strong>
# <strong class="userinput"><code>cp -i index.html public_html/</code></strong>             <em class="replaceable"><code>Copy with new timestamp</code></em>
# <strong class="userinput"><code>cp -il index.html public_html/</code></strong>            <em class="replaceable"><code>Create hard link instead of copy</code></em>
# <strong class="userinput"><code>cp -Rv public_html/ /mnt/usb/</code></strong>             <em class="replaceable"><code>Copy all files recursively (with</code></em>
<em class="replaceable"><code>verbose)</code></em></pre><p>The above examples show ways of copying files related to a personal web server. In the first <code class="literal">cp</code> example above, if an <code class="literal">index.html</code> file exists in <code class="literal">public_html</code>, you are prompted before overwriting it with the new file. In the next example, the <code class="literal">index.html</code> file is hard-linked to a file of the same name in the <code class="literal">public_html</code>
 directory. In that case, because both hard links point to the same 
file, editing the file from either location will change the contents of 
the file in both locations. (The link can only be done if <code class="literal">public_html/</code> and your home directory are in the same file system.)</p><p>The <code class="literal">cp -Rv</code> command copies all files below the <code class="literal">public_html/</code>
 directory, updating ownership and permission settings to match those of
 the user running the command. It also uses current date- and 
timestamps. If, for example, <code class="literal">/mnt/usb</code> represented a USB flash drive, that command would be a way to copy the contents of your personal web server to that drive.</p><p>The <code class="literal">dd</code> command is another way to <span class="strong"><strong>copy data</strong></span>.
 This command is very powerful because on BSD systems, everything is a 
file, including hardware peripherals. Here is an example:<a id="IDX-CHP-4-0433" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>dd if=/dev/zero of=/tmp/mynullfile count=1</code></strong>
1+0 records in
1+0 records out
512 bytes transferred in 0.000253 sees (2022113 bytes/sec)</pre><p><code class="literal">/dev/zero</code> is a special file that generates null characters. In the example just shown, the <code class="literal">dd</code> command takes <code class="literal">/dev/zero</code> as input file and outputs to <code class="literal">/tmp/mynullfile</code>.
 The count is the number of blocks. By default, a block is 512 bytes. 
The result is a 512-bytes long file full of null characters. You could 
use <code class="literal">less</code> or <code class="literal">vi</code> to view the contents of the file. However, a better tool to view the file would be the <code class="literal">od</code> (Octal Dump) command:</p><pre class="programlisting">$ <strong class="userinput"><code>od -vt x1 /tmp/mynullfile</code></strong>       <em class="replaceable"><code>View an octal dump of a file</code></em></pre><p>Here's another example of the <code class="literal">dd</code> command. This time, we set the block size to 2 bytes and copied 10 blocks (20 bytes):</p><pre class="programlisting">$ <strong class="userinput"><code>dd if=/dev/zero of=/tmp/mynullfile count=10 bs=2</code></strong>
10+0 records in
10+0 records out
20 bytes transferred in 0.000367 sees (54507 bytes/sec)</pre><div class="warning" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Warning</h3><p><span class="emphasis"><em>The
 following dd commands overwrite the contents of your disk partitions. 
To be on the safe side, examples show data being written to USB drives. 
That's so you could use something like a USB memory stick, which we 
presume can be overwritten without harming the contents of your hard 
drives. Don't try these commands if you have any confusion about the 
devices you are dealing with</em></span>.<a id="IDX-CHP-4-0434" class="indexterm"></a></p></div><p>The following command line <span class="strong"><strong>clones the first partition of the second IDE drive</strong></span>
 to the first USB drive. This can be useful for backing up a small 
partition to a USB memory stick. (Warning, the following command 
overwrites the contents of your USB drive.)</p><pre class="programlisting"># <strong class="userinput"><code>dd if=/dev/adls1 of=/dev/da0s1</code></strong></pre><p>The next example <span class="strong"><strong>makes a compressed backup</strong></span>
 of the first partition of the primary master IDE drive. Typically the 
partition should be unmounted before a backup such as this.</p><pre class="programlisting"># <strong class="userinput"><code>umount /dev/daOs1</code></strong>
# <strong class="userinput"><code>dd if=/dev/daOs1 | gzip &gt; bootpart.gz</code></strong></pre><p>The following command copies a boot image (<code class="literal">diskboot.img</code>) to your USB flash drive (assuming the drive appears as <code class="literal">/dev/daO</code>):</p><pre class="programlisting"># <strong class="userinput"><code>dd if=diskboot.img of=/dev/daO</code></strong></pre><p>This example copies the Master Boot Record from the second IDE hard drive to a file named <code class="literal">mymbrfile:</code></p><pre class="programlisting"># <strong class="userinput"><code>dd if=/dev/ad1s1 of=mymbrfile bs=512 count=1</code></strong></pre><p>If you add the dd_rescue program to your BSD system (<code class="literal">pkg_add -r dd_rescue</code>) you can create an ISO image with a command that is similar to <code class="literal">dd</code> but has many options and much more verbose feedback:</p><pre class="programlisting"># <strong class="userinput"><code>dd_rescue /dev/acdO myimage.iso</code></strong>
dd_rescue: (info): ipos:    139264.Ok, opos:    139264.0k, xferd:
139264.0k8.Ok
                   errs:            0, errxfer:      0.0k, succxfer:
139264.Ok
             +curr.rate:     6702kB/s, avg.rate: 8312kB/s, avg.load: 16.6%</pre></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="changing_file_attributes"></a>Changing File Attributes</h1></div></div></div><p>Files
 and directories in BSD file systems have read, write, and execute 
permissions associated with user, group, and others. However, there are 
also other attributes that can be attached to files and directories that
 are specific to certain file system types.<a id="IDX-CHP-4-0435" class="indexterm"></a><a id="IDX-CHP-4-0436" class="indexterm"></a><a id="IDX-CHP-4-0437" class="indexterm"></a><a id="IDX-CHP-4-0438" class="indexterm"></a><a id="IDX-CHP-4-0439" class="indexterm"></a><a id="IDX-CHP-4-0440" class="indexterm"></a><a id="IDX-CHP-4-0441" class="indexterm"></a><a id="IDX-CHP-4-0442" class="indexterm"></a><a id="IDX-CHP-4-0443" class="indexterm"></a><a id="IDX-CHP-4-0444" class="indexterm"></a><a id="IDX-CHP-4-0445" class="indexterm"></a><a id="IDX-CHP-4-0446" class="indexterm"></a></p><p>If
 you have added ext2 or ext3 file systems to your BSD system (possibly 
for Linux compatibility) you have special attributes that you may choose
 to use. Tools for creating and working with ext2 and ext3 file systems 
are available in FreeBSD from the e2fsprogs package (<code class="literal">pkg_add -r e2fsprogs</code>). See <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html" title="Chapter 7. Administering File Systems">Chapter 7</a> for information on creating and using ext2 and ext3 file systems.<a id="IDX-CHP-4-0447" class="indexterm"></a></p><p>You can <span class="strong"><strong>list ext2/ext3 attributes</strong></span> with the <code class="literal">lsattr</code> command. Most attributes are obscure and not turned on by default. Here's an example of using <code class="literal">lsattr</code> to see some files' attributes:</p><pre class="programlisting"># <strong class="userinput"><code>lsattr /mnt/usb/*</code></strong>
------------- /mnt/usb/01.txt
------------- /mnt/usb/02.txt
------------- /mnt/usb/03.txt
------------- /mnt/usb/04.txt
$ <strong class="userinput"><code>lsattr -aR /tmp/ | less</code></strong>       <em class="replaceable"><code>Recursively list all /tmp attributes</code></em></pre><p>The dashes represent 13 ext2/ext3 attributes that can be set. None are on by default. Those attributes are the following: <code class="literal">a</code> (append only), <code class="literal">c</code> (compressed), <code class="literal">d</code> (no dump), <code class="literal">i</code> (immutable), <code class="literal">j</code> (data journaling), <code class="literal">s</code> (secure deletion), <code class="literal">t</code> (no tail-merging), <code class="literal">u</code> (undeletable), <code class="literal">A</code> (no atime updates), <code class="literal">D</code> (synchronous directory updates), <code class="literal">S</code> (synchronous updates), and <code class="literal">T</code> (top of directory hierarchy). You can <span class="strong"><strong>change these attributes</strong></span> using the <code class="literal">chattr</code> command. Here are some examples:</p><pre class="programlisting"># <strong class="userinput"><code>chattr +i /mnt/usb/Ol.txt</code></strong>
$ <strong class="userinput"><code>chattr +a /mnt/usb/02.txt</code></strong>
$ <strong class="userinput"><code>chattr +d /mnt/usb/03.txt</code></strong>
$ <strong class="userinput"><code>lsattr /mnt/usb/*.txt</code></strong>
----i-------- /mnt/usb/01.txt
-----a------- /mnt/usb/02.txt
------d------- /mnt/usb/03.txt</pre><p>As shown in the preceding example, with the <code class="literal">+i</code> option set, the <code class="literal">01.txt</code>
 file becomes immutable, meaning that it can't be deleted, renamed, 
changed, or have a link created to it. Here, this prevents any arbitrary
 changes to that file. (The root user can't even remove an immutable 
file without agreeing to override the <code class="literal">i</code> attribute.) With <code class="literal">+a</code> set, a file can only be appended to and not deleted. If you use the <code class="literal">dump</code> command to back up your ext2/ext3 file systems, the <code class="literal">+d</code> option can prevent selected files from being backed up.</p><p>To <span class="strong"><strong>remove an attribute</strong></span> with <code class="literal">chatter</code>, use the minus sign (<code class="literal">-</code>). For example:</p><pre class="programlisting"># <strong class="userinput"><code>chattr -i /mnt/usb/01.txt</code></strong></pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Crackers who successfully break into a machine will often replace some system binaries (such as</em></span> <code class="literal">ls</code> <span class="emphasis"><em>or</em></span> <code class="literal">ps</code> <span class="emphasis"><em>)
 with corrupt versions and make them immutable. It's a good idea to 
occasionally check the attributes set for your executables (in</em></span> <code class="literal">/bin, /usr/bin, /sbin</code>, <span class="emphasis"><em>and</em></span> <code class="literal">/usr/sbin</code>, <span class="emphasis"><em>for example)</em></span>.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="searching_for_files"></a>Searching for Files</h1></div></div></div><p>Your BSD system can be configured to keep a database of all the files in the file system (with a few exceptions defined in <code class="literal">/etc/locate.rc</code>) by periodically running the <code class="literal">/usr/libexec/locate.updatedb</code> script. The <code class="literal">locate</code>
 command enables you to search that database. The results come back 
instantly, since the database is searched and not the actual file 
system. Before <code class="literal">locate</code> was available, most BSD users ran the <code class="literal">find</code> command to find files in the file system. Both <code class="literal">locate</code> and <code class="literal">find</code> are covered here.<a id="IDX-CHP-4-0448" class="indexterm"></a><a id="IDX-CHP-4-0449" class="indexterm"></a><a id="IDX-CHP-4-0450" class="indexterm"></a><a id="IDX-CHP-4-0451" class="indexterm"></a><a id="IDX-CHP-4-0452" class="indexterm"></a><a id="IDX-CHP-4-0453" class="indexterm"></a><a id="IDX-CHP-4-0454" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="generating_the_locate_database"></a>Generating the locate Database</h2></div></div></div><p>You can generate the locate database by running the following script:</p><pre class="programlisting">$ <strong class="userinput"><code>/usr/libexec/locate.updatedb</code></strong></pre><p>Note
 that by running this script as a regular user, the database will only 
include files that are accessible to all users, as well as that user in 
particular. You can run this script as root user to gather all files on 
your computer. But that could pose a security risk by allowing non-root 
users to see files you might otherwise want hidden from their sites.</p><p>After you run the <code class="literal">locate.updatedb</code> script, the <code class="literal">/var/db/locate.database</code> is created. You could add that script to a cron job to run periodically. You are now ready to use the <code class="literal">locate</code> command to search for files.<a id="IDX-CHP-4-0455" class="indexterm"></a></p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="finding_files_with_locate"></a>Finding Files with locate</h2></div></div></div><p>Because the database contains the name of every node in the file system, and not just commands, you can use <code class="literal">locate</code> to <span class="strong"><strong>find commands, devices, man pages, data file or anything else identified by a name</strong></span> in the file system. Here is an example:<a id="IDX-CHP-4-0456" class="indexterm"></a><a id="IDX-CHP-4-0457" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>locate atapifd</code></strong>
...
/boot/kernel/atapifd.ko
...</pre><p>The above example found the atapi.ko kernel module. <code class="literal">locate</code> is case sensitive unless you use the <code class="literal">-i</code> option. Here's an example:</p><pre class="programlisting">$ <strong class="userinput"><code>locate -i ImageMagick-6</code></strong>
/usr/local/share/ImageMagick-6.3.6
/usr/local/share/ImageMagick-6.3.6/ChangeLog
...</pre><p>Here are some examples using <code class="literal">locate</code> with regular expressions and with output limits:</p><pre class="programlisting">$ <strong class="userinput"><code>locate *atapi*ko</code></strong>         <em class="replaceable"><code>Locate files with atapi and ko in the name</code></em>
...
/boot/kernel/atapicam.ko
/boot/kernel/atapicd.ko
/boot/kernel/atapifd.ko
/boot/kernel/atapist.ko
$ <strong class="userinput"><code>locate -l 5 kernel</code></strong>      <em class="replaceable"><code>Limit number of files found to five</code></em>
/boot/kernel
/boot/kernel/3dfx.ko
/boot/kernel/3dfx_linux.ko
/boot/kernel/aac.ko
/boot/kernel/aac_linux.ko
locate: [show only 5 lines]</pre><p>You can find information about the location and size of the locate database as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>locate -S</code></strong>
Database: /var/db/locate.database
Compression: Front: 21.64%, Bigram: 61.00%, Total: 15.57%
Filenames: 276585, Characters: 13071602, Database size: 2035326
Bigram characters: 793708, Integers: 9379, 8-Bit characters: 0</pre><p>To <span class="strong"><strong>update the locate database immediately</strong></span>, run the <code class="literal">locate.updatedb</code> command again manually:</p><pre class="programlisting">$ <strong class="userinput"><code>/usr/libexec/locate.updatedb</code></strong></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="locating_files_with_find"></a>Locating Files with find</h2></div></div></div><p>Before the days of <code class="literal">locate</code>, the way to find files was with the <code class="literal">find</code> command. Although <code class="literal">locate</code> will come up with a file faster, <code class="literal">find</code> has many other powerful options for finding files based on attributes other than the name.<a id="IDX-CHP-4-0458" class="indexterm"></a><a id="IDX-CHP-4-0459" class="indexterm"></a><a id="IDX-CHP-4-0460" class="indexterm"></a><a id="IDX-CHP-4-0461" class="indexterm"></a><a id="IDX-CHP-4-0462" class="indexterm"></a><a id="IDX-CHP-4-0463" class="indexterm"></a><a id="IDX-CHP-4-0464" class="indexterm"></a><a id="IDX-CHP-4-0465" class="indexterm"></a><a id="IDX-CHP-4-0466" class="indexterm"></a><a id="IDX-CHP-4-0467" class="indexterm"></a><a id="IDX-CHP-4-0468" class="indexterm"></a><a id="IDX-CHP-4-0469" class="indexterm"></a><a id="IDX-CHP-4-0470" class="indexterm"></a><a id="IDX-CHP-4-0471" class="indexterm"></a><a id="IDX-CHP-4-0472" class="indexterm"></a><a id="IDX-CHP-4-0473" class="indexterm"></a><a id="IDX-CHP-4-0474" class="indexterm"></a><a id="IDX-CHP-4-0475" class="indexterm"></a><a id="IDX-CHP-4-0476" class="indexterm"></a><a id="IDX-CHP-4-0477" class="indexterm"></a><a id="IDX-CHP-4-0478" class="indexterm"></a><a id="IDX-CHP-4-0479" class="indexterm"></a></p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Searching
 the entire file system can take a long time to complete. Before 
searching the whole file system, consider searching a subset of the file
 system or excluding certain directories or remotely mounted file 
systems</em></span>.</p></div><p>This example searches the root file system (<code class="literal">/</code>) recursively for files named <code class="literal">wlan_wep.ko:</code></p><pre class="programlisting">$ <strong class="userinput"><code>find / -name "wlan_wep.ko" -print</code></strong>
find: /tmp/fam-root: Permission denied
find: /usr/local/etc/samba: Permission denied
/usr/share/man/man4/wlan_wep.4.gz
/usr/share/man/cat4/wlan_wep.4.gz
/boot/kernel/wlan_wep.ko</pre><p>Running find as a normal user can result in long lists of <code class="literal">Permission denied</code> as <code class="literal">find</code> tries to enter a directory you do not have permissions to. You can <span class="strong"><strong>filter out the inaccessible directories</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>find / -name wlan_wep.ko 2&gt;&amp;1 | grep -v "Permission denied"</code></strong></pre><p>Or <span class="strong"><strong>send all errors to the /dev/null</strong></span> bit bucket:</p><pre class="programlisting">$ <strong class="userinput"><code>find / -name wlan_wep.ko 2&gt; /dev/null</code></strong></pre><p>Because searches with <code class="literal">find</code> are case sensitive and must match the name exactly (<code class="literal">wlan_wep.ko</code> won't match other instances of <code class="literal">wlan_wep</code>), you can <span class="strong"><strong>use regular expressions to make your searches more inclusive</strong></span>. Here's an example:</p><pre class="programlisting">$ <strong class="userinput"><code>find / -name 'wlan_wep*' 2&gt; /dev/null</code></strong>
/boot/kernel/wlan_wep.ko
/boot/GENERIC/wlan_wep.ko
/usr/share/man/man4/wlan_wep.4.gz
...</pre><p>You can also <span class="strong"><strong>find files based on timestamps</strong></span>. This command line finds files in <code class="literal">/usr/bin/</code> that have been accessed in the past two minutes:</p><pre class="programlisting">$ <strong class="userinput"><code>find /usr/bin/ -amin −2</code></strong>
/usr/bin/
/usr/bin/find</pre><p>This <span class="strong"><strong>finds files that have not been accessed</strong></span> in <code class="literal">/home/chris</code> for over 60 days:</p><pre class="programlisting">$ <strong class="userinput"><code>find /home/chris/ -atime +60</code></strong></pre><p>Use the <code class="literal">-type d</code> option to <span class="strong"><strong>find directories</strong></span>. The following command line finds all directories under <code class="literal">/etc</code> and redirects stderr to the bit bucket (<code class="literal">/dev/null</code>):</p><pre class="programlisting">$ <strong class="userinput"><code>find /etc -type d -print 2&gt; /dev/null</code></strong></pre><p>This command line finds files in <code class="literal">/sbin</code> with permissions that match 555:</p><pre class="programlisting">$ <strong class="userinput"><code>find /sbin/ -perm 555</code></strong>
/sbin/adjkerntz
/sbin/ataeontrol
...</pre><p>The <code class="literal">exec</code> option to <code class="literal">find</code> is very powerful, because it lets you <span class="strong"><strong>act on the files found with the find command</strong></span>. The following command finds all the files in <code class="literal">/var</code> owned by the user <code class="literal">francois</code> (must be a valid user) and executes the <code class="literal">ls -l</code> command on each one:</p><pre class="programlisting">$ <strong class="userinput"><code>find /var -user francois -exec ls -l {} \;</code></strong></pre><p>An alternative to the <code class="literal">find</code> command's <code class="literal">exec</code> option is <code class="literal">xargs</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>find /var -user francois | xargs ls -l</code></strong></pre><p>There are big differences on how the two commands just shown operate, leading to very different performance. The <code class="literal">find -exec</code> spawns the command <code class="literal">ls</code> for each result it finds. The <code class="literal">xargs</code> command works more efficiently by passing many results as input to a single <code class="literal">ls</code> command.</p><p>To <span class="strong"><strong>negate a search criterion</strong></span>, place an exclamation point (<code class="literal">!</code>)
 before that criterion. The next example finds all the files that are 
not owned by the group root and are regular files, and then does an <code class="literal">ls -l</code> on each:</p><pre class="programlisting">$ <strong class="userinput"><code>find / ! -group wheel -type f 2&gt; /dev/null | xargs ls -l</code></strong></pre><p>The next example finds the files in <code class="literal">/sbin</code> that are regular files and are not executable by others, then feeds them to an <code class="literal">ls -l</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>find /sbin/ -type f ! -perm o+x | xargs ls -l</code></strong></pre><p><span class="strong"><strong>Finding files by size</strong></span>
 is a great way to determine what is filling up your hard disks. The 
following command line finds all files that are greater than 10 MB (<code class="literal">+10M</code>), lists those files from largest to smallest (<code class="literal">ls -ls</code>) and directs that list to a file (<code class="literal">/tmp/bigfiles.txt</code>):<a id="IDX-CHP-4-0480" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>find / -xdev -size +10M | xargs ls -lS &gt; /tmp/bigfiles.txt</code></strong></pre><p>In this example, the <code class="literal">-xdev</code> option prevents any mounted file systems, besides the root file system, from being searched. This is a good way to keep the <code class="literal">find</code> command from searching special file systems (such as the <code class="literal">/proc</code> file system, if that is mounted) and any remotely mounted file systems, as well as other locally mounted file systems.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_other_commands_to_find_files"></a>Using Other Commands to Find Files</h2></div></div></div><p>Other commands for finding files include the <code class="literal">whereis</code> and <code class="literal">which</code> commands. Here are some examples of those commands:<a id="IDX-CHP-4-0481" class="indexterm"></a><a id="IDX-CHP-4-0482" class="indexterm"></a><a id="IDX-CHP-4-0483" class="indexterm"></a><a id="IDX-CHP-4-0484" class="indexterm"></a><a id="IDX-CHP-4-0485" class="indexterm"></a><a id="IDX-CHP-4-0486" class="indexterm"></a><a id="IDX-CHP-4-0487" class="indexterm"></a><a id="IDX-CHP-4-0488" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>whereis man</code></strong>
man: /usr/bin/man /usr/share/man/man1/man1.gz</pre><p>The <code class="literal">whereis</code> command is useful because it not only finds commands, it also <span class="strong"><strong>finds man pages and configuration files associated with a command</strong></span>. From the example of <code class="literal">whereis</code> for the word <code class="literal">man</code>, you can see the man executable, its configuration file, and the location of man pages for the <code class="literal">man</code> command. The <code class="literal">which</code> command is useful when you're looking for the actual location of an executable file in your PATH, as in this example:</p><pre class="programlisting">$ <strong class="userinput"><code>pkg_info -W 'which mkfs.ext2'</code></strong>
/usr/local/sbin/mkfs.ext2 was installed by package e2fsprogs-1.40.2_1</pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="finding_out_more_about_files"></a>Finding Out More About Files</h1></div></div></div><p>Now that you know how to find files, you can get more information about those files. Using less-common options to the <code class="literal">ls</code> command lets you list information about a file that you won't see when you run <code class="literal">ls</code> without options. Commands such as <code class="literal">file</code> help you identify a file's type. With <code class="literal">md5sum</code> and <code class="literal">sha1sum</code>, you can verify the validity of a file.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="listing_files"></a>Listing Files</h2></div></div></div><p>Although you are probably quite familiar with the <code class="literal">ls</code> command, you may not be familiar with many of the useful options for <code class="literal">ls</code> that can help you find out a lot about the files on your system. Here are some examples of <span class="strong"><strong>using ls to display long lists</strong></span> (<code class="literal">-l</code>) of files and directories:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -l</code></strong>     <em class="replaceable"><code>Files and directories in current directory</code></em>
$ <strong class="userinput"><code>ls -la</code></strong>    <em class="replaceable"><code>Includes files/directories beginning with dot (.)</code></em>
$ <strong class="userinput"><code>ls -lt</code></strong>    <em class="replaceable"><code>Orders files by time recently changed</code></em>
$ <strong class="userinput"><code>ls -lS</code></strong>    <em class="replaceable"><code>Orders files by size (largest first)</code></em>
$ <strong class="userinput"><code>ls -li</code></strong>    <em class="replaceable"><code>Lists the inode associated with each file</code></em>
$ <strong class="userinput"><code>ls -ln</code></strong>    <em class="replaceable"><code>List numeric user/group IDs, instead of names</code></em>
$ <strong class="userinput"><code>ls -lh</code></strong>    <em class="replaceable"><code>List file sizes in human-readable form (K, M, etc.)</code></em>
$ <strong class="userinput"><code>ls -lR</code></strong>    <em class="replaceable"><code>List files recursively, from current and subdirectories</code></em></pre><p>When you list files, there are also ways to <span class="strong"><strong>have different types of files appear differently</strong></span> in the listing:</p><pre class="programlisting">$ <strong class="userinput"><code>ls -F</code></strong>                <em class="replaceable"><code>Add a character to indicate file type</code></em>
BSD6.2@      BSD7/   memo.txt   pipefile|   script.sh*  xpid.socket=
$ <strong class="userinput"><code>ls -G</code></strong>                <em class="replaceable"><code>Show file types as different colors</code></em>
$ <strong class="userinput"><code>ls -C</code></strong>                <em class="replaceable"><code>Show files listing in columns</code></em></pre><p>In the <code class="literal">-F</code> example, the output shows several different file types. The <code class="literal">BSD6.2@</code> indicates a symbolic link to a directory <code class="literal">BSD7/</code> is a regular directory, <code class="literal">memo.txt</code> is a regular file (no extra character), <code class="literal">pipefile</code>| is a named pipe (created with <code class="literal">mkfifo</code>), <code class="literal">script.sh*</code> is an executable file, and <code class="literal">xpid.socket=</code> is a socket. The next two examples display different file types in different colors and list output in columns, respectively.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="verifying_files"></a>Verifying Files</h2></div></div></div><p>When
 files such as software packages and CD or DVD images are shared over 
the Internet, often a sha1sum or md5sum file is published with it. Those
 files contain checksums that can be used to make sure that the file you
 downloaded is exactly the one that the repository published.<a id="IDX-CHP-4-0489" class="indexterm"></a><a id="IDX-CHP-4-0490" class="indexterm"></a><a id="IDX-CHP-4-0491" class="indexterm"></a><a id="IDX-CHP-4-0492" class="indexterm"></a><a id="IDX-CHP-4-0493" class="indexterm"></a><a id="IDX-CHP-4-0494" class="indexterm"></a><a id="IDX-CHP-4-0495" class="indexterm"></a></p><p>The following are examples of downloading an ISO image file, then using the md5 and <code class="literal">sha256</code> commands to <span class="strong"><strong>verify checksums of the file</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -c</code></strong>
<strong class="userinput"><code>ftp://ftp.freebsd.org/pub/FreeBSD/releases/i386/ISO-IMAGES/6.3/6.3-RELEASE-i386-</code></strong>
<strong class="userinput"><code>disc1.iso</code></strong>
$ <strong class="userinput"><code>md5 6.3-RELEASE-i386-disc1.iso</code></strong>
MD5 (6.3-RELEASE-i386-disc1.iso) =
      cdb0dfa4b2db3e4c9cc19138f4fb2ada
$ <strong class="userinput"><code>sha256 6.3-RELEASE-i386-disc1.iso</code></strong>
SHA156 (6.3-RELEASE-i386-disc1.iso) =
      15081a56d184a18c7cc3a5c3cd0d7d5b7d9304c9cc1d5fc40d875b0fd3047721</pre><p>Which
 command you choose depends on whether the provider of the file you are 
checking distributed md5sum or sha1sum information. FreeBSD offers both 
md5 and sha1 files. For example, here is what the CHECKSUM.MD5 file for 
the FreeBSD 6.3 distribution looked like:</p><pre class="programlisting">MD5 (6.3-RELEASE-i386-bootonly.iso) = ab1db0ae643e8c12ddbe855f533b8fae
MD5 (6.3-RELEASE-i386-disc1.iso) = cdbOdfa4b2db3e4c9cc19138f4fb2ada
MD5 (6.3-RELEASE-i386-disc2.iso) = e73a3d9cf5f3bfbf07384ef0a93ae5d5
MD5 (6.3-RELEASE-i386-disc3.iso) = 123840107a5578ce22875c440d41f453
MD5 (6.3-RELEASE-i386-docs.iso) = 17aa87ccfb01f4453d8ce078874029ab</pre><p>With all the ISO files listed in this CHECKSUM.MD5 file contained in the current directory, you can <span class="strong"><strong>verify them all at once</strong></span> using the <code class="literal">-c</code> option and the Linux-compatible <code class="literal">md5sum</code> command. Here is an example:</p><pre class="programlisting">$ <strong class="userinput"><code>/usr/compat/linux/usr/bin/md5sum -c CHECKSUM.MD5</code></strong>
6.3-RELEASE-i386-bootonly.iso: OK
6.3-RELEASE-i386-disc1.ISO: OK
6.3-RELEASE-i386-disc2.iso: OK
6.3-RELEASE-i386-disc3.iso: OK
6.3-RELEASE-i386-docs.iso: OK</pre><p>To <span class="strong"><strong>verify only one of the files listed</strong></span> in the checksum file, you could do something like the following:</p><pre class="programlisting">$ <strong class="userinput"><code>grep bootonly CHECKSUM.MD5 | /usr/compat/linux/usr/bin/md5sum -c</code></strong>
6.3-RELEASE-i386-bootonly.iso: OK</pre><p>If you had a SHA1SUM file instead of an MD5SUM file to check against, you could use the <code class="literal">sha1sum</code> command in the same way. By combining the <code class="literal">find</code> command described earlier in this chapter with the <code class="literal">m5</code> command, you can verify any part of your file system. For example, here's how to <span class="strong"><strong>create an MD5 checksum for every file in the /etc directory</strong></span> so they can be checked later to see if any have changed:</p><pre class="programlisting"># <strong class="userinput"><code>find /etc -type f -exec md5 {} \; 2&gt;/dev/null &gt; /tmp/md5.list</code></strong></pre><p>The result of the previous command line is a <code class="literal">/tmp/md5.list</code> file that contains a 128-bit checksum for every file in the <code class="literal">/etc</code> directory. Later, you could type the following command to see if any of those files have changed:</p><pre class="programlisting"># <strong class="userinput"><code>cd /etc</code></strong>
# <strong class="userinput"><code>/usr/compat/linux/usr/bin/md5sum -c /tmp/md5.list | grep -v `OK`</code></strong>
./hosts.allow: FAILED
md5sum: WARNING: 1 of 1668 computed checksums did NOT match</pre><p>As you can see from the output only one file changed (<code class="literal">hosts.allow</code>). So the next step is to check the changed file and see if the changes to that file were intentional.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id3"></a>Summary</h1></div></div></div><p>There are dozens of commands for exploring and working with files in BSD. Commands such as <code class="literal">chmod</code> can change the permissions associated with a file, whereas commands that include <code class="literal">lsattr</code> and <code class="literal">chattr</code> can be used to list and change file attributes that are associated with ext2 and ext3 file system types.<a id="IDX-CHP-4-0496" class="indexterm"></a><a id="IDX-CHP-4-0497" class="indexterm"></a><a id="IDX-CHP-4-0498" class="indexterm"></a></p><p>To move around the file system, people use the <code class="literal">cd</code> command most often. However, to move repeatedly among the same directories, you can use the <code class="literal">pushd</code> and <code class="literal">popd</code> commands to work with a stack of directories.</p><p>Copying files is done with the <code class="literal">cp</code> command. However, the <code class="literal">dd</code>
 command can be used to copy files (such as disk images) from a device 
(such as a CD-ROM drive). For creating directories, you can use the <code class="literal">mkdir</code> command.</p><p>Instead
 of keeping multiple copies of a file around on the file system, you can
 use symbolic links and hard links to have multiple file names point to 
the same file or directory. Symbolic links can be anywhere in the file 
system, whereas hard links must exist on the same partition that the 
original file is on.</p><p>To search for files, BSD systems offer the <code class="literal">locate</code> and <code class="literal">find</code> commands. To verify the integrity of files you download from the Internet, you can use the <code class="literal">md5</code>, <code class="literal">sha256</code>, <code class="literal">md5sum</code>, and <code class="literal">sha1sum</code> commands.</p></div>IN THIS CHAPTER

Setting permissions

Traversing the file system

Creating and copying files

Using hard/symbolic links

Changing file attributes

Searching for files

Listing and verifying files

Everything in a BSD file system can be viewed as a file. This includes data files, directories, devices, named pipes, links, and other types of files. Associated with each file is a set of information that determines who can access the file and how they can access it. This chapter covers many commands for exploring and working with files.
Understanding File Types

Directories and regular files are by far the file types you will use most often. However, there are several other types of files you will encounter as you use BSD. From the command line, there are many ways you can create, find, and list different types of files.

Files that provide access to the hardware components on your computer are referred to as device files. There are character and block devices. There are hard links and soft links you can use to make the same file accessible from different locations. Less often used directly by regular users are named pipes and sockets, which provide access points for processes to communicate with each other.
Using Regular Files

Regular files consist of data files (documents, music, images, archives, and so on) and commands (binaries and scripts). You can determine the type of a file using the file command. In the following example, you change to the directory containing bash shell documentation and use file to view some of the file types in that directory:

$ cd /usr/local/share/doc/libogg
$ file *
framing.html:       HTML document text
ogg:                directory

rfc3533.txt:        ASCII English text
stream.png:         PNG image data, 592 × 37, 8-bit colormap, non-interlaced
   ...

The file command that was run shows document and image files of different formats, related to libogg. It can look inside the files and determine that a file contains text with HTML markup (used in web pages), plain text, or an image. There is even a subdirectory shown (ogg).

Creating regular files can be done by any application that can save its data. If you just want to create some blank files to start with, there are many ways to do that. Here are two examples:

$ touch /tmp/newfile.txt                           Create a blank file
$ cat /dev/null > /tmp/newfile2.txt                Create an empty file

Doing a long list on a file is another way to determine its file type. For example:

$ ls -l /tmp/newfile2.txt       List a file to see its type
-rw-rw-r--  1 chris chris 0 Sep 5 14:19 newfile2

A dash in the first character of the 10-character permission information (-rw-rw-r--) indicates that the item is a regular file. (Permissions are explained in the "[Setting File and Directory Permissions](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#setting_file_and_directory_permissions)" section later in this chapter.) Commands are also regular files, but are usually saved as executables. Here are some examples:

$ ls -l /usr/bin/apropos
-r-xr-xr-x  1 root wheel 2248 Jan 12 2007 /usr/bin/apropos
$ file /usr/bin/apropos
/usr/bin/apropos: Bourne shell script text executable
$ file /bin/ls
/bin/ls: ELF 32-bit LSB executable, Intel 80386, version 1 (FreeBSD), for
FreeBSD 6.3, dynamically linked (uses shared libs), stripped

You can see that the apropos command is executable by the x settings for owner, group, and others. By running file on apropos, you can see that it is a shell script. That's opposed to a binary executable, such as the ls command indicated above.
Using Directories

A directory is a container for files and subdirectories. Directories are set up in a hierarchy from the root (/) down to multiple subdirectories, each separated by a slash (/). Directories are called folders when you access them from graphical file managers.

To create new directories for storing your data, you can use the mkdir command. Here are examples of using mkdir to create directories in different ways:

$ mkdir /tmp/new          Create "new" directory in /tmp
$ mkdir -p /tmp/a/b/c/new Create parent directories as needed for "new"
$ mkdir -m 700 /tmp/new2  Create new2 with drwx------ permissions

The first mkdir command simply adds the new directory to the existing /tmp directory. The second example creates directories as needed (subdirectories a, b, and c) to create the resulting new directory. The last command adds the -m option to set directory permissions as well.

You can identify the file as a directory because the first character in the 10-character permission string for a directory is a d:

$ file /tmp/new
/tmp/new: directory
$ ls -ld /tmp/new
drwxr-xr-x  2 chris chris 4096 Sep  5 14:53  /tmp/new

Note also that the execute bits (x) must be on, if you want people to be able to use the directory as their current directories.
Using Symbolic and Hard Links

Instead of copying files and directories to different parts of the file system, links can be set up to access that same file from multiple locations. BSD supports both soft links (usually called symbolic links) and hard links.

When you try to open a symbolic link that points to a file or change to one that points to a directory, the command you run acts on the file or directory that is the target of that link. The target has its own set of permissions and ownership that you cannot see from the symbolic link. The symbolic link can exist on a different disk partition than the target. In fact, the symbolic link can exist, even if the target doesn't.
Note

When you use commands such as tar to backup files that include symbolic links, there are ways of choosing whether or not the actual file the symbolic link points to is archived. If you do back up the actual file, restoring the file can cause the link to be overwritten (which may not be what you want). See the tar man page for details on different ways of backing up symbolic links.

A hard link can only be used on files (not directories) and is basically a way of giving multiple names to the same physical file. Every physical file has at least one hard link, which is commonly thought of as the file itself. Any additional names (hard links) that point to that single physical file must be on the same partition as the original target file (in fact, one way to tell that files are hard links is that they all have the same inode number). Changing permission, ownership, date/timestamp, or content of any hard link to a file results in all others being changed as well. However, deleting one link will not remove the file; it will continue to exist until the last link, or technically the last inode, to the file is deleted.

Here are some examples of using the ln command to create hard and symbolic links:

$ touch myfile
$ ln myfile myfile-hardlink
$ ln -s myfile myfile-symlink

$ ls -li myfile*
292007 -rw-rw-r--  3 francois francois 0 Mar 25 00:07 myfile
292007 -rw-rw-r--  3 francois francois 0 Mar 25 00:07 myfile-hardlink
292008 lrwxr-xr-x  2 francois francois 6 Mar 25 00:09 myfile-symlink -> myfile

Note that after creating the hard and symbolic link files, we used the ls -li command to list the results. The -li option shows the inodes associated with each file. You can see that myfile and myfile-hardlink both have the inode number of 292007 (signifying the exact same file on the hard disk). The myfile-symlink symbolic link has a different inode number. And although the hard link simply appears as a file (-), the symbolic link is identified as a link (l) with wide-open permissions. You won't know if you can access the file the symbolic link points to until you try it or list the link target.
Using Device Files

When applications need to communicate with your computer's hardware, they direct data to device files. By convention, device files are stored in the /dev directory. Historically, devices were generally divided into block devices (such as storage media) and character devices (such as serial ports and terminal devices). FreeBSD, however, uses only character devices to communicate with the hardware.

Here are examples of device files:

$ ls -l /dev/*              List devices
crw-r----- 1 root  operator  0,  94 Jan 29 19:12 acdO    CD drive
crw-r----- 1 root  operator  0,  85 Jan 29 19:12 adO     Hard Drive
crw--w---- 1 chris tty       0, 100 Jan 31 06:07 ttypO   Remote login terminal
crw------- 1 chris tty       0,  60 Jan 30 07:18 ttyvO   First virtual terminal
crw------- 1 root  wheel     0,  61 Jan 29 19:12 ttyv1   Second virtual terminal

Using Named Pipes and Sockets

When you want to allow one process to send information to another process, you can simply pipe (|) the output from one to the input of the other. However, to provide a presence in the file system from which a process can communicate with other processes, you can create named pipes or sockets. Named pipes are typically used for interprocess communication on the local system while sockets can be used for processes to communicate over a network.

Named pipes and sockets are often set up by applications in the /tmp directory. Here are some examples of named pipes and sockets:

$ ls -l /tmp/.TV-chris/tvtimefifo-local /tmp/.X11-unix/X0
prw-------  1 chris chris 0 Sep 26  2007 /tmp/.TV-chris/tvtimefifo-local
srwx------  1 chris wheel 0 Sep  4 01:30 /tmp/fam-chris/fam-

The first listing is a named pipe set up by a TV card player (note the p at the beginning indicating a named pipe). The second listing is a socket set up for interprocess communications.

To create your own named pipe, use the mkfifo command as follows:

$ mkfifo mypipe
$ ls -l mypipe
prw-r--r--  1 chris chris 0 Sep 26 00:57 mypipe

To find out what sockets are currently active on your system, use the sockstat command as follows:

$ sockstat
USER     COMMAND    PID   FD PROTO LOCAL ADDRESS     FOREIGN ADDRESS
chris    gnome-term 6514  3  stream -> /tmp/.X11-unix/X0
chris    gnome-term 6514  10 stream -> /tmp/.ICE-unix/2373
root     syslogd    557   4  dgram  /var/run/log
root     syslogd    557   5  dgram  /var/run/logpriv
root     devd       501   4  stream /var/run/devd.pipe

Unless you are developing applications, you probably won't need to create named pipes or sockets. Another way to find where named pipes and sockets exist on your system is to use the -type option to the find command, as described later in this chapter.
Setting File and Directory Permissions

The ability to access files, run commands, and change to a directory can be restricted with permission settings for user, group, and other users. When you do a long list (ls -l) of files and directories, the beginning 10 characters shown indicate what the item is (file, directory, character device, and so on) along with whether or not the item can be read, written, or executed. [Figure 4-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#read_comma_write_comma_and_execute_permi) illustrates the meaning of those 10 characters.
Read, write, and execute permissions are set for files and directories.

Figure 4-1. Read, write, and execute permissions are set for files and directories.

To follow along with examples in this section, create a directory called /tmp/test and a file called /tmp/test/hello.txt. Then do a long listing of those two items, as follows:

$ mkdir /tmp/test
$ echo "some text" > /tmp/test/hello.txt
$ ls -ld /tmp/test/ /tmp/test/hello.txt
drwxrwxr-x  2 francois wheel 4096 Mar 21 13:11 /tmp/test
-rw-r--r--  2 francois wheel   10 Mar 21 13:11 /tmp/test/hello.txt

After creating the directory and file, the first character of the long listing shows /tmp/test as a directory (d) and hello.txt as a file (-). Other types of files available in BSD that would appear as the first character include character devices (c), block devices (b) or symbolic links (l), named pipes (p), and sockets (s).

The next nine characters represent the permissions set on the file and directory. The first rwx indicates that the owner (francois) has read, write, and execute permissions on the directory. Likewise, the group wheel has the same permission (rwx). Then all other users have only read and execute permission (r-x); the dash indicates the missing write permission. For the hello.txt file, the user and group have read permission (r--) and others have read permission (r--).

When you set out to change permissions, each permission can be represented by an octal number (where read is 4, write is 2, and execute is 1) or a letter (rwx). Generally speaking, read permission lets you view the contents of the directory, write lets you change (add or modify) the contents of the directory, and execute lets you change to (in other words, access) the directory.

If you don't like the permissions you see on files or directories you own, you can change those permissions using the chmod command.
Changing Permissions with chmod

The chmod command lets you change the access permissions of files and directories. [Table 4-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#changing_directory_and_file_access_permi) shows several chmod command lines and how access to the directory or file changes.

Table 4-1. Changing Directory and File Access Permission

chmod command (octal or letters)
	

Original Permission
	

New Permission
	

Description

chmod 0700
	

any
	

drwx------
	

The directory's owner can read or write files in that directory as well as change to it. All other users (except root) have no access.

chmod 0711
	

any
	

drwx--x--x
	

Same for owner. All others can change to directory, but not view or change files in the directory. This can be useful for server hardening, where you prevent someone from listing directory contents, but allow access to a file in the directory if someone already knows it's there.

chmod go+r chmod 0777
	

drwx------
	

drwxr--r--
	

Adding read permission to a directory may not give desired results. Without execute on, others can't view the contents of any files in that directory.

chmod a=rwx chmod 0000
	

any
	

drwxrwxrwx
	

All permissions are wide open.

chmod a-rwx
	

any
	

d---------
	

All permissions are closed. Good to protect a directory from errant changes. However, backup programs that run as non-root may fail to back up the directory's contents.

chmod 666
	

any
	

-rw-rw-rw-
	

Open read/write permissions completely on a file.

chmod go-rw
	

-rw-rw-rw-
	

-rw-------
	

Don't let anyone except owner view, change, or delete the file.

chmod 644
	

any
	

-rw-r--r--
	

Only the owner can change or delete the file, but all can view it.

The first 0 in the mode line can usually be dropped (so you can use 777 instead of 0777). That placeholder has special meaning. It is an octal digit that can be used on commands (executables) to indicate that the command can run as a set-UID program (4), run as a set-GID program (2), or become a sticky program (1). With set-UID and set-GID, the command runs with the assigned user or group permissions (instead of running with permission of the user or group that launched the command).
Warning

SUID should not be used on shell scripts. A shell script that is owned by the root user is vulnerable to being exploited, resulting in an attacker gaining access to a shell with root user permissions.

Having the sticky bit on for a directory keeps users from removing or renaming files from that directory that they don't own (/tmp is an example). Given the right permission settings, however, users can change the contents of files they don't own in a sticky bit directory. The final permission character is t instead of x on a sticky directory. A command with sticky bit on used to cause the command to stay in memory, even while not being used. This is an old UNIX feature that is not supported in most modern BSD, UNIX, and Linux systems.

The -R option is a handy feature of the chmod command. With -R, you can recursively change permissions of all files and directories starting from a point in the file system. Here are some examples:

# chmod -R 700 /tmp/test   Open permission only to owner below /tmp/test
# chmod -R 000 /tmp/test   Close all permissions below /tmp/test
# chmod -R a+rwx /tmp/test Open all permissions to all below /tmp/test

Note that the -R option is inclusive of the directory you indicate. So the permissions above, for example, would change for the /tmp/test directory itself, and not just for the files and directories below that directory.
Setting the umask

Permissions given to a file or directory are assigned originally at the time that item is created. How those permissions are set is based on the user's current umask value. Using the umask command, you can set the permissions given to files and directories when you create them.

$ umask 0066    Make directories drwx--x--x and files -rw-------
$ umask 0077    Make directories drwx------ and files -rw-------
$ umask 0022    Make directories drwxr-xr-x and files -rw-r--r--
$ umask 0777    Make directories d--------- and files ----------

Changing Ownership

When you create a file or directory, your user account is assigned to that file or directory. So is your primary group. As root user, you can change the ownership (user) and group assigned to a file to a different user or group using the chown and chgrp commands. Here are some examples:

# chown chris test/          Change owner to chris
# chown chris:market test/   Change owner to chris and group to market
# chgrp market test/         Change group to market
# chown -R chris test/       Change all files below test/ to owner chris

The recursive option to chown (-R) just shown is useful if you need to change the ownership of an entire directory structure. As with chmod, using chown recursively changes permissions for the directory named, along with its contents. You might use chown recursively when a person leaves a company or stops using your web service. You can use chown -R to reassign their entire /home directory to a different user.
Traversing the File System

Basic commands for changing directories (cd), checking the current directory (pwd) and listing directory content (ls) are well known to even casual shell users. So this section focuses on some less-common options to those commands, as well as other lesser-known features for moving around the file system. Here are some quick examples of cd for moving around the file system:

$ cd                      Change to your home directory
$ cd $HOME                Change to your home directory
$ cd ~                    Change to your home directory
$ cd ~francois            Change to francois' home directory
$ cd -                    Change to previous working directory
$ cd $OLDPWD              Change to previous working directory (bash shell)
$ cd ~/public_html        Change to public_html in your home directory (if it
exists)
$ cd ..                   Change to parent of current directory
$ cd /usr/bin             Change to usr/bin from root directory
$ cd usr/bin              Change to usr/bin beneath current directory

If you want to find out what your current directory is, use pwd (print working directory):

$ pwd
/home/francois

Creating symbolic links is a way to access a file from other parts of the file system (see the section "[Using Symbolic and Hard Links](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html#using_symbolic_and_hard_links)" earlier in this chapter for more information on symbolic and hard links). However, symbolic links can cause some confusion about how parent directories are viewed. The following commands create a symbolic link to the /tmp directory from your home directory and show how to tell where you are related to a linked directory:

$ cd $HOME
$ ln -s /tmp tmp-link
$ ls -l tmp-link
lrwxrwxrwx 1 francois francois 13 Mar 24 12:41 tmp-link -> /tmp
$ cd tmp-link/
$ pwd
/home/francois/tmp-link
$ pwd -P                  Show the permanent location
/tmp
$ pwd -L                  Show the link location
/home/francois/tmp-link
$ cd -L ..                Go to the parent of the link location
$ pwd
/home/francois
$ cd tmp-link
$ cd -P ..                Go to the parent of the permanent location
$ pwd
/

Using the -P and -L options to pwd and cd, you can work with symbolically linked directories in their permanent or link locations, respectively. For example, cd -L .. takes you up one level to your home directory whereas cd -P .. takes you up one level above the permanent directory (/). Likewise, the -P and -L options to pwd show permanent and link locations.

If you use the csh or bash shells, they can remember a list of working directories for you. Such a list can be useful if you want to return to previously visited directories. That list is organized in the form of a stack. Use pushd and popd to add and remove directories.

$ pwd
/home/francois
$ pushd /usr/share/man/
/usr/share/man ~
$ pushd /var/log/
/var/log /usr/share/man ~
$ dirs
/var/log /usr/share/man ~
$ dirs -v
 0  /var/log
 1  /usr/share/man
 2  ~
$ popd
/usr/share/man ~
$ pwd
/usr/share/man
$ popd
~
$ pwd
/home/francois

The dirs, pushd, and popd commands can also be used to manipulate the order of directories on the stack. For example, pushd −0 pushes the last directory on the stack to the top of the stack (making it the current directory). The pushd −2 command pushes the third directory from the bottom of the stack to the top.
Copying Files

Provided you have write permission to the target directory, copying files and directories can be done with some fairly simple commands. The standard cp command will copy a file to a new name or the same name in a new directory, with a new timestamp associated with the new file. Other options to cp let you retain date/timestamps, copy recursively, and prompt before overwriting. Here are some examples:

# cd ; mkdir public_html ; touch index.html
# cp -i index.html public_html/             Copy with new timestamp
# cp -il index.html public_html/            Create hard link instead of copy
# cp -Rv public_html/ /mnt/usb/             Copy all files recursively (with
verbose)

The above examples show ways of copying files related to a personal web server. In the first cp example above, if an index.html file exists in public_html, you are prompted before overwriting it with the new file. In the next example, the index.html file is hard-linked to a file of the same name in the public_html directory. In that case, because both hard links point to the same file, editing the file from either location will change the contents of the file in both locations. (The link can only be done if public_html/ and your home directory are in the same file system.)

The cp -Rv command copies all files below the public_html/ directory, updating ownership and permission settings to match those of the user running the command. It also uses current date- and timestamps. If, for example, /mnt/usb represented a USB flash drive, that command would be a way to copy the contents of your personal web server to that drive.

The dd command is another way to copy data. This command is very powerful because on BSD systems, everything is a file, including hardware peripherals. Here is an example:

$ dd if=/dev/zero of=/tmp/mynullfile count=1
1+0 records in
1+0 records out
512 bytes transferred in 0.000253 sees (2022113 bytes/sec)

/dev/zero is a special file that generates null characters. In the example just shown, the dd command takes /dev/zero as input file and outputs to /tmp/mynullfile. The count is the number of blocks. By default, a block is 512 bytes. The result is a 512-bytes long file full of null characters. You could use less or vi to view the contents of the file. However, a better tool to view the file would be the od (Octal Dump) command:

$ od -vt x1 /tmp/mynullfile       View an octal dump of a file

Here's another example of the dd command. This time, we set the block size to 2 bytes and copied 10 blocks (20 bytes):

$ dd if=/dev/zero of=/tmp/mynullfile count=10 bs=2
10+0 records in
10+0 records out
20 bytes transferred in 0.000367 sees (54507 bytes/sec)

Warning

The following dd commands overwrite the contents of your disk partitions. To be on the safe side, examples show data being written to USB drives. That's so you could use something like a USB memory stick, which we presume can be overwritten without harming the contents of your hard drives. Don't try these commands if you have any confusion about the devices you are dealing with.

The following command line clones the first partition of the second IDE drive to the first USB drive. This can be useful for backing up a small partition to a USB memory stick. (Warning, the following command overwrites the contents of your USB drive.)

# dd if=/dev/adls1 of=/dev/da0s1

The next example makes a compressed backup of the first partition of the primary master IDE drive. Typically the partition should be unmounted before a backup such as this.

# umount /dev/daOs1
# dd if=/dev/daOs1 | gzip > bootpart.gz

The following command copies a boot image (diskboot.img) to your USB flash drive (assuming the drive appears as /dev/daO):

# dd if=diskboot.img of=/dev/daO

This example copies the Master Boot Record from the second IDE hard drive to a file named mymbrfile:

# dd if=/dev/ad1s1 of=mymbrfile bs=512 count=1

If you add the dd_rescue program to your BSD system (pkg_add -r dd_rescue) you can create an ISO image with a command that is similar to dd but has many options and much more verbose feedback:

# dd_rescue /dev/acdO myimage.iso
dd_rescue: (info): ipos:    139264.Ok, opos:    139264.0k, xferd:
139264.0k8.Ok
                   errs:            0, errxfer:      0.0k, succxfer:
139264.Ok
             +curr.rate:     6702kB/s, avg.rate: 8312kB/s, avg.load: 16.6%

Changing File Attributes

Files and directories in BSD file systems have read, write, and execute permissions associated with user, group, and others. However, there are also other attributes that can be attached to files and directories that are specific to certain file system types.

If you have added ext2 or ext3 file systems to your BSD system (possibly for Linux compatibility) you have special attributes that you may choose to use. Tools for creating and working with ext2 and ext3 file systems are available in FreeBSD from the e2fsprogs package (pkg_add -r e2fsprogs). See [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html) for information on creating and using ext2 and ext3 file systems.

You can list ext2/ext3 attributes with the lsattr command. Most attributes are obscure and not turned on by default. Here's an example of using lsattr to see some files' attributes:

# lsattr /mnt/usb/*
------------- /mnt/usb/01.txt
------------- /mnt/usb/02.txt
------------- /mnt/usb/03.txt
------------- /mnt/usb/04.txt
$ lsattr -aR /tmp/ | less       Recursively list all /tmp attributes

The dashes represent 13 ext2/ext3 attributes that can be set. None are on by default. Those attributes are the following: a (append only), c (compressed), d (no dump), i (immutable), j (data journaling), s (secure deletion), t (no tail-merging), u (undeletable), A (no atime updates), D (synchronous directory updates), S (synchronous updates), and T (top of directory hierarchy). You can change these attributes using the chattr command. Here are some examples:

# chattr +i /mnt/usb/Ol.txt
$ chattr +a /mnt/usb/02.txt
$ chattr +d /mnt/usb/03.txt
$ lsattr /mnt/usb/*.txt
----i-------- /mnt/usb/01.txt
-----a------- /mnt/usb/02.txt
------d------- /mnt/usb/03.txt

As shown in the preceding example, with the +i option set, the 01.txt file becomes immutable, meaning that it can't be deleted, renamed, changed, or have a link created to it. Here, this prevents any arbitrary changes to that file. (The root user can't even remove an immutable file without agreeing to override the i attribute.) With +a set, a file can only be appended to and not deleted. If you use the dump command to back up your ext2/ext3 file systems, the +d option can prevent selected files from being backed up.

To remove an attribute with chatter, use the minus sign (-). For example:

# chattr -i /mnt/usb/01.txt

Note

Crackers who successfully break into a machine will often replace some system binaries (such as ls or ps ) with corrupt versions and make them immutable. It's a good idea to occasionally check the attributes set for your executables (in /bin, /usr/bin, /sbin, and /usr/sbin, for example).
Searching for Files

Your BSD system can be configured to keep a database of all the files in the file system (with a few exceptions defined in /etc/locate.rc) by periodically running the /usr/libexec/locate.updatedb script. The locate command enables you to search that database. The results come back instantly, since the database is searched and not the actual file system. Before locate was available, most BSD users ran the find command to find files in the file system. Both locate and find are covered here.
Generating the locate Database

You can generate the locate database by running the following script:

$ /usr/libexec/locate.updatedb

Note that by running this script as a regular user, the database will only include files that are accessible to all users, as well as that user in particular. You can run this script as root user to gather all files on your computer. But that could pose a security risk by allowing non-root users to see files you might otherwise want hidden from their sites.

After you run the locate.updatedb script, the /var/db/locate.database is created. You could add that script to a cron job to run periodically. You are now ready to use the locate command to search for files.
Finding Files with locate

Because the database contains the name of every node in the file system, and not just commands, you can use locate to find commands, devices, man pages, data file or anything else identified by a name in the file system. Here is an example:

$ locate atapifd
...
/boot/kernel/atapifd.ko
...

The above example found the atapi.ko kernel module. locate is case sensitive unless you use the -i option. Here's an example:

$ locate -i ImageMagick-6
/usr/local/share/ImageMagick-6.3.6
/usr/local/share/ImageMagick-6.3.6/ChangeLog
...

Here are some examples using locate with regular expressions and with output limits:

$ locate *atapi*ko         Locate files with atapi and ko in the name
...
/boot/kernel/atapicam.ko
/boot/kernel/atapicd.ko
/boot/kernel/atapifd.ko
/boot/kernel/atapist.ko
$ locate -l 5 kernel      Limit number of files found to five
/boot/kernel
/boot/kernel/3dfx.ko
/boot/kernel/3dfx_linux.ko
/boot/kernel/aac.ko
/boot/kernel/aac_linux.ko
locate: [show only 5 lines]

You can find information about the location and size of the locate database as follows:

$ locate -S
Database: /var/db/locate.database
Compression: Front: 21.64%, Bigram: 61.00%, Total: 15.57%
Filenames: 276585, Characters: 13071602, Database size: 2035326
Bigram characters: 793708, Integers: 9379, 8-Bit characters: 0

To update the locate database immediately, run the locate.updatedb command again manually:

$ /usr/libexec/locate.updatedb

Locating Files with find

Before the days of locate, the way to find files was with the find command. Although locate will come up with a file faster, find has many other powerful options for finding files based on attributes other than the name.
Note

Searching the entire file system can take a long time to complete. Before searching the whole file system, consider searching a subset of the file system or excluding certain directories or remotely mounted file systems.

This example searches the root file system (/) recursively for files named wlan_wep.ko:

$ find / -name "wlan_wep.ko" -print
find: /tmp/fam-root: Permission denied
find: /usr/local/etc/samba: Permission denied
/usr/share/man/man4/wlan_wep.4.gz
/usr/share/man/cat4/wlan_wep.4.gz
/boot/kernel/wlan_wep.ko

Running find as a normal user can result in long lists of Permission denied as find tries to enter a directory you do not have permissions to. You can filter out the inaccessible directories:

$ find / -name wlan_wep.ko 2>&1 | grep -v "Permission denied"

Or send all errors to the /dev/null bit bucket:

$ find / -name wlan_wep.ko 2> /dev/null

Because searches with find are case sensitive and must match the name exactly (wlan_wep.ko won't match other instances of wlan_wep), you can use regular expressions to make your searches more inclusive. Here's an example:

$ find / -name 'wlan_wep*' 2> /dev/null
/boot/kernel/wlan_wep.ko
/boot/GENERIC/wlan_wep.ko
/usr/share/man/man4/wlan_wep.4.gz
...

You can also find files based on timestamps. This command line finds files in /usr/bin/ that have been accessed in the past two minutes:

$ find /usr/bin/ -amin −2
/usr/bin/
/usr/bin/find

This finds files that have not been accessed in /home/chris for over 60 days:

$ find /home/chris/ -atime +60

Use the -type d option to find directories. The following command line finds all directories under /etc and redirects stderr to the bit bucket (/dev/null):

$ find /etc -type d -print 2> /dev/null

This command line finds files in /sbin with permissions that match 555:

$ find /sbin/ -perm 555
/sbin/adjkerntz
/sbin/ataeontrol
...

The exec option to find is very powerful, because it lets you act on the files found with the find command. The following command finds all the files in /var owned by the user francois (must be a valid user) and executes the ls -l command on each one:

$ find /var -user francois -exec ls -l {} \;

An alternative to the find command's exec option is xargs:

$ find /var -user francois | xargs ls -l

There are big differences on how the two commands just shown operate, leading to very different performance. The find -exec spawns the command ls for each result it finds. The xargs command works more efficiently by passing many results as input to a single ls command.

To negate a search criterion, place an exclamation point (!) before that criterion. The next example finds all the files that are not owned by the group root and are regular files, and then does an ls -l on each:

$ find / ! -group wheel -type f 2> /dev/null | xargs ls -l

The next example finds the files in /sbin that are regular files and are not executable by others, then feeds them to an ls -l command:

$ find /sbin/ -type f ! -perm o+x | xargs ls -l

Finding files by size is a great way to determine what is filling up your hard disks. The following command line finds all files that are greater than 10 MB (+10M), lists those files from largest to smallest (ls -ls) and directs that list to a file (/tmp/bigfiles.txt):

$ find / -xdev -size +10M | xargs ls -lS > /tmp/bigfiles.txt

In this example, the -xdev option prevents any mounted file systems, besides the root file system, from being searched. This is a good way to keep the find command from searching special file systems (such as the /proc file system, if that is mounted) and any remotely mounted file systems, as well as other locally mounted file systems.
Using Other Commands to Find Files

Other commands for finding files include the whereis and which commands. Here are some examples of those commands:

$ whereis man
man: /usr/bin/man /usr/share/man/man1/man1.gz

The whereis command is useful because it not only finds commands, it also finds man pages and configuration files associated with a command. From the example of whereis for the word man, you can see the man executable, its configuration file, and the location of man pages for the man command. The which command is useful when you're looking for the actual location of an executable file in your PATH, as in this example:

$ pkg_info -W 'which mkfs.ext2'
/usr/local/sbin/mkfs.ext2 was installed by package e2fsprogs-1.40.2_1

Finding Out More About Files

Now that you know how to find files, you can get more information about those files. Using less-common options to the ls command lets you list information about a file that you won't see when you run ls without options. Commands such as file help you identify a file's type. With md5sum and sha1sum, you can verify the validity of a file.
Listing Files

Although you are probably quite familiar with the ls command, you may not be familiar with many of the useful options for ls that can help you find out a lot about the files on your system. Here are some examples of using ls to display long lists (-l) of files and directories:

$ ls -l     Files and directories in current directory
$ ls -la    Includes files/directories beginning with dot (.)
$ ls -lt    Orders files by time recently changed
$ ls -lS    Orders files by size (largest first)
$ ls -li    Lists the inode associated with each file
$ ls -ln    List numeric user/group IDs, instead of names
$ ls -lh    List file sizes in human-readable form (K, M, etc.)
$ ls -lR    List files recursively, from current and subdirectories

When you list files, there are also ways to have different types of files appear differently in the listing:

$ ls -F                Add a character to indicate file type
BSD6.2@      BSD7/   memo.txt   pipefile|   script.sh*  xpid.socket=
$ ls -G                Show file types as different colors
$ ls -C                Show files listing in columns

In the -F example, the output shows several different file types. The BSD6.2@ indicates a symbolic link to a directory BSD7/ is a regular directory, memo.txt is a regular file (no extra character), pipefile| is a named pipe (created with mkfifo), script.sh* is an executable file, and xpid.socket= is a socket. The next two examples display different file types in different colors and list output in columns, respectively.
Verifying Files

When files such as software packages and CD or DVD images are shared over the Internet, often a sha1sum or md5sum file is published with it. Those files contain checksums that can be used to make sure that the file you downloaded is exactly the one that the repository published.

The following are examples of downloading an ISO image file, then using the md5 and sha256 commands to verify checksums of the file:

$ wget -c
ftp://ftp.freebsd.org/pub/FreeBSD/releases/i386/ISO-IMAGES/6.3/6.3-RELEASE-i386-
disc1.iso
$ md5 6.3-RELEASE-i386-disc1.iso
MD5 (6.3-RELEASE-i386-disc1.iso) =
      cdb0dfa4b2db3e4c9cc19138f4fb2ada
$ sha256 6.3-RELEASE-i386-disc1.iso
SHA156 (6.3-RELEASE-i386-disc1.iso) =
      15081a56d184a18c7cc3a5c3cd0d7d5b7d9304c9cc1d5fc40d875b0fd3047721

Which command you choose depends on whether the provider of the file you are checking distributed md5sum or sha1sum information. FreeBSD offers both md5 and sha1 files. For example, here is what the CHECKSUM.MD5 file for the FreeBSD 6.3 distribution looked like:

MD5 (6.3-RELEASE-i386-bootonly.iso) = ab1db0ae643e8c12ddbe855f533b8fae
MD5 (6.3-RELEASE-i386-disc1.iso) = cdbOdfa4b2db3e4c9cc19138f4fb2ada
MD5 (6.3-RELEASE-i386-disc2.iso) = e73a3d9cf5f3bfbf07384ef0a93ae5d5
MD5 (6.3-RELEASE-i386-disc3.iso) = 123840107a5578ce22875c440d41f453
MD5 (6.3-RELEASE-i386-docs.iso) = 17aa87ccfb01f4453d8ce078874029ab

With all the ISO files listed in this CHECKSUM.MD5 file contained in the current directory, you can verify them all at once using the -c option and the Linux-compatible md5sum command. Here is an example:

$ /usr/compat/linux/usr/bin/md5sum -c CHECKSUM.MD5
6.3-RELEASE-i386-bootonly.iso: OK
6.3-RELEASE-i386-disc1.ISO: OK
6.3-RELEASE-i386-disc2.iso: OK
6.3-RELEASE-i386-disc3.iso: OK
6.3-RELEASE-i386-docs.iso: OK

To verify only one of the files listed in the checksum file, you could do something like the following:

$ grep bootonly CHECKSUM.MD5 | /usr/compat/linux/usr/bin/md5sum -c
6.3-RELEASE-i386-bootonly.iso: OK

If you had a SHA1SUM file instead of an MD5SUM file to check against, you could use the sha1sum command in the same way. By combining the find command described earlier in this chapter with the m5 command, you can verify any part of your file system. For example, here's how to create an MD5 checksum for every file in the /etc directory so they can be checked later to see if any have changed:

# find /etc -type f -exec md5 {} \; 2>/dev/null > /tmp/md5.list

The result of the previous command line is a /tmp/md5.list file that contains a 128-bit checksum for every file in the /etc directory. Later, you could type the following command to see if any of those files have changed:

# cd /etc
# /usr/compat/linux/usr/bin/md5sum -c /tmp/md5.list | grep -v `OK`
./hosts.allow: FAILED
md5sum: WARNING: 1 of 1668 computed checksums did NOT match

As you can see from the output only one file changed (hosts.allow). So the next step is to check the changed file and see if the changes to that file were intentional.
Summary

There are dozens of commands for exploring and working with files in BSD. Commands such as chmod can change the permissions associated with a file, whereas commands that include lsattr and chattr can be used to list and change file attributes that are associated with ext2 and ext3 file system types.

To move around the file system, people use the cd command most often. However, to move repeatedly among the same directories, you can use the pushd and popd commands to work with a stack of directories.

Copying files is done with the cp command. However, the dd command can be used to copy files (such as disk images) from a device (such as a CD-ROM drive). For creating directories, you can use the mkdir command.

Instead of keeping multiple copies of a file around on the file system, you can use symbolic links and hard links to have multiple file names point to the same file or directory. Symbolic links can be anywhere in the file system, whereas hard links must exist on the same partition that the original file is on.

To search for files, BSD systems offer the locate and find commands. To verify the integrity of files you download from the Internet, you can use the md5, sha256, md5sum, and sha1sum commands.