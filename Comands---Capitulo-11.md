<div class="titlepage"><div><div><h1 class="title">Chapter 11. Managing Network Connections</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id10"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Get network statistics</strong></span></p><p><span class="strong"><strong>Starting network devices with ifconfig</strong></span></p><p><span class="strong"><strong>Managing wireless cards</strong></span></p><p><span class="strong"><strong>Checking DNS name resolution with dig, host, and hostname</strong></span></p><p><span class="strong"><strong>Check connectivity with ping and arping</strong></span></p><p><span class="strong"><strong>Trace connections with traceroute and route</strong></span></p><p><span class="strong"><strong>Watch the network with netstat, tcpdump, and nmap</strong></span></p></div><p>Connecting
 to a network from a BSD system is often as easy as attaching your 
computer's network interface card to your ISP's hardware (such as a DSL 
or cable modem) and rebooting. However, if your network interface 
doesn't come up or requires some manual intervention, there are many 
commands available for configuring network interfaces, checking network 
connections, and setting up special routing.<a id="IDX-CHP-11-1317" class="indexterm"></a><a id="IDX-CHP-11-1318" class="indexterm"></a></p><p>This chapter covers many useful commands for configuring and working with your network interface cards (NICs), such as <code class="literal">sysinstall</code> and <code class="literal">ifconfig</code>.
 In particular, it covers ways of configuring wired Ethernet, wireless 
Ethernet, and modem network hardware. The chapter describes commands 
such as <code class="literal">netstat</code>, <code class="literal">dig</code>, and <code class="literal">ping</code> for getting information about your network when your hardware is connected and network interfaces are in place.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="configuring_network_interfaces_using_sys"></a>Configuring Network Interfaces Using sysinstall</h1></div></div></div><p>When
 you first install your FreeBSD system, the installer lets you configure
 any wired Ethernet cards attached to your computer, with the use of a 
DHCP server detected on your network. Alternatively, you can set a 
static IP address, along with your hostname and IP addresses for your 
gateway machine and name servers. After installation, you can use the <code class="literal">sysinstall</code> utility to configure your network interfaces. Start it as root user by typing:<a id="IDX-CHP-11-1319" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>sysinstall</code></strong></pre><p>From the FreeBSD Configuration menu that appears, select Networking </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Configuring Network Interfaces Using sysinstall" width="14" height="12"></div><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><span class="strong"><strong>Ethernet Network Interface Card (fxp0, lnc0, or other)</strong></span> — Wired connection to Ethernet network</p></li><li class="listitem"><p><span class="strong"><strong>Parallel Port IP (plip0)</strong></span> — Direct connection to another computer between the parallel ports</p></li><li class="listitem"><p><span class="strong"><strong>Serial Line Internet Protocol (cuad0)</strong></span> — Serial port connection to a modem or null modem to another computer</p></li><li class="listitem"><p><span class="strong"><strong>Point-to-Point Protocol (ppp0)</strong></span> — Serial port connection to modem or null modem to another computer</p></li></ul></div><p>Of
 the two serial interfaces, SLIP is older but PPP is more commonly used 
today. PLIP requires a special cable and, because Ethernet network cards
 are so inexpensive these days, PLIP is rarely used.</p><p>If your 
Ethernet NIC is supported, you should see the name of that card in the 
sysinstall display. To configure that interface, you can configure IPv6 
networking. Then you have the option of either getting your computer's 
address information from DHCP, or configuring it manually. If you 
configure manually, you can enter the computer's hostname, domain name, 
gateway (IPv4), name server, IP address (IPv4) netmask, and any options 
to <code class="literal">ifconfig</code>.</p><p>In some cases, however, 
your network interfaces may not be working. Likewise, there may be ways 
you want to work with your network interfaces that are not supported 
from sysinstall. In those cases, the following sections describe how to 
work with your network interfaces from the command line.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>The
 interface names for your Ethernet NICs are based on the driver used to 
support that NIC. If you are coming from a Linux environment you may 
expect Ethernet interfaces to be named eth0, eth1 and so on. In FreeBSD,
 the names might be fxp0, em0, lnc0 or something else. Examples in this 
chapter use fxp0 to represent a wired Ethernet NIC interface</em></span>.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="managing_network_interface_cards"></a>Managing Network Interface Cards</h1></div></div></div><p>If
 the network hardware on your computer didn't immediately come up and 
let you connect to the Internet, there are some steps you should go 
through to troubleshoot the problem:<a id="IDX-CHP-11-1322" class="indexterm"></a><a id="IDX-CHP-11-1323" class="indexterm"></a><a id="IDX-CHP-11-1324" class="indexterm"></a><a id="IDX-CHP-11-1325" class="indexterm"></a><a id="IDX-CHP-11-1326" class="indexterm"></a><a id="IDX-CHP-11-1327" class="indexterm"></a><a id="IDX-CHP-11-1328" class="indexterm"></a><a id="IDX-CHP-11-1329" class="indexterm"></a><a id="IDX-CHP-11-1330" class="indexterm"></a><a id="IDX-CHP-11-1331" class="indexterm"></a><a id="IDX-CHP-11-1332" class="indexterm"></a><a id="IDX-CHP-11-1333" class="indexterm"></a><a id="IDX-CHP-11-1334" class="indexterm"></a><a id="IDX-CHP-11-1335" class="indexterm"></a><a id="IDX-CHP-11-1336" class="indexterm"></a><a id="IDX-CHP-11-1337" class="indexterm"></a><a id="IDX-CHP-11-1338" class="indexterm"></a><a id="IDX-CHP-11-1339" class="indexterm"></a><a id="IDX-CHP-11-1340" class="indexterm"></a><a id="IDX-CHP-11-1341" class="indexterm"></a><a id="IDX-CHP-11-1342" class="indexterm"></a><a id="IDX-CHP-11-1343" class="indexterm"></a><a id="IDX-CHP-11-1344" class="indexterm"></a><a id="IDX-CHP-11-1345" class="indexterm"></a><a id="IDX-CHP-11-1346" class="indexterm"></a><a id="IDX-CHP-11-1347" class="indexterm"></a><a id="IDX-CHP-11-1348" class="indexterm"></a><a id="IDX-CHP-11-1349" class="indexterm"></a><a id="IDX-CHP-11-1350" class="indexterm"></a><a id="IDX-CHP-11-1351" class="indexterm"></a><a id="IDX-CHP-11-1352" class="indexterm"></a><a id="IDX-CHP-11-1353" class="indexterm"></a><a id="IDX-CHP-11-1354" class="indexterm"></a><a id="IDX-CHP-11-1355" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p>Check
 that your network interface card (NIC) is properly installed and that 
the cable is connected to your network (ISPs CPE, switch, and so on).</p></li><li class="listitem"><p>After the cable is connected, make sure you have a link with no speed or duplex mismatches.</p></li><li class="listitem"><p>If all else fails, consider replacing your NIC with a known-good spare to isolate a hardware failure.</p></li></ul></div><p>To check your link from your BSD system and to set speed and duplex, the <code class="literal">ifconfig</code> command provides that and many other features.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>If you are used to tools such as</em></span> <code class="literal">ethtool</code> <span class="emphasis"><em>and</em></span> <code class="literal">mii-tool</code><span class="emphasis"><em>, coming from Linux or other UNIX environments, the</em></span> <code class="literal">ifconfig</code> <span class="emphasis"><em>command contains many of the same features you would get from those two commands</em></span>.</p></div><p>To <span class="strong"><strong>view the syntax of the ifconfig command</strong></span>, type any invalid option:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig -?</code></strong> <em class="replaceable"><code>View options to the ifconfig command</code></em>
ifconfig: illegal option -- ?
usage: ifconfig [-L] [-C] interface address_family [address [dest_address]]
                [parameters]
       ifconfig interface create
       ifconfig -a [-L] [-C] [-d] [-m] [-u] [-v] [address_family]
       ifconfig -l [-d] [-u] [address_family]
       ifconfig [-L] [-C] [-d] [-m] [-u] [-v]</pre><p>To <span class="strong"><strong>display just the names of every available network interface</strong></span>, use the <code class="literal">-l</code> option. The following example shows that there is a Ethernet NIC (fxp0), parallel port (plip0) and loopback (lo0):</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig -l</code></strong> <em class="replaceable"><code>List names of network interfaces</code></em>
fxp0 plip0 lo0</pre><p>To <span class="strong"><strong>display settings for a specific Ethernet card</strong></span>, add the interface name to the command. For example, to view card information for fxp0 (the first wired Ethernet NIC), type:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig fxp0</code></strong> <em class="replaceable"><code>See settings for NIC at fxp0</code></em>
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu 1500
        options=8&lt;VLAN_MTU&gt;
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet autoselect (100baseTX &lt;full-duplex&gt;)
        status: active</pre><p>To <span class="strong"><strong>display a capabilities list for a particular network card</strong></span>, use the <code class="literal">-m</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig -m fxp0</code></strong> <em class="replaceable"><code>Display driver information for NIC</code></em>
fxp0: flags=108843&lt;UP,BROADCAST,RUNNING,SIMPLEX,NEEDSGIANT&gt; mtu 1500
      options=8&lt;VLAN_MTU&gt;
      capabilities=8&lt;VLAN_MTU&gt;</pre><pre class="programlisting">inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
ether 00:d0:b7:79:a5:35
media: Ethernet autoselect (100baseTX &lt;full-duplex&gt;)
status: active
supported media:
        media autoselect
        media 100baseTX mediaopt full-duplex
        media 100baseTX
        media 10baseT/UTP mediaopt full-duplex
        media 10baseT/UTP
        media none
        media 100baseTX mediaopt hw-loopback</pre><p>The <code class="literal">ifconfig</code> command can be used to <span class="strong"><strong>change NIC settings</strong></span> as well as display them.</p><p>To <span class="strong"><strong>hard-set the NIC to 100Mpbs with full duplex</strong></span>, type this:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig fxp0 media 100baseTX mediaopt full-duplex</code></strong>   <em class="replaceable"><code>Change speed/duplex</code></em>
# <strong class="userinput"><code>ifconfig fxp0</code></strong>                                        <em class="replaceable"><code>View new NIC settings</code></em>
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu 1500
        options=8&lt;VLAN_MTU&gt;
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 100baseTX &lt;full-duplex&gt;
        status: active</pre><p>To <span class="strong"><strong>hard-set the speed to 10Mpbs</strong></span>, type this:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig fxp0 media 10baseT/UTP</code></strong>        <em class="replaceable"><code>Change speed</code></em>
# <strong class="userinput"><code>ifconfig fxp0</code></strong>                          <em class="replaceable"><code>View new NIC settings</code></em>
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu 1500
        options=8&lt;VLAN_MTU&gt;
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP &lt;full-duplex&gt;
        status: active</pre><p>To <span class="strong"><strong>change the IP address and netmask</strong></span>, type this:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig fxp0 inet 10.0.0.208 netmask 255.0.0.0</code></strong> <em class="replaceable"><code>Change IP and netmask</code></em>
# <strong class="userinput"><code>ifconfig fxp0</code></strong>                                   <em class="replaceable"><code>View new NIC settings</code></em>
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu 1500
        options=8&lt;VLAN_MTU&gt;
        inet 10.0.0.208 netmask 0xff000000 broadcast 10.255.255.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP &lt;full-duplex&gt;
        status: active</pre><p>The changes just made to your NIC 
