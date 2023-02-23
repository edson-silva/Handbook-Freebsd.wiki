<div class="titlepage"><div><div><h1 class="title">Chapter 12. Accessing Network Resources</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id11"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Web browsing with elinks</strong></span></p><p><span class="strong"><strong>Wget, curl, lftp, and scp for file transfers</strong></span></p><p><span class="strong"><strong>Sharing directories with NFS, Samba, and SSHFS</strong></span></p><p><span class="strong"><strong>IRC chats with irssi</strong></span></p><p><span class="strong"><strong>Mail and mutt e-mail clients</strong></span></p></div><p>In
 the time it takes to fire up a graphical FTP client, you could already 
have downloaded a few dozen files from a remote server using command 
line tools. Even when a GUI is available, commands for transferring 
files, web browsing, sharing directories, and reading mail can be quick 
and efficient to use. When no GUI is available, they can be lifesavers.</p><p>This chapter covers commands for accessing resources (files, e-mail, shared directories, and online chats) over the network.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="running_commands_to_browse_the_web"></a>Running Commands to Browse the Web</h1></div></div></div><p>Text-mode
 web browsers provide a quick way to check that a web server is working 
or to get information from a web server when a useable GUI isn't 
available. The once-popular <code class="literal">lynx</code> text-based browser was supplanted in most UNIX-like systems by the <code class="literal">links</code> browser, which was later replaced by <code class="literal">elinks</code>.<a id="IDX-CHP-12-1470" class="indexterm"></a><a id="IDX-CHP-12-1471" class="indexterm"></a><a id="IDX-CHP-12-1472" class="indexterm"></a><a id="IDX-CHP-12-1473" class="indexterm"></a><a id="IDX-CHP-12-1474" class="indexterm"></a><a id="IDX-CHP-12-1475" class="indexterm"></a><a id="IDX-CHP-12-1476" class="indexterm"></a><a id="IDX-CHP-12-1477" class="indexterm"></a><a id="IDX-CHP-12-1478" class="indexterm"></a><a id="IDX-CHP-12-1479" class="indexterm"></a><a id="IDX-CHP-12-1480" class="indexterm"></a></p><p>The <code class="literal">elinks</code> browser runs in a terminal window. Aside from not displaying images in the terminal, <code class="literal">elinks</code>
 can handle most basic HTML content and features: tables, frames, tabbed
 browsing, cookies, history, mime types, and simple cascading style 
sheets (CSS). You can even use your mouse to follow links and select 
menu items.</p><p>Because <code class="literal">elinks</code> supports 
multiple colors, as long as the terminal you are using supports multiple
 colors, it's easy to spot links and headings in the text. (Colors may 
not work within a <code class="literal">screen</code> session.) Here are some examples of <code class="literal">elinks</code> command lines:</p><pre class="programlisting">$ <strong class="userinput"><code>elinks</code></strong>                             <em class="replaceable"><code>Prompts for file name or URL</code></em>
$ <strong class="userinput"><code>elinks www.handsonhistory.com</code></strong>      <em class="replaceable"><code>Opens file name or URL you request</code></em></pre><p>If
 you have a mouse, click near the top of the terminal window to see the 
menu. Select the menu name or item you want. Select a link to go to that
 link. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html#control_keys_for_using_elinks" title="Table 12-1. Control Keys for Using elinks">Table 12-1</a> shows <code class="literal">elinks</code> keyboard navigation keys.<a id="IDX-CHP-12-1481" class="indexterm"></a></p><div class="table"><a id="control_keys_for_using_elinks"></a><p class="title"><strong>Table 12-1. Control Keys for Using elinks</strong></p><div class="table-contents">

Keys | Description | Keys | Description
-- | -- | -- | --
Esc (or F9) | Toggle menu on and off (then arrow keys or mouse to navigate menus). | = | View page information.
Down arrow | Go to next link or editable field on page. | Ctrl+R | Reload page.
Up arrow | Go to previous link or editable field on the page. | a | Bookmark current page.
Right arrow or Enter | Go forward to highlighted link. Enter text in highlighted form field. | t | Open new browser tab.
Left arrow | Go back to previous page. | > | Go to next tab.
/ | Search forward. | < | Go to previous tab.
? | Search backwards. | c | Close current tab.
n | Find next. | d | Download current link.
N | Find previous. | D | View downloads.
PageUp | Scroll one page up. | A | Add current link to bookmarks.
PageDown | Scroll one page down. | s | View bookmarks.
g | Go to a URL. | v | View current image.
q or Ctrl+C | Exit elinks. | h | View global history manager.

</div></div><p>You can add global settings for <code class="literal">elinks</code> to <code class="literal">/etc/elinks.conf</code>. Per-user settings are stored in each user's <code class="literal">$HOME/.elinks</code> directory. Type <code class="literal">man elinkskeys</code> to see available settings.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="transferring_files"></a>Transferring Files</h1></div></div></div><p>Commands
 available with FreeBSD for downloading files from remote servers (HTTP,
 HTTPS, FTP, or SSH) are plentiful and powerful. You might choose one 
command over another because of the specific options you need. For 
example, you may want to perform a download over an encrypted 
connection, resume an aborted download, or do recursive downloads. This 
section describes how to use <code class="literal">wget, ftp, lftp, scp</code>, and <code class="literal">sftp</code>.<a id="IDX-CHP-12-1482" class="indexterm"></a><a id="IDX-CHP-12-1483" class="indexterm"></a><a id="IDX-CHP-12-1484" class="indexterm"></a><a id="IDX-CHP-12-1485" class="indexterm"></a><a id="IDX-CHP-12-1486" class="indexterm"></a><a id="IDX-CHP-12-1487" class="indexterm"></a></p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="downloading_files_with_wget"></a>Downloading Files with wget</h2></div></div></div><p>Sometimes you need to <span class="strong"><strong>download a file from a remote server</strong></span>
 using the command line. For example, you find a link to a software 
package, but the link goes through several HTTP redirects that prevent <code class="literal">pkg_add</code>
 from installing straight from HTTP. Or you may want to script the 
automated download of a file, such as a log file, every night.<a id="IDX-CHP-12-1488" class="indexterm"></a></p><p>The <code class="literal">wget</code> command can download files from web servers (HTTP and HTTPS) and FTP servers (<code class="literal">pkg_add -r wget</code>). With a server that doesn't require authentication, a <code class="literal">wget</code> command can be as simple as the <code class="literal">wget</code> command and the location of the download file:</p><pre class="programlisting">$ <strong class="userinput"><code>wget http://upload.wikimedia.Org/wikipedia/coinmons/2/2c/Chokladbollaropg</code></strong></pre><p>If, for example, an <span class="strong"><strong>FTP server requires a login and password</strong></span>, you can enter that information on the <code class="literal">wget</code> command line in the following forms:<a id="IDX-CHP-12-1489" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>wget ftp://user:password@ftp.example.com/path/to/file</code></strong>
$ <strong class="userinput"><code>wget --user=user --password=password ftp://ftp.example.com/path/to/file</code></strong></pre><p>For example:</p><pre class="programlisting">$ <strong class="userinput"><code>wget ftp://chris:mykuulpwd@ftp.linuxtoys.net/home/chris/image.jpg</code></strong>
$ <strong class="userinput"><code>wget --user=chris --password=mykuulpwd \</code></strong>
        <strong class="userinput"><code>ftp://ftp.linuxtoys.net/home/chris/image.jpg</code></strong></pre><p>You can <span class="strong"><strong>use wget to download a single web page</strong></span> as follows:<a id="IDX-CHP-12-1490" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>wget http://www.google.com</code></strong>      <em class="replaceable"><code>Download only the web page</code></em></pre><p>If you open the resulting <code class="literal">index.html</code>,
 you'll have all sorts of broken links. To download all the images and 
other elements required to render the page properly, use the <code class="literal">-p</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -p http://www.google.com</code></strong>      <em class="replaceable"><code>Download web page and other elements</code></em></pre><p>When you open the resulting <code class="literal">index.html</code>
 in your browser, chances are you will still have all the broken links 
even though all the images were downloaded. That's because the links 
need to be translated to point to your local files. So instead, do this:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -pk http://www.google.com</code></strong>      <em class="replaceable"><code>Download pages and use local file names</code></em></pre><p>And if you'd like <code class="literal">wget</code> to keep the original file and also do the translation, type this:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -pkK http://www.google.com</code></strong>    <em class="replaceable"><code>Rename to local names, keep original</code></em></pre><p>Sometimes an HTML file you download does not have a <code class="literal">.html</code> extension, but ends in <code class="literal">.asp</code> or <code class="literal">.cgi</code> instead. That may result in your browser not knowing how to open your local copy of the file. You can have <code class="literal">wget</code> append <code class="literal">.html</code> to those files using the <code class="literal">-E</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -E http://www.aspexamples.com</code></strong>     <em class="replaceable"><code>Append .html to downloaded files</code></em></pre><p>With the <code class="literal">wget</code> command, you can <span class="strong"><strong>recursively mirror an entire web site</strong></span>. While copying files and directories for the entire depth of the server's file structure, the <code class="literal">-m</code>
 option adds timestamping and keeps FTP directory listings. (Use this 
with caution, because it can take a lot of time and space):<a id="IDX-CHP-12-1491" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>wget -m http://www.linuxtoys.net</code></strong></pre><p>Using some of the options just described, the following command line results in the most <span class="strong"><strong>usable local copy of a web site</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>wget -mEkK http://www.linuxtoys.net</code></strong></pre><p>If you have ever had a large file download (such as a CD or DVD image file) disconnect before it completed, you may find the <code class="literal">-c</code> option to <code class="literal">wget</code> to be a lifesaver. Using <code class="literal">-c, wget</code> resumes where it left off, <span class="strong"><strong>continuing an interrupted file download</strong></span>. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>wget http://example.com/DVD.iso</code></strong>     <em class="replaceable"><code>Begin downloading large file</code></em>
  ...
95%[==========  ] 685,251,583 55K/s   <em class="replaceable"><code>Download killed before completion</code></em>
$ <strong class="userinput"><code>wget -c http://example.com/DVD.iso</code></strong>  <em class="replaceable"><code>Resume download where stopped</code></em>
  ...
HTTP request sent, awaiting response... 206 Partial Content
Length: 699,389,952 (667), 691,513 (66M) remaining [text/plain]</pre><p>Because of the continue feature (<code class="literal">-c</code>), <code class="literal">wget</code>
 can be particularly useful for those with slow Internet connections who
 need to download large files. If you have ever had a several hour 
download get killed just before it finished, you'll know what we mean. 
(Note that if you don't use <code class="literal">-c</code> when you mean to resume a file download, the file will be saved to a different file: the original name with a <code class="literal">.1</code> appended to it.)</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="transferring_files_with_curl"></a>Transferring Files with cURL</h2></div></div></div><p>The client for URLs application (<code class="literal">curl</code> command) provides similar features to <code class="literal">wget</code> for transferring files using web and FTP protocols. However, the <code class="literal">curl</code>
 command can also transfer files using other popular protocols, 
including SSH protocols (SCP and SFTP), LDAP, DICT, Telnet, and File.<a id="IDX-CHP-12-1492" class="indexterm"></a><a id="IDX-CHP-12-1493" class="indexterm"></a><a id="IDX-CHP-12-1494" class="indexterm"></a><a id="IDX-CHP-12-1495" class="indexterm"></a><a id="IDX-CHP-12-1496" class="indexterm"></a><a id="IDX-CHP-12-1497" class="indexterm"></a><a id="IDX-CHP-12-1498" class="indexterm"></a><a id="IDX-CHP-12-1499" class="indexterm"></a><a id="IDX-CHP-12-1500" class="indexterm"></a><a id="IDX-CHP-12-1501" class="indexterm"></a><a id="IDX-CHP-12-1502" class="indexterm"></a></p><p>Instead of supporting large, recursive downloads (as <code class="literal">wget</code> does), <code class="literal">curl</code> is designed for <span class="emphasis"><em>single-shot file transfers</em></span>. It does, however, support more protocols (as noted) and some neat advanced features. Here are a few interesting examples of <span class="strong"><strong>file transfers with curl</strong></span> for downloading a three-disc set of ISO images for FreeBSD:<a id="IDX-CHP-12-1503" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>curl -O \</code></strong>
<strong class="userinput"><code>ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-i386/6.3/6.3-RELEASE-i386-disc[1-3].iso</code></strong>
$ <strong class="userinput"><code>curl -OO \</code></strong>
<strong class="userinput"><code>ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-i386/6.3/6.3-RELEASE-i386-disc{1,2,3}.iso</code></strong></pre><p>The commands just shown illustrate how to use square brackets to indicate a range [<code class="literal">1–3</code>] and curly brackets for a list {<code class="literal">1,2,3</code>} of characters or numbers to match files.</p><p>The following set of <code class="literal">curl</code> commands illustrates how to download, upload, and delete files from password-protected servers.</p><pre class="programlisting">$ <strong class="userinput"><code>curl -O ftp://chris:MyPasswd@ftp.example.com/home/chris/fileA</code></strong> \
    <strong class="userinput"><code>-Q '-DELE fileA'</code></strong>
$ <strong class="userinput"><code>curl -T install.log ftp://chris:MyPasswd@ftp.example.com/tmp/</code></strong> \
    <strong class="userinput"><code>-Q "-RNFR install.log" -Q "-RNTO Xinstall.log</code></strong>
$ <strong class="userinput"><code>curl ftp://ftp.freebsd.org/pub/FreeBSD/doc/en/books/</code></strong>     <em class="replaceable"><code>List books contents</code></em></pre><p>The first command line adds a user name and password (<code class="literal">chris:MyPasswd</code>), downloads a file (<code class="literal">fileA</code>) from the server, and then deletes the file on the server once the download is done (<code class="literal">-Q '-DELE fileA'</code>). The next example uploads (<code class="literal">-T</code>) the file <code class="literal">install.log</code> to an FTP server. Then it renames the remote file to <code class="literal">Xinstall.log</code>. The last example tells <code class="literal">curl</code> to list the contents of the <code class="literal">/pub/FreeBSD/doc/en/books/</code> directory at <code class="systemitem">ftp.freebsd.org</code>.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="transferring_files_with_ftp_commands"></a>Transferring Files with FTP Commands</h2></div></div></div><p>Most BSD systems come with the standard FTP client (<code class="literal">ftp</code>
 command), that works the same way it does on most UNIX and Windows 
