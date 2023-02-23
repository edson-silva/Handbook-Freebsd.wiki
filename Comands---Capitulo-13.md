<div class="titlepage"><div><div><h1 class="title">Chapter 13. Doing Remote System Administration</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id12"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Configuring SSH</strong></span></p><p><span class="strong"><strong>Using SSH for remote login</strong></span></p><p><span class="strong"><strong>Using SSH to do tunneling</strong></span></p><p><span class="strong"><strong>Using SSH to provide proxy service</strong></span></p><p><span class="strong"><strong>Using SSH with private keys</strong></span></p><p><span class="strong"><strong>Using screen remote multiplexing terminal</strong></span></p><p><span class="strong"><strong>Accessing remote Windows desktops</strong></span></p><p><span class="strong"><strong>Sharing remote desktops with VNC</strong></span></p></div><p>Most
 professional BSD administrators do not run a graphical interface on 
their Internet servers. As a result, when you need to access other 
computers for remote administration, you will almost surely need to work
 from the command line at some time. Luckily, there are many 
feature-rich BSD commands to help you do so.</p><p>Tools associated with
 the Secure Shell (SSH) service not only allow remote login and file 
transfer, but they also offer encrypted communication to keep your 
remote administration work secure. With tools such as Virtual Network 
Computing (VNC), you can have a server's remote desktop appear on your 
local client computer. These and other features for doing remote systems
 administration are described in this chapter.<a id="IDX-CHP-13-1628" class="indexterm"></a><a id="IDX-CHP-13-1629" class="indexterm"></a></p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="doing_remote_login_and_tunneling_with_ss"></a>Doing Remote Login and Tunneling with SSH</h1></div></div></div><p>BSD
 systems, like their big brother UNIX, grew up on university networks. 
At a time when the only users of these networks were students and 
professors, and with networks mostly isolated from each other, there was
 little need for security.<a id="IDX-CHP-13-1630" class="indexterm"></a><a id="IDX-CHP-13-1631" class="indexterm"></a><a id="IDX-CHP-13-1632" class="indexterm"></a><a id="IDX-CHP-13-1633" class="indexterm"></a><a id="IDX-CHP-13-1634" class="indexterm"></a><a id="IDX-CHP-13-1635" class="indexterm"></a><a id="IDX-CHP-13-1636" class="indexterm"></a><a id="IDX-CHP-13-1637" class="indexterm"></a><a id="IDX-CHP-13-1638" class="indexterm"></a><a id="IDX-CHP-13-1639" class="indexterm"></a><a id="IDX-CHP-13-1640" class="indexterm"></a></p><p>Applications
 and protocols that were designed in those times (the 1970s and 1980s) 
reflect that lack of concern for encryption and authentication. SMTP is a
 perfect example of that. This is also true of the first generation of 
UNIX remote tools: <code class="literal">telnet</code>, <code class="literal">ftp</code> (file transfer protocol), <code class="literal">rsh</code> (remote shell), <code class="literal">rcp</code> (remote copy), <code class="literal">rexec</code> (remote execution) and <code class="literal">rlogin</code>
 (remote login). These tools send user credentials and traffic in clear 
text. For that reason, they are very dangerous to use on the public, 
untrusted Internet, and have become mostly deprecated and replaced with 
the Secure Shell (SSH) commands (<code class="literal">ssh</code>, <code class="literal">scp</code>, <code class="literal">sftp</code> commands, and related services).</p><p>Although there are still some uses for the legacy remote commands (see the "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#using_legacy_communications_tools" title="Using Legacy Communications Tools">Using Legacy Communications Tools</a>"
 sidebar), most of this section describes how to use SSH commands to 
handle most of your needs for remote communications commands.</p><div class="sidebar"><a id="using_legacy_communications_tools"></a><div class="titlepage"><div><div><p class="title"><strong>Using Legacy Communications Tools</strong></p></div></div></div><p>Despite
 the fact that SSH provides better tools for remote communications, 
legacy communications commands, sometimes referred to as r commands, are
 still included with most major BSD distributions. Some of these tools 
will perform faster than equivalent SSH commands because they don't need
 to do encryption. So some old-school UNIX administrators may use them 
occasionally on private networks or still include them in old scripts. 
Although, for the most part, you should ignore these legacy remote 
commands, one of these commands in particular can be useful in some 
cases: <code class="literal">telnet</code>.</p><p>The <code class="literal">telnet</code>
 command is still used to communicate with some network appliances 
(routers, switches, UPSes, and so on) that do not have the horsepower to
 run an <code class="literal">ssh</code> daemon. Even though it poses a security risk, some appliance manufactures include <code class="literal">telnet</code> support anyway.</p><p>One good way to use the <code class="literal">telnet</code>
 command, however, is for troubleshooting many Internet protocols such 
as POP3, SMTP, HTTP, and others. Under the hood, these plain-text 
protocols are simply automated telnet sessions during which a client 
(such as a browser or mail user agent) exchanges text with a server. The
 only difference is the TCP port in use. Here is an example of how you 
could telnet to the HTTP port (80) of a web server:<a id="IDX-CHP-13-1641" class="indexterm"></a><a id="IDX-CHP-13-1642" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>telnet www.example.com 80</code></strong>
Trying 208.77.188.166...
Connected to www.example.com.
Escape character is '^]'.
<strong class="userinput"><code>GET /index.html</code></strong>
&lt;!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd"&gt;
 &lt;html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en"&gt;
       &lt;head&gt;
              &lt;title&gt;My Web server...</pre><p>Similarly you can 
telnet to a mail server on port 25 (SMTP) and 110 (POP3) and issue the 
proper commands to troubleshoot e-mail problems. For more complete 
descriptions of using the <code class="literal">telnet</code> command to troubleshoot network protocols, refer to <span class="emphasis"><em>Linux Troubleshooting Bible</em></span> (ISBN 076456997X, Wiley Publishing, 2004), pages 505 and 508.<a id="IDX-CHP-13-1643" class="indexterm"></a></p><p>If you need to forcefully exit your telnet session, type the escape sequence (<code class="literal">Ctrl+]</code> by default). This will stop sending your keyboard input to the remote end and bring you to the <code class="literal">telnet</code> command prompt where can type <code class="literal">quit</code> or <code class="literal">?</code> for more options.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="configuring_ssh"></a>Configuring SSH</h2></div></div></div><p>Nowadays,
 the all-purpose tool of remote system administration is Secure Shell 
(SSH). SSH commands and services replace all the old remote tools, add 
strong encryption, public keys, and many other features. The most common
 implementation of SSH in the free and open source software world is 
OpenSSH (<code class="systemitem">www.openssh.com</code>), maintained by the OpenBSD project. OpenSSH provides both client and server components. Here are a few facts about SSH:<a id="IDX-CHP-13-1644" class="indexterm"></a><a id="IDX-CHP-13-1645" class="indexterm"></a><a id="IDX-CHP-13-1646" class="indexterm"></a><a id="IDX-CHP-13-1647" class="indexterm"></a><a id="IDX-CHP-13-1648" class="indexterm"></a><a id="IDX-CHP-13-1649" class="indexterm"></a><a id="IDX-CHP-13-1650" class="indexterm"></a><a id="IDX-CHP-13-1651" class="indexterm"></a><a id="IDX-CHP-13-1652" class="indexterm"></a><a id="IDX-CHP-13-1653" class="indexterm"></a><a id="IDX-CHP-13-1654" class="indexterm"></a><a id="IDX-CHP-13-1655" class="indexterm"></a><a id="IDX-CHP-13-1656" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p>For Windows, you can use the SSH tools within Cygwin (<code class="systemitem">www.cygwin.com</code>). But unless you're already using Cygwin (a UNIX-like environment for Windows), we recommend PuTTY (<code class="systemitem">www.chiark.greenend.org/uk/sgatatham/putty</code>). PuTTY is a powerful open source Telnet/SSH client.<a id="IDX-CHP-13-1657" class="indexterm"></a><a id="IDX-CHP-13-1658" class="indexterm"></a></p></li><li class="listitem"><p>Use
 SSH version 2 whenever possible, because it is the most secure. Some 
SSH-enabled network appliances may only support older, less secure 
versions. OpenSSH supports all versions. Some older BSD systems accepted
 SSH v1 and v2 connections. Newer releases accept version 2 by default.</p></li><li class="listitem"><p>In FreeBSD, to enable the SSH service, check that the following line is contained in the <code class="literal">/etc/rc.conf</code> file (which it should be by default):</p><pre class="programlisting">sshd_enable="YES"</pre><p>To configure the service, edit the <code class="literal">/etc/ssh/sshd_config</code> file.</p></li><li class="listitem"><p>To <span class="strong"><strong>configure the ssh client</strong></span>, edit the <code class="literal">/etc/ssh/ssh_config</code> file.</p></li></ul></div><p>If you prefer to use graphical tools to administer your remote BSD system, you can enable <span class="emphasis"><em>X11 Tunneling</em></span> (also called <span class="emphasis"><em>X11 Port Forwarding</em></span>).
 With X11 Tunneling enabled (on both the SSH client and server), you can
 start an X application on the server and have it displayed on the 