settings are good for the current session. When you reboot, however, 
those settings will be lost. To <span class="strong"><strong>make these settings stick at the next reboot</strong></span> or network restart, add the options to the ifconfig_fxp0 line in the <code class="literal">/etc/rc.conf</code> file (change fxp0 to the appropriate interface name if it's not the first Ethernet NIC interface). For example:</p><pre class="programlisting">ifconfig_fxp0="inet 10.0.0.208 netmask 255.0.0.0 media 100baseTX"</pre><p>The <code class="literal">netstat</code> command provides many ways to <span class="strong"><strong>get network interface statistics</strong></span>. With no options, <code class="literal">netstat</code> <span class="strong"><strong>shows active network connections and active sockets</strong></span> as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat</code></strong>              <em class="replaceable"><code>Show active connections and sockets</code></em>
Active Internet connections
Proto Recv-Q Send-Q  Local Address          Foreign Address        (state)
tcp4       0      0  10.0.0.204.62963       10.0.0.204.ssh         TIME_WAIT
tcp4       0      0  10.0.0.204.ssh         einstein.47835         ESTABLISHED
Active UNIX domain sockets
Address  Type   Recv-Q Send-Q    Inode     Conn  Refs  Nextref Addr
c241aa64 stream      0      0        0 c241a9d8    0        0
c241a9d8 stream      0      0        0 c241aa64    0        0
c241a4ec stream      0      0 c2445bb0        0    0        0 /var/run/devd.pipe
 ...</pre><p>To <span class="strong"><strong>show quick statistics on all network interfaces</strong></span>, use <code class="literal">netstat</code> as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat -i</code></strong>             <em class="replaceable"><code>Get network interface statistics for all interfaces</code></em>
netstat -i
Name    Mtu Network       Address              Ipkts Ierrs    Opkts Oerrs  Coll
fxp0   1500 &lt;Link#1&gt;      00:d0:b7:79:a5:35     8019     0     2910     0     0
fxp0   1500 10            10.0.0.204             313     -      183     -     -
plip0  1500 &lt;Link#2&gt;                               0     0        0     0     0
lo0    16384 &lt;Link#3&gt;                             27     0       27     0     0
 ...</pre><p>Use the <code class="literal">-w</code> option to get <code class="literal">netstat</code> to <span class="strong"><strong>refresh network interface statistics every second</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat -w 2 -I fxp0</code></strong>              <em class="replaceable"><code>Refresh network statistics every 2 seconds</code></em>
            input         (Total)           output
packets     errs       bytes    packets  errs      bytes colls
     13        0         266         12     0        244     0
      2        0        5938          1     0      84282     0
     92        2        6676        116     0     115574     0
    183        3       16862        225     0     369602     0
    152        2       13642        191     0     264566     0
    137        4        6836        169     0     103890     0
    113        0       10276        139     0     144936     0</pre><p>You can <span class="strong"><strong>check if there are active connections to your computer</strong></span> from <code class="literal">netstat</code> with the <code class="literal">-p</code> option as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat -p tcp</code></strong>                           <em class="replaceable"><code>Display active TCP connections</code></em>
Active Internet connections</pre><pre class="programlisting">Proto Recv-Q Send-Q  Local Address         Foreign Address         (state)
tcp4       0      0  10.0.0.204.ssh        thompson.62963          ESTABLISHED
tcp4       0      0  10.0.0.204.ssh        einstein.47835          ESTABLISHED</pre><p>As the output indicates, the <code class="literal">netstat</code> shows two connections from remote computers that have active <code class="literal">ssh</code> sessions to the local computer. Here are some other quick examples of the <code class="literal">netstat</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat -r</code></strong>                  <em class="replaceable"><code>Display kernel routing tables for IPv4 and IPv6</code></em>
$ <strong class="userinput"><code>netstat -rs</code></strong>                 <em class="replaceable"><code>Display routing stats (bad routes, dynamic routes)</code></em>
$ <strong class="userinput"><code>netstat -s -p tcp | less</code></strong>    <em class="replaceable"><code>Display detailed statistics for TCP interfaces</code></em>
$ <strong class="userinput"><code>netstat -n</code></strong>                  <em class="replaceable"><code>Display output with IP addresses, not hostnames</code></em>
$ <strong class="userinput"><code>netstat -m</code></strong>                  <em class="replaceable"><code>Display information on network memory buffers</code></em></pre></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="managing_network_connections-id1"></a>Managing Network Connections</h1></div></div></div><p>Starting
 and stopping the network interfaces for your wired Ethernet connections
 to your LAN or the Internet are usually handled automatically at the 
time you boot and shut down your BSD system. However, you can run 
scripts from the <code class="literal">/etc/rc.d</code> directory to start and stop your network interfaces any time you want or edit the <code class="literal">/etc/rc.conf</code> file to set whether or not your network services start automatically.<a id="IDX-CHP-11-1356" class="indexterm"></a></p><p>The <code class="literal">ifconfig</code> command can also be used to configure, activate, and deactivate interfaces.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="starting_and_stopping_ethernet_connectio"></a>Starting and Stopping Ethernet Connections</h2></div></div></div><p>The reason that your wired Ethernet interfaces just come up in many cases when you boot your BSD system is that the <code class="literal">netif</code> service is set to be on when the system boots up. After the system is booted, you can use the <code class="literal">netif</code> script to stop, start, and restart your network interfaces.</p><p>The script that starts your network interfaces in FreeBSD is <code class="literal">/etc/rc.d/netif</code>. As with other BSD services, you can start and stop the <code class="literal">netif</code> service by running the script with options such as start, stop, and restart.</p><p>To <span class="strong"><strong>take all network interfaces offline then bring them back online</strong></span>, type the following as root user:</p><pre class="programlisting"># <strong class="userinput"><code>/etc/rc.d/netif restart</code></strong>       <em class="replaceable"><code>Shutdown and bring up network interfaces</code></em>
Stopping network: lo0 fxp0 plip0.
DHCPREQUEST on fxp0 to 255.255.255.255 port 67
DHCPACK from 10.0.0.1
bound to 10.0.0.204 -- renewal in 7200 seconds.
lo0: flags=8049&lt;UP,LOOPBACK,RUNNING,MULTICAST&gt; mtu 16384
        inet6 fe80::1%lo0 prefixlen 64 scopeid 0x3
        inet6 ::1 prefixlen 128
        inet 127.0.0.1 netmask 0xff000000
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu 1500</pre><pre class="programlisting">options=8&lt;VLAN_MTU&gt;
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP &lt;full-duplex&gt;
        status: active</pre><p>Use the start and stop options to <span class="strong"><strong>start and stop your network interfaces</strong></span>, respectively:</p><pre class="programlisting"># <strong class="userinput"><code>/etc/rc.d/netif stop</code></strong>          <em class="replaceable"><code>Shutdown network interfaces</code></em>
# <strong class="userinput"><code>/etc/rc.d/netif start</code></strong>         <em class="replaceable"><code>Bring up network interfaces</code></em></pre><p>You can also use the <code class="literal">ifconfig</code> command to bring network interfaces up and down. For example:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig fxp0 down</code></strong>        <em class="replaceable"><code>Turn off network interface for Ethernet card (fxp0)</code></em>
# <strong class="userinput"><code>ifconfig fxp0 -d</code></strong>          <em class="replaceable"><code>List network interfaces that are down</code></em>
fxp0: flags=8802&lt;BROADCAST,SIMPLEX,MULTICAST&gt; mtu 1500
  ...
# <strong class="userinput"><code>ifconfig fxp0 up</code></strong>          <em class="replaceable"><code>Turn on network interface for Ethernet card (fxp0)</code></em>
# <strong class="userinput"><code>ifconfig fxp0 -u</code></strong>          <em class="replaceable"><code>List network interfaces that are up</code></em>
fxp0: flags=8843&lt;UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST&gt; mtu
  ...</pre><p>Note that the network interfaces will appear as active after running <code class="literal">ifconfig</code> with the <code class="literal">down</code>
 option. However, the words UP and RUNNING will no longer appear when 
you list the interface and no data will be able to go in either 
direction across that interface.</p><p>When your network interfaces are up, there are tools you can use to view information about those interfaces and associated NICs.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="starting_and_stopping_network_services"></a>Starting and Stopping Network Services</h2></div></div></div><p>You can start and stop services associated with your network interfaces in much the same way that you used the <code class="literal">netif</code> script to start and stop the interfaces. Services such as the Secure Shell (<code class="literal">sshd</code>) and Network File System (<code class="literal">nfsd</code>) can be set to start automatically when the system boots based on settings in the <code class="literal">/etc/rc.conf</code> file.<a id="IDX-CHP-11-1357" class="indexterm"></a><a id="IDX-CHP-11-1358" class="indexterm"></a><a id="IDX-CHP-11-1359" class="indexterm"></a><a id="IDX-CHP-11-1360" class="indexterm"></a><a id="IDX-CHP-11-1361" class="indexterm"></a><a id="IDX-CHP-11-1362" class="indexterm"></a></p><p>Information on how to configure and start network services is contained in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch10.html" title="Chapter 10. Managing the System">Chapter 10</a>.
 To find out the options available when you run network service scripts,
 just type the path to the script with no options. For example:</p><pre class="programlisting"># <strong class="userinput"><code>/etc/rc.d/sendmail</code></strong>        <em class="replaceable"><code>Check options available with start-up script</code></em>
Usage: /etc/rc.d/sendmail [fast|force|one](start|stop|restart|rcvar|status|poll)</pre><p>Here are some examples of starting and using network services that have already been configured:<a id="IDX-CHP-11-1363" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>/etc/rc.d/sshd restart</code></strong>       <em class="replaceable"><code>Stop and start the SSH service</code></em>
# <strong class="userinput"><code>/etc/rc.d/sshd reload</code></strong>        <em class="replaceable"><code>Reload config files from /etc/ssh directory</code></em></pre><pre class="programlisting"># <strong class="userinput"><code>/etc/rc.d/sshd keygen</code></strong>        <em class="replaceable"><code>Generate host keys, if you need them (/etc/ssh)</code></em>

# <strong class="userinput"><code>/etc/rc.d/nfsd status</code></strong>        <em class="replaceable"><code>Check status of NFS service</code></em>
nfsd is not running
# <strong class="userinput"><code>/etc/rc.d/nfsd start</code></strong>         <em class="replaceable"><code>Start the NFS service</code></em>
Starting nfsd
# <strong class="userinput"><code>/etc/rc.d/nfsd start</code></strong>         <em class="replaceable"><code>Show process IDS of NFS server processes</code></em>
Waiting for PIDS: 8394 8395 8396 8397 8398</pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_wireless_connections"></a>Using Wireless Connections</h1></div></div></div><p>Setting
 up wireless connections in FreeBSD has been tricky in the past, 
primarily due to the fact that open source drivers have not been 
available for the vast majority of wireless LAN cards on the market. So 
the first thing you need to do is choose a wireless card that is 
supported by BSD. The next thing is to configure your wireless network 
interface using the <code class="literal">ifconfig</code> command.<a id="IDX-CHP-11-1364" class="indexterm"></a><a id="IDX-CHP-11-1365" class="indexterm"></a><a id="IDX-CHP-11-1366" class="indexterm"></a><a id="IDX-CHP-11-1367" class="indexterm"></a><a id="IDX-CHP-11-1368" class="indexterm"></a><a id="IDX-CHP-11-1369" class="indexterm"></a><a id="IDX-CHP-11-1370" class="indexterm"></a><a id="IDX-CHP-11-1371" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="getting_wireless_driver"></a>Getting Wireless Driver</h2></div></div></div><p>If
 you have any choice in the matter, you should purchase a wireless LAN 
card that has open source drivers available that are packaged with your 
BSD system. If you are not sure of the manufacturer and model of your 
wireless card, if you have a PCI card you can <span class="strong"><strong>determine exactly what wireless card you have</strong></span>, using the <code class="literal">lspci</code> command (<code class="literal">pkg_add-r pciutils</code>):</p><pre class="programlisting"># <strong class="userinput"><code>lspci | grep -i wireless</code></strong>       <em class="replaceable"><code>Search for wireless PCI cards</code></em>
01:09.0 Network controller: Broadcom Corporation BCM4306 802.11b/g
    Wireless LAN Controller (rev 03)</pre><p>The wireless card shown is 
not one of the supported cards. If that is the case with your card, you 
might be able to use the ndis miniport driver wrapper (type <span class="strong"><strong>man ndis</strong></span>). With the ndis driver you can use Windows drivers to get your wireless LAN cards to work.<a id="IDX-CHP-11-1372" class="indexterm"></a></p><p>Wireless LAN cards for which there are drivers in FreeBSD are shown in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch11.html#wireless_lan_cards_for_freebsd" title="Table 11-1. Wireless LAN Cards for FreeBSD">Table 11-1</a>.</p><div class="table"><a id="wireless_lan_cards_for_freebsd"></a><p class="title"><strong>Table 11-1. Wireless LAN Cards for FreeBSD</strong></p><div class="table-contents">

Driver name | Supported Wireless Cards | Line to add to /boot/loader.conf
-- | -- | --
an | Aironet Communications 4500/4800 Cisco Aironet 340 and 350 series Xircom Wireless Ethernet Adapter | if_an_load="YES"
ath | Atheros 802.11 Wireless Adapter Supports all Atheros Cardbus/PCI (except AR5005VL) | if_ath_load="YES"
awi | AMD PCnetMobile IEEE802.11 BayStack 650/660 Icom SL-200 Melco WLI-PCM NEL SSMagic Netwave AirSurfer Plus/Pro Nokia C020 WLAN Farallon SkyLINE | if_awi_load="YES"
cnw | Netwave AirSurfer Wireless LAN Xircon CreditCard Netwave | if_cnw_load="YES"
ipw | Intel PRO/Wireless 2100 MiniPCI | if_ipw_load="YES"
iwi | Intel PRO/Wireless 2200BG/ 2225BG MiniPCI/ 2915ABG 802.11 Adapters | if_iwi_load="YES"
ral | Ralink Technology RT2500 | if_ral_load="YES"
ural | Ralink Technology RT2500USB | if_ural_load="YES"
wi | Dozens of cards that include the following wireless chipsets: Lucent Hermes, Intersil PRISM-II, Intersil PRISM-2.5 and Symbol Spectrun24 | if_wi_load="YES"

</div></div><p>As
 indicated in the third column, if the wireless driver isn't already 
built into your kernel, you can configure it to load as a module when 
you boot your computer. Just add the line shown to the <code class="literal">/boot/loader.conf</code> file. Along with the specific driver for your card, you also need the wlan 802.11 generic driver:</p><pre class="programlisting">wlan_load="YES"</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="configuring_wireless_interfaces"></a>Configuring Wireless Interfaces</h2></div></div></div><p>Here are some <code class="literal">ifconfig</code> command lines to configure network interfaces for the supported cards shown in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch11.html#wireless_lan_cards_for_freebsd" title="Table 11-1. Wireless LAN Cards for FreeBSD">Table 11-1</a>
 (once the drivers have been loaded). To give you an idea of the 
available options, different options are shown with each wireless 
interface command line:<a id="IDX-CHP-11-1373" class="indexterm"></a><a id="IDX-CHP-11-1374" class="indexterm"></a><a id="IDX-CHP-11-1375" class="indexterm"></a><a id="IDX-CHP-11-1376" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>ifconfig an0 inet 10.0.1.1 netmask 0xffffff00</code></strong>     <em class="replaceable"><code>Add Aironet card interface</code></em>
# <strong class="userinput"><code>ifconfig ath0 inet 10.0.1.1</code></strong> \      <em class="replaceable"><code>Connect Atheros card to existing network</code></em>
     <strong class="userinput"><code>netmask 0xffffff00 ssid "net01"</code></strong>    named net01
# <strong class="userinput"><code>ifconfig awi0 inet 10.0.1.1</code></strong> \      <em class="replaceable"><code>Connect PCnetMobile card (64-bit WEP)</code></em>
     <strong class="userinput"><code>netmask 0xffffff00 ssid "net01"</code></strong>
     <strong class="userinput"><code>wepmode on wepkey 0x45320185622</code></strong></pre><pre class="programlisting"># <strong class="userinput"><code>ifconfig cnw0 inet 10.0.1.1</code></strong> \      <em class="replaceable"><code>Connect Netwave Airsurfer access point</code></em>
     <strong class="userinput"><code>netmask 0xffffff00 ssid "net01" \</code></strong>
     <strong class="userinput"><code>mode 11g mediaopt hostap</code></strong>
# <strong class="userinput"><code>ifconfig ipw0 inet 10.0.1.1</code></strong> \      <em class="replaceable"><code>Connect Intel PRO 2100 (104-bit WEP)</code></em>
     <strong class="userinput"><code>netmask 0xffffff00 ssid "net01" \</code></strong>
     <strong class="userinput"><code>wepmode on wepkey 0x01002948535224150910124312</code></strong>
# <strong class="userinput"><code>ifconfig iwi0 inet 10.0.1.1</code></strong> \       <em class="replaceable"><code>Connect Intel PRO 2200BG (128-bit WEP)</code></em>
     <strong class="userinput"><code>netmask 0xffffff00 ssid "net01" \</code></strong>
     <strong class="userinput"><code>wepmode on wepkey 0x01020304050607080910111213 weptxkey 1</code></strong></pre><p>After
 the wireless card interface is configured, you can check it or bring it
 up and down as you would any network interface. You can also do a few 
other things to check on the wireless network. For example:</p><pre class="programlisting"># <strong class="userinput"><code>ifconfig iwi0</code></strong>           <em class="replaceable"><code>Check the status of wireless connection</code></em>
# <strong class="userinput"><code>ifconfig ath0 down</code></strong>      <em class="replaceable"><code>Turn off wireless network</code></em>
# <strong class="userinput"><code>ifconfig ipw0 up</code></strong>        <em class="replaceable"><code>Bring up wireless network</code></em>
# <strong class="userinput"><code>ifconfig cnw0 scan</code></strong>      <em class="replaceable"><code>Scan for and display any stations found</code></em></pre><p>There are other commands for working with wireless cards after they have been configured. For example, you can use the <code class="literal">wicontrol</code> (Aironet cards), <code class="literal">ancontrol</code> (Aironet cards) and <code class="literal">raycontrol</code>
 (Raylink cards) commands to view and work with settings on your 
wireless cards. Here are some commands for working with Atheros, 
Intersil, or Lucent wireless cards:</p><pre class="programlisting"># <strong class="userinput"><code>wicontrol -i wi0 -o</code></strong>     <em class="replaceable"><code>Display statistics associated with wireless card</code></em>
# <strong class="userinput"><code>wicontrol -i wi0 -C</code></strong>     <em class="replaceable"><code>Display cached signal strength information</code></em>
# <strong class="userinput"><code>wicontrol -i wi0 -X</code></strong>     <em class="replaceable"><code>Erase cached signal strength information</code></em>
# <strong class="userinput"><code>raycontrol -i ray0 -o</code></strong>   <em class="replaceable"><code>Display current statistics from driver</code></em>
# <strong class="userinput"><code>raycontrol -i ray0 -t 3</code></strong>      <em class="replaceable"><code>Set transmission rate to medium</code></em>
# <strong class="userinput"><code>raycontrol -i ray0 -n net02</code></strong>  <em class="replaceable"><code>Set network name to net0</code></em>
# <strong class="userinput"><code>ancontrol -i an0 -A</code></strong>     <em class="replaceable"><code>Display access point that is preferred</code></em>
# <strong class="userinput"><code>ancontrol -i an0 -S</code></strong>     <em class="replaceable"><code>Display list of SSIDs</code></em></pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="checking_name_resolution"></a>Checking Name Resolution</h1></div></div></div><p>Because
 IP addresses are numbers, and people prefer to address things by name, 
TCP/IP networks (such as the Internet) rely on DNS to resolve hostnames 
into IP addresses. FreeBSD provides several tools for looking up 
information related to DNS name resolution.<a id="IDX-CHP-11-1377" class="indexterm"></a><a id="IDX-CHP-11-1378" class="indexterm"></a><a id="IDX-CHP-11-1379" class="indexterm"></a><a id="IDX-CHP-11-1380" class="indexterm"></a><a id="IDX-CHP-11-1381" class="indexterm"></a><a id="IDX-CHP-11-1382" class="indexterm"></a><a id="IDX-CHP-11-1383" class="indexterm"></a><a id="IDX-CHP-11-1384" class="indexterm"></a><a id="IDX-CHP-11-1385" class="indexterm"></a><a id="IDX-CHP-11-1386" class="indexterm"></a><a id="IDX-CHP-11-1387" class="indexterm"></a><a id="IDX-CHP-11-1388" class="indexterm"></a><a id="IDX-CHP-11-1389" class="indexterm"></a><a id="IDX-CHP-11-1390" class="indexterm"></a><a id="IDX-CHP-11-1391" class="indexterm"></a><a id="IDX-CHP-11-1392" class="indexterm"></a><a id="IDX-CHP-11-1393" class="indexterm"></a><a id="IDX-CHP-11-1394" class="indexterm"></a><a id="IDX-CHP-11-1395" class="indexterm"></a><a id="IDX-CHP-11-1396" class="indexterm"></a></p><p>When
 you first installed FreeBSD, you either identified Domain Name System 
(DNS) servers to do name resolution or had them assigned automatically 
from a DHCP server. That information is then stored in the <code class="literal">/etc/resolv.conf</code> file, looking something like the following:<a id="IDX-CHP-11-1397" class="indexterm"></a></p><pre class="programlisting">nameserver 11.22.33.44
nameserver 22.33.44.55</pre><p>The numbers shown above are replaced by 
real IP addresses of computers that serve as DNS name servers. When you 
can connect to working DNS servers, you can use commands to query those 
servers and look up host computers.</p><p>You can use the <code class="literal">dig</code> command (which should be used instead of the deprecated <code class="literal">nslookup</code> command) to look up information from a DNS server. The <code class="literal">host</code> command can be used to look up address information for a hostname or domain name.</p><p>To <span class="strong"><strong>search your DNS servers for a particular hostname</strong></span> (in the following examples <code class="systemitem">www.turbosphere.com</code>), use the <code class="literal">dig</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>dig www.turbosphere.com</code></strong>   <em class="replaceable"><code>Search DNS servers set in /etc/resolv.conf</code></em>
; &lt;&lt;&gt;&gt; DiG 9.3.3 &lt;&lt;&gt;&gt; www.turbosphere.com
;; global options:  printcmd
;; Got answer:
;; -&gt;&gt;HEADER&lt;&lt;- opcode: QUERY, status: NOERROR, id: 45
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 2, ADDITIONAL: 2

;; QUESTION SECTION:
;www.turbosphere.com.           IN      A
...</pre><p>Instead of using your assigned name server, you can <span class="strong"><strong>query a specific name server</strong></span>.
 This is useful if you believe that your name server is not resolving 
the address of a particular host properly. So you can check different 
servers to see how the name resolves. The following example queries the 
DNS server at <code class="literal">4.2.2.1</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>dig www.turbosphere.com @4.2.2.1</code></strong></pre><p>Using <code class="literal">dig</code>, you can also <span class="strong"><strong>query for a specific record type</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>dig turbosphere.com mx</code></strong>  <em class="replaceable"><code>Queries for the mail exchanger</code></em>
$ <strong class="userinput"><code>dig turbosphere.com ns</code></strong>  <em class="replaceable"><code>Queries for the authoritative name servers</code></em></pre><p>Use the <code class="literal">+trace</code> option to <span class="strong"><strong>trace a recursive query</strong></span> from the top-level DNS servers down to the authoritative servers:</p><pre class="programlisting">$ <strong class="userinput"><code>dig +trace www.turbosphere.com</code></strong>   <em class="replaceable"><code>Recursively trace DNS servers</code></em></pre><p>If you just want to <span class="strong"><strong>see the IP address of a host computer</strong></span>, use the <code class="literal">+short</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>dig +short www.turbosphere.com</code></strong>   <em class="replaceable"><code>Display only name/IP address pair</code></em>
turbosphere.com.
66.113.99.70</pre><p>You can use <code class="literal">dig</code> <span class="strong"><strong>to do a reverse lookup to find DNS information based on IP address</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>dig -x 66.113.99.70</code></strong>               <em class="replaceable"><code>Get DNS information based on IP address</code></em></pre><p>You can use <code class="literal">host</code> to <span class="strong"><strong>do a reverse DNS lookup</strong></span> as well:<a id="IDX-CHP-11-1398" class="indexterm"></a><a id="IDX-CHP-11-1399" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>host 66.113.99.70</code></strong>
70.99.133.66.in-addr.arpa domain name pointer boost.turbosphere.com.</pre><p>To <span class="strong"><strong>get hostname information for the local machine</strong></span>, use the <code class="literal">hostname</code> and <code class="literal">dnsdomainname</code> commands:</p><pre class="programlisting">$ <strong class="userinput"><code>hostname</code></strong>               <em class="replaceable"><code>View the local computer's full DNS hostname</code></em>
boost.turbosphere.com
$ <strong class="userinput"><code>hostname -s</code></strong>            <em class="replaceable"><code>View the local computer's short hostname</code></em>
boost</pre><p>You can also use <code class="literal">hostname</code> to <span class="strong"><strong>set the local hostname temporarily</strong></span> (until the next reboot). Here's an example:</p><pre class="programlisting"># <strong class="userinput"><code>hostname server1.example.com</code></strong>      <em class="replaceable"><code>Set local hostname</code></em></pre><p>Changing the hostname of a running machine may adversely affect some running daemons. Instead, we recommend you <span class="strong"><strong>set the local hostname so it is set each time the system starts up</strong></span>. One way to do that is to set the hostname option in the <code class="literal">/etc/rc.conf</code> file. For the previous example, the hostname line would appear as follows:</p><pre class="programlisting">hostname="server1.example.com"</pre></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="troubleshooting_network_problems"></a>Troubleshooting Network Problems</h1></div></div></div><p>Troubleshooting
 networks is generally done from the bottom layer up. As discussed in 
the beginning of this chapter, the first step is to make sure that the 
physical network layer components (cables, NICs, and so on) are 
connected and working. Next, check that the links between physical nodes
 are working. After that, there are lots of tools for checking the 
connectivity to a particular host.<a id="IDX-CHP-11-1400" class="indexterm"></a><a id="IDX-CHP-11-1401" class="indexterm"></a><a id="IDX-CHP-11-1402" class="indexterm"></a><a id="IDX-CHP-11-1403" class="indexterm"></a><a id="IDX-CHP-11-1404" class="indexterm"></a><a id="IDX-CHP-11-1405" class="indexterm"></a><a id="IDX-CHP-11-1406" class="indexterm"></a><a id="IDX-CHP-11-1407" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="checking_connectivity_to_a_host"></a>Checking Connectivity to a Host</h2></div></div></div><p>When you know you have a link and no duplex mismatch, the next step is to <code class="literal">ping</code> your default gateway. You should have configured the default gateway (<code class="literal">gw</code>), whether you did that manually or had it set automatically by DHCP when the network started. To <span class="strong"><strong>check your default gateway in the actual routing table</strong></span>, use the <code class="literal">route</code> command to find a host on the other side of that gateway as follows:</p><pre class="programlisting"># <strong class="userinput"><code>route get example.com</code></strong>
   route to: www.example.com
destination: default
       mask: default
    gateway: 10.0.0.1
  interface: fxp0</pre><pre class="programlisting">flags: &lt;UP,GATEWAY,DONE,STATIC&gt;
recvpipe  sendpipe  ssthresh  rtt,msec     rttvar    hopcount       mtu     expire
      0         0         0         0          0           0       1500         0</pre><p>The gateway for the default route is 10.0.0.1. To <span class="strong"><strong>make sure there is IP connectivity to that gateway</strong></span>, use the <code class="literal">ping</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>ping 10.0.0.1</code></strong>
PING 10.0.0.1 (10.0.0.1) 56 data bytes
64 bytes from 10.0.0.1: icmp_seq=0 ttl=64 time=1.43 ms
64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=0.382 ms
64 bytes from 10.0.0.1: icmp_seq=2 ttl=64 time=0.313 ms
64 bytes from 10.0.0.1: icmp_seq=3 ttl=64 time=0.360 ms

--- 10.0.0.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss
round-trip min/avg/max/stddev = 0.313/0.621/1.432/0.469 ms</pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Some hosts are configured to ignore ping requests. So not getting a reply doesn't indicate that the host or gateway is down</em></span>.</p></div><p>By default, <code class="literal">ping</code> continues until you press Ctrl+C. Other <code class="literal">ping</code> options include the following:</p><pre class="programlisting">$ <strong class="userinput"><code>ping -a 10.0.0.1</code></strong>       <em class="replaceable"><code>Add an audible ping as ping progresses</code></em>
$ <strong class="userinput"><code>ping -c 4 10.0.0.1</code></strong>     <em class="replaceable"><code>Ping 4 times and exit (default in Windows)</code></em>
$ <strong class="userinput"><code>ping -q -c 5 10.0.0.1</code></strong>  <em class="replaceable"><code>Show summary of pings (works best with -c)</code></em>
# <strong class="userinput"><code>ping -f 10.0.0.1</code></strong>       <em class="replaceable"><code>Send a flood of pings (must be root)</code></em>
$ <strong class="userinput"><code>ping -i 3 10.0.0.1</code></strong>     <em class="replaceable"><code>Send packets in 3-second intervals</code></em>
# <strong class="userinput"><code>ping -s 1500 10.0.0.1</code></strong>  <em class="replaceable"><code>Set packet size to 1500 bytes (must be root)</code></em>
PING 10.0.0.1 (10.0.0.1) 1500 data bytes</pre><p>Use the <code class="literal">ping flood</code> option with caution. By default, <code class="literal">ping</code>
 sends small packets (56 bytes). Large packets (such as the 1500-byte 
setting just shown) are good to make faulty NICs or connections stand 
out. Only the root user can send a flood of pings or pings with byte 
sized over the default 56 bytes.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="checking_address_resolution_protocol_ope"></a>Checking Address Resolution Protocol (ARP)</h2></div></div></div><p>If
 you're not able to ping your gateway, you may have an issue at the 
Ethernet MAC layer. The Address Resolution Protocol (ARP) can be used to
 find information at the MAC layer. To view and configure ARP entries, 
use the <code class="literal">arp</code> command. This example shows <code class="literal">arp</code> listing computers in the ARP cache by hostname:<a id="IDX-CHP-11-1408" class="indexterm"></a><a id="IDX-CHP-11-1409" class="indexterm"></a><a id="IDX-CHP-11-1410" class="indexterm"></a><a id="IDX-CHP-11-1411" class="indexterm"></a><a id="IDX-CHP-11-1412" class="indexterm"></a><a id="IDX-CHP-11-1413" class="indexterm"></a><a id="IDX-CHP-11-1414" class="indexterm"></a><a id="IDX-CHP-11-1415" class="indexterm"></a><a id="IDX-CHP-11-1416" class="indexterm"></a><a id="IDX-CHP-11-1417" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>arp -a</code></strong>         <em class="replaceable"><code>List all current ARP entries</code></em>
ritchie (10.0.0.1) at 00:10:5a:ab:f6:a7 on fxp0 [ethernet]
einstein (10.0.0.50) at 00:0b:6a:02:ec:98 on fxp0 [ethernet]
thompson (10.0.0.204) at 00:d0:b7:79:a5:35 on fxp0 permanent [ethernet]</pre><p>In
 this example, you can see the names of other computers that the local 
computer's ARP cache knows about and the associated hardware address 
(MAC address) of each computer's NIC. To <span class="strong"><strong>delete an entry from the ARP cache</strong></span>, use the <code class="literal">-d</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>arp -d 10.0.0.50</code></strong>               <em class="replaceable"><code>Delete address 10.0.0.50 from ARP cache</code></em></pre><p>Instead of just letting ARP dynamically learn about other systems, you can <span class="strong"><strong>add static ARP entries to the cache</strong></span> using the <code class="literal">-s</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>arp -s 10.0.0.51 00:0B:6A:02:EC:95</code></strong>     <em class="replaceable"><code>Add IP and MAC addresses to ARP</code></em></pre><p>To <span class="strong"><strong>query a subnet to see if an IP is already in use</strong></span>, and to find the MAC address of the device using it, use the <code class="literal">arping</code> command (<code class="literal">pkg_add -r arping</code>). The <code class="literal">arping</code> command can be used to check for IP conflicts before bringing an Ethernet NIC up. Here are examples:</p><pre class="programlisting"># <strong class="userinput"><code>arping 10.0.0.50</code></strong>           <em class="replaceable"><code>Query subnet to see if 10.0.0.50 is in use</code></em>
ARPING 10.0.0.50
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=0 time=9.966 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=1 time=9.930 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=2 time=9.930 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=3 time=9.931 msec
<strong class="userinput"><code>^C</code></strong>
--- 10.0.0.50 statistics ---
4 packets transmitted, 4 packets received, 0% unanswered
# <strong class="userinput"><code>arping -I fxp0 10.0.0.50</code></strong>   Specify interface to query from</pre><p>Like the <code class="literal">ping</code> command, the <code class="literal">arping</code>
 command continuously queries for the address until the command is ended
 by typing Ctrl+C. Typically, you just want to know if the target is 
alive, so you can run the following command:</p><pre class="programlisting"># <strong class="userinput"><code>arping -c 1 10.0.0.51</code></strong>    <em class="replaceable"><code>Query 10.0.0.50 and stop after 2 counts</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="tracing_routes_to_hosts"></a>Tracing Routes to Hosts</h2></div></div></div><p>After
 you make sure that you can ping your gateway and even reach machines 
that are outside your network, you may still have issues reaching a 
specific host or network. If that's true, you can <span class="strong"><strong>use traceroute to find the bottleneck or point of failure</strong></span>:<a id="IDX-CHP-11-1418" class="indexterm"></a><a id="IDX-CHP-11-1419" class="indexterm"></a><a id="IDX-CHP-11-1420" class="indexterm"></a><a id="IDX-CHP-11-1421" class="indexterm"></a><a id="IDX-CHP-11-1422" class="indexterm"></a><a id="IDX-CHP-11-1423" class="indexterm"></a><a id="IDX-CHP-11-1424" class="indexterm"></a><a id="IDX-CHP-11-1425" class="indexterm"></a><a id="IDX-CHP-11-1426" class="indexterm"></a><a id="IDX-CHP-11-1427" class="indexterm"></a><a id="IDX-CHP-11-1428" class="indexterm"></a><a id="IDX-CHP-11-1429" class="indexterm"></a><a id="IDX-CHP-11-1430" class="indexterm"></a><a id="IDX-CHP-11-1431" class="indexterm"></a><a id="IDX-CHP-11-1432" class="indexterm"></a><a id="IDX-CHP-11-1433" class="indexterm"></a><a id="IDX-CHP-11-1434" class="indexterm"></a><a id="IDX-CHP-11-1435" class="indexterm"></a><a id="IDX-CHP-11-1436" class="indexterm"></a><a id="IDX-CHP-11-1437" class="indexterm"></a><a id="IDX-CHP-11-1438" class="indexterm"></a><a id="IDX-CHP-11-1439" class="indexterm"></a><a id="IDX-CHP-11-1440" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>traceroute boost.turbosphere.com</code></strong>  <em class="replaceable"><code>Follow the route taken to a host</code></em>
traceroute to boost.turbosphere.com (66.113.99.70),64 hops max,40 byte packets
 1  10.0.0.1 (10.0.0.1)  0.281 ms  0.289 ms  0.237 ms
 2  tl-03.hbci.com (51.55.11.1)  6.213 ms  6.189 ms  6.083 ms
 3  172.17.2.153 (172.17.2.153)  14.070 ms  14.025 ms  13.974 ms
 4  so-0-3-2.ar2.MIN1.gblx.net (208.48.1.117)  19.076 ms  19.053 ms 19.004 ms
 5  so1-0-0-2488M.ar4.SEA1.gblx.net(67.17.71.210)94.697 ms 94.668 ms 94.612ms
 6  64.215.31.114 (64.215.31.114)  99.643 ms  101.647 ms  101.577 ms
 7  dr02-v109.tac.opticfusion.net(209.147.112.50)262.301ms 233.316ms 233.153 ms
 8  dr01-v100.tac.opticfusion.net (66.113.96.1) 99.313 ms 99.401 ms 99.353 ms
 9  boost.turbosphere.com (66.113.99.70) 99.251 ms 96.215 ms 100.220 ms</pre><p>As
 you can see, the longest hop is between 4 (Global Crossing probably in 
Minneapolis) and 5 (GC in Seattle). That gap is not really a bottleneck;
 it just reflects the distance between those hops. Sometimes, the last 
hops look like this:</p><pre class="programlisting">28 * * *
29 * * *
30 * * *</pre><p>The lines of asterisks (*) at the end of the trace can 
be caused by firewalls that block traffic to the target. However, if you
 see several asterisks before the destination, those can indicate heavy 
congestion or equipment failures and point to a bottleneck.</p><p>By default, <code class="literal">traceroute</code>
 uses UDP packets, which provide a more realistic performance picture 
than ICMP. That's because some Internet hops will give lower priority to
 ICMP traffic. If you'd still like to trace using ICMP packets, try this
 command:</p><pre class="programlisting"># <strong class="userinput"><code>traceroute -I boost.turbosphere.com</code></strong>  <em class="replaceable"><code>Use ICMP packets to trace a route</code></em></pre><p>To <span class="strong"><strong>trace a route to a remote host using TCP packets</strong></span>, use the <code class="literal">-T</code> option to <code class="literal">traceroute</code>:</p><pre class="programlisting"># <strong class="userinput"><code>traceroute -P TCP boost.turbosphere.com</code></strong>  <em class="replaceable"><code>Use TCP packets to trace a route</code></em></pre><p>By default, <code class="literal">traceroute</code> connects to port 80. You can <span class="strong"><strong>set a different port</strong></span> using the <code class="literal">-p</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>traceroute -P TCP -p 25 boost.turbosphere.com</code></strong>  <em class="replaceable"><code>Connect to port 25 in trace</code></em></pre><p>You can <span class="strong"><strong>view IP addresses instead of hostnames</strong></span> by disabling name resolution of hops:</p><pre class="programlisting">$ <strong class="userinput"><code>traceroute -n boost.turbosphere.com</code></strong>   <em class="replaceable"><code>Disable name resolution in trace</code></em></pre><p>To view and manipulate the kernel's routing table, the <code class="literal">route</code> command used to be the tool of choice. This is slowly being replaced by the <code class="literal">ip route</code> command in some Linux distributions, but is still commonly used in BSD distributions.</p><p>You can use the <code class="literal">route</code> command to <span class="strong"><strong>display your local routing table</strong></span>. Here are two examples of the <code class="literal">route</code> command, with and without DNS name resolution:</p><pre class="programlisting"># <strong class="userinput"><code>route get freebsd.org</code></strong>            <em class="replaceable"><code>Display local routing table information</code></em>
   route to: freebsd.org
destination: default
       mask: default
    gateway: 10.0.0.1
  interface: fxp0
      flags: &lt;UP,GATEWAY,DONE,STATIC&gt;
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
# <strong class="userinput"><code>route -n get freebsd.org</code></strong>        <em class="replaceable"><code>Display routing table without DNS lookup</code></em>
route to: 69.147.83.40
destination: default</pre><pre class="programlisting">mask: default
    gateway: 10.0.0.1
  interface: fxp0
      flags: &lt;UP,GATEWAY,DONE,STATIC&gt;
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0</pre><p>You can <span class="strong"><strong>change the default route on your system</strong></span> using the <code class="literal">add default</code> options as follows:</p><pre class="programlisting"># <strong class="userinput"><code>route add default 10.0.0.2</code></strong>          Change the default route</pre><p>You can <span class="strong"><strong>add a new route to your network</strong></span> by specifying the destination and the IP address of the gateway (such as, <code class="literal">10.0.0.100</code>):</p><pre class="programlisting"># <strong class="userinput"><code>route add -net 192.168.0.0 netmask 255.255.255.0 gw 10.0.0.100</code></strong></pre><p>You can <span class="strong"><strong>delete a route</strong></span> using the <code class="literal">delete</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>route delete -net 192.168.0.0</code></strong> <em class="replaceable"><code>Delete a route</code></em></pre><p>To <span class="strong"><strong>make a new route permanent</strong></span>, create a <code class="literal">defaultrouter</code> entry in the <code class="literal">/etc/rc.conf</code> file. For example, to make the default route be set to <code class="literal">10.0.0.2</code> at each system reboot, you could add the following entry to the file <code class="literal">/etc/rc.conf</code>:</p><pre class="programlisting">defaultrouter="10.0.0.2"</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="displaying_netstat_connections_and_stati"></a>Displaying netstat Connections and Statistics</h2></div></div></div><p>Another command that can display information about the routing table is the <code class="literal">netstat</code> command. However, <code class="literal">netstat</code> can also <span class="strong"><strong>display information about packets sent between transportlayer protocols</strong></span> (TCP and UDP), and ICMP.<a id="IDX-CHP-11-1441" class="indexterm"></a><a id="IDX-CHP-11-1442" class="indexterm"></a><a id="IDX-CHP-11-1443" class="indexterm"></a><a id="IDX-CHP-11-1444" class="indexterm"></a><a id="IDX-CHP-11-1445" class="indexterm"></a><a id="IDX-CHP-11-1446" class="indexterm"></a><a id="IDX-CHP-11-1447" class="indexterm"></a><a id="IDX-CHP-11-1448" class="indexterm"></a><a id="IDX-CHP-11-1449" class="indexterm"></a><a id="IDX-CHP-11-1450" class="indexterm"></a><a id="IDX-CHP-11-1451" class="indexterm"></a><a id="IDX-CHP-11-1452" class="indexterm"></a><a id="IDX-CHP-11-1453" class="indexterm"></a><a id="IDX-CHP-11-1454" class="indexterm"></a><a id="IDX-CHP-11-1455" class="indexterm"></a><a id="IDX-CHP-11-1456" class="indexterm"></a><a id="IDX-CHP-11-1457" class="indexterm"></a></p><p>To use <code class="literal">netstat</code> to <span class="strong"><strong>display the routing table</strong></span>, type the following:</p><pre class="programlisting"># <strong class="userinput"><code>netstat -rny</code></strong>              <em class="replaceable"><code>Display the routing table</code></em>
Routing tables
Internet:
Destination         Gateway            Flags    Refs     Use   Netif Expire
default             10.0.0.1           UGS         0     681    fxp0
10.0.0.1            00:10:5a:ab:f6:a7  UHLW        2       0    fxp0    268
10.0.0.50           00:0b:6a:02:ec:98  UHLW        2     980    fxp0    690
127.0.0.1           127.0.0.1          UH          0      32     lo0
...</pre><p>To use <code class="literal">netstat</code> to <span class="strong"><strong>display detailed summaries of activities for TCP, ICMP, UDP and protocols</strong></span>, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>netstat -s | less</code></strong>      <em class="replaceable"><code>Show summary of TCP, ICMP, UDP activities</code></em>
tcp:
        21156 packets sent
                19743 data packets (1184618 bytes)
                207 data packets (44928 bytes) retransmitted
                62 data packets unnecessarily retransmitted
                0 resends initiated by MTU discovery
                964 ack-only packets (149 delayed)
                0 URG only packets
                0 window probe packets
...</pre><p>You can see a <span class="strong"><strong>list of TCP statistics for each interface</strong></span>, by typing the following:</p><pre class="programlisting"># <strong class="userinput"><code>netstat -i -p tcp</code></strong>           <em class="replaceable"><code>View TCP activities</code></em>
Name    Mtu Network        Address              Ipkts Ierrs     Opkts Oerrs   Coll
fxp0   1500 &lt;Link#1&gt;       00:d0:b7:79:a5:35    38600     0     36776     0      0
plip0  1500 &lt;Link#2&gt;                                0     0         0     0      0
lo0   16384 &lt;Link#3&gt;                               40     0        40     0      0
lo0   16384 fe80:3::1      fe80:3::1                0     -         0     -      -
lo0   16384 localhost.loc  ::1                      4     -         4     -      -
...</pre><p>You can <span class="strong"><strong>view information about active sockets</strong></span>. This includes information on server processes listening for requests from the network:</p><pre class="programlisting"># <strong class="userinput"><code>netstat -AanW -p tcp</code></strong>
Active Internet connections (including servers)
Socket   Proto Recv-Q Send-Q  Local Address    Foreign Address    (state)
c24e0000 tcp4       0      0  127.0.0.1.6010   *.*                LISTEN
c24c6910 tcp4       0      0  10.0.0.204.22    10.0.0.50.45664    ESTABLISHED
c24c6570 tcp4       0      0  127.0.0.1.25     *.*                LISTEN
c24c6ae0 tcp4       0      0  *.22             *.*                LISTEN
c24c5000 tcp4       0      0  *.949            *.*                LISTEN
c24c51d0 tcp4       0      0  *.897            *.*                LISTEN
c24c5740 tcp4       0      0  *.2049           *.*                LISTEN
c24c5ae0 tcp4       0      0  *.649            *.*                LISTEN
c24c5cb0 tcp4       0      0  *.111            *.*                LISTEN</pre><p>From the example above, you can see that there is one established connection (a remote login via <code class="literal">ssh</code> on port 22 from the host at address 10.0.0.50). Other sockets represent processes listening for a variety of service requests.</p><p>To <span class="strong"><strong>display how much data has been transferred over a particular interface (in bytes)</strong></span>, use the <code class="literal">-I</code> and <code class="literal">-b</code> options. For example:</p><pre class="programlisting"># <strong class="userinput"><code>netstat -I fxp0 -b</code></strong>
Name Mtu Network  Address            Ipkts Ierrs  Ibytes  Opkts Oerrs  Obytes
fxp0 1500 &lt;Link#1&gt; 00:d0:b7:79:a5:35 39753     0 5213277  37430     0 4322243
fxp0 1500 10/24    thompson          39662     - 4651787  37388     - 3797160</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="other_useful_network_tools"></a>Other Useful Network Tools</h2></div></div></div><p>If you'd like to <span class="strong"><strong>see header information about packets</strong></span> as they are sent and received by your system, use <code class="literal">tcpdump</code>. The <code class="literal">tcpdump</code>
 command has a lot of advanced features, most of which revolve around 
filtering and finding a needle in a haystack of packets. If you run <code class="literal">tcpdump</code> on a remote machine, your screen will be flooded with all the <code class="literal">ssh</code> traffic between your client and the remote machine. To get started without having to learn too much about how <code class="literal">tcpdump</code> filtering works, run the following command:<a id="IDX-CHP-11-1458" class="indexterm"></a><a id="IDX-CHP-11-1459" class="indexterm"></a><a id="IDX-CHP-11-1460" class="indexterm"></a><a id="IDX-CHP-11-1461" class="indexterm"></a><a id="IDX-CHP-11-1462" class="indexterm"></a><a id="IDX-CHP-11-1463" class="indexterm"></a><a id="IDX-CHP-11-1464" class="indexterm"></a><a id="IDX-CHP-11-1465" class="indexterm"></a><a id="IDX-CHP-11-1466" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>tcpdump not port ssh</code></strong>      <em class="replaceable"><code>Find all TCP packets EXCEPT those associated with ssh</code></em></pre><p>If you'd like to <span class="strong"><strong>dig deeper into packet-level traffic</strong></span>, use <code class="literal">wireshark</code> (formerly known as <code class="literal">ethereal</code>). A graphical version of <code class="literal">wireshark</code> is available for the GNOME desktop environment (<code class="literal">pkg_add -r wireshark</code>). You can run <code class="literal">wireshark</code> with X over <code class="literal">ssh</code> on a remote machine. <code class="literal">Wireshark</code> is a very powerful packet sniffer that rivals the best commercial tools.</p><p>To <span class="strong"><strong>explore networks and remote machines and see what services they offer</strong></span>, use <code class="literal">nmap</code> (<code class="literal">pkg_add -r nmap</code>). The <code class="literal">nmap</code> command is the most common port scanner. It was even featured in the movie <span class="emphasis"><em>The Matrix Reloaded</em></span>. Make sure that you are authorized to scan the systems or networks you are scanning. The <code class="literal">nmap</code> command is part of the nmap package and can be run as a user, but several scan types require root privilege.</p><p>Here's how to <span class="strong"><strong>do a basic host scan</strong></span> with <code class="literal">nmap</code>:<a id="IDX-CHP-11-1467" class="indexterm"></a><a id="IDX-CHP-11-1468" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>nmap 127.0.0.1</code></strong>          <em class="replaceable"><code>Scan your localhost, to see how nmap works</code></em>
# <strong class="userinput"><code>nmap 10.0.0.1</code></strong>           <em class="replaceable"><code>Scan ports on computer at 10.0.0.1</code></em></pre><p>To <span class="strong"><strong>get maximum verbosity</strong></span> from <code class="literal">nmap</code>, use the <code class="literal">-vv</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>nmap -vv 10.0.0.1</code></strong>       <em class="replaceable"><code>Show maximum verbosity from nmap output</code></em></pre><p>To use <code class="literal">nmap</code> to <span class="strong"><strong>scan an entire network</strong></span>, use the network address as an argument. In the following example, we add the <code class="literal">-sP</code> option to tell <code class="literal">nmap</code> to perform a simple ping sweep:<a id="IDX-CHP-11-1469" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>nmap -vv -sP 10.0.0.0/24</code></strong>   <em class="replaceable"><code>Scan hosts on an entire network</code></em></pre><p>You can be very specific about the information that <code class="literal">nmap</code> gathers for you. In the following example, the <code class="literal">-P0</code> option tells <code class="literal">nmap</code> not to use <code class="literal">ping</code> (this is good for scanning machines that don't respond to <code class="literal">ping</code>). The <code class="literal">-O</code> option displays OS fingerprinting for the machine you are scanning. The <code class="literal">-p 100-200</code> tells <code class="literal">nmap</code> to scan only ports 100 through 200:</p><pre class="programlisting"># <strong class="userinput"><code>nmap -vv -P0 -O -p 100-200 10.0.0.1</code></strong>  <em class="replaceable"><code>No ping, OS fingerprint, ports 100-200</code></em></pre><p>The <code class="literal">nmap</code> command has a lot more options for advanced usage. Refer to the <code class="literal">nmap</code> man page (<code class="literal">man nmap</code>) for further information.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id10"></a>Summary</h1></div></div></div><p>Nearly
 every aspect of the network connections from your BSD system can be 
configured, checked, and monitored using command line tools. You can 
view and change settings of your NICs using the <code class="literal">ifconfig</code> command. You can view network statistics with <code class="literal">netstat</code>.</p><p>To start and stop your network, commands such as <code class="literal">netif</code> and <code class="literal">ifconfig</code> are easy to manage. When a connection is established, you can see statistics about that connection using <code class="literal">netstat</code> and <code class="literal">route</code> commands.</p><p>To check DNS name resolution, use the <code class="literal">dig</code>, <code class="literal">host</code>, and <code class="literal">hostname</code> commands. Commands for checking connectivity and routes to a host include <code class="literal">ping</code>, <code class="literal">arp</code>, <code class="literal">traceroute</code>, and <code class="literal">arping</code>.</p></div>Chapter 11. Managing Network Connections

IN THIS CHAPTER

Get network statistics

Starting network devices with ifconfig

Managing wireless cards

Checking DNS name resolution with dig, host, and hostname

Check connectivity with ping and arping

Trace connections with traceroute and route

Watch the network with netstat, tcpdump, and nmap

Connecting to a network from a BSD system is often as easy as attaching your computer's network interface card to your ISP's hardware (such as a DSL or cable modem) and rebooting. However, if your network interface doesn't come up or requires some manual intervention, there are many commands available for configuring network interfaces, checking network connections, and setting up special routing.

This chapter covers many useful commands for configuring and working with your network interface cards (NICs), such as sysinstall and ifconfig. In particular, it covers ways of configuring wired Ethernet, wireless Ethernet, and modem network hardware. The chapter describes commands such as netstat, dig, and ping for getting information about your network when your hardware is connected and network interfaces are in place.
Configuring Network Interfaces Using sysinstall

When you first install your FreeBSD system, the installer lets you configure any wired Ethernet cards attached to your computer, with the use of a DHCP server detected on your network. Alternatively, you can set a static IP address, along with your hostname and IP addresses for your gateway machine and name servers. After installation, you can use the sysinstall utility to configure your network interfaces. Start it as root user by typing:

# sysinstall

From the FreeBSD Configuration menu that appears, select Networking
Configuring Network Interfaces Using sysinstall

    Ethernet Network Interface Card (fxp0, lnc0, or other) — Wired connection to Ethernet network

    Parallel Port IP (plip0) — Direct connection to another computer between the parallel ports

    Serial Line Internet Protocol (cuad0) — Serial port connection to a modem or null modem to another computer

    Point-to-Point Protocol (ppp0) — Serial port connection to modem or null modem to another computer

Of the two serial interfaces, SLIP is older but PPP is more commonly used today. PLIP requires a special cable and, because Ethernet network cards are so inexpensive these days, PLIP is rarely used.

If your Ethernet NIC is supported, you should see the name of that card in the sysinstall display. To configure that interface, you can configure IPv6 networking. Then you have the option of either getting your computer's address information from DHCP, or configuring it manually. If you configure manually, you can enter the computer's hostname, domain name, gateway (IPv4), name server, IP address (IPv4) netmask, and any options to ifconfig.

In some cases, however, your network interfaces may not be working. Likewise, there may be ways you want to work with your network interfaces that are not supported from sysinstall. In those cases, the following sections describe how to work with your network interfaces from the command line.
Note

The interface names for your Ethernet NICs are based on the driver used to support that NIC. If you are coming from a Linux environment you may expect Ethernet interfaces to be named eth0, eth1 and so on. In FreeBSD, the names might be fxp0, em0, lnc0 or something else. Examples in this chapter use fxp0 to represent a wired Ethernet NIC interface.
Managing Network Interface Cards

If the network hardware on your computer didn't immediately come up and let you connect to the Internet, there are some steps you should go through to troubleshoot the problem:

    Check that your network interface card (NIC) is properly installed and that the cable is connected to your network (ISPs CPE, switch, and so on).

    After the cable is connected, make sure you have a link with no speed or duplex mismatches.

    If all else fails, consider replacing your NIC with a known-good spare to isolate a hardware failure.

To check your link from your BSD system and to set speed and duplex, the ifconfig command provides that and many other features.
Note

If you are used to tools such as ethtool and mii-tool, coming from Linux or other UNIX environments, the ifconfig command contains many of the same features you would get from those two commands.

To view the syntax of the ifconfig command, type any invalid option:

# ifconfig -? View options to the ifconfig command
ifconfig: illegal option -- ?
usage: ifconfig [-L] [-C] interface address_family [address [dest_address]]
                [parameters]
       ifconfig interface create
       ifconfig -a [-L] [-C] [-d] [-m] [-u] [-v] [address_family]
       ifconfig -l [-d] [-u] [address_family]
       ifconfig [-L] [-C] [-d] [-m] [-u] [-v]

To display just the names of every available network interface, use the -l option. The following example shows that there is a Ethernet NIC (fxp0), parallel port (plip0) and loopback (lo0):

# ifconfig -l List names of network interfaces
fxp0 plip0 lo0

To display settings for a specific Ethernet card, add the interface name to the command. For example, to view card information for fxp0 (the first wired Ethernet NIC), type:

# ifconfig fxp0 See settings for NIC at fxp0
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        options=8<VLAN_MTU>
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet autoselect (100baseTX <full-duplex>)
        status: active

To display a capabilities list for a particular network card, use the -m option:

# ifconfig -m fxp0 Display driver information for NIC
fxp0: flags=108843<UP,BROADCAST,RUNNING,SIMPLEX,NEEDSGIANT> mtu 1500
      options=8<VLAN_MTU>
      capabilities=8<VLAN_MTU>

inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
ether 00:d0:b7:79:a5:35
media: Ethernet autoselect (100baseTX <full-duplex>)
status: active
supported media:
        media autoselect
        media 100baseTX mediaopt full-duplex
        media 100baseTX
        media 10baseT/UTP mediaopt full-duplex
        media 10baseT/UTP
        media none
        media 100baseTX mediaopt hw-loopback

The ifconfig command can be used to change NIC settings as well as display them.

To hard-set the NIC to 100Mpbs with full duplex, type this:

# ifconfig fxp0 media 100baseTX mediaopt full-duplex   Change speed/duplex
# ifconfig fxp0                                        View new NIC settings
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        options=8<VLAN_MTU>
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 100baseTX <full-duplex>
        status: active

To hard-set the speed to 10Mpbs, type this:

# ifconfig fxp0 media 10baseT/UTP        Change speed
# ifconfig fxp0                          View new NIC settings
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        options=8<VLAN_MTU>
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP <full-duplex>
        status: active

To change the IP address and netmask, type this:

# ifconfig fxp0 inet 10.0.0.208 netmask 255.0.0.0 Change IP and netmask
# ifconfig fxp0                                   View new NIC settings
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        options=8<VLAN_MTU>
        inet 10.0.0.208 netmask 0xff000000 broadcast 10.255.255.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP <full-duplex>
        status: active

The changes just made to your NIC settings are good for the current session. When you reboot, however, those settings will be lost. To make these settings stick at the next reboot or network restart, add the options to the ifconfig_fxp0 line in the /etc/rc.conf file (change fxp0 to the appropriate interface name if it's not the first Ethernet NIC interface). For example:

ifconfig_fxp0="inet 10.0.0.208 netmask 255.0.0.0 media 100baseTX"

The netstat command provides many ways to get network interface statistics. With no options, netstat shows active network connections and active sockets as follows:

$ netstat              Show active connections and sockets
Active Internet connections
Proto Recv-Q Send-Q  Local Address          Foreign Address        (state)
tcp4       0      0  10.0.0.204.62963       10.0.0.204.ssh         TIME_WAIT
tcp4       0      0  10.0.0.204.ssh         einstein.47835         ESTABLISHED
Active UNIX domain sockets
Address  Type   Recv-Q Send-Q    Inode     Conn  Refs  Nextref Addr
c241aa64 stream      0      0        0 c241a9d8    0        0
c241a9d8 stream      0      0        0 c241aa64    0        0
c241a4ec stream      0      0 c2445bb0        0    0        0 /var/run/devd.pipe
 ...

To show quick statistics on all network interfaces, use netstat as follows:

$ netstat -i             Get network interface statistics for all interfaces
netstat -i
Name    Mtu Network       Address              Ipkts Ierrs    Opkts Oerrs  Coll
fxp0   1500 <Link#1>      00:d0:b7:79:a5:35     8019     0     2910     0     0
fxp0   1500 10            10.0.0.204             313     -      183     -     -
plip0  1500 <Link#2>                               0     0        0     0     0
lo0    16384 <Link#3>                             27     0       27     0     0
 ...

Use the -w option to get netstat to refresh network interface statistics every second:

$ netstat -w 2 -I fxp0              Refresh network statistics every 2 seconds
            input         (Total)           output
packets     errs       bytes    packets  errs      bytes colls
     13        0         266         12     0        244     0
      2        0        5938          1     0      84282     0
     92        2        6676        116     0     115574     0
    183        3       16862        225     0     369602     0
    152        2       13642        191     0     264566     0
    137        4        6836        169     0     103890     0
    113        0       10276        139     0     144936     0

You can check if there are active connections to your computer from netstat with the -p option as follows:

$ netstat -p tcp                           Display active TCP connections
Active Internet connections

Proto Recv-Q Send-Q  Local Address         Foreign Address         (state)
tcp4       0      0  10.0.0.204.ssh        thompson.62963          ESTABLISHED
tcp4       0      0  10.0.0.204.ssh        einstein.47835          ESTABLISHED

As the output indicates, the netstat shows two connections from remote computers that have active ssh sessions to the local computer. Here are some other quick examples of the netstat command:

$ netstat -r                  Display kernel routing tables for IPv4 and IPv6
$ netstat -rs                 Display routing stats (bad routes, dynamic routes)
$ netstat -s -p tcp | less    Display detailed statistics for TCP interfaces
$ netstat -n                  Display output with IP addresses, not hostnames
$ netstat -m                  Display information on network memory buffers

Managing Network Connections

Starting and stopping the network interfaces for your wired Ethernet connections to your LAN or the Internet are usually handled automatically at the time you boot and shut down your BSD system. However, you can run scripts from the /etc/rc.d directory to start and stop your network interfaces any time you want or edit the /etc/rc.conf file to set whether or not your network services start automatically.

The ifconfig command can also be used to configure, activate, and deactivate interfaces.
Starting and Stopping Ethernet Connections

The reason that your wired Ethernet interfaces just come up in many cases when you boot your BSD system is that the netif service is set to be on when the system boots up. After the system is booted, you can use the netif script to stop, start, and restart your network interfaces.

The script that starts your network interfaces in FreeBSD is /etc/rc.d/netif. As with other BSD services, you can start and stop the netif service by running the script with options such as start, stop, and restart.

To take all network interfaces offline then bring them back online, type the following as root user:

# /etc/rc.d/netif restart       Shutdown and bring up network interfaces
Stopping network: lo0 fxp0 plip0.
DHCPREQUEST on fxp0 to 255.255.255.255 port 67
DHCPACK from 10.0.0.1
bound to 10.0.0.204 -- renewal in 7200 seconds.
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> mtu 16384
        inet6 fe80::1%lo0 prefixlen 64 scopeid 0x3
        inet6 ::1 prefixlen 128
        inet 127.0.0.1 netmask 0xff000000
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu 1500

options=8<VLAN_MTU>
        inet 10.0.0.204 netmask 0xffffff00 broadcast 10.0.0.255
        ether 00:d0:b7:79:a5:35
        media: Ethernet 10baseT/UTP <full-duplex>
        status: active

Use the start and stop options to start and stop your network interfaces, respectively:

# /etc/rc.d/netif stop          Shutdown network interfaces
# /etc/rc.d/netif start         Bring up network interfaces

You can also use the ifconfig command to bring network interfaces up and down. For example:

# ifconfig fxp0 down        Turn off network interface for Ethernet card (fxp0)
# ifconfig fxp0 -d          List network interfaces that are down
fxp0: flags=8802<BROADCAST,SIMPLEX,MULTICAST> mtu 1500
  ...
# ifconfig fxp0 up          Turn on network interface for Ethernet card (fxp0)
# ifconfig fxp0 -u          List network interfaces that are up
fxp0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> mtu
  ...

Note that the network interfaces will appear as active after running ifconfig with the down option. However, the words UP and RUNNING will no longer appear when you list the interface and no data will be able to go in either direction across that interface.

When your network interfaces are up, there are tools you can use to view information about those interfaces and associated NICs.
Starting and Stopping Network Services

You can start and stop services associated with your network interfaces in much the same way that you used the netif script to start and stop the interfaces. Services such as the Secure Shell (sshd) and Network File System (nfsd) can be set to start automatically when the system boots based on settings in the /etc/rc.conf file.

Information on how to configure and start network services is contained in [Chapter 10](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch10.html). To find out the options available when you run network service scripts, just type the path to the script with no options. For example:

# /etc/rc.d/sendmail        Check options available with start-up script
Usage: /etc/rc.d/sendmail [fast|force|one](start|stop|restart|rcvar|status|poll)

Here are some examples of starting and using network services that have already been configured:

# /etc/rc.d/sshd restart       Stop and start the SSH service
# /etc/rc.d/sshd reload        Reload config files from /etc/ssh directory

# /etc/rc.d/sshd keygen        Generate host keys, if you need them (/etc/ssh)

# /etc/rc.d/nfsd status        Check status of NFS service
nfsd is not running
# /etc/rc.d/nfsd start         Start the NFS service
Starting nfsd
# /etc/rc.d/nfsd start         Show process IDS of NFS server processes
Waiting for PIDS: 8394 8395 8396 8397 8398

Using Wireless Connections

Setting up wireless connections in FreeBSD has been tricky in the past, primarily due to the fact that open source drivers have not been available for the vast majority of wireless LAN cards on the market. So the first thing you need to do is choose a wireless card that is supported by BSD. The next thing is to configure your wireless network interface using the ifconfig command.
Getting Wireless Driver

If you have any choice in the matter, you should purchase a wireless LAN card that has open source drivers available that are packaged with your BSD system. If you are not sure of the manufacturer and model of your wireless card, if you have a PCI card you can determine exactly what wireless card you have, using the lspci command (pkg_add-r pciutils):

# lspci | grep -i wireless       Search for wireless PCI cards
01:09.0 Network controller: Broadcom Corporation BCM4306 802.11b/g
    Wireless LAN Controller (rev 03)

The wireless card shown is not one of the supported cards. If that is the case with your card, you might be able to use the ndis miniport driver wrapper (type man ndis). With the ndis driver you can use Windows drivers to get your wireless LAN cards to work.

Wireless LAN cards for which there are drivers in FreeBSD are shown in [Table 11-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch11.html#wireless_lan_cards_for_freebsd).

Table 11-1. Wireless LAN Cards for FreeBSD

Driver name
	

Supported Wireless Cards
	

Line to add to /boot/loader.conf

an
	

Aironet Communications 4500/4800 Cisco Aironet 340 and 350 series Xircom Wireless Ethernet Adapter
	

if_an_load="YES"

ath
	

Atheros 802.11 Wireless Adapter Supports all Atheros Cardbus/PCI (except AR5005VL)
	

if_ath_load="YES"

awi
	

AMD PCnetMobile IEEE802.11

BayStack 650/660

Icom SL-200

Melco WLI-PCM

NEL SSMagic

Netwave AirSurfer Plus/Pro

Nokia C020 WLAN

Farallon SkyLINE
	

if_awi_load="YES"

cnw
	

Netwave AirSurfer Wireless LAN Xircon CreditCard Netwave
	

if_cnw_load="YES"

ipw
	

Intel PRO/Wireless 2100 MiniPCI
	

if_ipw_load="YES"

iwi
	

Intel PRO/Wireless 2200BG/ 2225BG MiniPCI/ 2915ABG 802.11 Adapters
	

if_iwi_load="YES"

ral
	

Ralink Technology RT2500
	

if_ral_load="YES"

ural
	

Ralink Technology RT2500USB
	

if_ural_load="YES"

wi
	

Dozens of cards that include the following wireless chipsets:

Lucent Hermes, Intersil PRISM-II, Intersil PRISM-2.5 and Symbol Spectrun24
	

if_wi_load="YES"

As indicated in the third column, if the wireless driver isn't already built into your kernel, you can configure it to load as a module when you boot your computer. Just add the line shown to the /boot/loader.conf file. Along with the specific driver for your card, you also need the wlan 802.11 generic driver:

wlan_load="YES"

Configuring Wireless Interfaces

Here are some ifconfig command lines to configure network interfaces for the supported cards shown in [Table 11-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch11.html#wireless_lan_cards_for_freebsd) (once the drivers have been loaded). To give you an idea of the available options, different options are shown with each wireless interface command line:

# ifconfig an0 inet 10.0.1.1 netmask 0xffffff00     Add Aironet card interface
# ifconfig ath0 inet 10.0.1.1 \      Connect Atheros card to existing network
     netmask 0xffffff00 ssid "net01"    named net01
# ifconfig awi0 inet 10.0.1.1 \      Connect PCnetMobile card (64-bit WEP)
     netmask 0xffffff00 ssid "net01"
     wepmode on wepkey 0x45320185622

# ifconfig cnw0 inet 10.0.1.1 \      Connect Netwave Airsurfer access point
     netmask 0xffffff00 ssid "net01" \
     mode 11g mediaopt hostap
# ifconfig ipw0 inet 10.0.1.1 \      Connect Intel PRO 2100 (104-bit WEP)
     netmask 0xffffff00 ssid "net01" \
     wepmode on wepkey 0x01002948535224150910124312
# ifconfig iwi0 inet 10.0.1.1 \       Connect Intel PRO 2200BG (128-bit WEP)
     netmask 0xffffff00 ssid "net01" \
     wepmode on wepkey 0x01020304050607080910111213 weptxkey 1

After the wireless card interface is configured, you can check it or bring it up and down as you would any network interface. You can also do a few other things to check on the wireless network. For example:

# ifconfig iwi0           Check the status of wireless connection
# ifconfig ath0 down      Turn off wireless network
# ifconfig ipw0 up        Bring up wireless network
# ifconfig cnw0 scan      Scan for and display any stations found

There are other commands for working with wireless cards after they have been configured. For example, you can use the wicontrol (Aironet cards), ancontrol (Aironet cards) and raycontrol (Raylink cards) commands to view and work with settings on your wireless cards. Here are some commands for working with Atheros, Intersil, or Lucent wireless cards:

# wicontrol -i wi0 -o     Display statistics associated with wireless card
# wicontrol -i wi0 -C     Display cached signal strength information
# wicontrol -i wi0 -X     Erase cached signal strength information
# raycontrol -i ray0 -o   Display current statistics from driver
# raycontrol -i ray0 -t 3      Set transmission rate to medium
# raycontrol -i ray0 -n net02  Set network name to net0
# ancontrol -i an0 -A     Display access point that is preferred
# ancontrol -i an0 -S     Display list of SSIDs

Checking Name Resolution

Because IP addresses are numbers, and people prefer to address things by name, TCP/IP networks (such as the Internet) rely on DNS to resolve hostnames into IP addresses. FreeBSD provides several tools for looking up information related to DNS name resolution.

When you first installed FreeBSD, you either identified Domain Name System (DNS) servers to do name resolution or had them assigned automatically from a DHCP server. That information is then stored in the /etc/resolv.conf file, looking something like the following:

nameserver 11.22.33.44
nameserver 22.33.44.55

The numbers shown above are replaced by real IP addresses of computers that serve as DNS name servers. When you can connect to working DNS servers, you can use commands to query those servers and look up host computers.

You can use the dig command (which should be used instead of the deprecated nslookup command) to look up information from a DNS server. The host command can be used to look up address information for a hostname or domain name.

To search your DNS servers for a particular hostname (in the following examples www.turbosphere.com), use the dig command as follows:

$ dig www.turbosphere.com   Search DNS servers set in /etc/resolv.conf
; <<>> DiG 9.3.3 <<>> www.turbosphere.com
;; global options:  printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 2, ADDITIONAL: 2

;; QUESTION SECTION:
;www.turbosphere.com.           IN      A
...

Instead of using your assigned name server, you can query a specific name server. This is useful if you believe that your name server is not resolving the address of a particular host properly. So you can check different servers to see how the name resolves. The following example queries the DNS server at 4.2.2.1:

$ dig www.turbosphere.com @4.2.2.1

Using dig, you can also query for a specific record type:

$ dig turbosphere.com mx  Queries for the mail exchanger
$ dig turbosphere.com ns  Queries for the authoritative name servers

Use the +trace option to trace a recursive query from the top-level DNS servers down to the authoritative servers:

$ dig +trace www.turbosphere.com   Recursively trace DNS servers

If you just want to see the IP address of a host computer, use the +short option:

$ dig +short www.turbosphere.com   Display only name/IP address pair
turbosphere.com.
66.113.99.70

You can use dig to do a reverse lookup to find DNS information based on IP address:

$ dig -x 66.113.99.70               Get DNS information based on IP address

You can use host to do a reverse DNS lookup as well:

$ host 66.113.99.70
70.99.133.66.in-addr.arpa domain name pointer boost.turbosphere.com.

To get hostname information for the local machine, use the hostname and dnsdomainname commands:

$ hostname               View the local computer's full DNS hostname
boost.turbosphere.com
$ hostname -s            View the local computer's short hostname
boost

You can also use hostname to set the local hostname temporarily (until the next reboot). Here's an example:

# hostname server1.example.com      Set local hostname

Changing the hostname of a running machine may adversely affect some running daemons. Instead, we recommend you set the local hostname so it is set each time the system starts up. One way to do that is to set the hostname option in the /etc/rc.conf file. For the previous example, the hostname line would appear as follows:

hostname="server1.example.com"

Troubleshooting Network Problems

Troubleshooting networks is generally done from the bottom layer up. As discussed in the beginning of this chapter, the first step is to make sure that the physical network layer components (cables, NICs, and so on) are connected and working. Next, check that the links between physical nodes are working. After that, there are lots of tools for checking the connectivity to a particular host.
Checking Connectivity to a Host

When you know you have a link and no duplex mismatch, the next step is to ping your default gateway. You should have configured the default gateway (gw), whether you did that manually or had it set automatically by DHCP when the network started. To check your default gateway in the actual routing table, use the route command to find a host on the other side of that gateway as follows:

# route get example.com
   route to: www.example.com
destination: default
       mask: default
    gateway: 10.0.0.1
  interface: fxp0

flags: <UP,GATEWAY,DONE,STATIC>
recvpipe  sendpipe  ssthresh  rtt,msec     rttvar    hopcount       mtu     expire
      0         0         0         0          0           0       1500         0

The gateway for the default route is 10.0.0.1. To make sure there is IP connectivity to that gateway, use the ping command as follows:

$ ping 10.0.0.1
PING 10.0.0.1 (10.0.0.1) 56 data bytes
64 bytes from 10.0.0.1: icmp_seq=0 ttl=64 time=1.43 ms
64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=0.382 ms
64 bytes from 10.0.0.1: icmp_seq=2 ttl=64 time=0.313 ms
64 bytes from 10.0.0.1: icmp_seq=3 ttl=64 time=0.360 ms

--- 10.0.0.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss
round-trip min/avg/max/stddev = 0.313/0.621/1.432/0.469 ms

Note

Some hosts are configured to ignore ping requests. So not getting a reply doesn't indicate that the host or gateway is down.

By default, ping continues until you press Ctrl+C. Other ping options include the following:

$ ping -a 10.0.0.1       Add an audible ping as ping progresses
$ ping -c 4 10.0.0.1     Ping 4 times and exit (default in Windows)
$ ping -q -c 5 10.0.0.1  Show summary of pings (works best with -c)
# ping -f 10.0.0.1       Send a flood of pings (must be root)
$ ping -i 3 10.0.0.1     Send packets in 3-second intervals
# ping -s 1500 10.0.0.1  Set packet size to 1500 bytes (must be root)
PING 10.0.0.1 (10.0.0.1) 1500 data bytes

Use the ping flood option with caution. By default, ping sends small packets (56 bytes). Large packets (such as the 1500-byte setting just shown) are good to make faulty NICs or connections stand out. Only the root user can send a flood of pings or pings with byte sized over the default 56 bytes.
Checking Address Resolution Protocol (ARP)

If you're not able to ping your gateway, you may have an issue at the Ethernet MAC layer. The Address Resolution Protocol (ARP) can be used to find information at the MAC layer. To view and configure ARP entries, use the arp command. This example shows arp listing computers in the ARP cache by hostname:

# arp -a         List all current ARP entries
ritchie (10.0.0.1) at 00:10:5a:ab:f6:a7 on fxp0 [ethernet]
einstein (10.0.0.50) at 00:0b:6a:02:ec:98 on fxp0 [ethernet]
thompson (10.0.0.204) at 00:d0:b7:79:a5:35 on fxp0 permanent [ethernet]

In this example, you can see the names of other computers that the local computer's ARP cache knows about and the associated hardware address (MAC address) of each computer's NIC. To delete an entry from the ARP cache, use the -d option:

# arp -d 10.0.0.50               Delete address 10.0.0.50 from ARP cache

Instead of just letting ARP dynamically learn about other systems, you can add static ARP entries to the cache using the -s option:

# arp -s 10.0.0.51 00:0B:6A:02:EC:95     Add IP and MAC addresses to ARP

To query a subnet to see if an IP is already in use, and to find the MAC address of the device using it, use the arping command (pkg_add -r arping). The arping command can be used to check for IP conflicts before bringing an Ethernet NIC up. Here are examples:

# arping 10.0.0.50           Query subnet to see if 10.0.0.50 is in use
ARPING 10.0.0.50
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=0 time=9.966 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=1 time=9.930 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=2 time=9.930 msec
60 bytes from 00:0b:6a:02:ec:98 (10.0.0.50): index=3 time=9.931 msec
^C
--- 10.0.0.50 statistics ---
4 packets transmitted, 4 packets received, 0% unanswered
# arping -I fxp0 10.0.0.50   Specify interface to query from

Like the ping command, the arping command continuously queries for the address until the command is ended by typing Ctrl+C. Typically, you just want to know if the target is alive, so you can run the following command:

# arping -c 1 10.0.0.51    Query 10.0.0.50 and stop after 2 counts

Tracing Routes to Hosts

After you make sure that you can ping your gateway and even reach machines that are outside your network, you may still have issues reaching a specific host or network. If that's true, you can use traceroute to find the bottleneck or point of failure:

$ traceroute boost.turbosphere.com  Follow the route taken to a host
traceroute to boost.turbosphere.com (66.113.99.70),64 hops max,40 byte packets
 1  10.0.0.1 (10.0.0.1)  0.281 ms  0.289 ms  0.237 ms
 2  tl-03.hbci.com (51.55.11.1)  6.213 ms  6.189 ms  6.083 ms
 3  172.17.2.153 (172.17.2.153)  14.070 ms  14.025 ms  13.974 ms
 4  so-0-3-2.ar2.MIN1.gblx.net (208.48.1.117)  19.076 ms  19.053 ms 19.004 ms
 5  so1-0-0-2488M.ar4.SEA1.gblx.net(67.17.71.210)94.697 ms 94.668 ms 94.612ms
 6  64.215.31.114 (64.215.31.114)  99.643 ms  101.647 ms  101.577 ms
 7  dr02-v109.tac.opticfusion.net(209.147.112.50)262.301ms 233.316ms 233.153 ms
 8  dr01-v100.tac.opticfusion.net (66.113.96.1) 99.313 ms 99.401 ms 99.353 ms
 9  boost.turbosphere.com (66.113.99.70) 99.251 ms 96.215 ms 100.220 ms

As you can see, the longest hop is between 4 (Global Crossing probably in Minneapolis) and 5 (GC in Seattle). That gap is not really a bottleneck; it just reflects the distance between those hops. Sometimes, the last hops look like this:

28 * * *
29 * * *
30 * * *

The lines of asterisks (*) at the end of the trace can be caused by firewalls that block traffic to the target. However, if you see several asterisks before the destination, those can indicate heavy congestion or equipment failures and point to a bottleneck.

By default, traceroute uses UDP packets, which provide a more realistic performance picture than ICMP. That's because some Internet hops will give lower priority to ICMP traffic. If you'd still like to trace using ICMP packets, try this command:

# traceroute -I boost.turbosphere.com  Use ICMP packets to trace a route

To trace a route to a remote host using TCP packets, use the -T option to traceroute:

# traceroute -P TCP boost.turbosphere.com  Use TCP packets to trace a route

By default, traceroute connects to port 80. You can set a different port using the -p option:

# traceroute -P TCP -p 25 boost.turbosphere.com  Connect to port 25 in trace

You can view IP addresses instead of hostnames by disabling name resolution of hops:

$ traceroute -n boost.turbosphere.com   Disable name resolution in trace

To view and manipulate the kernel's routing table, the route command used to be the tool of choice. This is slowly being replaced by the ip route command in some Linux distributions, but is still commonly used in BSD distributions.

You can use the route command to display your local routing table. Here are two examples of the route command, with and without DNS name resolution:

# route get freebsd.org            Display local routing table information
   route to: freebsd.org
destination: default
       mask: default
    gateway: 10.0.0.1
  interface: fxp0
      flags: <UP,GATEWAY,DONE,STATIC>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
# route -n get freebsd.org        Display routing table without DNS lookup
route to: 69.147.83.40
destination: default

mask: default
    gateway: 10.0.0.1
  interface: fxp0
      flags: <UP,GATEWAY,DONE,STATIC>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0

You can change the default route on your system using the add default options as follows:

# route add default 10.0.0.2          Change the default route

You can add a new route to your network by specifying the destination and the IP address of the gateway (such as, 10.0.0.100):

# route add -net 192.168.0.0 netmask 255.255.255.0 gw 10.0.0.100

You can delete a route using the delete option:

# route delete -net 192.168.0.0 Delete a route

To make a new route permanent, create a defaultrouter entry in the /etc/rc.conf file. For example, to make the default route be set to 10.0.0.2 at each system reboot, you could add the following entry to the file /etc/rc.conf:

defaultrouter="10.0.0.2"

Displaying netstat Connections and Statistics

Another command that can display information about the routing table is the netstat command. However, netstat can also display information about packets sent between transportlayer protocols (TCP and UDP), and ICMP.

To use netstat to display the routing table, type the following:

# netstat -rny              Display the routing table
Routing tables
Internet:
Destination         Gateway            Flags    Refs     Use   Netif Expire
default             10.0.0.1           UGS         0     681    fxp0
10.0.0.1            00:10:5a:ab:f6:a7  UHLW        2       0    fxp0    268
10.0.0.50           00:0b:6a:02:ec:98  UHLW        2     980    fxp0    690
127.0.0.1           127.0.0.1          UH          0      32     lo0
...

To use netstat to display detailed summaries of activities for TCP, ICMP, UDP and protocols, type the following:

$ netstat -s | less      Show summary of TCP, ICMP, UDP activities
tcp:
        21156 packets sent
                19743 data packets (1184618 bytes)
                207 data packets (44928 bytes) retransmitted
                62 data packets unnecessarily retransmitted
                0 resends initiated by MTU discovery
                964 ack-only packets (149 delayed)
                0 URG only packets
                0 window probe packets
...

You can see a list of TCP statistics for each interface, by typing the following:

# netstat -i -p tcp           View TCP activities
Name    Mtu Network        Address              Ipkts Ierrs     Opkts Oerrs   Coll
fxp0   1500 <Link#1>       00:d0:b7:79:a5:35    38600     0     36776     0      0
plip0  1500 <Link#2>                                0     0         0     0      0
lo0   16384 <Link#3>                               40     0        40     0      0
lo0   16384 fe80:3::1      fe80:3::1                0     -         0     -      -
lo0   16384 localhost.loc  ::1                      4     -         4     -      -
...

You can view information about active sockets. This includes information on server processes listening for requests from the network:

# netstat -AanW -p tcp
Active Internet connections (including servers)
Socket   Proto Recv-Q Send-Q  Local Address    Foreign Address    (state)
c24e0000 tcp4       0      0  127.0.0.1.6010   *.*                LISTEN
c24c6910 tcp4       0      0  10.0.0.204.22    10.0.0.50.45664    ESTABLISHED
c24c6570 tcp4       0      0  127.0.0.1.25     *.*                LISTEN
c24c6ae0 tcp4       0      0  *.22             *.*                LISTEN
c24c5000 tcp4       0      0  *.949            *.*                LISTEN
c24c51d0 tcp4       0      0  *.897            *.*                LISTEN
c24c5740 tcp4       0      0  *.2049           *.*                LISTEN
c24c5ae0 tcp4       0      0  *.649            *.*                LISTEN
c24c5cb0 tcp4       0      0  *.111            *.*                LISTEN

From the example above, you can see that there is one established connection (a remote login via ssh on port 22 from the host at address 10.0.0.50). Other sockets represent processes listening for a variety of service requests.

To display how much data has been transferred over a particular interface (in bytes), use the -I and -b options. For example:

# netstat -I fxp0 -b
Name Mtu Network  Address            Ipkts Ierrs  Ibytes  Opkts Oerrs  Obytes
fxp0 1500 <Link#1> 00:d0:b7:79:a5:35 39753     0 5213277  37430     0 4322243
fxp0 1500 10/24    thompson          39662     - 4651787  37388     - 3797160

Other Useful Network Tools

If you'd like to see header information about packets as they are sent and received by your system, use tcpdump. The tcpdump command has a lot of advanced features, most of which revolve around filtering and finding a needle in a haystack of packets. If you run tcpdump on a remote machine, your screen will be flooded with all the ssh traffic between your client and the remote machine. To get started without having to learn too much about how tcpdump filtering works, run the following command:

# tcpdump not port ssh      Find all TCP packets EXCEPT those associated with ssh

If you'd like to dig deeper into packet-level traffic, use wireshark (formerly known as ethereal). A graphical version of wireshark is available for the GNOME desktop environment (pkg_add -r wireshark). You can run wireshark with X over ssh on a remote machine. Wireshark is a very powerful packet sniffer that rivals the best commercial tools.

To explore networks and remote machines and see what services they offer, use nmap (pkg_add -r nmap). The nmap command is the most common port scanner. It was even featured in the movie The Matrix Reloaded. Make sure that you are authorized to scan the systems or networks you are scanning. The nmap command is part of the nmap package and can be run as a user, but several scan types require root privilege.

Here's how to do a basic host scan with nmap:

# nmap 127.0.0.1          Scan your localhost, to see how nmap works
# nmap 10.0.0.1           Scan ports on computer at 10.0.0.1

To get maximum verbosity from nmap, use the -vv option:

# nmap -vv 10.0.0.1       Show maximum verbosity from nmap output

To use nmap to scan an entire network, use the network address as an argument. In the following example, we add the -sP option to tell nmap to perform a simple ping sweep:

# nmap -vv -sP 10.0.0.0/24   Scan hosts on an entire network

You can be very specific about the information that nmap gathers for you. In the following example, the -P0 option tells nmap not to use ping (this is good for scanning machines that don't respond to ping). The -O option displays OS fingerprinting for the machine you are scanning. The -p 100-200 tells nmap to scan only ports 100 through 200:

# nmap -vv -P0 -O -p 100-200 10.0.0.1  No ping, OS fingerprint, ports 100-200

The nmap command has a lot more options for advanced usage. Refer to the nmap man page (man nmap) for further information.
Summary

Nearly every aspect of the network connections from your BSD system can be configured, checked, and monitored using command line tools. You can view and change settings of your NICs using the ifconfig command. You can view network statistics with netstat.

To start and stop your network, commands such as netif and ifconfig are easy to manage. When a connection is established, you can see statistics about that connection using netstat and route commands.

To check DNS name resolution, use the dig, host, and hostname commands. Commands for checking connectivity and routes to a host include ping, arp, traceroute, and arping.