systems. We recommend you use the full-featured user-friendly <code class="literal">lftp</code> instead (as root, type <code class="literal">pkg_add -r lftp</code>).<a id="IDX-CHP-12-1504" class="indexterm"></a><a id="IDX-CHP-12-1505" class="indexterm"></a><a id="IDX-CHP-12-1506" class="indexterm"></a><a id="IDX-CHP-12-1507" class="indexterm"></a><a id="IDX-CHP-12-1508" class="indexterm"></a><a id="IDX-CHP-12-1509" class="indexterm"></a><a id="IDX-CHP-12-1510" class="indexterm"></a><a id="IDX-CHP-12-1511" class="indexterm"></a><a id="IDX-CHP-12-1512" class="indexterm"></a><a id="IDX-CHP-12-1513" class="indexterm"></a><a id="IDX-CHP-12-1514" class="indexterm"></a></p><p>With these FTP clients, you open a session to the FTP server (as opposed to just grabbing a file, as you do with <code class="literal">wget</code> and <code class="literal">curl</code>).
 Then you navigate the server much as you would a local file system, 
getting and putting documents across the network connection. Here are 
examples of how to <span class="strong"><strong>connect to an FTP server with lftp</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>lftp ftp.freebsd.org</code></strong>                  <em class="replaceable"><code>Anonymous connection</code></em>
lftp ftp.freebsd.org:~&gt;
$ <strong class="userinput"><code>lftp francois@example.com</code></strong>             <em class="replaceable"><code>Authenticated connection</code></em>
lftp example.com:~&gt;
$ <strong class="userinput"><code>lftp -u francois example.com</code></strong>          <em class="replaceable"><code>Authenticated connection</code></em>
Password: <strong class="userinput"><code>******</code></strong>
lftp example.com:~&gt;
$ <strong class="userinput"><code>lftp -u francois,Mypwd example.com</code></strong>    <em class="replaceable"><code>Authentication with password</code></em>
lftp example.com:~&gt;</pre><pre class="programlisting">$ <strong class="userinput"><code>lftp</code></strong>                                  <em class="replaceable"><code>Start lftp with no connection</code></em>
lftp :-&gt; <strong class="userinput"><code>open ftp.freebsd.org</code></strong>        <em class="replaceable"><code>Start connection in lftp session</code></em>
lftp ftp.freebsd.org:~&gt;</pre><div class="warning" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Warning</h3><p><span class="emphasis"><em>The
 fourth example should be avoided in real life. Passwords that are 
entered in a command line end up stored in clear text in your</em></span> <code class="literal">~/.bash_history</code>, <span class="emphasis"><em>if you use the</em></span> <code class="literal">bash</code> <span class="emphasis"><em>shell. They may also be visible to other users in the output of</em></span> <code class="literal">ps auwx</code>.</p></div><p>When
 a connection is established to an FTP server, you can use a set of 
commands during the FTP session. FTP commands are similar to shell 
commands. Just as in a <code class="literal">bash</code> shell, you can press Tab to autocomplete file names. In a session, <code class="literal">lftp</code> also supports sending multiple jobs to the background (Ctrl+Z) and returning them to foreground (<code class="literal">wait</code> or <code class="literal">fg</code>).
 These are useful if you want to continue traversing the FTP site while 