client. All communication across that connection is encrypted.</p><p>FreeBSD comes with X11 forwarding turned on (<code class="literal">X11Forwarding yes</code>) for the server (<code class="literal">sshd</code> daemon). You still need to enable it on the client side. To <span class="strong"><strong>enable X11 forwarding on the client for a one-time session</strong></span>, connect with the following command:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -X francois@myserver</code></strong></pre><p>To <span class="strong"><strong>enable X11 forwarding permanently for all users</strong></span>, add <code class="literal">Forwardx11 yes</code> to <code class="literal">/etc/ssh/ssh_config</code>. To enable it permanently for a specific user only, add the lines to that user's <code class="literal">~/.ssh/config</code>. After those settings have been added, the–X option is no longer required to use X11 Tunneling. Run <code class="literal">ssh</code> to connect to the remote system as you would normally. To test that the tunneling is working, run <code class="literal">xclock</code> after <code class="literal">ssh</code>'ing into the remote machine, and it should appear on your client desktop.</p><p>SSH Tunneling is an excellent way to securely use remote graphical tools!</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="logging_in_remotely_with_ssh"></a>Logging in Remotely with ssh</h2></div></div></div><p>To <span class="strong"><strong>securely log in to a remote host</strong></span>, you can use either of two different syntaxes to specify the user name:<a id="IDX-CHP-13-1659" class="indexterm"></a><a id="IDX-CHP-13-1660" class="indexterm"></a><a id="IDX-CHP-13-1661" class="indexterm"></a><a id="IDX-CHP-13-1662" class="indexterm"></a><a id="IDX-CHP-13-1663" class="indexterm"></a><a id="IDX-CHP-13-1664" class="indexterm"></a><a id="IDX-CHP-13-1665" class="indexterm"></a><a id="IDX-CHP-13-1666" class="indexterm"></a><a id="IDX-CHP-13-1667" class="indexterm"></a><a id="IDX-CHP-13-1668" class="indexterm"></a><a id="IDX-CHP-13-1669" class="indexterm"></a><a id="IDX-CHP-13-1670" class="indexterm"></a><a id="IDX-CHP-13-1671" class="indexterm"></a><a id="IDX-CHP-13-1672" class="indexterm"></a><a id="IDX-CHP-13-1673" class="indexterm"></a><a id="IDX-CHP-13-1674" class="indexterm"></a><a id="IDX-CHP-13-1675" class="indexterm"></a><a id="IDX-CHP-13-1676" class="indexterm"></a><a id="IDX-CHP-13-1677" class="indexterm"></a><a id="IDX-CHP-13-1678" class="indexterm"></a><a id="IDX-CHP-13-1679" class="indexterm"></a><a id="IDX-CHP-13-1680" class="indexterm"></a><a id="IDX-CHP-13-1681" class="indexterm"></a><a id="IDX-CHP-13-1682" class="indexterm"></a><a id="IDX-CHP-13-1683" class="indexterm"></a><a id="IDX-CHP-13-1684" class="indexterm"></a><a id="IDX-CHP-13-1685" class="indexterm"></a><a id="IDX-CHP-13-1686" class="indexterm"></a><a id="IDX-CHP-13-1687" class="indexterm"></a><a id="IDX-CHP-13-1688" class="indexterm"></a><a id="IDX-CHP-13-1689" class="indexterm"></a><a id="IDX-CHP-13-1690" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ssh -l francois myserver</code></strong>
$ <strong class="userinput"><code>ssh francois@myserver</code></strong></pre><p>However, <code class="literal">scp</code> and <code class="literal">sftp</code> commands (discussed in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html" title="Chapter 12. Accessing Network Resources">Chapter 12</a>) only support the <span class="email"><a class="email" href="mailto:user@server">user@server</a></span> syntax, so we recommend you get used to that one. If you don't specify the user name, <code class="literal">ssh</code> will attempt to log in using the same user you are logged in as locally. When connected, if you need to <span class="strong"><strong>forcefully exit your ssh session</strong></span>, type the escape sequence of a tilde followed by a period (<code class="literal">~.</code>).</p><p><span class="strong"><strong>Accessing SSH on a Different Port</strong></span></p><p>For security purposes, a remote host may have its <span class="strong"><strong>SSH service listening to a different port</strong></span> than the default port number 22. If that's the case, use the <code class="literal">-p</code> option to <code class="literal">ssh</code> to contact that service:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -p 12345 francois@turbosphere.com</code></strong>    <em class="replaceable"><code>Connect to SSH on port 12345</code></em></pre><p><span class="strong"><strong>Using SSH to Do Tunneling (X11 Port Forwarding)</strong></span></p><p>With
 SSH tunneling configured as described earlier, the SSH service forwards
 X Window System clients to your local display. However, tunneling can 
be used with other TCP-based protocols as well.</p><p><span class="strong"><strong>Tunneling for X11 Clients</strong></span></p><p>The following sequence of commands illustrates <span class="strong"><strong>starting an SSH session, then starting a few X applications so they appear on the local desktop</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -x francois@myserver</code></strong>                <em class="replaceable"><code>Start ssh connection to myserver</code></em>
francois@myserver's password: <strong class="userinput"><code>*******</code></strong>
[francois@myserver ~}$ <strong class="userinput"><code>echo $DISPLAY</code></strong>   <em class="replaceable"><code>Show the current X display entry</code></em>
localhost:10.0                      <em class="replaceable"><code>SSH sets display to localhost:10.0</code></em>
[francois@myserver ~}$ <strong class="userinput"><code>xeyes&amp;</code></strong>               <em class="replaceable"><code>Show moving desktop eyes</code></em>
[francois@myserver ~}$ <strong class="userinput"><code>gnome-system-monitor&amp;</code></strong><em class="replaceable"><code>Monitor system activities</code></em>
[francois@myserver ~}$ <strong class="userinput"><code>xcalc&amp;</code></strong>               <em class="replaceable"><code>Use a calculator</code></em></pre><p>As more connections are requested, the $DISPLAY will be set to 11.0, 12.0, and so on.</p><p><span class="strong"><strong>Tunneling for CUPS Printing Remote Administration</strong></span></p><p>X11 is not the only protocol that can be tunneled over SSH. You can <span class="strong"><strong>forward any TCP port</strong></span> with SSH. This is a great way to configure secure tunnels quickly and easily. No configuration is required on the server side.</p><p>For example, <code class="literal">myserver</code> is a print server with the CUPS printing service's web-based user interface enabled (running on port <code class="literal">631</code>). That GUI is only accessible from the local machine. On my client PC, I tunnel to that service using <code class="literal">ssh</code> with the following options:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -L 1234:localhost:631 myserver</code></strong></pre><p>This example forwards port <code class="literal">1234</code> on my client PC to localhost port <code class="literal">631</code> on the server. I can now browse to <code class="systemitem">http://localhost:1234</code> on my client PC. This will be redirected to <code class="literal">cupsd</code> listening on port <code class="literal">631</code> on the server. Note that you need root privilege to forward ports with numbers less than 1024.</p><p><span class="strong"><strong>Tunneling to an Internet Service</strong></span></p><p>Another example of using SSH tunneling is when your <span class="strong"><strong>local machine is blocked from connecting to the Internet</strong></span>, but you can get to another machine (<code class="literal">myserver</code>) that has an Internet connection. The following example enables you to visit the <code class="systemitem">Google.com</code> web site (HTTP, TCP port <code class="literal">80</code>) across an SSH connection to a computer named <code class="literal">myserver</code> that has a connection to the Internet:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -L 12345:google.com:80 myserver</code></strong></pre><p>With this example, any connection to the local port <code class="literal">12345</code> is directed across an SSH tunnel to <code class="literal">myserver</code>, which in turn opens a connection to <code class="systemitem">Google.com</code> port <code class="literal">80</code>. You can now browse to <code class="systemitem">http://localhost:12345</code> and use <code class="literal">myserver</code> as a relay to the <code class="systemitem">Google.com</code> web site. Since you only intend to use <code class="literal">ssh</code> to forward a port, and not to obtain a shell on the server, you can add the <code class="literal">-N</code> option to <span class="strong"><strong>prevent the execution of remote commands</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -L 12345:google.com:80 -N myserver</code></strong></pre><p><span class="strong"><strong>Using SSH as a SOCKS Proxy</strong></span></p><p>The
 previous example demonstrates that you can forward a port from the 
client to a machine other than the server. In the real world, the best 
way to <span class="strong"><strong>get your browser traffic out of your local network via an encrypted tunnel</strong></span> is using SSH's built-in SOCKS proxy feature. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -D 12345 myserver</code></strong></pre><p>The dynamic (<code class="literal">-D</code>) option of <code class="literal">ssh</code> enables you to log in to <code class="literal">myserver</code> (as usual). As long as the connection is open, all requests directed to port <code class="literal">12345</code> are then forwarded to <code class="literal">myserver</code>. Next, set your browser of choice to use <code class="literal">localhost</code> port <code class="literal">12345</code> as a SOCKS v4 proxy and you're good to go.</p><p>For example, to get to the Connection Settings window in your Firefox browser select Edit </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Logging in Remotely with ssh" width="14" height="12"></div><div class="figure"><a id="use_the_firefox_connections_settings_win"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/1301.png" alt="Use the Firefox Connections Settings window for proxy configuration." width="434"></div></div><p class="title"><strong>Figure 13-1. Use the Firefox Connections Settings window for proxy configuration.</strong></p></div><p>To test your setup, try disconnecting your ssh session and browsing to any web site. Your browser should give you a proxy error.</p><p>From a Windows client, the same port forwarding can be accomplished in Putty by selecting Connection </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Use the Firefox Connections Settings window for proxy configuration." width="14" height="12"></div><p><span class="strong"><strong>Using ssh with Public Key Authentication</strong></span></p><p>Up to this point, we've only used <code class="literal">ssh</code> with the default password authentication. The <code class="literal">ssh</code> command also supports public key authentication. This offers several benefits:<a id="IDX-CHP-13-1691" class="indexterm"></a><a id="IDX-CHP-13-1692" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><span class="strong"><strong>Automated logins for scripts and cron jobs:</strong></span>
 By assigning an empty passphrase you can use ssh in a script to log in 
automatically. Although this is convenient, it is also dangerous, 
because anybody who gets to your key file can connect to any machine you
 can. Configuring for automatic login can also be done with a passphrase
 and a key agent. This is a trade-off between convenience and security, 
as explained below.</p></li><li class="listitem"><p><span class="strong"><strong>A two-factor authentication:</strong></span>
 When using a passphrase-protected key for interactive logins, 
authentication is done using two factors (the key and the passphrase) 
instead of one.<a id="IDX-CHP-13-1693" class="indexterm"></a></p></li></ul></div><p><span class="strong"><strong>Using Public Key Logins</strong></span></p><p>Here's the process for <span class="strong"><strong>setting up key-based communications</strong></span>
 between two BSD systems. In the following example, we use empty 
passphrases for no-password logins. If you prefer to protect your key 
with a passphrase, simply enter it when prompted during the first step 
(key pair creation).</p><p>On the client system, run the following <code class="literal">ssh-keygen</code> command <span class="strong"><strong>to generate the key pair</strong></span> while logged in as the user who needs to initiate communications:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-keygen</code></strong>
Generating public/private rsa key pair.
Enter file in which to save the key (/home/chris/.ssh/id_rsa): <strong class="userinput"><code>&lt;Enter&gt;</code></strong>
Enter passphrase (empty for no passphrase): <strong class="userinput"><code>&lt;Enter&gt;</code></strong>
Enter same passphrase again: <strong class="userinput"><code>&lt;Enter&gt;</code></strong>
Your identification has been saved in /home/chris/.ssh/id_rsa.
Your public key has been saved in /home/chris/.ssh/id_rsa.pub.
The key fingerprint is:
ac:db:a4:8e:3f:2a:90:4f:05:9f:b4:44:74:0e:d3:db chris@host.domain.com</pre><p>Note
 that at each prompt you pressed the Enter key to create the default key
 file name and to enter (and verify) an empty passphrase. You now have a
 private key that you need to keep very safe, especially since in this 
procedure you didn't protect it with a passphrase.</p><p>You also now have a public key (<code class="literal">id_rsa.pub</code>),
 which was created by the previous command. This public key needs to be 
installed on hosts you want to connect to. The content of <code class="literal">~/.ssh/id_rsa.pub</code> needs to be copied (securely) to <code class="literal">~/.ssh/authorized_keys</code> for the user you want to <code class="literal">ssh</code> to on the remote server. The <code class="literal">authorized_keys</code> file can contain more than one public key, if multiple users use <code class="literal">ssh</code> to connect to this account.</p><p>Log in to the <span class="emphasis"><em>remote server</em></span> system as the user that you will want to <code class="literal">ssh</code> as with the key. If you don't already have a <code class="literal">~/.ssh</code> directory, the first step is to create it as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>cd</code></strong>
$ <strong class="userinput"><code>mkdir .ssh</code></strong>
$ <strong class="userinput"><code>chmod 700 .ssh</code></strong></pre><p>The
 next step is to copy (securely) the public key file from the client and
 put it in an authorized keys file on the server. This can be 
accomplished using <code class="literal">scp</code>. For example, assuming the client system named <code class="literal">myclient</code> and client user named <code class="literal">chris</code>, type the following on the server:</p><pre class="programlisting">$ <strong class="userinput"><code>scp chris@myclient:/home/chris/.ssh/id_rsa.pub</code></strong>  <em class="replaceable"><code>Get client id_rsa.pub</code></em>
$ <strong class="userinput"><code>cat id_rsa.pub &gt;&gt; ~/.ssh/authorized_keys</code></strong> <em class="replaceable"><code>Add to your keys</code></em>
$ <strong class="userinput"><code>chmod 600 ~/.ssh/authorized_keys</code></strong>               <em class="replaceable"><code>Close permissions</code></em>
$ <strong class="userinput"><code>rm id_rsa.pub</code></strong>              <em class="replaceable"><code>Delete public key after copying its content</code></em></pre><p>This procedure can also be accomplished by editing the <code class="literal">~/.ssh/authorized_keys</code>
 text file on the server and copying and pasting the public key from the
 client. Make sure you do so securely over ssh, and make sure not to 
insert any line breaks in the key. The entire key should fit on one 
single line, even if it wraps on your screen.</p><p>Then from the client (using the client and server user accounts you just configured), you can just <code class="literal">ssh</code> to the server and the key will be used. If you set a passphrase, you will be asked for it as you would for a password.</p><p><span class="strong"><strong>Saving Private Keys to Use from a USB Flash Drive</strong></span></p><p>If you'd like to <span class="strong"><strong>store your private key</strong></span> somewhere safer than your hard drive, you can use a USB flash drive (sometimes called a thumbdrive or pen drive):</p><pre class="programlisting">$ <strong class="userinput"><code>mv ~/.ssh/id_rsa /media/</code></strong>
<em class="replaceable"><code>THUMBDRIVE1</code></em><strong class="userinput"><code>/myprivatekey</code></strong></pre><p>And then, when you want <span class="strong"><strong>to use the key</strong></span>, insert the USB drive and type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -i /media/</code></strong>
<em class="replaceable"><code>THUMBDRIVE1</code></em><strong class="userinput"><code>/myprivatekey chris@myserver</code></strong></pre><p>Using
 keys with passphrases is more secure than simple passwords, but also 
more cumbersome. To make your life easier, you can use <code class="literal">ssh-agent</code> to <span class="strong"><strong>store unlocked keys for the duration of your session</strong></span>. When you add an unlocked key to your running <code class="literal">ssh-agent</code>, you can run <code class="literal">ssh</code> using the key without being prompted for the passphrase each time.</p><p>To see what the <code class="literal">ssh-agent</code> command does, run the command with no option. A three-line <code class="literal">bash</code> script appears when you run it, as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-agent</code></strong>
SSH_AUTH_SOCK=/tmp/ssh-SkEQZ18329/agent.18329; export SSH_AUTH_SOCK;
SSH_AGENT_PID=18330; export SSH_AGENT_PID;
echo Agent pid 18330;</pre><p>The first two lines of the output just 
shown need to be executed by your shell. Copy and paste those lines into
 your shell now. You can avoid this extra step by starting <code class="literal">ssh-agent</code> and having the <code class="literal">bash</code> shell evaluate its output by typing the following:</p><pre class="programlisting">$ <strong class="userinput"><code>eval 'ssh-agent'</code></strong>
Agent pid 18408</pre><p>You can now unlock keys and add them to your running agent. Assuming you have already run the <code class="literal">ssh-keygen</code> command to create a default key, let's <span class="strong"><strong>add that default key</strong></span> using the <code class="literal">ssh-add</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-add</code></strong>
Enter passphrase for /home/chris/.ssh/id_rsa: <strong class="userinput"><code>*******</code></strong>
Identity added: /home/chris/.ssh/id_rsa (/home/chris/.ssh/id_rsa)</pre><p>Next you could add the key you stored on the USB thumbdrive:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-add /media/</code></strong>
<em class="replaceable"><code>THUMBDRIVE1</code></em><strong class="userinput"><code>/myprivatekey</code></strong></pre><p>Use the <code class="literal">-l</code> option to <code class="literal">ssh-add</code> to <span class="strong"><strong>list the keys stored in the agent</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-add -l</code></strong>
2048 f7:b0:7a:5a:65:3c:cd:45:b5:1c:de:f8:26:ee:8d:78 /home/chris/.ssh/id_rsa
(RSA)
2048 f7:b0:7a:5a:65:3c:cd:45:b5:1c:de:f8:26:ee:8d:78
/media/<em class="replaceable"><code>THUMBDRIVE1</code></em>/myprivatekey (RSA)</pre><p>To <span class="strong"><strong>remove one key from the agent</strong></span>, for example the one from the USB thumbdrive, run <code class="literal">ssh-add</code> with the <code class="literal">-d</code> option as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-add -d /media/</code></strong>
<em class="replaceable"><code>THUMBDRIVE1</code></em><strong class="userinput"><code>/myprivatekey</code></strong></pre><p>To <span class="strong"><strong>remove all the keys stored in the agent</strong></span>, use the <code class="literal">-D</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh-add -D</code></strong></pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_screen_colon_a_rich_remote_shell"></a>Using screen: A Rich Remote Shell</h1></div></div></div><p>The <code class="literal">ssh</code>
 command gives you only one screen. If you lose that screen, you lose 
all you were doing on the remote computer. That can be very bad if you 
were in the middle of something important, such as a 12-hour compile. 
And if you want to do three things at once, for example <code class="literal">vi httpd.conf</code>, <code class="literal">tail -f error_log</code>, <code class="literal">service httpd reload</code>, you need to open three separate <code class="literal">ssh</code> sessions.<a id="IDX-CHP-13-1694" class="indexterm"></a><a id="IDX-CHP-13-1695" class="indexterm"></a><a id="IDX-CHP-13-1696" class="indexterm"></a><a id="IDX-CHP-13-1697" class="indexterm"></a><a id="IDX-CHP-13-1698" class="indexterm"></a><a id="IDX-CHP-13-1699" class="indexterm"></a><a id="IDX-CHP-13-1700" class="indexterm"></a><a id="IDX-CHP-13-1701" class="indexterm"></a><a id="IDX-CHP-13-1702" class="indexterm"></a><a id="IDX-CHP-13-1703" class="indexterm"></a><a id="IDX-CHP-13-1704" class="indexterm"></a><a id="IDX-CHP-13-1705" class="indexterm"></a><a id="IDX-CHP-13-1706" class="indexterm"></a><a id="IDX-CHP-13-1707" class="indexterm"></a><a id="IDX-CHP-13-1708" class="indexterm"></a><a id="IDX-CHP-13-1709" class="indexterm"></a></p><p>Essentially, <code class="literal">screen</code> is a terminal multiplexer. If you are a system administrator working on remote servers, <code class="literal">screen</code>
 is a great tool for managing a remote computer with only a command line
 interface available. Besides allowing multiple shell sessions, <code class="literal">screen</code> also lets you disconnect, and then reconnect to that same <code class="literal">screen</code> session later.</p><p>The <code class="literal">screen</code> software package is available with FreeBSD. To <span class="strong"><strong>create and install the screen package</strong></span>, type the following from the FreeBSD server on which you want to use <code class="literal">screen</code>:<a id="IDX-CHP-13-1710" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>cd /usr/ports/sysutils/screen</code></strong>
# <strong class="userinput"><code>make install</code></strong></pre><p>To <span class="strong"><strong>use screen</strong></span>, run the <code class="literal">ssh</code> command from a client system to connect to the BSD server where <code class="literal">screen</code> is installed. Then simply type the following command:</p><pre class="programlisting">$ <strong class="userinput"><code>screen</code></strong></pre><p>If you ran <code class="literal">screen</code> from a Terminal window, after you see the license message press Enter and you should see a regular <code class="literal">bash</code> prompt in the window. To control <code class="literal">screen</code>,
 press the Ctrl+A key combo, followed by another keystroke. For example,
 Ctrl+A followed by ? (noted as Ctrl+A, ?) displays the help screen. 
With <code class="literal">screen</code> running, here are some commands and control keys you can use to operate <code class="literal">screen</code>.<a id="IDX-CHP-13-1711" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>screen -ls</code></strong>                      <em class="replaceable"><code>List active screens</code></em>
There is a screen on:</pre><pre class="programlisting">7089.pts-2.myserver    (Attached)    <em class="replaceable"><code>Shows screen is attached</code></em>
1 Socket in /var/run/screen/S-francois.
$ <strong class="userinput"><code>Ctrl+A, A</code></strong>           <em class="replaceable"><code>Change window title</code></em>
Set window's title to: My Server             <em class="replaceable"><code>Type a new title</code></em>
$ <strong class="userinput"><code>Ctrl+A, C</code></strong>           <em class="replaceable"><code>Create a new window</code></em>
$ <strong class="userinput"><code>Ctrl+A, "</code></strong>           <em class="replaceable"><code>Show active window titles</code></em>
Num Name                 Flags
  0 My Server                                <em class="replaceable"><code>Up/down arrows change windows</code></em>
  1 bash
$ <strong class="userinput"><code>Ctrl+A, Ctrl+D</code></strong>      <em class="replaceable"><code>Detach screen from terminal</code></em>
$ <strong class="userinput"><code>screen -ls</code></strong>          <em class="replaceable"><code>List active screens</code></em>
There is a screen on:
        7089.pts-2.myserver    (Detached)    <em class="replaceable"><code>Shows screen is detached</code></em>
1 Socket in /var/run/screen/S-francois.</pre><p>The <code class="literal">screen</code> session just shown resulted in two windows (each running a <code class="literal">bash</code> shell) being created. You can create as many as you like and name them as you choose. Also, instead of detaching from the <code class="literal">screen</code> session, you could have just closed it by exiting the shell in each open window (type <code class="literal">exit</code> or Ctrl+D).</p><p>When the <code class="literal">screen</code>
 session is detached, you are returned to the shell that was opened when
 you first logged into the server. You can reconnect to that screen 
session as described in the following "Reconnecting to a screen Session"
 section.</p><p><a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#control_keys_for_using_screen" title="Table 13-1. Control Keys for Using screen">Table 13-1</a> shows some other useful control key sequences available with <code class="literal">screen</code>.</p><div class="table"><a id="control_keys_for_using_screen"></a><p class="title"><strong>Table 13-1. Control Keys for Using screen</strong></p><div class="table-contents">

Keys | Description
-- | --
Ctrl+A, ? | Show help screen.
Ctrl+A, C | Create new window.
Ctrl+A, Ctrl+D | Detach screen from terminal. The screen session and its windows keep running.
Ctrl+A," | View list of windows.
Ctrl+A,' | Prompt for number or name of window to switch to.
Ctrl+A, Ctrl+N | Go to next window, if multiple screen windows are open.
Ctrl+A, n | View next window.
Ctrl+A, P | View previous window.
Ctrl+A, A | Rename current window.
Ctrl+A, W | Show the list of window names in the title bar.

</div></div><p><span class="strong"><strong>Reconnecting to a screen Session</strong></span></p><p>After
 you detach from a screen session, you can return to that screen again 
later (even after you log out and disconnect from the server). <span class="strong"><strong>To reconnect</strong></span> when only one screen is running, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -r</code></strong></pre><p>If there are several screen sessions running, <code class="literal">screen -r</code> won't work. For example, this shows what happens when two detached screen sessions are running:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -r</code></strong>
There are several suitable screens on:
        7089.pts-2.myserver    (Detached)
        7263.pts-2.myserver    (Detached)
Type "screen [-d] -r [pid.]tty.host" to resume one of them.</pre><p>As the output suggests, you could identify the <code class="literal">screen</code>
 session you want by its name (which, by default, is a combination of 
the session's process ID, tty name, and hostname). For example:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -r 7089.pts-2.myserver</code></strong></pre><p><span class="strong"><strong>Naming screen Sessions</strong></span></p><p>Instead of using the default names, you can <span class="strong"><strong>create more descriptive names for your screen sessions</strong></span> when you start <code class="literal">screen</code>. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -S mysession</code></strong>
$ <strong class="userinput"><code>screen -ls</code></strong>
There is a screen on:
        26523.mysession (Attached)</pre><p><span class="strong"><strong>Sharing screen Sessions</strong></span></p><p>The <code class="literal">screen</code> command also allows the <code class="literal">sharing of screens</code>.
 This feature is great for tech support, because each person connected 
to the session can both type into and watch the current session! 
Creating a named screen, as in the preceding section, makes this easier.
 Because you are sharing a screen, use either a temporary user account 
or temporary password, for security reasons. Then another person on a 
different computer can ssh to the server (using the same user name) and 
type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -x mysession</code></strong></pre><p>Just as with <code class="literal">screen -r</code>, if there's only one screen running, you don't need to specify which screen you're connecting to:</p><pre class="programlisting">$ <strong class="userinput"><code>screen -x</code></strong></pre></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_a_remote_windows_desktop"></a>Using a Remote Windows Desktop</h1></div></div></div><p>Many
 system administrators who become comfortable using a BSD desktop prefer
 to do administration of their Windows systems from BSD whenever 
possible. BSD systems provide tools such as rdesktop and tsclient, which
 enable you to connect to a Windows system running Windows Terminal 
Services.<a id="IDX-CHP-13-1712" class="indexterm"></a><a id="IDX-CHP-13-1713" class="indexterm"></a><a id="IDX-CHP-13-1714" class="indexterm"></a></p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Because
 there are no BSD or other UNIX implementations of Microsoft's 
proprietary Remote Desktop Protocol (RDP), there are no methods for 
doing RDP-enabled Remote Windows Desktops in FreeBSD. If you are 
interested in encrypted remote desktop solutions, refer to projects that
 use SSH to encrypt remote desktops, such as NoMachine (</em></span><code class="systemitem">www.nomachine.com</code><span class="emphasis"><em>)</em></span>.</p></div><p>To be able to <span class="strong"><strong>connect to your Windows system desktop from FreeBSD</strong></span>,
 you have to enable Remote Desktop from your Windows system. To do that 
from Windows XP (and others) rightclick My Computer and select 
Properties. Then choose the Remote tab from the System Properties window
 and select the Allow users to connect remotely to this computer check 
box. Select which users you want to let connect to the Windows box and 
click OK.</p><p>Now, from FreeBSD, you can use either the <code class="literal">rdesktop</code> or <code class="literal">tsclient</code> (a graphical wrapper around <code class="literal">rdesktop</code>)
 to connect to the Windows system using Remote Desktop Protocol (RDP). 
If those applications are not already installed, type the following from
 your FreeBSD system:</p><pre class="programlisting"># <strong class="userinput"><code>pkg_add -r rdesktop</code></strong>
# <strong class="userinput"><code>pkg_add -r tsclient</code></strong></pre><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="connecting_to_a_windows_desktop_with_tsc"></a>Connecting to a Windows Desktop with tsclient</h2></div></div></div><p>If you are used to using Windows' Remote Desktop Connection (formerly known as <span class="emphasis"><em>Terminal Services Client)</em></span>
 to connect from one Windows box to another, you will probably find the 
tsclient tool a good way to connect to a Windows desktop from a BSD 
system. Running <code class="literal">tsclient</code> opens a Terminal Server Client window that mimics the Windows remote desktop client's user interface.<a id="IDX-CHP-13-1715" class="indexterm"></a><a id="IDX-CHP-13-1716" class="indexterm"></a></p><p>When the tsclient package is installed, launch <code class="literal">tsclient</code> by selecting Applications </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Connecting to a Windows Desktop with tsclient" width="14" height="12"></div><pre class="programlisting">$ <strong class="userinput"><code>tsclient &amp;</code></strong></pre><p><a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#terminal_server_client_open_parenthesis" title="Figure 13-2. Terminal Server Client (tsclient) connects to Windows desktops">Figure 13-2</a> shows the Terminal Server Client window.</p><p>Probably
 all you need to enter on this screen is the name or IP address of the 
Windows system. You will probably be prompted for user name and 
password, depending on how the Windows system is configured. Select 
different tabs to further refine your connection to the remote Windows 
desktop.</p><div class="figure"><a id="terminal_server_client_open_parenthesis"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/1302.png" alt="Terminal Server Client (tsclient) connects to Windows desktops" width="358"></div></div><p class="title"><strong>Figure 13-2. Terminal Server Client (tsclient) connects to Windows desktops</strong></p></div><p>Note that <code class="literal">tsclient</code> can also be used as a client for VNC and XDMCP.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="connecting_to_a_windows_desktop_with_rde"></a>Connecting to a Windows Desktop with rdesktop</h2></div></div></div><p>If you prefer not to use the <code class="literal">tclient</code> wrapper described above, you can <span class="strong"><strong>log in to a remote Windows desktop</strong></span> using the <code class="literal">rdesktop</code> command. The <code class="literal">rdesktop</code>
 command requests a login to the Windows machine, then opens the Windows
 desktop for the user after you log in. Here are examples of the <code class="literal">rdesktop</code> command:<a id="IDX-CHP-13-1717" class="indexterm"></a><a id="IDX-CHP-13-1718" class="indexterm"></a><a id="IDX-CHP-13-1719" class="indexterm"></a><a id="IDX-CHP-13-1720" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>rdesktop 172.16.18.66</code></strong>             <em class="replaceable"><code>Login to desktop at IP address</code></em>
$ <strong class="userinput"><code>rdesktop -u chris -p M6pyXX win1</code></strong>  <em class="replaceable"><code>Identify user/password for host win1</code></em>
$ <strong class="userinput"><code>rdesktop -f win1</code></strong>                  <em class="replaceable"><code>Run rdesktop in full-screen mode</code></em>
$ <strong class="userinput"><code>rdesktop -r sound:local win1</code></strong>      <em class="replaceable"><code>Direct sound from server to client</code></em>
$ <strong class="userinput"><code>rdesktop -E win1</code></strong>                  <em class="replaceable"><code>Disable client/server encryption</code></em></pre><p>If
 you disable client/server encryption, the login packet is encrypted, 
but everything after that is not. Although this can improve performance 
greatly, anyone sniffing your LAN may be able to see your clear-text 
communications (including any interactive logins after the initial login
 packet). Other <code class="literal">rdesktop</code> options that can improve performance on your Windows desktop include <code class="literal">-m</code> (don't send mouse motion events), <code class="literal">-D</code> (hide window manager's decorations), and <code class="literal">-K</code> (don't override window manager key bindings).</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_remote_bsd_desktop_and_application"></a>Using Remote BSD Desktop and Applications</h1></div></div></div><p>The
 X Window System (X) should not be run on typical production servers for
 security and performance reasons. But thanks to the client-server 
nature of X, you can run an X-enabled program on a remote machine with 
its graphical output directed to your desktop. In that relationship, the
 application running from the remote machine is referred to as the <span class="emphasis"><em>X client</em></span>, and your desktop is the <span class="emphasis"><em>X server</em></span>.
 When running remote X applications on untrusted networks or the 
Internet, use SSH forwarding as described earlier. On trusted LANs, do 
it without SSH, as described here.<a id="IDX-CHP-13-1721" class="indexterm"></a><a id="IDX-CHP-13-1722" class="indexterm"></a><a id="IDX-CHP-13-1723" class="indexterm"></a><a id="IDX-CHP-13-1724" class="indexterm"></a><a id="IDX-CHP-13-1725" class="indexterm"></a><a id="IDX-CHP-13-1726" class="indexterm"></a><a id="IDX-CHP-13-1727" class="indexterm"></a></p><p>By default, your X desktop will not allow remote X applications to connect (pop-up) on your desktop. You can <span class="strong"><strong>allow remote apps on your desktop</strong></span> using the <code class="literal">xhost</code> command. On your local BSD display, use the <code class="literal">xhost</code> command to control which remote machines can connect to X and display applications on your desktop. Here are examples of <code class="literal">xhost</code>:</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Listening
 for remote X clients is disabled in FreeBSD by default. Before you 
allow access to your X display, you need to start your X desktop with 
the</em></span> <code class="literal">-listen_tcp</code> <span class="emphasis"><em>option. For example, start your desktop by typing:</em></span> <code class="literal">startx-listen_tcp</code>.</p></div><pre class="programlisting">$ <strong class="userinput"><code>xhost</code></strong>                   <em class="replaceable"><code>List allowed hosts</code></em>
access control enabled, only authorized clients can connect
$ <strong class="userinput"><code>xhost +</code></strong>                 <em class="replaceable"><code>Disable access control (dangerous)</code></em>
access control disabled, clients can connect from any host
$ <strong class="userinput"><code>xhost -</code></strong>                 <em class="replaceable"><code>Re-enable access control</code></em>
access control enabled, only authorized clients can connect
$ <strong class="userinput"><code>xhost remotemachine</code></strong>     <em class="replaceable"><code>Add an allowed host</code></em>
remotemachine being added to access control list</pre><p>Access control 
should be completely disabled only for troubleshooting purposes. 
However, with access enabled for a particular host machine (<span class="emphasis"><em>remotemachine</em></span>
 in this case), you can do the following from a shell on the remote 
computer to have X applications from that machine appear on the local 
desktop (in this case called <span class="emphasis"><em>localmachine</em></span>):</p><pre class="programlisting">$ <strong class="userinput"><code>export DISPLAY=localmachine:0</code></strong>           <em class="replaceable"><code>Set the DISPLAY to localmachine:0</code></em>
$ <strong class="userinput"><code>xterm &amp;</code></strong>                                 <em class="replaceable"><code>Open remote Terminal on local</code></em>
<strong class="userinput"><code>$ xclock &amp;</code></strong>                                <em class="replaceable"><code>Open remote clock on local</code></em>
<strong class="userinput"><code>$ gtali &amp;</code></strong>                                 <em class="replaceable"><code>Open remote dice game on local</code></em></pre><p>After setting the <code class="literal">DISPLAY</code> variable on <span class="emphasis"><em>remotemachine</em></span> to point to <span class="emphasis"><em>localmachine</em></span>, any application run from that shell on <span class="emphasis"><em>remotemachine</em></span> should appear on Desktop 0 on <span class="emphasis"><em>localmachine</em></span>. In this case, we started Terminal window, clock, and game applications.</p><p>Sharing
 X applications in this way between BSD and other UNIX-like hosts is 
pretty easy. However, it is not trivial to use across other computer 
platforms. If your desktop runs Windows, you have to run an X server. A 
free solution is Cygwin, which includes an X server. There are also 
feature-rich commercial X servers but they can be very expensive. To 
share remote desktops across different operating system platforms, we 
suggest you use Virtual Network Computing (VNC).<a id="IDX-CHP-13-1728" class="indexterm"></a><a id="IDX-CHP-13-1729" class="indexterm"></a></p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="sharing_desktops_using_vnc"></a>Sharing Desktops Using VNC</h1></div></div></div><p>Virtual Network Computing (VNC) consists of server and client software that enables you to assume remote control of a <span class="strong"><strong>full desktop display from one computer on another</strong></span>.
 In FreeBSD and similar systems, you need the VNC package to access a 
remote desktop on your display (client) or share a desktop from your 
computer (server). To install those VNC client and server software 
components, type the following:<a id="IDX-CHP-13-1730" class="indexterm"></a><a id="IDX-CHP-13-1731" class="indexterm"></a><a id="IDX-CHP-13-1732" class="indexterm"></a><a id="IDX-CHP-13-1733" class="indexterm"></a><a id="IDX-CHP-13-1734" class="indexterm"></a><a id="IDX-CHP-13-1735" class="indexterm"></a><a id="IDX-CHP-13-1736" class="indexterm"></a><a id="IDX-CHP-13-1737" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>pkg_add -r vnc</code></strong></pre><p>VNC
 client and server are available for, and interoperable with, many 
different operating systems. VNC servers are available on BSD, Linux, 
Windows (32-bit), Mac OS X, and UNIX systems. VNC clients are offered on
 those, and many other types of systems (including OS/2, PalmOS, and 
even as a Java application running in a web browser).</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Opening
 access to manipulate your desktop represents a security risk. You can 
help minimize that risk by running the VNC server on the local host 
only, then having remote users connect to the machine using SSH (or 
Putty from Windows systems)</em></span>.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="setting_up_the_vnc_server"></a>Setting Up the VNC Server</h2></div></div></div><p>Because
 VNC shares desktops on a per-user basis, you can start by logging in as
 the user whose desktop you want to share. As that user, you want to 
create a VNC password and launch the VNC server. Here's how:</p><div class="orderedlist"><ol class="orderedlist"><li class="listitem"><p>Create a directory to hold the VNC settings:</p><pre class="programlisting">$ <strong class="userinput"><code>mkdir $HOME/.vnc</code></strong></pre></li><li class="listitem"><p>Create a VNC password for that user:</p><pre class="programlisting">$ <strong class="userinput"><code>vncpasswd</code></strong>
Password: <strong class="userinput"><code>*******</code></strong>
Verify: <strong class="userinput"><code>*******</code></strong></pre></li><li class="listitem"><p>Finally, you can start the VNC service (<code class="literal">vncserver</code>) either by running <code class="literal">vncserver</code>
 directly from the shell or by adding the command to a start-up file 
that is launched each time the system boots. For now, run the following 
command to start the VNC server:</p><pre class="programlisting">$ <strong class="userinput"><code>vncserver</code></strong></pre><p>If
 you are using the firewall built into your system, make sure you open 
the port(s) for VNC. Each display runs on its own port. Display number N
 is accessed on TCP port 5900+N. For example, display 1 is accessible on
 port 5901. Refer to <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch14.html" title="Chapter 14. Locking Down Security">Chapter 14</a> for more details on firewalls.</p></li></ol></div><p>The
 vncserver command will start an Xvnc process to listen on the first 
available display (probably :1). It will also create a basic set of X 
applications to start when someone connects to the server (in the <code class="literal">$HOME/.vnc/xstartup</code>
 file). You can add or change those applications as you like, including 
the window manager used (twm is the default). In that same directory are
 log files and the VNC <code class="literal">passwd</code> file.</p><p>A
 VNC client, with access to your computer and your password, can connect
 to your VNC service as described in the next section. If you are 
setting up the VNC service temporarily, after the client is done 
connecting to your VNC service, you can kill the VNC server as follows:<a id="IDX-CHP-13-1738" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>vncserver -kill :1</code></strong>
Killing Xvnc process ID 49901</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="starting_up_the_vnc_client"></a>Starting Up the VNC Client</h2></div></div></div><p>With
 the VNC server running, you can connect to a desktop on that server 
from any of the client systems mentioned earlier (BSD, Windows, Linux, 
Mac OS X, UNIX, and so on). For example, assuming your VNC server is on a
 system named <code class="literal">myserver</code>, you could type the following command to <span class="strong"><strong>start that remote desktop</strong></span> from another BSD system:<a id="IDX-CHP-13-1739" class="indexterm"></a><a id="IDX-CHP-13-1740" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>vncviewer myserver:1</code></strong>          <em class="replaceable"><code>Connect to VNC service on myserver display 1</code></em></pre><p>You can also use <code class="literal">tsclient</code> to connect; for this example, you would just specify <code class="literal">myserver:1</code> as the computer and VNC as the protocol. By default, once you connect via VNC, all you get is a very basic window manager (<code class="literal">twm</code>) and a terminal. <span class="strong"><strong>To get the full desktop</strong></span> next time the user logs in, you should edit your VNC <code class="literal">$HOME/.vnc/xstartup</code> file on the VNC server. For example, log in as the user who started the server and type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>vi $HOME/.vnc/xstartup</code></strong></pre><p>When
 editing that file, change the following lines to include the window 
manager you want (replace twm) and applications you want (replace or add
 applications starting with the xterm line). Here is an example of the 
contents of that file:</p><pre class="programlisting">#!/bin/sh

 [ -r $HOME/.Xresources ] &amp;&amp; xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &amp;
xterm -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &amp;
twm &amp;</pre><p>On older version of the VNC software, the file may not
 exist. So create it and add the two lines above. After creating the 
file, set its permissions as follows:</p><pre class="programlisting"># <strong class="userinput"><code>chmod 755 $HOME/.vnc/xstartup</code></strong>
Then, for the changes to take effect you need to kill and restart the VNC server.</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_vnc_on_untrusted_networks_with_ssh"></a>Using VNC on Untrusted Networks with SSH</h2></div></div></div><p>VNC
 is a considered to be an insecure protocol. The password is sent using 
fairly weak encryption and the rest of the session is not encrypted at 
all. For that reason, when using VNC over an untrusted network or the 
Internet, we recommend you tunnel it over SSH.<a id="IDX-CHP-13-1741" class="indexterm"></a><a id="IDX-CHP-13-1742" class="indexterm"></a><a id="IDX-CHP-13-1743" class="indexterm"></a><a id="IDX-CHP-13-1744" class="indexterm"></a><a id="IDX-CHP-13-1745" class="indexterm"></a><a id="IDX-CHP-13-1746" class="indexterm"></a><a id="IDX-CHP-13-1747" class="indexterm"></a></p><p>For a general description of how the SSH service works, refer to the "<a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#doing_remote_login_and_tunneling_with_ss" title="Doing Remote Login and Tunneling with SSH">Doing Remote Login and Tunneling with SSH</a>" section earlier in this chapter. To forward VNC display 2 (port 5902) on the computer named <code class="literal">myserver</code>, to the same local port, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -L 5902:localhost:5902 myserver</code></strong></pre><p>In
 case VNC is already running on the client, you could assign the service
 to an arbitrary port (to avoid running into the same port number). For 
example:</p><pre class="programlisting">$ <strong class="userinput"><code>ssh -L 55902:localhost:5902 user@myserver</code></strong>
$ <strong class="userinput"><code>vncviewer localhost:55902</code></strong></pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>If you start using VNC routinely, you may want to look at</em></span> <code class="literal">tightvnc</code><span class="emphasis"><em>. The</em></span> <code class="literal">tightvnc</code> <span class="emphasis"><em>project
 provides another open source implementation of the VNC protocol, under 
active development and with newer features and optimizations. These 
features include built-in ssh tunneling</em></span>.</p></div></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="sharing_a_vnc_desktop_with_vino"></a>Sharing a VNC Desktop with Vino</h2></div></div></div><p>If you're running GNOME and would like to <span class="strong"><strong>share your existing GNOME desktop</strong></span> (<code class="literal">display :0</code>), you can do so with Vino (as root, type <code class="literal">pkg_add -r vino</code>). From the GNOME Desktop panel, select System </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Sharing a VNC Desktop with Vino" width="14" height="12"></div><p>In
 the Remote Desktop Preferences window, selecting the "Allow other users
 to view your desktop" check box enables remote VNC viewers to view your
 desktop; by contrast, selecting the "Allow other users to control your 
desktop" check box enables others to manipulate your desktop with their 
mouse and keyboard.</p><p>If the "Ask you for confirmation" check box is
 selected, a remote request to view your desktop causes a pop-up window 
to okay the connection before the requestor can see your desktop. 
Selecting the "Require the user to enter this password" check box is a 
good idea, to prevent those without a password from viewing your 
desktop. (Be sure the password is at least eight characters.)</p><div class="figure"><a id="vino_lets_remote_users_view_comma_and_po"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/1303.png" alt="Vino lets remote users view, and possibly control, your desktop." width="336"></div></div><p class="title"><strong>Figure 13-3. Vino lets remote users view, and possibly control, your desktop.</strong></p></div><p>As
 the Remote Desktop Preferences window notes, you can use vncviewer from
 another BSD system (with the address and display number shown) to 
display the shared desktop to another system. However, VNC clients from 
many different operating systems should work as well.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id12"></a>Summary</h1></div></div></div><p>If
 you ever find yourself in a position where you need to administer 
multiple BSD systems, you have a rich set of commands with BSD systems 
for doing remote system administration. The Secure Shell (SSH) facility 
offers encrypted communications between clients and servers for remote 
login, tunneling, and file transfer.</p><p>Virtual Network Computing 
(VNC) lets one BSD system share its desktop with a client system so that
 the remote desktop appears right on the client's desktop. With tools 
such as Vino, you can even share a desktop in such a way that the VNC 
server and client can both work from the same desktop at the same time.</p></div>Chapter 13. Doing Remote System Administration

IN THIS CHAPTER

Configuring SSH

Using SSH for remote login

Using SSH to do tunneling

Using SSH to provide proxy service

Using SSH with private keys

Using screen remote multiplexing terminal

Accessing remote Windows desktops

Sharing remote desktops with VNC

Most professional BSD administrators do not run a graphical interface on their Internet servers. As a result, when you need to access other computers for remote administration, you will almost surely need to work from the command line at some time. Luckily, there are many feature-rich BSD commands to help you do so.

Tools associated with the Secure Shell (SSH) service not only allow remote login and file transfer, but they also offer encrypted communication to keep your remote administration work secure. With tools such as Virtual Network Computing (VNC), you can have a server's remote desktop appear on your local client computer. These and other features for doing remote systems administration are described in this chapter.
Doing Remote Login and Tunneling with SSH

BSD systems, like their big brother UNIX, grew up on university networks. At a time when the only users of these networks were students and professors, and with networks mostly isolated from each other, there was little need for security.

Applications and protocols that were designed in those times (the 1970s and 1980s) reflect that lack of concern for encryption and authentication. SMTP is a perfect example of that. This is also true of the first generation of UNIX remote tools: telnet, ftp (file transfer protocol), rsh (remote shell), rcp (remote copy), rexec (remote execution) and rlogin (remote login). These tools send user credentials and traffic in clear text. For that reason, they are very dangerous to use on the public, untrusted Internet, and have become mostly deprecated and replaced with the Secure Shell (SSH) commands (ssh, scp, sftp commands, and related services).

Although there are still some uses for the legacy remote commands (see the "[Using Legacy Communications Tools](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#using_legacy_communications_tools)" sidebar), most of this section describes how to use SSH commands to handle most of your needs for remote communications commands.

Using Legacy Communications Tools

Despite the fact that SSH provides better tools for remote communications, legacy communications commands, sometimes referred to as r commands, are still included with most major BSD distributions. Some of these tools will perform faster than equivalent SSH commands because they don't need to do encryption. So some old-school UNIX administrators may use them occasionally on private networks or still include them in old scripts. Although, for the most part, you should ignore these legacy remote commands, one of these commands in particular can be useful in some cases: telnet.

The telnet command is still used to communicate with some network appliances (routers, switches, UPSes, and so on) that do not have the horsepower to run an ssh daemon. Even though it poses a security risk, some appliance manufactures include telnet support anyway.

One good way to use the telnet command, however, is for troubleshooting many Internet protocols such as POP3, SMTP, HTTP, and others. Under the hood, these plain-text protocols are simply automated telnet sessions during which a client (such as a browser or mail user agent) exchanges text with a server. The only difference is the TCP port in use. Here is an example of how you could telnet to the HTTP port (80) of a web server:

$ telnet www.example.com 80
Trying 208.77.188.166...
Connected to www.example.com.
Escape character is '^]'.
GET /index.html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
 <html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
       <head>
              <title>My Web server...

Similarly you can telnet to a mail server on port 25 (SMTP) and 110 (POP3) and issue the proper commands to troubleshoot e-mail problems. For more complete descriptions of using the telnet command to troubleshoot network protocols, refer to Linux Troubleshooting Bible (ISBN 076456997X, Wiley Publishing, 2004), pages 505 and 508.

If you need to forcefully exit your telnet session, type the escape sequence (Ctrl+] by default). This will stop sending your keyboard input to the remote end and bring you to the telnet command prompt where can type quit or ? for more options.
Configuring SSH

Nowadays, the all-purpose tool of remote system administration is Secure Shell (SSH). SSH commands and services replace all the old remote tools, add strong encryption, public keys, and many other features. The most common implementation of SSH in the free and open source software world is OpenSSH (www.openssh.com), maintained by the OpenBSD project. OpenSSH provides both client and server components. Here are a few facts about SSH:

    For Windows, you can use the SSH tools within Cygwin (www.cygwin.com). But unless you're already using Cygwin (a UNIX-like environment for Windows), we recommend PuTTY (www.chiark.greenend.org/uk/sgatatham/putty). PuTTY is a powerful open source Telnet/SSH client.

    Use SSH version 2 whenever possible, because it is the most secure. Some SSH-enabled network appliances may only support older, less secure versions. OpenSSH supports all versions. Some older BSD systems accepted SSH v1 and v2 connections. Newer releases accept version 2 by default.

    In FreeBSD, to enable the SSH service, check that the following line is contained in the /etc/rc.conf file (which it should be by default):

    sshd_enable="YES"

    To configure the service, edit the /etc/ssh/sshd_config file.

    To configure the ssh client, edit the /etc/ssh/ssh_config file.

If you prefer to use graphical tools to administer your remote BSD system, you can enable X11 Tunneling (also called X11 Port Forwarding). With X11 Tunneling enabled (on both the SSH client and server), you can start an X application on the server and have it displayed on the client. All communication across that connection is encrypted.

FreeBSD comes with X11 forwarding turned on (X11Forwarding yes) for the server (sshd daemon). You still need to enable it on the client side. To enable X11 forwarding on the client for a one-time session, connect with the following command:

$ ssh -X francois@myserver

To enable X11 forwarding permanently for all users, add Forwardx11 yes to /etc/ssh/ssh_config. To enable it permanently for a specific user only, add the lines to that user's ~/.ssh/config. After those settings have been added, the–X option is no longer required to use X11 Tunneling. Run ssh to connect to the remote system as you would normally. To test that the tunneling is working, run xclock after ssh'ing into the remote machine, and it should appear on your client desktop.

SSH Tunneling is an excellent way to securely use remote graphical tools!
Logging in Remotely with ssh

To securely log in to a remote host, you can use either of two different syntaxes to specify the user name:

$ ssh -l francois myserver
$ ssh francois@myserver

However, scp and sftp commands (discussed in [Chapter 12](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html)) only support the [user@server](mailto:user@server) syntax, so we recommend you get used to that one. If you don't specify the user name, ssh will attempt to log in using the same user you are logged in as locally. When connected, if you need to forcefully exit your ssh session, type the escape sequence of a tilde followed by a period (~.).

Accessing SSH on a Different Port

For security purposes, a remote host may have its SSH service listening to a different port than the default port number 22. If that's the case, use the -p option to ssh to contact that service:

$ ssh -p 12345 francois@turbosphere.com    Connect to SSH on port 12345

Using SSH to Do Tunneling (X11 Port Forwarding)

With SSH tunneling configured as described earlier, the SSH service forwards X Window System clients to your local display. However, tunneling can be used with other TCP-based protocols as well.

Tunneling for X11 Clients

The following sequence of commands illustrates starting an SSH session, then starting a few X applications so they appear on the local desktop:

$ ssh -x francois@myserver                Start ssh connection to myserver
francois@myserver's password: *******
[francois@myserver ~}$ echo $DISPLAY   Show the current X display entry
localhost:10.0                      SSH sets display to localhost:10.0
[francois@myserver ~}$ xeyes&               Show moving desktop eyes
[francois@myserver ~}$ gnome-system-monitor&Monitor system activities
[francois@myserver ~}$ xcalc&               Use a calculator

As more connections are requested, the $DISPLAY will be set to 11.0, 12.0, and so on.

Tunneling for CUPS Printing Remote Administration

X11 is not the only protocol that can be tunneled over SSH. You can forward any TCP port with SSH. This is a great way to configure secure tunnels quickly and easily. No configuration is required on the server side.

For example, myserver is a print server with the CUPS printing service's web-based user interface enabled (running on port 631). That GUI is only accessible from the local machine. On my client PC, I tunnel to that service using ssh with the following options:

$ ssh -L 1234:localhost:631 myserver

This example forwards port 1234 on my client PC to localhost port 631 on the server. I can now browse to http://localhost:1234 on my client PC. This will be redirected to cupsd listening on port 631 on the server. Note that you need root privilege to forward ports with numbers less than 1024.

Tunneling to an Internet Service

Another example of using SSH tunneling is when your local machine is blocked from connecting to the Internet, but you can get to another machine (myserver) that has an Internet connection. The following example enables you to visit the Google.com web site (HTTP, TCP port 80) across an SSH connection to a computer named myserver that has a connection to the Internet:

$ ssh -L 12345:google.com:80 myserver

With this example, any connection to the local port 12345 is directed across an SSH tunnel to myserver, which in turn opens a connection to Google.com port 80. You can now browse to http://localhost:12345 and use myserver as a relay to the Google.com web site. Since you only intend to use ssh to forward a port, and not to obtain a shell on the server, you can add the -N option to prevent the execution of remote commands:

$ ssh -L 12345:google.com:80 -N myserver

Using SSH as a SOCKS Proxy

The previous example demonstrates that you can forward a port from the client to a machine other than the server. In the real world, the best way to get your browser traffic out of your local network via an encrypted tunnel is using SSH's built-in SOCKS proxy feature. For example:

$ ssh -D 12345 myserver

The dynamic (-D) option of ssh enables you to log in to myserver (as usual). As long as the connection is open, all requests directed to port 12345 are then forwarded to myserver. Next, set your browser of choice to use localhost port 12345 as a SOCKS v4 proxy and you're good to go.

For example, to get to the Connection Settings window in your Firefox browser select Edit
Logging in Remotely with ssh
Use the Firefox Connections Settings window for proxy configuration.

Figure 13-1. Use the Firefox Connections Settings window for proxy configuration.

To test your setup, try disconnecting your ssh session and browsing to any web site. Your browser should give you a proxy error.

From a Windows client, the same port forwarding can be accomplished in Putty by selecting Connection
Use the Firefox Connections Settings window for proxy configuration.

Using ssh with Public Key Authentication

Up to this point, we've only used ssh with the default password authentication. The ssh command also supports public key authentication. This offers several benefits:

    Automated logins for scripts and cron jobs: By assigning an empty passphrase you can use ssh in a script to log in automatically. Although this is convenient, it is also dangerous, because anybody who gets to your key file can connect to any machine you can. Configuring for automatic login can also be done with a passphrase and a key agent. This is a trade-off between convenience and security, as explained below.

    A two-factor authentication: When using a passphrase-protected key for interactive logins, authentication is done using two factors (the key and the passphrase) instead of one.

Using Public Key Logins

Here's the process for setting up key-based communications between two BSD systems. In the following example, we use empty passphrases for no-password logins. If you prefer to protect your key with a passphrase, simply enter it when prompted during the first step (key pair creation).

On the client system, run the following ssh-keygen command to generate the key pair while logged in as the user who needs to initiate communications:

$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/chris/.ssh/id_rsa): <Enter>
Enter passphrase (empty for no passphrase): <Enter>
Enter same passphrase again: <Enter>
Your identification has been saved in /home/chris/.ssh/id_rsa.
Your public key has been saved in /home/chris/.ssh/id_rsa.pub.
The key fingerprint is:
ac:db:a4:8e:3f:2a:90:4f:05:9f:b4:44:74:0e:d3:db chris@host.domain.com

Note that at each prompt you pressed the Enter key to create the default key file name and to enter (and verify) an empty passphrase. You now have a private key that you need to keep very safe, especially since in this procedure you didn't protect it with a passphrase.

You also now have a public key (id_rsa.pub), which was created by the previous command. This public key needs to be installed on hosts you want to connect to. The content of ~/.ssh/id_rsa.pub needs to be copied (securely) to ~/.ssh/authorized_keys for the user you want to ssh to on the remote server. The authorized_keys file can contain more than one public key, if multiple users use ssh to connect to this account.

Log in to the remote server system as the user that you will want to ssh as with the key. If you don't already have a ~/.ssh directory, the first step is to create it as follows:

$ cd
$ mkdir .ssh
$ chmod 700 .ssh

The next step is to copy (securely) the public key file from the client and put it in an authorized keys file on the server. This can be accomplished using scp. For example, assuming the client system named myclient and client user named chris, type the following on the server:

$ scp chris@myclient:/home/chris/.ssh/id_rsa.pub  Get client id_rsa.pub
$ cat id_rsa.pub >> ~/.ssh/authorized_keys Add to your keys
$ chmod 600 ~/.ssh/authorized_keys               Close permissions
$ rm id_rsa.pub              Delete public key after copying its content

This procedure can also be accomplished by editing the ~/.ssh/authorized_keys text file on the server and copying and pasting the public key from the client. Make sure you do so securely over ssh, and make sure not to insert any line breaks in the key. The entire key should fit on one single line, even if it wraps on your screen.

Then from the client (using the client and server user accounts you just configured), you can just ssh to the server and the key will be used. If you set a passphrase, you will be asked for it as you would for a password.

Saving Private Keys to Use from a USB Flash Drive

If you'd like to store your private key somewhere safer than your hard drive, you can use a USB flash drive (sometimes called a thumbdrive or pen drive):

$ mv ~/.ssh/id_rsa /media/
THUMBDRIVE1/myprivatekey

And then, when you want to use the key, insert the USB drive and type the following:

$ ssh -i /media/
THUMBDRIVE1/myprivatekey chris@myserver

Using keys with passphrases is more secure than simple passwords, but also more cumbersome. To make your life easier, you can use ssh-agent to store unlocked keys for the duration of your session. When you add an unlocked key to your running ssh-agent, you can run ssh using the key without being prompted for the passphrase each time.

To see what the ssh-agent command does, run the command with no option. A three-line bash script appears when you run it, as follows:

$ ssh-agent
SSH_AUTH_SOCK=/tmp/ssh-SkEQZ18329/agent.18329; export SSH_AUTH_SOCK;
SSH_AGENT_PID=18330; export SSH_AGENT_PID;
echo Agent pid 18330;

The first two lines of the output just shown need to be executed by your shell. Copy and paste those lines into your shell now. You can avoid this extra step by starting ssh-agent and having the bash shell evaluate its output by typing the following:

$ eval 'ssh-agent'
Agent pid 18408

You can now unlock keys and add them to your running agent. Assuming you have already run the ssh-keygen command to create a default key, let's add that default key using the ssh-add command:

$ ssh-add
Enter passphrase for /home/chris/.ssh/id_rsa: *******
Identity added: /home/chris/.ssh/id_rsa (/home/chris/.ssh/id_rsa)

Next you could add the key you stored on the USB thumbdrive:

$ ssh-add /media/
THUMBDRIVE1/myprivatekey

Use the -l option to ssh-add to list the keys stored in the agent:

$ ssh-add -l
2048 f7:b0:7a:5a:65:3c:cd:45:b5:1c:de:f8:26:ee:8d:78 /home/chris/.ssh/id_rsa
(RSA)
2048 f7:b0:7a:5a:65:3c:cd:45:b5:1c:de:f8:26:ee:8d:78
/media/THUMBDRIVE1/myprivatekey (RSA)

To remove one key from the agent, for example the one from the USB thumbdrive, run ssh-add with the -d option as follows:

$ ssh-add -d /media/
THUMBDRIVE1/myprivatekey

To remove all the keys stored in the agent, use the -D option:

$ ssh-add -D

Using screen: A Rich Remote Shell

The ssh command gives you only one screen. If you lose that screen, you lose all you were doing on the remote computer. That can be very bad if you were in the middle of something important, such as a 12-hour compile. And if you want to do three things at once, for example vi httpd.conf, tail -f error_log, service httpd reload, you need to open three separate ssh sessions.

Essentially, screen is a terminal multiplexer. If you are a system administrator working on remote servers, screen is a great tool for managing a remote computer with only a command line interface available. Besides allowing multiple shell sessions, screen also lets you disconnect, and then reconnect to that same screen session later.

The screen software package is available with FreeBSD. To create and install the screen package, type the following from the FreeBSD server on which you want to use screen:

# cd /usr/ports/sysutils/screen
# make install

To use screen, run the ssh command from a client system to connect to the BSD server where screen is installed. Then simply type the following command:

$ screen

If you ran screen from a Terminal window, after you see the license message press Enter and you should see a regular bash prompt in the window. To control screen, press the Ctrl+A key combo, followed by another keystroke. For example, Ctrl+A followed by ? (noted as Ctrl+A, ?) displays the help screen. With screen running, here are some commands and control keys you can use to operate screen.

$ screen -ls                      List active screens
There is a screen on:

7089.pts-2.myserver    (Attached)    Shows screen is attached
1 Socket in /var/run/screen/S-francois.
$ Ctrl+A, A           Change window title
Set window's title to: My Server             Type a new title
$ Ctrl+A, C           Create a new window
$ Ctrl+A, "           Show active window titles
Num Name                 Flags
  0 My Server                                Up/down arrows change windows
  1 bash
$ Ctrl+A, Ctrl+D      Detach screen from terminal
$ screen -ls          List active screens
There is a screen on:
        7089.pts-2.myserver    (Detached)    Shows screen is detached
1 Socket in /var/run/screen/S-francois.

The screen session just shown resulted in two windows (each running a bash shell) being created. You can create as many as you like and name them as you choose. Also, instead of detaching from the screen session, you could have just closed it by exiting the shell in each open window (type exit or Ctrl+D).

When the screen session is detached, you are returned to the shell that was opened when you first logged into the server. You can reconnect to that screen session as described in the following "Reconnecting to a screen Session" section.

[Table 13-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#control_keys_for_using_screen) shows some other useful control key sequences available with screen.

Table 13-1. Control Keys for Using screen

Keys
	

Description

Ctrl+A, ?
	

Show help screen.

Ctrl+A, C
	

Create new window.

Ctrl+A, Ctrl+D
	

Detach screen from terminal. The screen session and its windows keep running.

Ctrl+A,"
	

View list of windows.

Ctrl+A,'
	

Prompt for number or name of window to switch to.

Ctrl+A, Ctrl+N
	

Go to next window, if multiple screen windows are open.

Ctrl+A, n
	

View next window.

Ctrl+A, P
	

View previous window.

Ctrl+A, A
	

Rename current window.

Ctrl+A, W
	

Show the list of window names in the title bar.

Reconnecting to a screen Session

After you detach from a screen session, you can return to that screen again later (even after you log out and disconnect from the server). To reconnect when only one screen is running, type the following:

$ screen -r

If there are several screen sessions running, screen -r won't work. For example, this shows what happens when two detached screen sessions are running:

$ screen -r
There are several suitable screens on:
        7089.pts-2.myserver    (Detached)
        7263.pts-2.myserver    (Detached)
Type "screen [-d] -r [pid.]tty.host" to resume one of them.

As the output suggests, you could identify the screen session you want by its name (which, by default, is a combination of the session's process ID, tty name, and hostname). For example:

$ screen -r 7089.pts-2.myserver

Naming screen Sessions

Instead of using the default names, you can create more descriptive names for your screen sessions when you start screen. For example:

$ screen -S mysession
$ screen -ls
There is a screen on:
        26523.mysession (Attached)

Sharing screen Sessions

The screen command also allows the sharing of screens. This feature is great for tech support, because each person connected to the session can both type into and watch the current session! Creating a named screen, as in the preceding section, makes this easier. Because you are sharing a screen, use either a temporary user account or temporary password, for security reasons. Then another person on a different computer can ssh to the server (using the same user name) and type the following:

$ screen -x mysession

Just as with screen -r, if there's only one screen running, you don't need to specify which screen you're connecting to:

$ screen -x

Using a Remote Windows Desktop

Many system administrators who become comfortable using a BSD desktop prefer to do administration of their Windows systems from BSD whenever possible. BSD systems provide tools such as rdesktop and tsclient, which enable you to connect to a Windows system running Windows Terminal Services.
Note

Because there are no BSD or other UNIX implementations of Microsoft's proprietary Remote Desktop Protocol (RDP), there are no methods for doing RDP-enabled Remote Windows Desktops in FreeBSD. If you are interested in encrypted remote desktop solutions, refer to projects that use SSH to encrypt remote desktops, such as NoMachine (www.nomachine.com).

To be able to connect to your Windows system desktop from FreeBSD, you have to enable Remote Desktop from your Windows system. To do that from Windows XP (and others) rightclick My Computer and select Properties. Then choose the Remote tab from the System Properties window and select the Allow users to connect remotely to this computer check box. Select which users you want to let connect to the Windows box and click OK.

Now, from FreeBSD, you can use either the rdesktop or tsclient (a graphical wrapper around rdesktop) to connect to the Windows system using Remote Desktop Protocol (RDP). If those applications are not already installed, type the following from your FreeBSD system:

# pkg_add -r rdesktop
# pkg_add -r tsclient

Connecting to a Windows Desktop with tsclient

If you are used to using Windows' Remote Desktop Connection (formerly known as Terminal Services Client) to connect from one Windows box to another, you will probably find the tsclient tool a good way to connect to a Windows desktop from a BSD system. Running tsclient opens a Terminal Server Client window that mimics the Windows remote desktop client's user interface.

When the tsclient package is installed, launch tsclient by selecting Applications
Connecting to a Windows Desktop with tsclient

$ tsclient &

[Figure 13-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#terminal_server_client_open_parenthesis) shows the Terminal Server Client window.

Probably all you need to enter on this screen is the name or IP address of the Windows system. You will probably be prompted for user name and password, depending on how the Windows system is configured. Select different tabs to further refine your connection to the remote Windows desktop.
Terminal Server Client (tsclient) connects to Windows desktops

Figure 13-2. Terminal Server Client (tsclient) connects to Windows desktops

Note that tsclient can also be used as a client for VNC and XDMCP.
Connecting to a Windows Desktop with rdesktop

If you prefer not to use the tclient wrapper described above, you can log in to a remote Windows desktop using the rdesktop command. The rdesktop command requests a login to the Windows machine, then opens the Windows desktop for the user after you log in. Here are examples of the rdesktop command:

$ rdesktop 172.16.18.66             Login to desktop at IP address
$ rdesktop -u chris -p M6pyXX win1  Identify user/password for host win1
$ rdesktop -f win1                  Run rdesktop in full-screen mode
$ rdesktop -r sound:local win1      Direct sound from server to client
$ rdesktop -E win1                  Disable client/server encryption

If you disable client/server encryption, the login packet is encrypted, but everything after that is not. Although this can improve performance greatly, anyone sniffing your LAN may be able to see your clear-text communications (including any interactive logins after the initial login packet). Other rdesktop options that can improve performance on your Windows desktop include -m (don't send mouse motion events), -D (hide window manager's decorations), and -K (don't override window manager key bindings).
Using Remote BSD Desktop and Applications

The X Window System (X) should not be run on typical production servers for security and performance reasons. But thanks to the client-server nature of X, you can run an X-enabled program on a remote machine with its graphical output directed to your desktop. In that relationship, the application running from the remote machine is referred to as the X client, and your desktop is the X server. When running remote X applications on untrusted networks or the Internet, use SSH forwarding as described earlier. On trusted LANs, do it without SSH, as described here.

By default, your X desktop will not allow remote X applications to connect (pop-up) on your desktop. You can allow remote apps on your desktop using the xhost command. On your local BSD display, use the xhost command to control which remote machines can connect to X and display applications on your desktop. Here are examples of xhost:
Note

Listening for remote X clients is disabled in FreeBSD by default. Before you allow access to your X display, you need to start your X desktop with the -listen_tcp option. For example, start your desktop by typing: startx-listen_tcp.

$ xhost                   List allowed hosts
access control enabled, only authorized clients can connect
$ xhost +                 Disable access control (dangerous)
access control disabled, clients can connect from any host
$ xhost -                 Re-enable access control
access control enabled, only authorized clients can connect
$ xhost remotemachine     Add an allowed host
remotemachine being added to access control list

Access control should be completely disabled only for troubleshooting purposes. However, with access enabled for a particular host machine (remotemachine in this case), you can do the following from a shell on the remote computer to have X applications from that machine appear on the local desktop (in this case called localmachine):

$ export DISPLAY=localmachine:0           Set the DISPLAY to localmachine:0
$ xterm &                                 Open remote Terminal on local
$ xclock &                                Open remote clock on local
$ gtali &                                 Open remote dice game on local

After setting the DISPLAY variable on remotemachine to point to localmachine, any application run from that shell on remotemachine should appear on Desktop 0 on localmachine. In this case, we started Terminal window, clock, and game applications.

Sharing X applications in this way between BSD and other UNIX-like hosts is pretty easy. However, it is not trivial to use across other computer platforms. If your desktop runs Windows, you have to run an X server. A free solution is Cygwin, which includes an X server. There are also feature-rich commercial X servers but they can be very expensive. To share remote desktops across different operating system platforms, we suggest you use Virtual Network Computing (VNC).
Sharing Desktops Using VNC

Virtual Network Computing (VNC) consists of server and client software that enables you to assume remote control of a full desktop display from one computer on another. In FreeBSD and similar systems, you need the VNC package to access a remote desktop on your display (client) or share a desktop from your computer (server). To install those VNC client and server software components, type the following:

# pkg_add -r vnc

VNC client and server are available for, and interoperable with, many different operating systems. VNC servers are available on BSD, Linux, Windows (32-bit), Mac OS X, and UNIX systems. VNC clients are offered on those, and many other types of systems (including OS/2, PalmOS, and even as a Java application running in a web browser).
Note

Opening access to manipulate your desktop represents a security risk. You can help minimize that risk by running the VNC server on the local host only, then having remote users connect to the machine using SSH (or Putty from Windows systems).
Setting Up the VNC Server

Because VNC shares desktops on a per-user basis, you can start by logging in as the user whose desktop you want to share. As that user, you want to create a VNC password and launch the VNC server. Here's how:

    Create a directory to hold the VNC settings:

    $ mkdir $HOME/.vnc

    Create a VNC password for that user:

    $ vncpasswd
    Password: *******
    Verify: *******

    Finally, you can start the VNC service (vncserver) either by running vncserver directly from the shell or by adding the command to a start-up file that is launched each time the system boots. For now, run the following command to start the VNC server:

    $ vncserver

    If you are using the firewall built into your system, make sure you open the port(s) for VNC. Each display runs on its own port. Display number N is accessed on TCP port 5900+N. For example, display 1 is accessible on port 5901. Refer to [Chapter 14](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch14.html) for more details on firewalls.

The vncserver command will start an Xvnc process to listen on the first available display (probably :1). It will also create a basic set of X applications to start when someone connects to the server (in the $HOME/.vnc/xstartup file). You can add or change those applications as you like, including the window manager used (twm is the default). In that same directory are log files and the VNC passwd file.

A VNC client, with access to your computer and your password, can connect to your VNC service as described in the next section. If you are setting up the VNC service temporarily, after the client is done connecting to your VNC service, you can kill the VNC server as follows:

$ vncserver -kill :1
Killing Xvnc process ID 49901

Starting Up the VNC Client

With the VNC server running, you can connect to a desktop on that server from any of the client systems mentioned earlier (BSD, Windows, Linux, Mac OS X, UNIX, and so on). For example, assuming your VNC server is on a system named myserver, you could type the following command to start that remote desktop from another BSD system:

$ vncviewer myserver:1          Connect to VNC service on myserver display 1

You can also use tsclient to connect; for this example, you would just specify myserver:1 as the computer and VNC as the protocol. By default, once you connect via VNC, all you get is a very basic window manager (twm) and a terminal. To get the full desktop next time the user logs in, you should edit your VNC $HOME/.vnc/xstartup file on the VNC server. For example, log in as the user who started the server and type the following:

$ vi $HOME/.vnc/xstartup

When editing that file, change the following lines to include the window manager you want (replace twm) and applications you want (replace or add applications starting with the xterm line). Here is an example of the contents of that file:

#!/bin/sh

 [ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &
xterm -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
twm &

On older version of the VNC software, the file may not exist. So create it and add the two lines above. After creating the file, set its permissions as follows:

# chmod 755 $HOME/.vnc/xstartup
Then, for the changes to take effect you need to kill and restart the VNC server.

Using VNC on Untrusted Networks with SSH

VNC is a considered to be an insecure protocol. The password is sent using fairly weak encryption and the rest of the session is not encrypted at all. For that reason, when using VNC over an untrusted network or the Internet, we recommend you tunnel it over SSH.

For a general description of how the SSH service works, refer to the "[Doing Remote Login and Tunneling with SSH](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html#doing_remote_login_and_tunneling_with_ss)" section earlier in this chapter. To forward VNC display 2 (port 5902) on the computer named myserver, to the same local port, type the following:

$ ssh -L 5902:localhost:5902 myserver

In case VNC is already running on the client, you could assign the service to an arbitrary port (to avoid running into the same port number). For example:

$ ssh -L 55902:localhost:5902 user@myserver
$ vncviewer localhost:55902

Note

If you start using VNC routinely, you may want to look at tightvnc. The tightvnc project provides another open source implementation of the VNC protocol, under active development and with newer features and optimizations. These features include built-in ssh tunneling.
Sharing a VNC Desktop with Vino

If you're running GNOME and would like to share your existing GNOME desktop (display :0), you can do so with Vino (as root, type pkg_add -r vino). From the GNOME Desktop panel, select System
Sharing a VNC Desktop with Vino

In the Remote Desktop Preferences window, selecting the "Allow other users to view your desktop" check box enables remote VNC viewers to view your desktop; by contrast, selecting the "Allow other users to control your desktop" check box enables others to manipulate your desktop with their mouse and keyboard.

If the "Ask you for confirmation" check box is selected, a remote request to view your desktop causes a pop-up window to okay the connection before the requestor can see your desktop. Selecting the "Require the user to enter this password" check box is a good idea, to prevent those without a password from viewing your desktop. (Be sure the password is at least eight characters.)
Vino lets remote users view, and possibly control, your desktop.

Figure 13-3. Vino lets remote users view, and possibly control, your desktop.

As the Remote Desktop Preferences window notes, you can use vncviewer from another BSD system (with the address and display number shown) to display the shared desktop to another system. However, VNC clients from many different operating systems should work as well.
Summary

If you ever find yourself in a position where you need to administer multiple BSD systems, you have a rich set of commands with BSD systems for doing remote system administration. The Secure Shell (SSH) facility offers encrypted communications between clients and servers for remote login, tunneling, and file transfer.

Virtual Network Computing (VNC) lets one BSD system share its desktop with a client system so that the remote desktop appears right on the client's desktop. With tools such as Vino, you can even share a desktop in such a way that the VNC server and client can both work from the same desktop at the same time.