files are downloading or uploading. Background jobs run in parallel. 
Type <code class="literal">jobs</code> to see a list of running background jobs. Type <code class="literal">help</code> to see a list of <code class="literal">lftp</code> commands.</p><p>The following sample <code class="literal">lftp</code> session illustrates <span class="strong"><strong>useful commands when downloading</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>lftp ftp.freebsd.org</code></strong>
lftp ftp.freebsd.org:~&gt; <strong class="userinput"><code>pwd</code></strong>                               <em class="replaceable"><code>Check current directory</code></em>
ftp://ftp.freebsd.org
lftp ftp.freebsd.org:~&gt; <strong class="userinput"><code>ls</code></strong>                                <em class="replaceable"><code>List current directory</code></em>
drwxr-xr-x   3 ftpuser  ftpuser     512 Jun  5  2007 pub
drwxr-xr-x   3 ftpuser  ftpuser     512 Jun  5  2007 sup
lftp ftp.freebsd.org:~&gt; <strong class="userinput"><code>cd /pub/FreeBSD/doc/en/books/faq</code></strong>  <em class="replaceable"><code>Change directory</code></em>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>get book.pdf.bz2</code></strong>                <em class="replaceable"><code>Download a file</code></em>
book.pdf.bz2 at 776398 (1%) 467.2K/S eta:26m {Receiving data]
lftp ftp.freebsd.org:...&gt; &lt;<strong class="userinput"><code>Ctrl+z&gt;</code></strong>               <em class="replaceable"><code>Send download to background</code></em>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>cd /pub/FreeBSD/doc/en/articles/explaining-bsd</code></strong>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>mget *</code></strong>                 <em class="replaceable"><code>Get all from explaining-bsd</code></em>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>!ls</code></strong>                            <em class="replaceable"><code>Run local ls</code></em>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>bookmark add article</code></strong>           <em class="replaceable"><code>Bookmark location</code></em>
lftp ftp.freebsd.org:...&gt; <strong class="userinput"><code>quit</code></strong>                           <em class="replaceable"><code>Close lftp</code></em></pre><p>This session logs in as the anonymous user at <code class="systemitem">ftp.freebsd.org</code>. After changing to the directory containing the document I was looking for, I downloaded it using the <code class="literal">get</code> command. By typing Ctrl+Z, the download could continue while I did other activities. Next, the <code class="literal">mget</code> command (which allows wildcards such as <code class="literal">*</code>) downloaded all files from the <code class="literal">explaining-bsd</code> directory.</p><p>Any command preceded by an exclamation mark (such as <code class="literal">!ls</code>) is executed by the local shell. The <code class="literal">bookmark</code> command saves the current location (in this case, the directory <code class="literal">/pub/FreeBSD/doc/en/articles/explaining-bsd</code> on the <code class="systemitem">freebsd.org</code> FTP site) under the name <code class="literal">article</code>, so next time I can run <code class="literal">lftp article</code> to return to the same location. The <code class="literal">quit</code> command ends the session.</p><p>Here are some <span class="strong"><strong>useful commands during an authenticated lftp upload session</strong></span>. This assumes you have the necessary file permissions on the server:<a id="IDX-CHP-12-1515" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>lftp chris@example.com</code></strong>
Password: <strong class="userinput"><code>*******</code></strong>
lftp example.com:~&gt; <strong class="userinput"><code>led /home/chris/songs</code></strong>   <em class="replaceable"><code>Change to a local directory</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>cd pub/uploads</code></strong>          <em class="replaceable"><code>Change to server directory</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>mkdir songs</code></strong>             <em class="replaceable"><code>Create directory on server</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>chmod 700 songs</code></strong>         <em class="replaceable"><code>Change remote directory perms</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>cd songs</code></strong>                <em class="replaceable"><code>Change to the new directory</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>put song.ogg tune.ogg</code></strong>   <em class="replaceable"><code>Upload files to server</code></em>
3039267 bytes transferred
lftp example.com:~&gt; <strong class="userinput"><code>mput /var/songs/*</code></strong>       <em class="replaceable"><code>Upload matched files</code></em>
lftp example.com:~&gt; <strong class="userinput"><code>quit</code></strong>                    <em class="replaceable"><code>Close lftp</code></em></pre><p>The <code class="literal">lftp</code> session illustrates how you can use shell command names to operate on remote directories (provided you have permission). The <code class="literal">mkdir</code> and <code class="literal">chmod</code> commands create a directory and leave permissions open only to your user account. The <code class="literal">put</code> command uploads one or more files to the remote server. The <code class="literal">mput</code> command can use wildcards to match multiple files for download. Other commands include <code class="literal">mirror</code> (to download a directory tree) and <code class="literal">mirror -R</code> (to upload a directory tree).</p><p><code class="literal">lftp</code> also provides a shell script for <span class="strong"><strong>non-interactive download sessions</strong></span>: <code class="literal">lftpget</code>. The syntax of <code class="literal">lftpget</code> is similar to that of the <code class="literal">wget</code> command:</p><pre class="programlisting">$ <strong class="userinput"><code>lftpget ftp://ftp.freebsd.org:/pub/FreeBSD/doc/en/books/handbook/book.pdf.bz2</code></strong></pre><p>Keep
 in mind that standard FTP clients are insecure because they do all 
their work in clear text. So your alternative, especially when security 
is a major issue, is to use SSH tools to transfer files.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_ssh_tools_to_transfer_files"></a>Using SSH Tools to Transfer Files</h2></div></div></div><p>Because
 SSH utilities are among the most important tools in a system 
administrator's arsenal of communications commands, some of the more 
complex uses of configuring and using SSH utilities are covered in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html" title="Chapter 13. Doing Remote System Administration">Chapter 13</a>. However, in their most basic form, SSH utilities are the tools you should use most often for basic file transfer.<a id="IDX-CHP-12-1516" class="indexterm"></a><a id="IDX-CHP-12-1517" class="indexterm"></a><a id="IDX-CHP-12-1518" class="indexterm"></a><a id="IDX-CHP-12-1519" class="indexterm"></a><a id="IDX-CHP-12-1520" class="indexterm"></a><a id="IDX-CHP-12-1521" class="indexterm"></a><a id="IDX-CHP-12-1522" class="indexterm"></a><a id="IDX-CHP-12-1523" class="indexterm"></a><a id="IDX-CHP-12-1524" class="indexterm"></a><a id="IDX-CHP-12-1525" class="indexterm"></a><a id="IDX-CHP-12-1526" class="indexterm"></a><a id="IDX-CHP-12-1527" class="indexterm"></a><a id="IDX-CHP-12-1528" class="indexterm"></a><a id="IDX-CHP-12-1529" class="indexterm"></a><a id="IDX-CHP-12-1530" class="indexterm"></a><a id="IDX-CHP-12-1531" class="indexterm"></a><a id="IDX-CHP-12-1532" class="indexterm"></a><a id="IDX-CHP-12-1533" class="indexterm"></a><a id="IDX-CHP-12-1534" class="indexterm"></a></p><p>In particular, the <code class="literal">scp</code>
 command will do most of what you need to get a file from one computer 
to another, while making that communication safe by encrypting both the 
password stage and data transfer stage of the process. The <code class="literal">scp</code> command replaces the <code class="literal">rcp</code> command as the most popular tool for host-to-host file copies.</p><div class="warning" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Warning</h3><p><span class="emphasis"><em>You do not get a warning before overwriting existing files with</em></span> <code class="literal">scp</code>, <span class="emphasis"><em>so be sure that the target host doesn't contain any files or directories you want that are in the path of your</em></span> <code class="literal">scp</code> <span class="emphasis"><em>file copies</em></span>.<a id="IDX-CHP-12-1535" class="indexterm"></a></p></div><p><span class="strong"><strong>Copying Remote Files with scp</strong></span></p><p>To use <code class="literal">scp</code>
 to transfer files, the SSH service (usually the sshd server daemon) 
must be running on the remote system. Here are some examples of <span class="strong"><strong>useful scp commands</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>scp myfile francois@server1:/tmp/</code></strong>       <em class="replaceable"><code>Copy myfile to server1</code></em>
Password: <strong class="userinput"><code>******</code></strong>
$ <strong class="userinput"><code>scp server1:/tmp/myfile .</code></strong>               <em class="replaceable"><code>Copy remote myfile to local working dir</code></em>
Password: <strong class="userinput"><code>******</code></strong></pre><p>Use the <code class="literal">-p</code> option to <span class="strong"><strong>preserve permissions and timestamps</strong></span> on the copied files:</p><pre class="programlisting">$ <strong class="userinput"><code>scp -p myfile server1:/tmp/</code></strong></pre><p>If the SSH service is configured to listen on a port other than the default port 22, use <code class="literal">-P</code> to <span class="strong"><strong>indicate that port</strong></span> on the <code class="literal">scp</code> command line:</p><pre class="programlisting">$ <strong class="userinput"><code>scp -P 12345 myfile server1:/tmp/</code></strong>        <em class="replaceable"><code>Connect to a particular port</code></em></pre><p>To do <span class="strong"><strong>recursive copies</strong></span>, from a particular point in the remote file system, use the <code class="literal">-r</code> option:<a id="IDX-CHP-12-1536" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>scp -r mydir francois@server1:/tmp/</code></strong>        <em class="replaceable"><code>Copies all mydir to remote /tmp</code></em></pre><p>Although <code class="literal">scp</code>
 is most useful when you know the exact locations of the file(s) you 
need to copy, sometimes it's more helpful to browse and transfer files 
interactively.</p><p><span class="strong"><strong>Copying Remote Files in sftp and lftp Sessions</strong></span></p><p>The <code class="literal">sftp</code> command lets you use an ftp-like interface to <span class="strong"><strong>find and copy files over SSH protocols</strong></span>. Here's an example of how to start an <code class="literal">sftp</code> session:</p><pre class="programlisting">$ <strong class="userinput"><code>sftp chris@server1</code></strong>
chrisSserver1's password: <strong class="userinput"><code>*****</code></strong>
sftp&gt;</pre><p>Use <code class="literal">sftp</code> in the same manner as you use regular ftp clients. Type <span class="strong"><strong>?</strong></span> for a list of commands. You can change remote directories (<code class="literal">cd</code>), change local directories (<code class="literal">lcd</code>), check current remote and local directories (<code class="literal">pwd</code> and <code class="literal">lpwd</code>), and list remote and local contents (<code class="literal">ls</code> and <code class="literal">lls</code>). Depending on the permission of the user you logged in as, you may be able to create and remove directories (<code class="literal">mkdir</code> and <code class="literal">rmdir</code>), and change permissions (<code class="literal">chmod</code>) and ownership/group (<code class="literal">chown</code> and <code class="literal">chgrp</code>) of files and directories.</p><p>You can also use <code class="literal">lftp</code> (discussed earlier in this chapter) as an <code class="literal">sftp</code> client. Using <code class="literal">lftp</code> adds some user-friendly features such as <span class="strong"><strong>path completion</strong></span> using the Tab key:<a id="IDX-CHP-12-1537" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>lftp sftp://chris@server1</code></strong>
Password: <strong class="userinput"><code>********</code></strong>
lftp chris@server1:~&gt;</pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_windows_file_transfer_tools"></a>Using Windows File Transfer Tools</h2></div></div></div><p>In
 many cases, people need to get files from BSD servers using Windows 
clients. If your client operating system is Windows, you can use one of 
the following open source tools to get files from BSD servers:<a id="IDX-CHP-12-1538" class="indexterm"></a><a id="IDX-CHP-12-1539" class="indexterm"></a><a id="IDX-CHP-12-1540" class="indexterm"></a><a id="IDX-CHP-12-1541" class="indexterm"></a><a id="IDX-CHP-12-1542" class="indexterm"></a><a id="IDX-CHP-12-1543" class="indexterm"></a><a id="IDX-CHP-12-1544" class="indexterm"></a><a id="IDX-CHP-12-1545" class="indexterm"></a></p><div class="itemizedlist"><ul class="itemizedlist"><li class="listitem"><p><span class="strong"><strong>WinSCP</strong></span>(<code class="systemitem">http://winscp.net</code>): Graphical <code class="literal">scp, sftp</code>, and FTP client for Windows over SSH1 and SSH2 protocols.<a id="IDX-CHP-12-1546" class="indexterm"></a></p></li><li class="listitem"><p><span class="strong"><strong>FileZilla</strong></span>(<code class="systemitem">http://filezilla.sourceforge.net</code>): Provides graphical client FTP and SFTP services in Windows, as well as offering FTP server features.<a id="IDX-CHP-12-1547" class="indexterm"></a></p></li><li class="listitem"><p><span class="strong"><strong>PSCP</strong></span>(<code class="systemitem">www.chiark.greenend.org.uk/~sgtatham/putty/</code>): Command line <code class="literal">scp</code> client that is part of the PuTTY suite.</p></li><li class="listitem"><p><span class="strong"><strong>PSFTP</strong></span>(<code class="systemitem">www.chiark.greenend.org.uk/~sgtatham/putty/</code>): Command line <code class="literal">sftp</code> client that is part of the PuTTY suite.</p></li></ul></div></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="sharing_remote_directories"></a>Sharing Remote Directories</h1></div></div></div><p>Tools
 described to this point in the chapter provide atomic file access, 
where a connection is set up and files are transferred in one shot. In 
times where more persistent, on-going access to a remote directory of 
files is needed, services for sharing and mounting remote file systems 
can be most useful. Such services include Network File System (NFS), 
Samba, and SSHFS.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="sharing_remote_directories_with_nfs"></a>Sharing Remote Directories with NFS</h2></div></div></div><p>Before
 sharing directories from your BSD system with NFS, you must start the 
NFS service. To do this in FreeBSD, copy NFS lines from the <code class="literal">/etc/defaults/rc.conf</code> file to the <code class="literal">/etc/rc.conf</code> file and enable them. Here is what we added to the file <code class="literal">/etc/rc.conf</code>:<a id="IDX-CHP-12-1548" class="indexterm"></a><a id="IDX-CHP-12-1549" class="indexterm"></a><a id="IDX-CHP-12-1550" class="indexterm"></a><a id="IDX-CHP-12-1551" class="indexterm"></a><a id="IDX-CHP-12-1552" class="indexterm"></a></p><pre class="programlisting">nfs_server_enable=<strong class="userinput"><code>"YES"</code></strong>       <em class="replaceable"><code># This host is an NFS server (or NO).</code></em>
rpc_lockd_enable=<strong class="userinput"><code>"YES"</code></strong>        <em class="replaceable"><code># Run NFS rpc.lockd needed for client/server.</code></em>
rpc_statd_enable=<strong class="userinput"><code>"YES"</code></strong>        <em class="replaceable"><code># Run NFS rpc.statd needed for client/server.</code></em>
nfs_server_flags="-u -t -n 4" <em class="replaceable"><code># Flags to nfsd (if enabled)</code></em></pre><p>The NFS service will start the next time you reboot BSD. Or you can start it immediately by typing this as root user:</p><pre class="programlisting"># <strong class="userinput"><code>nfsd -u -t -n 4</code></strong>                Start the NFS service manually</pre><p>When your BSD system is running the NFS service, you can add entries to the <code class="literal">/etc/exports</code> file on the server to share directories with remote clients and <code class="literal">showmount</code>
 commands to see available and mounted shared directories. Mounting a 
shared directory is done with special options to the standard <code class="literal">mount</code> command.</p><p><span class="strong"><strong>Sharing Directories from an NFS Server</strong></span></p><p>With the NFS server running as just described, directories can be shared from that server by adding entries to the <code class="literal">/etc/exports</code> file. Here are examples of entries to that file:</p><pre class="programlisting"><strong class="userinput"><code>/usr/ports /usr/ports/Tools dt001</code></strong>    <em class="replaceable"><code>Let dt01 mount /usr/ports, /usr/ports/Tools</code></em>
<strong class="userinput"><code>/usr/ports -rw mapall=jake</code></strong>           <em class="replaceable"><code>Share read/write, all users map to jake</code></em>
<strong class="userinput"><code>/usr/ports -alldirs -network 10.0.0</code></strong>  <em class="replaceable"><code>All on 10.0.0 can mount all /usr/ports dirs</code></em></pre><p>The examples just shown illustrate how an NFS server can share a specific directory (<code class="literal">/usr/ports</code>), several specific directories (<code class="literal">/usr/ports/Tools</code>), or any directory beneath the named directory (<code class="literal">-alldirs</code>). Client permission can be mapped into specific users on the server (<code class="literal">mapall=</code>) and host access can be granted to machines on select subnets (<code class="literal">-network</code>).</p><p><span class="strong"><strong>Viewing and Exporting NFS Shares</strong></span></p><p>From the BSD server system, you can use the <code class="literal">showmount</code> command to <span class="strong"><strong>see what shared directories are available from the local system</strong></span>. For example:</p><pre class="programlisting"># <strong class="userinput"><code>/usr/sbin/showmount -e</code></strong>
Export list for server.example.com
/export/myshare  client.example.com
/mnt/public      *</pre><p>From a client BSD system, you can use the <code class="literal">showmount</code> command to <span class="strong"><strong>see what shared directories are available from a selected computer</strong></span>. For example:</p><pre class="programlisting"># <strong class="userinput"><code>/usr/sbin/showmount -e server2.example.com</code></strong>
<strong class="userinput"><code>Exports list on server2.example.com</code></strong>
/export/myshare client.example.com
/mnt/public     *</pre><p><span class="strong"><strong>Mounting NFS Shares</strong></span></p><p>Use the <code class="literal">mount</code> command to mount a remote NFS share on the local computer. Here is an example:</p><pre class="programlisting"># <strong class="userinput"><code>mkdlr /mnt/server-share</code></strong>
# <strong class="userinput"><code>mount server.example.com:/export/myshare /mnt/server-share</code></strong></pre><p>This example notes the NFS server (<code class="systemitem">server.example.com</code>) and the shared directory from that server (<code class="literal">/export/myshare</code>). The local mount point, which must exist before mounting the share, appears at the end of the command (<code class="literal">/mnt/server-share</code>).</p><p><span class="strong"><strong>Pass NFS-specific options</strong></span> to the <code class="literal">mount</code> command by adding them after the <code class="literal">-o</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>mount -o rw,hard,intr server.example.com:/export/myshare /mnt/server-share</code></strong></pre><p>The <code class="literal">rw</code> option mounts the remote directory with read-write permissions, assuming that permission is available. With <code class="literal">hard</code> set, someone using the share will see a <code class="literal">server not responding</code> message when a read or write operation times out. If that happens, having set the <code class="literal">intr</code> option lets you <span class="strong"><strong>interrupt a hung request to a remote server</strong></span> (type Ctrl+C).</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="sharing_remote_directories_with_samba"></a>Sharing Remote Directories with Samba</h2></div></div></div><p>Samba
 is the open source implementation of the Windows file and print sharing
 protocol originally known as Server Message Block (SMB) and now called 
Common Internet File System (CIFS). There is an implementation of Samba 
in BSD, as well as in many other operating systems. You can install the 
basic Samba package by typing this as root user:<a id="IDX-CHP-12-1553" class="indexterm"></a><a id="IDX-CHP-12-1554" class="indexterm"></a><a id="IDX-CHP-12-1555" class="indexterm"></a><a id="IDX-CHP-12-1556" class="indexterm"></a><a id="IDX-CHP-12-1557" class="indexterm"></a><a id="IDX-CHP-12-1558" class="indexterm"></a><a id="IDX-CHP-12-1559" class="indexterm"></a><a id="IDX-CHP-12-1560" class="indexterm"></a><a id="IDX-CHP-12-1561" class="indexterm"></a><a id="IDX-CHP-12-1562" class="indexterm"></a><a id="IDX-CHP-12-1563" class="indexterm"></a><a id="IDX-CHP-12-1564" class="indexterm"></a><a id="IDX-CHP-12-1565" class="indexterm"></a><a id="IDX-CHP-12-1566" class="indexterm"></a><a id="IDX-CHP-12-1567" class="indexterm"></a><a id="IDX-CHP-12-1568" class="indexterm"></a><a id="IDX-CHP-12-1569" class="indexterm"></a><a id="IDX-CHP-12-1570" class="indexterm"></a><a id="IDX-CHP-12-1571" class="indexterm"></a><a id="IDX-CHP-12-1572" class="indexterm"></a><a id="IDX-CHP-12-1573" class="indexterm"></a><a id="IDX-CHP-12-1574" class="indexterm"></a><a id="IDX-CHP-12-1575" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>pkg_add -r samba3</code></strong></pre><p>Graphical
 tools for sharing, querying, and mounting shared SMB directories from 
Windows include the Samba SWAT web-based administration tool. To <span class="strong"><strong>use the SWAT tool</strong></span> in FreeBSD, enable the inetd service (<code class="literal">add inetd_enable="YES"</code> to <code class="literal">/etc/rc.conf</code>) and turn on SWAT (remove the comment character from the swat line in <code class="literal">/etc/inetd.conf</code>). Reboot (or run <code class="literal">/usr/sbin/inetd -wW -C 60</code>) and open SWAT by pointing your browser at the SWAT service (<code class="systemitem">http://localhost:901</code>) and typing the root user name and password.<a id="IDX-CHP-12-1576" class="indexterm"></a></p><p>You can create an initial <code class="literal">/usr/local/etc/smb.conf</code>
 file from the Samba SWAT screen or create it directly using any text 
editor. Commands for working with Samba shares can be used to query SMB 
servers, mount directories, and share directories.</p><p>To start a 
Samba server, you can run the smbd and nmbd servers manually. However, 
if you have SWAT running as described above, you can start the entire 
service (with the proper options), add shares, and view your 
configuration from the SWAT screen. From the Samba SWAT screen, select 
STATUS, then choose Start All to start the service.</p><p><span class="strong"><strong>Viewing and Accessing Samba Shares</strong></span></p><p>To <span class="strong"><strong>scan your network for SMB hosts</strong></span>, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>findsmb</code></strong>
                             *=DMB
                             +=LMB
IP ADDR         NETBIOS NAME  WORKGROUP/OS/VERSION
------------------------------------------------------------------------
192.168.1.1     SERVER1      +[MYWORKGROUP] [Unix] [Samba 3.0.25a-3.fc7]</pre><p>To <span class="strong"><strong>view a text representation of your network neighborhood</strong></span> (shared directories and printers), use <code class="literal">smbtree</code>:</p><pre class="programlisting"># <strong class="userinput"><code>smbtree</code></strong>
Password: <strong class="userinput"><code>******</code></strong>
MYGROUP
  \\THOMPSON              Samba Server Version 3.0.25a-3.fc7</pre><pre class="programlisting">\\THOMPSON\hp2100  HP LaserJet 2100M Printer
   \\THOMPSON\IPC$    IPC Service (Samba Server Version 3.0.25a-3.fc7)
\\EINSTEIN            Samba Server
   \\EINSTEIN\hp5550  HP DeskJet 5550 Printer
   \\EINSTEIN\IPC$    IPC Service (Samba Server)</pre><p>To <span class="strong"><strong>add an existing BSD user as a Samba user</strong></span>, use the <code class="literal">smbpasswd</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>smbpasswd -a francois</code></strong>
New SMB password: <strong class="userinput"><code>******</code></strong>
Retype new SMB password: <strong class="userinput"><code>******</code></strong>
Added user francois</pre><p>To <span class="strong"><strong>list services offered by a server to an anonymous user</strong></span>, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>smbclient -L server</code></strong>
Password: <strong class="userinput"><code>******</code></strong>
Anynymous login successful
Domain=[MYGROUP] OS=[Unix] Server=Samba 3.0.23c
tree connect failed: NT_STSTUS_LOGON_FAILURE</pre><p>Here's the output from <code class="literal">smbclient</code> for a specific user named francois:</p><pre class="programlisting">$ <strong class="userinput"><code>smbclient -L server -U francois</code></strong>
Password: <strong class="userinput"><code>******</code></strong>
Domain=[MYGROUP] OS=[Unix] Server=[Samba 3.0.23c]

    Sharename   Type    Comment
    ---------   ----    -------
    IPC$        IPC     IPC Service (Samba Server Version 3.0.23c)
    hp5550      Printer HP DeskJet 5550 Printer

        Server               Comment
        ---------            -------
        THOMPSON             Samba Server Version 3.0.23c

        Workgroup            Master
        ---------            -------
        MYGROUP              THOMPSON</pre><p>To <span class="strong"><strong>connect to a Samba share ftp-style</strong></span>, type the following:</p><pre class="programlisting">$ <strong class="userinput"><code>smbclient //192.168.1.1/myshare -U francois</code></strong>
Password:
Domain=[MYWORKGROUP] OS=[Unix] Server=[Samba 3.0.23c]
smb: \&gt;</pre><p>As with most FTP clients, type <span class="strong"><strong>help</strong></span> or <span class="strong"><strong>?</strong></span> to see a list of available commands. Likewise, you can use common shell-type commands, such as <code class="literal">cd, ls, get, put</code>, and <code class="literal">quit</code>, to <span class="strong"><strong>get around on the SMB host</strong></span>.</p><p><span class="strong"><strong>Mounting Samba Shares</strong></span></p><p>You can <span class="strong"><strong>mount remote Samba shares on your local file system</strong></span> much as you would a local file system or remote NFS file system. To mount the share:</p><pre class="programlisting"># <strong class="userinput"><code>mount -t smbfs //francois@192.168.1.1/myshare /mnt/mymount/</code></strong></pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>The Samba file system (</em></span><code class="literal">smbfs</code><span class="emphasis"><em>),
 while still available on FreeBSD, is deprecated on some Linux systems. 
If you are mounting a Samba share from a BSD system to a Linux system, 
indicate CIFS (</em></span><code class="literal">-t cifs</code><span class="emphasis"><em>) as the file system type when you mount that remote Samba share</em></span>.</p></div><p>You can <span class="strong"><strong>see the current connections and file locks</strong></span> on a server using the <code class="literal">smbstatus</code> command. This will tell you if someone has mounted your shared directories or is currently using an <code class="literal">smbclient</code> connection to your server:</p><pre class="programlisting"># smbstatus
Samba version 3.0.23c
PID    Username     Group     Machine
------------------------------------------
 5466  francois     francois 10.0.0.55   (10.0.0.55)

Service    pid   machine    Connected at
-------------------------------------------
myshare    5644  10.0.0.55  Tue Jun  3 15:08:29 2008

No locked files</pre><p>To see a more <span class="strong"><strong>brief output</strong></span>, use the <code class="literal">-b</code> option:<a id="IDX-CHP-12-1577" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>smbstatus -b</code></strong></pre><p><span class="strong"><strong>Looking Up Samba Hosts</strong></span></p><p>NetBIOS names are used to identify hosts in Samba. You can <span class="strong"><strong>determine the IP address of a computer</strong></span> using the <code class="literal">nmblookup</code> command to broadcast for a particular NetBIOS name on the local subnet as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>nmblookup thompson</code></strong>
querying thompson on 192.168.1.255
192.168.1.1 server1&lt;00&gt;</pre><p>To <span class="strong"><strong>find the IP address for a server on a specific subnet</strong></span>, use the <code class="literal">-U</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>nmblookup -U 192.168.1.0 server1</code></strong>
querying server1 on 192.168.1.255
192.168.1.1 server1&lt;00&gt;</pre><p><span class="strong"><strong>Checking Samba Configuration</strong></span></p><p>If
 you are unable to use a Samba share or if you have other problems 
communicating with your Samba server, you can test the Samba 
configuration on the server. The <code class="literal">testparm</code> command can be used to <span class="strong"><strong>check your main Samba configuration file</strong></span> (<code class="literal">smb.conf</code>):</p><pre class="programlisting">$ <strong class="userinput"><code>testparm</code></strong>
Load smb config files from /usr/local/etc/smb.conf
Processing section "[homes]"
Processing section "[printers]"
Processing section "[myshare]"
Loaded services file OK.
Server role: ROLE_STANDALONE
Press Enter to see a dump of your service definitions</pre><p>After pressing Enter as instructed, you can see the settings from your <code class="literal">smb.conf</code> file. Here's how an entry for the <code class="literal">myshare</code> shared directory used earlier in an example, might appear in the <code class="literal">smb.conf</code> file:</p><pre class="programlisting">[myshare]
          path = /home/francois
          username = francois
          valid users = francois
          hosts allow = einstein
          available = yes</pre><p>This entry allows the Samba user francois to access the <code class="literal">/home/francois</code> directory (represented by the <code class="literal">myshare</code> share name) from the host computer named einstein. The share is shown as being currently available.</p><p>The previous example of <code class="literal">testparm</code> showed the entries you set in the <code class="literal">smb.conf</code> file. However, it doesn't <span class="strong"><strong>show all the default entries you didn't set</strong></span>. You can view those using the <code class="literal">-v</code> option. Pipe it to the <code class="literal">less</code> command to page through the settings:</p><pre class="programlisting">$ <strong class="userinput"><code>testparm -v | less</code></strong></pre><p>If you want to <span class="strong"><strong>test a configuration file before it goes live</strong></span>, you can tell <code class="literal">testparm</code> to use a file other than <code class="literal">/etc/samba/smb.conf</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>testparm /etc/samba/test-smb.conf</code></strong></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="sharing_remote_directories_with_sshfs"></a>Sharing Remote Directories with SSHFS</h2></div></div></div><p>Another magical trick you can do over the SSH protocol is mount remote file systems. Using the SSH file system (<code class="literal">sshfs</code>), you can mount any directory from an SSH server that your user account can access from your local BSD system. <code class="literal">sshfs</code> provides encryption of the mount operation as well as of all the data being transferred. Another cool aspect of <code class="literal">sshfs</code> is that it requires no setup on the server side (other than having SSH service running).<a id="IDX-CHP-12-1578" class="indexterm"></a><a id="IDX-CHP-12-1579" class="indexterm"></a><a id="IDX-CHP-12-1580" class="indexterm"></a><a id="IDX-CHP-12-1581" class="indexterm"></a><a id="IDX-CHP-12-1582" class="indexterm"></a><a id="IDX-CHP-12-1583" class="indexterm"></a></p><p>Here is a quick procedure for <span class="strong"><strong>mounting a directory of documents from a remote server to a local directory</strong></span>.
 Doing this only requires that the remote server is running SSH, is 
accessible, and that the directory you want is accessible to your user 
account on the server. Here we are mounting a directory named <code class="literal">/var/docs</code> from the host at <code class="literal">10.0.0.50</code> to a mount point called <code class="literal">/mnt/docs</code> on the local system:</p><pre class="programlisting"># <strong class="userinput"><code>pkg_add -r fusefs-sshfs</code></strong>                   <em class="replaceable"><code>Install fuse-sshfs software</code></em>
# <strong class="userinput"><code>kldload /usr/local/modules/fuse.ko</code></strong>        <em class="replaceable"><code>Install fuse.ko module</code></em>
# <strong class="userinput"><code>sysctl vfs.usermount=1</code></strong>                     <em class="replaceable"><code>Allow regular users to mount</code></em>
# <strong class="userinput"><code>mkdir /mnt/docs</code></strong>                            <em class="replaceable"><code>Create mount point</code></em>
# <strong class="userinput"><code>sshfs chris@10.0.0.50:/var/docs /mnt/docs</code></strong>  <em class="replaceable"><code>Mount remote directory</code></em></pre><p>When you are done using the remote directory, you can <span class="strong"><strong>unmount</strong></span> it with the <code class="literal">umount</code> command:</p><pre class="programlisting"># <strong class="userinput"><code>umount /var/docs</code></strong>                      <em class="replaceable"><code>Unmount remote directory</code></em></pre></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="chatting_with_friends_in_irc"></a>Chatting with Friends in IRC</h1></div></div></div><p>Despite
 the emergence of instant messaging, Internet Relay Chat (IRC) is still 
used by a lot of people today. Freenode.net has tons of chat rooms 
dedicated to supporting major open source software projects. In fact, 
many people stay logged into them all day and just watch the discussions
 of their favorite BSD projects scroll by. This is known as <span class="emphasis"><em>lurking</em></span>.<a id="IDX-CHP-12-1584" class="indexterm"></a><a id="IDX-CHP-12-1585" class="indexterm"></a><a id="IDX-CHP-12-1586" class="indexterm"></a><a id="IDX-CHP-12-1587" class="indexterm"></a><a id="IDX-CHP-12-1588" class="indexterm"></a><a id="IDX-CHP-12-1589" class="indexterm"></a><a id="IDX-CHP-12-1590" class="indexterm"></a><a id="IDX-CHP-12-1591" class="indexterm"></a><a id="IDX-CHP-12-1592" class="indexterm"></a><a id="IDX-CHP-12-1593" class="indexterm"></a><a id="IDX-CHP-12-1594" class="indexterm"></a><a id="IDX-CHP-12-1595" class="indexterm"></a><a id="IDX-CHP-12-1596" class="indexterm"></a><a id="IDX-CHP-12-1597" class="indexterm"></a><a id="IDX-CHP-12-1598" class="indexterm"></a><a id="IDX-CHP-12-1599" class="indexterm"></a></p><p>The xchat utility is a good graphical, multi-operating system IRC client (to install, type <code class="literal">pkg_add -r xchat</code>). Once the xchat package is installed, from the GNOME desktop in FreeBSD you can select Applications </p><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/U001.png" alt="Chatting with Friends in IRC" width="14" height="12"></div><p>The original IRC client was <code class="literal">ircII</code>.
 It allowed the addition of scripts — in some ways similar to macros 
found in productivity suites — that automated some of the commands and 
increased usability. The most popular was PhoEniX by Vassago. Then came 
BitchX, which started as an ircII script and then became a full-blown 
client. Today, most people use <code class="literal">irssi</code>. To <span class="strong"><strong>install and launch irssi</strong></span> from FreeBSD, type:<a id="IDX-CHP-12-1602" class="indexterm"></a><a id="IDX-CHP-12-1603" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>pkg_add -r irssi</code></strong>
$ <strong class="userinput"><code>irssi -n JayJoe200x</code></strong></pre><p>In
 this example, the user name (nick) is set to JayJoe199x (you should 
choose your own). You should see a blue status bar at the bottom of the 
screen indicating that you are in Window 1, the status window. IRC 
commands are preceded with a / character. For example, to <span class="strong"><strong>connect to the freenode server</strong></span>, type:</p><pre class="programlisting"><strong class="userinput"><code>/connect chat.freenode.net</code></strong></pre><p>If you don't add your user name on the command line, you are connected to <code class="literal">chat.freenode.net</code> under the user name you are logged in under. On IRC, a chat room is called a <span class="emphasis"><em>channel</em></span> and has a pound sign (<code class="literal">#</code>) in front of the name. Next, try <span class="strong"><strong>joining the #freebsd IRC channel</strong></span>:</p><pre class="programlisting"><strong class="userinput"><code>/join #freebsd</code></strong></pre><p>Your screen should look similar to <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html#irssi_connected_to_number_symble_freebsd" title="Figure 12-1. irssi connected to #freebsd on Freenode">Figure 12-1</a>.</p><div class="figure"><a id="irssi_connected_to_number_symble_freebsd"></a><div class="figure-contents"><div><img src="https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780470376034/files/figs/1201.png" alt="irssi connected to #freebsd on Freenode" height="225"></div></div><p class="title"><strong>Figure 12-1. irssi connected to #freebsd on Freenode</strong></p></div><p>You are now in the channel in Window 2, as indicated in the status bar. Switch among the <code class="literal">irssi</code> windows by typing <code class="literal">Alt+1, Alt+2</code>, and so on (or Ctrl+N and Ctrl+P). To <span class="strong"><strong>get help</strong></span> at any time, type <code class="literal">/help</code>. To <span class="strong"><strong>get help for a command</strong></span>, type <code class="literal">/help</code> <span class="emphasis"><em>command</em></span>, where <span class="emphasis"><em>command</em></span>
 is the name of the command you want more information on. Help text will
 output in the status window, not necessarily the current window.<a id="IDX-CHP-12-1604" class="indexterm"></a></p><p>To add to the IRC chat, simply type a message and press Enter to <span class="strong"><strong>send the message</strong></span> to those in the channel. Type <code class="literal">/part</code> to leave a channel. Type <code class="literal">/quit</code> to <span class="strong"><strong>exit</strong></span> the program.</p><p>There is a lot more to <code class="literal">irssi</code>. You can customize it and improve your experience significantly. Refer to the <code class="literal">irssi</code> documentation (<code class="systemitem">www.irssi.org/documentation</code>) for more information about how to use <code class="literal">irssi</code>.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_text-based_e-mail_clients"></a>Using Text-Based e-mail Clients</h1></div></div></div><p>Most
 Mail User Agents (MUAs) are GUI-based these days. So if you began using
 e-mail in the past decade or so, you probably think of Evolution, 
Kmail, Thunderbird, or (on Windows systems) Outlook when it comes to 
e-mail clients. On the first UNIX and BSD systems, however, e-mail was 
handled by text-based applications.<a id="IDX-CHP-12-1605" class="indexterm"></a><a id="IDX-CHP-12-1606" class="indexterm"></a><a id="IDX-CHP-12-1607" class="indexterm"></a><a id="IDX-CHP-12-1608" class="indexterm"></a><a id="IDX-CHP-12-1609" class="indexterm"></a><a id="IDX-CHP-12-1610" class="indexterm"></a><a id="IDX-CHP-12-1611" class="indexterm"></a><a id="IDX-CHP-12-1612" class="indexterm"></a></p><p>If
 you find yourself needing to check e-mail on a remote server or other 
text-based environment, venerable text-based mail clients are available 
and still quite useful. In fact, some hard-core geeks still use 
text-based mail clients exclusively, touting their efficiency and 
scoffing at HTML-based messages.</p><p>The mail clients described in 
this chapter expect your messages to be stored in standard MBOX format 
on the local system. That means that you are either logged into the mail
 server or you have already downloaded the messages locally (for 
example, by using POP3 or similar).<a id="IDX-CHP-12-1613" class="indexterm"></a></p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>Text-based
 mail clients can be used to read mail already downloaded by other mail 
clients. For example, you could open your Evolution mail Inbox file by 
typing</em></span> <code class="literal">mail -f $HOME/.evolution/mail/local/Inbox</code>.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="managing_e-mail_with_mail"></a>Managing e-mail with mail</h2></div></div></div><p>The
 oldest, and easiest to use when you just want a quick check for 
messages in the root user's mailbox on a remote server, is the <code class="literal">mail</code> command (<code class="literal">/bin/mail</code>). If your $MAIL variable is set, just login as root and type <code class="literal">mail</code>. Otherwise, use the <code class="literal">-f</code> option, as noted earlier, to identify the mailbox file directly (<code class="literal">mail -f /var/mail/root</code>).<a id="IDX-CHP-12-1614" class="indexterm"></a><a id="IDX-CHP-12-1615" class="indexterm"></a><a id="IDX-CHP-12-1616" class="indexterm"></a><a id="IDX-CHP-12-1617" class="indexterm"></a><a id="IDX-CHP-12-1618" class="indexterm"></a><a id="IDX-CHP-12-1619" class="indexterm"></a></p><p>Although <code class="literal">mail</code> can be used interactively, it is often used for <span class="strong"><strong>sending script-based e-mails</strong></span>. Here are some examples:</p><pre class="programlisting">$ <strong class="userinput"><code>uname -a | mail -s 'My BSD version' chris@example.com</code></strong>
$ <strong class="userinput"><code>ps auwx | mail -s 'My Process List' chris@example.com</code></strong></pre><p>The two <code class="literal">mail</code>
 examples just shown provide quick ways to mail off some text without 
having to open a GUI mail application. The first example sends the 
output from the <code class="literal">uname -a</code> command to the user <span class="email"><a class="email" href="mailto:chris@example.com">chris@example.com</a></span>. The subject (-s) is set to <code class="literal">'My BSD Version'</code>. In the second example, a list of currently running processes (<code class="literal">ps auwx</code>) is sent to the same user with a subject of <code class="literal">'My Process List'</code>.</p><p>Used interactively, by default the <code class="literal">mail</code> command opens the mailbox set by your current shell's <code class="literal">$MAIL</code> value. For example:</p><pre class="programlisting"># <strong class="userinput"><code>echo $MAIL</code></strong>
/var/mail/root
# <strong class="userinput"><code>mail</code></strong>
Mail version 8.1 6/6/93.  Type ? for help.
"/var/mail/root": 25 messages 25 new
&gt;N  1 root@thompson.locald  Tue Jan  8 03:02  41/1193  "X5 security run output"
 N  2 root@thompson.locald  Tue Jan  8 03:02  73/2504  "X5 daily run output"
 N  3 root@thompson.locald  Sat Jan 19 03:02  35/1119  "X5 security run output"
 N  4 root@thompson.locald  Sat Jan 19 03:02  70/2419  "X5 daily run output"
&amp;</pre><p>The current message has a greater-than sign (<code class="literal">&gt;</code>)
 next to it. New messages have an N at the beginning, unread (but not 
new) have a U, and if there is no letter, the message has been read. The
 prompt at the bottom (<code class="literal">&amp;</code>) is ready to accept commands.</p><p>At this point, you are in command mode. You can use simple commands to <span class="strong"><strong>move around</strong></span> and <span class="strong"><strong>perform basic mail functions</strong></span> in <code class="literal">mail</code>. Type <span class="strong"><strong>?</strong></span> to see a list of commands, or type the number of the message you want to see. Type <span class="strong"><strong>v3</strong></span> to open the third message in the <code class="literal">vi</code> editor. Type <span class="strong"><strong>h18</strong></span> to see a list of message headers that begins with message 18. To reply to message 7, type <span class="strong"><strong>r7</strong></span> (type your message, then put a dot on a line by itself to send the message). Type <span class="strong"><strong>d4</strong></span> to delete the fourth message (or <span class="strong"><strong>d4-9</strong></span> to delete messages four through nine). Type <span class="strong"><strong>!bash</strong></span> to escape to the shell (then exit to return to <code class="literal">mail</code>).</p><p>Before you exit <code class="literal">mail</code>, know that any messages you view will be copied from your mailbox file to your <code class="literal">$HOME/mbox</code> file when you exit, unless you preserve them (<code class="literal">pre*</code>). To have all messages stay in your mailbox, exit by typing <span class="strong"><strong>x</strong></span>. To save your changes to the mailbox, type <span class="strong"><strong>q</strong></span> to exit.</p><p>You
 can open any file that is in MBOX format when you use mail. For 
example, if you are logged in as root user, but want to open the mailbox
 for the user <code class="literal">chris</code>, type this:</p><pre class="programlisting"># <strong class="userinput"><code>mail -f /var/mail/chris</code></strong></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="managing_e-mail_with_mutt"></a>Managing e-mail with mutt</h2></div></div></div><p>If you want to use a command-line mail client on an on-going basis, we recommend you use <code class="literal">mutt</code> instead of <code class="literal">mail</code>. The <code class="literal">mail</code> command has many limitations, such as not being able to send attachments without encoding them in advance (such as with the <code class="literal">uuencode</code> command), while <code class="literal">mutt</code> has many features for handling modern e-mail needs. The <code class="literal">mutt</code> command is part of the mutt package (<code class="literal">pkg_add -r mutt</code>).<a id="IDX-CHP-12-1620" class="indexterm"></a><a id="IDX-CHP-12-1621" class="indexterm"></a><a id="IDX-CHP-12-1622" class="indexterm"></a><a id="IDX-CHP-12-1623" class="indexterm"></a><a id="IDX-CHP-12-1624" class="indexterm"></a><a id="IDX-CHP-12-1625" class="indexterm"></a></p><p>Like <code class="literal">mail, mutt</code> can also be used to pop off a message from a script. <code class="literal">mutt</code> also adds the capability to <span class="strong"><strong>send attachments</strong></span>. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>mutt -s "My BSD Version" -a /tmp/version.txt \</code></strong>
      <strong class="userinput"><code>chris@example.com &lt; email-body.txt</code></strong>
$ <strong class="userinput"><code>mutt -s "My BSD Version" -a /tmp/version.txt \</code></strong>
      <strong class="userinput"><code>chris@example.com &lt; /dev/null</code></strong></pre><p>The first example just shown includes the file <code class="literal">email-body.txt</code> as the body of the message and attaches the file <code class="literal">/tmp/version.txt</code> as an attachment. The second example sends the attachment, but has a blank message body (<code class="literal">&lt; /dev/null</code>).</p><p>You can <span class="strong"><strong>begin your mutt mail session</strong></span> (assuming your default $MAIL mailbox) by simply typing:</p><pre class="programlisting">$ <strong class="userinput"><code>mutt</code></strong></pre><pre class="programlisting">/home/chris/Mail does not exist. Create it? ([yes]/no): <strong class="userinput"><code>y</code></strong>

q:Quit  d:Del  u:Undel  s:Save  m:Mail  r:Reply  g:Group  ?:Help

   1 O   Jun 16 Jason Buckman   (  69) Try out tripwire
   2 O   Jun 18 Billy Bob       ( 171) Visit the place

--Mutt: /var/mail/root [Msgs:22 New:2 Old:20 63K]--(date/date)--(all)--</pre><p>Because <code class="literal">mutt</code> is screen-oriented, it is easier to use than <code class="literal">mail</code>. As with <code class="literal">mail</code>, you <span class="strong"><strong>use key commands to move around in mutt</strong></span>. As usual, type <span class="strong"><strong>?</strong></span>
 to get help. Hints appear across the top bar to help you with your 
mail. Use the up and down arrow keys to highlight the messages you want 
to read. Press Enter to view the highlighted message. Use PageUp and 
PageDown to page through each message or advance to the next message. 
Press <span class="strong"><strong>i</strong></span> to return to the message headers.</p><p>Search forward for text using slash (<code class="literal">/</code>) or backwards using Escape slash (<code class="literal">Esc-/</code>). Type <span class="strong"><strong>n</strong></span> to search again. Press Tab to jump to the next new or unread message. Or go to the previous one using Esc-Tab. Type <span class="strong"><strong>s</strong></span> to save the current message to a file. Type <span class="strong"><strong>d</strong></span> to delete a message. To undelete a message, type the message number to go to it, then press <span class="strong"><strong>u</strong></span> to undelete it.</p><p>To send a new mail message, type <span class="strong"><strong>m</strong></span>. After adding the recipient and subject, a blank message opens in <code class="literal">vi</code> (or whatever you have your $EDITOR set to). After exiting the message body, type <span class="strong"><strong>a</strong></span> to add an attachment, if you like. Type <span class="strong"><strong>?</strong></span> to see other ways of manipulating your message, headers or attachments. Press <span class="strong"><strong>y</strong></span> to send the message or <span class="strong"><strong>q</strong></span> to abort the send.</p><p>When you are done, type <span class="strong"><strong>x</strong></span> to exit without changing your mailbox; type <span class="strong"><strong>q</strong></span> to exit and incorporate the changes you made (messages read, deleted, and so on).</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id11"></a>Summary</h1></div></div></div><p>Network access commands provide quick and efficient ways to get content you need over a network. The <code class="literal">elinks</code>
 web browser is a popular screen-oriented command for browsing the Web 
or taking a quick look at any HTML file. Dozens of commands are 
available to download files over FTP, HTTP, SSH, or other protocols, 
including <code class="literal">wget, curl, lftp</code>, and <code class="literal">scp</code>.<a id="IDX-CHP-12-1626" class="indexterm"></a><a id="IDX-CHP-12-1627" class="indexterm"></a></p><p>For
 more on-going access to remote directories of files, this chapter 
covers how to use NFS, Samba, and SSHFS command tools. You can do IRC 
chats, which are popular among open source projects, using the <code class="literal">irssi</code> command. For text-based e-mail clients, you have choices such as the <code class="literal">mail</code> and <code class="literal">mutt</code> commands.</p></div>Chapter 12. Accessing Network Resources

IN THIS CHAPTER

Web browsing with elinks

Wget, curl, lftp, and scp for file transfers

Sharing directories with NFS, Samba, and SSHFS

IRC chats with irssi

Mail and mutt e-mail clients

In the time it takes to fire up a graphical FTP client, you could already have downloaded a few dozen files from a remote server using command line tools. Even when a GUI is available, commands for transferring files, web browsing, sharing directories, and reading mail can be quick and efficient to use. When no GUI is available, they can be lifesavers.

This chapter covers commands for accessing resources (files, e-mail, shared directories, and online chats) over the network.
Running Commands to Browse the Web

Text-mode web browsers provide a quick way to check that a web server is working or to get information from a web server when a useable GUI isn't available. The once-popular lynx text-based browser was supplanted in most UNIX-like systems by the links browser, which was later replaced by elinks.

The elinks browser runs in a terminal window. Aside from not displaying images in the terminal, elinks can handle most basic HTML content and features: tables, frames, tabbed browsing, cookies, history, mime types, and simple cascading style sheets (CSS). You can even use your mouse to follow links and select menu items.

Because elinks supports multiple colors, as long as the terminal you are using supports multiple colors, it's easy to spot links and headings in the text. (Colors may not work within a screen session.) Here are some examples of elinks command lines:

$ elinks                             Prompts for file name or URL
$ elinks www.handsonhistory.com      Opens file name or URL you request

If you have a mouse, click near the top of the terminal window to see the menu. Select the menu name or item you want. Select a link to go to that link. [Table 12-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html#control_keys_for_using_elinks) shows elinks keyboard navigation keys.

Table 12-1. Control Keys for Using elinks

Keys
	

Description
	

Keys
	

Description

Esc (or F9)
	

Toggle menu on and off (then arrow keys or mouse to navigate menus).
	

=
	

View page information.

Down arrow
	

Go to next link or editable field on page.
	

Ctrl+R
	

Reload page.

Up arrow
	

Go to previous link or editable field on the page.
	

a
	

Bookmark current page.

Right arrow or Enter
	

Go forward to highlighted link. Enter text in highlighted form field.
	

t
	

Open new browser tab.

Left arrow
	

Go back to previous page.
	

>
	

Go to next tab.

/
	

Search forward.
	

<
	

Go to previous tab.

?
	

Search backwards.
	

c
	

Close current tab.

n
	

Find next.
	

d
	

Download current link.

N
	

Find previous.
	

D
	

View downloads.

PageUp
	

Scroll one page up.
	

A
	

Add current link to bookmarks.

PageDown
	

Scroll one page down.
	

s
	

View bookmarks.

g
	

Go to a URL.
	

v
	

View current image.

q or Ctrl+C
	

Exit elinks.
	

h
	

View global history manager.

You can add global settings for elinks to /etc/elinks.conf. Per-user settings are stored in each user's $HOME/.elinks directory. Type man elinkskeys to see available settings.
Transferring Files

Commands available with FreeBSD for downloading files from remote servers (HTTP, HTTPS, FTP, or SSH) are plentiful and powerful. You might choose one command over another because of the specific options you need. For example, you may want to perform a download over an encrypted connection, resume an aborted download, or do recursive downloads. This section describes how to use wget, ftp, lftp, scp, and sftp.
Downloading Files with wget

Sometimes you need to download a file from a remote server using the command line. For example, you find a link to a software package, but the link goes through several HTTP redirects that prevent pkg_add from installing straight from HTTP. Or you may want to script the automated download of a file, such as a log file, every night.

The wget command can download files from web servers (HTTP and HTTPS) and FTP servers (pkg_add -r wget). With a server that doesn't require authentication, a wget command can be as simple as the wget command and the location of the download file:

$ wget http://upload.wikimedia.Org/wikipedia/coinmons/2/2c/Chokladbollaropg

If, for example, an FTP server requires a login and password, you can enter that information on the wget command line in the following forms:

$ wget ftp://user:password@ftp.example.com/path/to/file
$ wget --user=user --password=password ftp://ftp.example.com/path/to/file

For example:

$ wget ftp://chris:mykuulpwd@ftp.linuxtoys.net/home/chris/image.jpg
$ wget --user=chris --password=mykuulpwd \
        ftp://ftp.linuxtoys.net/home/chris/image.jpg

You can use wget to download a single web page as follows:

$ wget http://www.google.com      Download only the web page

If you open the resulting index.html, you'll have all sorts of broken links. To download all the images and other elements required to render the page properly, use the -p option:

$ wget -p http://www.google.com      Download web page and other elements

When you open the resulting index.html in your browser, chances are you will still have all the broken links even though all the images were downloaded. That's because the links need to be translated to point to your local files. So instead, do this:

$ wget -pk http://www.google.com      Download pages and use local file names

And if you'd like wget to keep the original file and also do the translation, type this:

$ wget -pkK http://www.google.com    Rename to local names, keep original

Sometimes an HTML file you download does not have a .html extension, but ends in .asp or .cgi instead. That may result in your browser not knowing how to open your local copy of the file. You can have wget append .html to those files using the -E option:

$ wget -E http://www.aspexamples.com     Append .html to downloaded files

With the wget command, you can recursively mirror an entire web site. While copying files and directories for the entire depth of the server's file structure, the -m option adds timestamping and keeps FTP directory listings. (Use this with caution, because it can take a lot of time and space):

$ wget -m http://www.linuxtoys.net

Using some of the options just described, the following command line results in the most usable local copy of a web site:

$ wget -mEkK http://www.linuxtoys.net

If you have ever had a large file download (such as a CD or DVD image file) disconnect before it completed, you may find the -c option to wget to be a lifesaver. Using -c, wget resumes where it left off, continuing an interrupted file download. For example:

$ wget http://example.com/DVD.iso     Begin downloading large file
  ...
95%[==========  ] 685,251,583 55K/s   Download killed before completion
$ wget -c http://example.com/DVD.iso  Resume download where stopped
  ...
HTTP request sent, awaiting response... 206 Partial Content
Length: 699,389,952 (667), 691,513 (66M) remaining [text/plain]

Because of the continue feature (-c), wget can be particularly useful for those with slow Internet connections who need to download large files. If you have ever had a several hour download get killed just before it finished, you'll know what we mean. (Note that if you don't use -c when you mean to resume a file download, the file will be saved to a different file: the original name with a .1 appended to it.)
Transferring Files with cURL

The client for URLs application (curl command) provides similar features to wget for transferring files using web and FTP protocols. However, the curl command can also transfer files using other popular protocols, including SSH protocols (SCP and SFTP), LDAP, DICT, Telnet, and File.

Instead of supporting large, recursive downloads (as wget does), curl is designed for single-shot file transfers. It does, however, support more protocols (as noted) and some neat advanced features. Here are a few interesting examples of file transfers with curl for downloading a three-disc set of ISO images for FreeBSD:

$ curl -O \
ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-i386/6.3/6.3-RELEASE-i386-disc[1-3].iso
$ curl -OO \
ftp.freebsd.org/pub/FreeBSD/ISO-IMAGES-i386/6.3/6.3-RELEASE-i386-disc{1,2,3}.iso

The commands just shown illustrate how to use square brackets to indicate a range [1–3] and curly brackets for a list {1,2,3} of characters or numbers to match files.

The following set of curl commands illustrates how to download, upload, and delete files from password-protected servers.

$ curl -O ftp://chris:MyPasswd@ftp.example.com/home/chris/fileA \
    -Q '-DELE fileA'
$ curl -T install.log ftp://chris:MyPasswd@ftp.example.com/tmp/ \
    -Q "-RNFR install.log" -Q "-RNTO Xinstall.log
$ curl ftp://ftp.freebsd.org/pub/FreeBSD/doc/en/books/     List books contents

The first command line adds a user name and password (chris:MyPasswd), downloads a file (fileA) from the server, and then deletes the file on the server once the download is done (-Q '-DELE fileA'). The next example uploads (-T) the file install.log to an FTP server. Then it renames the remote file to Xinstall.log. The last example tells curl to list the contents of the /pub/FreeBSD/doc/en/books/ directory at ftp.freebsd.org.
Transferring Files with FTP Commands

Most BSD systems come with the standard FTP client (ftp command), that works the same way it does on most UNIX and Windows systems. We recommend you use the full-featured user-friendly lftp instead (as root, type pkg_add -r lftp).

With these FTP clients, you open a session to the FTP server (as opposed to just grabbing a file, as you do with wget and curl). Then you navigate the server much as you would a local file system, getting and putting documents across the network connection. Here are examples of how to connect to an FTP server with lftp:

$ lftp ftp.freebsd.org                  Anonymous connection
lftp ftp.freebsd.org:~>
$ lftp francois@example.com             Authenticated connection
lftp example.com:~>
$ lftp -u francois example.com          Authenticated connection
Password: ******
lftp example.com:~>
$ lftp -u francois,Mypwd example.com    Authentication with password
lftp example.com:~>

$ lftp                                  Start lftp with no connection
lftp :-> open ftp.freebsd.org        Start connection in lftp session
lftp ftp.freebsd.org:~>

Warning

The fourth example should be avoided in real life. Passwords that are entered in a command line end up stored in clear text in your ~/.bash_history, if you use the bash shell. They may also be visible to other users in the output of ps auwx.

When a connection is established to an FTP server, you can use a set of commands during the FTP session. FTP commands are similar to shell commands. Just as in a bash shell, you can press Tab to autocomplete file names. In a session, lftp also supports sending multiple jobs to the background (Ctrl+Z) and returning them to foreground (wait or fg). These are useful if you want to continue traversing the FTP site while files are downloading or uploading. Background jobs run in parallel. Type jobs to see a list of running background jobs. Type help to see a list of lftp commands.

The following sample lftp session illustrates useful commands when downloading:

$ lftp ftp.freebsd.org
lftp ftp.freebsd.org:~> pwd                               Check current directory
ftp://ftp.freebsd.org
lftp ftp.freebsd.org:~> ls                                List current directory
drwxr-xr-x   3 ftpuser  ftpuser     512 Jun  5  2007 pub
drwxr-xr-x   3 ftpuser  ftpuser     512 Jun  5  2007 sup
lftp ftp.freebsd.org:~> cd /pub/FreeBSD/doc/en/books/faq  Change directory
lftp ftp.freebsd.org:...> get book.pdf.bz2                Download a file
book.pdf.bz2 at 776398 (1%) 467.2K/S eta:26m {Receiving data]
lftp ftp.freebsd.org:...> <Ctrl+z>               Send download to background
lftp ftp.freebsd.org:...> cd /pub/FreeBSD/doc/en/articles/explaining-bsd
lftp ftp.freebsd.org:...> mget *                 Get all from explaining-bsd
lftp ftp.freebsd.org:...> !ls                            Run local ls
lftp ftp.freebsd.org:...> bookmark add article           Bookmark location
lftp ftp.freebsd.org:...> quit                           Close lftp

This session logs in as the anonymous user at ftp.freebsd.org. After changing to the directory containing the document I was looking for, I downloaded it using the get command. By typing Ctrl+Z, the download could continue while I did other activities. Next, the mget command (which allows wildcards such as *) downloaded all files from the explaining-bsd directory.

Any command preceded by an exclamation mark (such as !ls) is executed by the local shell. The bookmark command saves the current location (in this case, the directory /pub/FreeBSD/doc/en/articles/explaining-bsd on the freebsd.org FTP site) under the name article, so next time I can run lftp article to return to the same location. The quit command ends the session.

Here are some useful commands during an authenticated lftp upload session. This assumes you have the necessary file permissions on the server:

$ lftp chris@example.com
Password: *******
lftp example.com:~> led /home/chris/songs   Change to a local directory
lftp example.com:~> cd pub/uploads          Change to server directory
lftp example.com:~> mkdir songs             Create directory on server
lftp example.com:~> chmod 700 songs         Change remote directory perms
lftp example.com:~> cd songs                Change to the new directory
lftp example.com:~> put song.ogg tune.ogg   Upload files to server
3039267 bytes transferred
lftp example.com:~> mput /var/songs/*       Upload matched files
lftp example.com:~> quit                    Close lftp

The lftp session illustrates how you can use shell command names to operate on remote directories (provided you have permission). The mkdir and chmod commands create a directory and leave permissions open only to your user account. The put command uploads one or more files to the remote server. The mput command can use wildcards to match multiple files for download. Other commands include mirror (to download a directory tree) and mirror -R (to upload a directory tree).

lftp also provides a shell script for non-interactive download sessions: lftpget. The syntax of lftpget is similar to that of the wget command:

$ lftpget ftp://ftp.freebsd.org:/pub/FreeBSD/doc/en/books/handbook/book.pdf.bz2

Keep in mind that standard FTP clients are insecure because they do all their work in clear text. So your alternative, especially when security is a major issue, is to use SSH tools to transfer files.
Using SSH Tools to Transfer Files

Because SSH utilities are among the most important tools in a system administrator's arsenal of communications commands, some of the more complex uses of configuring and using SSH utilities are covered in [Chapter 13](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html). However, in their most basic form, SSH utilities are the tools you should use most often for basic file transfer.

In particular, the scp command will do most of what you need to get a file from one computer to another, while making that communication safe by encrypting both the password stage and data transfer stage of the process. The scp command replaces the rcp command as the most popular tool for host-to-host file copies.
Warning

You do not get a warning before overwriting existing files with scp, so be sure that the target host doesn't contain any files or directories you want that are in the path of your scp file copies.

Copying Remote Files with scp

To use scp to transfer files, the SSH service (usually the sshd server daemon) must be running on the remote system. Here are some examples of useful scp commands:

$ scp myfile francois@server1:/tmp/       Copy myfile to server1
Password: ******
$ scp server1:/tmp/myfile .               Copy remote myfile to local working dir
Password: ******

Use the -p option to preserve permissions and timestamps on the copied files:

$ scp -p myfile server1:/tmp/

If the SSH service is configured to listen on a port other than the default port 22, use -P to indicate that port on the scp command line:

$ scp -P 12345 myfile server1:/tmp/        Connect to a particular port

To do recursive copies, from a particular point in the remote file system, use the -r option:

$ scp -r mydir francois@server1:/tmp/        Copies all mydir to remote /tmp

Although scp is most useful when you know the exact locations of the file(s) you need to copy, sometimes it's more helpful to browse and transfer files interactively.

Copying Remote Files in sftp and lftp Sessions

The sftp command lets you use an ftp-like interface to find and copy files over SSH protocols. Here's an example of how to start an sftp session:

$ sftp chris@server1
chrisSserver1's password: *****
sftp>

Use sftp in the same manner as you use regular ftp clients. Type ? for a list of commands. You can change remote directories (cd), change local directories (lcd), check current remote and local directories (pwd and lpwd), and list remote and local contents (ls and lls). Depending on the permission of the user you logged in as, you may be able to create and remove directories (mkdir and rmdir), and change permissions (chmod) and ownership/group (chown and chgrp) of files and directories.

You can also use lftp (discussed earlier in this chapter) as an sftp client. Using lftp adds some user-friendly features such as path completion using the Tab key:

$ lftp sftp://chris@server1
Password: ********
lftp chris@server1:~>

Using Windows File Transfer Tools

In many cases, people need to get files from BSD servers using Windows clients. If your client operating system is Windows, you can use one of the following open source tools to get files from BSD servers:

    WinSCP(http://winscp.net): Graphical scp, sftp, and FTP client for Windows over SSH1 and SSH2 protocols.

    FileZilla(http://filezilla.sourceforge.net): Provides graphical client FTP and SFTP services in Windows, as well as offering FTP server features.

    PSCP(www.chiark.greenend.org.uk/~sgtatham/putty/): Command line scp client that is part of the PuTTY suite.

    PSFTP(www.chiark.greenend.org.uk/~sgtatham/putty/): Command line sftp client that is part of the PuTTY suite.

Sharing Remote Directories

Tools described to this point in the chapter provide atomic file access, where a connection is set up and files are transferred in one shot. In times where more persistent, on-going access to a remote directory of files is needed, services for sharing and mounting remote file systems can be most useful. Such services include Network File System (NFS), Samba, and SSHFS.
Sharing Remote Directories with NFS

Before sharing directories from your BSD system with NFS, you must start the NFS service. To do this in FreeBSD, copy NFS lines from the /etc/defaults/rc.conf file to the /etc/rc.conf file and enable them. Here is what we added to the file /etc/rc.conf:

nfs_server_enable="YES"       # This host is an NFS server (or NO).
rpc_lockd_enable="YES"        # Run NFS rpc.lockd needed for client/server.
rpc_statd_enable="YES"        # Run NFS rpc.statd needed for client/server.
nfs_server_flags="-u -t -n 4" # Flags to nfsd (if enabled)

The NFS service will start the next time you reboot BSD. Or you can start it immediately by typing this as root user:

# nfsd -u -t -n 4                Start the NFS service manually

When your BSD system is running the NFS service, you can add entries to the /etc/exports file on the server to share directories with remote clients and showmount commands to see available and mounted shared directories. Mounting a shared directory is done with special options to the standard mount command.

Sharing Directories from an NFS Server

With the NFS server running as just described, directories can be shared from that server by adding entries to the /etc/exports file. Here are examples of entries to that file:

/usr/ports /usr/ports/Tools dt001    Let dt01 mount /usr/ports, /usr/ports/Tools
/usr/ports -rw mapall=jake           Share read/write, all users map to jake
/usr/ports -alldirs -network 10.0.0  All on 10.0.0 can mount all /usr/ports dirs

The examples just shown illustrate how an NFS server can share a specific directory (/usr/ports), several specific directories (/usr/ports/Tools), or any directory beneath the named directory (-alldirs). Client permission can be mapped into specific users on the server (mapall=) and host access can be granted to machines on select subnets (-network).

Viewing and Exporting NFS Shares

From the BSD server system, you can use the showmount command to see what shared directories are available from the local system. For example:

# /usr/sbin/showmount -e
Export list for server.example.com
/export/myshare  client.example.com
/mnt/public      *

From a client BSD system, you can use the showmount command to see what shared directories are available from a selected computer. For example:

# /usr/sbin/showmount -e server2.example.com
Exports list on server2.example.com
/export/myshare client.example.com
/mnt/public     *

Mounting NFS Shares

Use the mount command to mount a remote NFS share on the local computer. Here is an example:

# mkdlr /mnt/server-share
# mount server.example.com:/export/myshare /mnt/server-share

This example notes the NFS server (server.example.com) and the shared directory from that server (/export/myshare). The local mount point, which must exist before mounting the share, appears at the end of the command (/mnt/server-share).

Pass NFS-specific options to the mount command by adding them after the -o option:

# mount -o rw,hard,intr server.example.com:/export/myshare /mnt/server-share

The rw option mounts the remote directory with read-write permissions, assuming that permission is available. With hard set, someone using the share will see a server not responding message when a read or write operation times out. If that happens, having set the intr option lets you interrupt a hung request to a remote server (type Ctrl+C).
Sharing Remote Directories with Samba

Samba is the open source implementation of the Windows file and print sharing protocol originally known as Server Message Block (SMB) and now called Common Internet File System (CIFS). There is an implementation of Samba in BSD, as well as in many other operating systems. You can install the basic Samba package by typing this as root user:

$ pkg_add -r samba3

Graphical tools for sharing, querying, and mounting shared SMB directories from Windows include the Samba SWAT web-based administration tool. To use the SWAT tool in FreeBSD, enable the inetd service (add inetd_enable="YES" to /etc/rc.conf) and turn on SWAT (remove the comment character from the swat line in /etc/inetd.conf). Reboot (or run /usr/sbin/inetd -wW -C 60) and open SWAT by pointing your browser at the SWAT service (http://localhost:901) and typing the root user name and password.

You can create an initial /usr/local/etc/smb.conf file from the Samba SWAT screen or create it directly using any text editor. Commands for working with Samba shares can be used to query SMB servers, mount directories, and share directories.

To start a Samba server, you can run the smbd and nmbd servers manually. However, if you have SWAT running as described above, you can start the entire service (with the proper options), add shares, and view your configuration from the SWAT screen. From the Samba SWAT screen, select STATUS, then choose Start All to start the service.

Viewing and Accessing Samba Shares

To scan your network for SMB hosts, type the following:

$ findsmb
                             *=DMB
                             +=LMB
IP ADDR         NETBIOS NAME  WORKGROUP/OS/VERSION
------------------------------------------------------------------------
192.168.1.1     SERVER1      +[MYWORKGROUP] [Unix] [Samba 3.0.25a-3.fc7]

To view a text representation of your network neighborhood (shared directories and printers), use smbtree:

# smbtree
Password: ******
MYGROUP
  \\THOMPSON              Samba Server Version 3.0.25a-3.fc7

\\THOMPSON\hp2100  HP LaserJet 2100M Printer
   \\THOMPSON\IPC$    IPC Service (Samba Server Version 3.0.25a-3.fc7)
\\EINSTEIN            Samba Server
   \\EINSTEIN\hp5550  HP DeskJet 5550 Printer
   \\EINSTEIN\IPC$    IPC Service (Samba Server)

To add an existing BSD user as a Samba user, use the smbpasswd command:

# smbpasswd -a francois
New SMB password: ******
Retype new SMB password: ******
Added user francois

To list services offered by a server to an anonymous user, type the following:

$ smbclient -L server
Password: ******
Anynymous login successful
Domain=[MYGROUP] OS=[Unix] Server=Samba 3.0.23c
tree connect failed: NT_STSTUS_LOGON_FAILURE

Here's the output from smbclient for a specific user named francois:

$ smbclient -L server -U francois
Password: ******
Domain=[MYGROUP] OS=[Unix] Server=[Samba 3.0.23c]

    Sharename   Type    Comment
    ---------   ----    -------
    IPC$        IPC     IPC Service (Samba Server Version 3.0.23c)
    hp5550      Printer HP DeskJet 5550 Printer

        Server               Comment
        ---------            -------
        THOMPSON             Samba Server Version 3.0.23c

        Workgroup            Master
        ---------            -------
        MYGROUP              THOMPSON

To connect to a Samba share ftp-style, type the following:

$ smbclient //192.168.1.1/myshare -U francois
Password:
Domain=[MYWORKGROUP] OS=[Unix] Server=[Samba 3.0.23c]
smb: \>

As with most FTP clients, type help or ? to see a list of available commands. Likewise, you can use common shell-type commands, such as cd, ls, get, put, and quit, to get around on the SMB host.

Mounting Samba Shares

You can mount remote Samba shares on your local file system much as you would a local file system or remote NFS file system. To mount the share:

# mount -t smbfs //francois@192.168.1.1/myshare /mnt/mymount/

Note

The Samba file system (smbfs), while still available on FreeBSD, is deprecated on some Linux systems. If you are mounting a Samba share from a BSD system to a Linux system, indicate CIFS (-t cifs) as the file system type when you mount that remote Samba share.

You can see the current connections and file locks on a server using the smbstatus command. This will tell you if someone has mounted your shared directories or is currently using an smbclient connection to your server:

# smbstatus
Samba version 3.0.23c
PID    Username     Group     Machine
------------------------------------------
 5466  francois     francois 10.0.0.55   (10.0.0.55)

Service    pid   machine    Connected at
-------------------------------------------
myshare    5644  10.0.0.55  Tue Jun  3 15:08:29 2008

No locked files

To see a more brief output, use the -b option:

$ smbstatus -b

Looking Up Samba Hosts

NetBIOS names are used to identify hosts in Samba. You can determine the IP address of a computer using the nmblookup command to broadcast for a particular NetBIOS name on the local subnet as follows:

$ nmblookup thompson
querying thompson on 192.168.1.255
192.168.1.1 server1<00>

To find the IP address for a server on a specific subnet, use the -U option:

$ nmblookup -U 192.168.1.0 server1
querying server1 on 192.168.1.255
192.168.1.1 server1<00>

Checking Samba Configuration

If you are unable to use a Samba share or if you have other problems communicating with your Samba server, you can test the Samba configuration on the server. The testparm command can be used to check your main Samba configuration file (smb.conf):

$ testparm
Load smb config files from /usr/local/etc/smb.conf
Processing section "[homes]"
Processing section "[printers]"
Processing section "[myshare]"
Loaded services file OK.
Server role: ROLE_STANDALONE
Press Enter to see a dump of your service definitions

After pressing Enter as instructed, you can see the settings from your smb.conf file. Here's how an entry for the myshare shared directory used earlier in an example, might appear in the smb.conf file:

[myshare]
          path = /home/francois
          username = francois
          valid users = francois
          hosts allow = einstein
          available = yes

This entry allows the Samba user francois to access the /home/francois directory (represented by the myshare share name) from the host computer named einstein. The share is shown as being currently available.

The previous example of testparm showed the entries you set in the smb.conf file. However, it doesn't show all the default entries you didn't set. You can view those using the -v option. Pipe it to the less command to page through the settings:

$ testparm -v | less

If you want to test a configuration file before it goes live, you can tell testparm to use a file other than /etc/samba/smb.conf:

$ testparm /etc/samba/test-smb.conf

Sharing Remote Directories with SSHFS

Another magical trick you can do over the SSH protocol is mount remote file systems. Using the SSH file system (sshfs), you can mount any directory from an SSH server that your user account can access from your local BSD system. sshfs provides encryption of the mount operation as well as of all the data being transferred. Another cool aspect of sshfs is that it requires no setup on the server side (other than having SSH service running).

Here is a quick procedure for mounting a directory of documents from a remote server to a local directory. Doing this only requires that the remote server is running SSH, is accessible, and that the directory you want is accessible to your user account on the server. Here we are mounting a directory named /var/docs from the host at 10.0.0.50 to a mount point called /mnt/docs on the local system:

# pkg_add -r fusefs-sshfs                   Install fuse-sshfs software
# kldload /usr/local/modules/fuse.ko        Install fuse.ko module
# sysctl vfs.usermount=1                     Allow regular users to mount
# mkdir /mnt/docs                            Create mount point
# sshfs chris@10.0.0.50:/var/docs /mnt/docs  Mount remote directory

When you are done using the remote directory, you can unmount it with the umount command:

# umount /var/docs                      Unmount remote directory

Chatting with Friends in IRC

Despite the emergence of instant messaging, Internet Relay Chat (IRC) is still used by a lot of people today. Freenode.net has tons of chat rooms dedicated to supporting major open source software projects. In fact, many people stay logged into them all day and just watch the discussions of their favorite BSD projects scroll by. This is known as lurking.

The xchat utility is a good graphical, multi-operating system IRC client (to install, type pkg_add -r xchat). Once the xchat package is installed, from the GNOME desktop in FreeBSD you can select Applications
Chatting with Friends in IRC

The original IRC client was ircII. It allowed the addition of scripts — in some ways similar to macros found in productivity suites — that automated some of the commands and increased usability. The most popular was PhoEniX by Vassago. Then came BitchX, which started as an ircII script and then became a full-blown client. Today, most people use irssi. To install and launch irssi from FreeBSD, type:

# pkg_add -r irssi
$ irssi -n JayJoe200x

In this example, the user name (nick) is set to JayJoe199x (you should choose your own). You should see a blue status bar at the bottom of the screen indicating that you are in Window 1, the status window. IRC commands are preceded with a / character. For example, to connect to the freenode server, type:

/connect chat.freenode.net

If you don't add your user name on the command line, you are connected to chat.freenode.net under the user name you are logged in under. On IRC, a chat room is called a channel and has a pound sign (#) in front of the name. Next, try joining the #freebsd IRC channel:

/join #freebsd

Your screen should look similar to [Figure 12-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html#irssi_connected_to_number_symble_freebsd).
irssi connected to #freebsd on Freenode

Figure 12-1. irssi connected to #freebsd on Freenode

You are now in the channel in Window 2, as indicated in the status bar. Switch among the irssi windows by typing Alt+1, Alt+2, and so on (or Ctrl+N and Ctrl+P). To get help at any time, type /help. To get help for a command, type /help command, where command is the name of the command you want more information on. Help text will output in the status window, not necessarily the current window.

To add to the IRC chat, simply type a message and press Enter to send the message to those in the channel. Type /part to leave a channel. Type /quit to exit the program.

There is a lot more to irssi. You can customize it and improve your experience significantly. Refer to the irssi documentation (www.irssi.org/documentation) for more information about how to use irssi.
Using Text-Based e-mail Clients

Most Mail User Agents (MUAs) are GUI-based these days. So if you began using e-mail in the past decade or so, you probably think of Evolution, Kmail, Thunderbird, or (on Windows systems) Outlook when it comes to e-mail clients. On the first UNIX and BSD systems, however, e-mail was handled by text-based applications.

If you find yourself needing to check e-mail on a remote server or other text-based environment, venerable text-based mail clients are available and still quite useful. In fact, some hard-core geeks still use text-based mail clients exclusively, touting their efficiency and scoffing at HTML-based messages.

The mail clients described in this chapter expect your messages to be stored in standard MBOX format on the local system. That means that you are either logged into the mail server or you have already downloaded the messages locally (for example, by using POP3 or similar).
Note

Text-based mail clients can be used to read mail already downloaded by other mail clients. For example, you could open your Evolution mail Inbox file by typing mail -f $HOME/.evolution/mail/local/Inbox.
Managing e-mail with mail

The oldest, and easiest to use when you just want a quick check for messages in the root user's mailbox on a remote server, is the mail command (/bin/mail). If your $MAIL variable is set, just login as root and type mail. Otherwise, use the -f option, as noted earlier, to identify the mailbox file directly (mail -f /var/mail/root).

Although mail can be used interactively, it is often used for sending script-based e-mails. Here are some examples:

$ uname -a | mail -s 'My BSD version' chris@example.com
$ ps auwx | mail -s 'My Process List' chris@example.com

The two mail examples just shown provide quick ways to mail off some text without having to open a GUI mail application. The first example sends the output from the uname -a command to the user [chris@example.com](mailto:chris@example.com). The subject (-s) is set to 'My BSD Version'. In the second example, a list of currently running processes (ps auwx) is sent to the same user with a subject of 'My Process List'.

Used interactively, by default the mail command opens the mailbox set by your current shell's $MAIL value. For example:

# echo $MAIL
/var/mail/root
# mail
Mail version 8.1 6/6/93.  Type ? for help.
"/var/mail/root": 25 messages 25 new
>N  1 root@thompson.locald  Tue Jan  8 03:02  41/1193  "X5 security run output"
 N  2 root@thompson.locald  Tue Jan  8 03:02  73/2504  "X5 daily run output"
 N  3 root@thompson.locald  Sat Jan 19 03:02  35/1119  "X5 security run output"
 N  4 root@thompson.locald  Sat Jan 19 03:02  70/2419  "X5 daily run output"
&

The current message has a greater-than sign (>) next to it. New messages have an N at the beginning, unread (but not new) have a U, and if there is no letter, the message has been read. The prompt at the bottom (&) is ready to accept commands.

At this point, you are in command mode. You can use simple commands to move around and perform basic mail functions in mail. Type ? to see a list of commands, or type the number of the message you want to see. Type v3 to open the third message in the vi editor. Type h18 to see a list of message headers that begins with message 18. To reply to message 7, type r7 (type your message, then put a dot on a line by itself to send the message). Type d4 to delete the fourth message (or d4-9 to delete messages four through nine). Type !bash to escape to the shell (then exit to return to mail).

Before you exit mail, know that any messages you view will be copied from your mailbox file to your $HOME/mbox file when you exit, unless you preserve them (pre*). To have all messages stay in your mailbox, exit by typing x. To save your changes to the mailbox, type q to exit.

You can open any file that is in MBOX format when you use mail. For example, if you are logged in as root user, but want to open the mailbox for the user chris, type this:

# mail -f /var/mail/chris

Managing e-mail with mutt

If you want to use a command-line mail client on an on-going basis, we recommend you use mutt instead of mail. The mail command has many limitations, such as not being able to send attachments without encoding them in advance (such as with the uuencode command), while mutt has many features for handling modern e-mail needs. The mutt command is part of the mutt package (pkg_add -r mutt).

Like mail, mutt can also be used to pop off a message from a script. mutt also adds the capability to send attachments. For example:

$ mutt -s "My BSD Version" -a /tmp/version.txt \
      chris@example.com < email-body.txt
$ mutt -s "My BSD Version" -a /tmp/version.txt \
      chris@example.com < /dev/null

The first example just shown includes the file email-body.txt as the body of the message and attaches the file /tmp/version.txt as an attachment. The second example sends the attachment, but has a blank message body (< /dev/null).

You can begin your mutt mail session (assuming your default $MAIL mailbox) by simply typing:

$ mutt

/home/chris/Mail does not exist. Create it? ([yes]/no): y

q:Quit  d:Del  u:Undel  s:Save  m:Mail  r:Reply  g:Group  ?:Help

   1 O   Jun 16 Jason Buckman   (  69) Try out tripwire
   2 O   Jun 18 Billy Bob       ( 171) Visit the place

--Mutt: /var/mail/root [Msgs:22 New:2 Old:20 63K]--(date/date)--(all)--

Because mutt is screen-oriented, it is easier to use than mail. As with mail, you use key commands to move around in mutt. As usual, type ? to get help. Hints appear across the top bar to help you with your mail. Use the up and down arrow keys to highlight the messages you want to read. Press Enter to view the highlighted message. Use PageUp and PageDown to page through each message or advance to the next message. Press i to return to the message headers.

Search forward for text using slash (/) or backwards using Escape slash (Esc-/). Type n to search again. Press Tab to jump to the next new or unread message. Or go to the previous one using Esc-Tab. Type s to save the current message to a file. Type d to delete a message. To undelete a message, type the message number to go to it, then press u to undelete it.

To send a new mail message, type m. After adding the recipient and subject, a blank message opens in vi (or whatever you have your $EDITOR set to). After exiting the message body, type a to add an attachment, if you like. Type ? to see other ways of manipulating your message, headers or attachments. Press y to send the message or q to abort the send.

When you are done, type x to exit without changing your mailbox; type q to exit and incorporate the changes you made (messages read, deleted, and so on).
Summary

Network access commands provide quick and efficient ways to get content you need over a network. The elinks web browser is a popular screen-oriented command for browsing the Web or taking a quick look at any HTML file. Dozens of commands are available to download files over FTP, HTTP, SSH, or other protocols, including wget, curl, lftp, and scp.

For more on-going access to remote directories of files, this chapter covers how to use NFS, Samba, and SSHFS command tools. You can do IRC chats, which are popular among open source projects, using the irssi command. For text-based e-mail clients, you have choices such as the mail and mutt commands.