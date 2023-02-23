<div class="titlepage"><div><div><h1 class="title">Chapter 5. Manipulating Text</h1></div></div></div><div class="sidebar"><a id="in_this_chapter-id4"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS CHAPTER</strong></p></div></div></div><p><span class="strong"><strong>Matching text with Regular Expressions</strong></span></p><p><span class="strong"><strong>Editing text files with vi, JOE, or nano</strong></span></p><p><span class="strong"><strong>Using graphical text editors</strong></span></p><p><span class="strong"><strong>Listing text with cat, head, and tail</strong></span></p><p><span class="strong"><strong>Paging text with less and more</strong></span></p><p><span class="strong"><strong>Paginating text with pr</strong></span></p><p><span class="strong"><strong>Searching for text with grep</strong></span></p><p><span class="strong"><strong>Stream editing with sed, tr, cut, and awk</strong></span></p><p><span class="strong"><strong>Finding differences in files with diff</strong></span></p><p><span class="strong"><strong>Converting text files to different formats</strong></span></p></div><p>With
 only a shell available on the first UNIX systems (on which BSD systems 
were based), using those systems meant dealing primarily with commands 
and plain text files. Documents, program code, configuration files, 
e-mail, and almost anything you created or configured was represented by
 text files. To work with those files, developers created many text 
manipulation tools.</p><p>Despite having graphical tools for working 
with text, most seasoned BSD users find command line tools to be more 
efficient and convenient. Text editors such as vi (vim), Emacs, JOE, 
nano, and Pico are available with most BSD distributions. Commands such 
as <code class="literal">grep</code>, <code class="literal">sed</code>, and <code class="literal">awk</code> can be used to find, and possibly change, pieces of information within text files.</p><p>This
 chapter explains how to use many popular commands for working with text
 files in BSD systems. It also explores some of the less common uses of 
text manipulation commands that you might find interesting.</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="matching_text_with_regular_expressions"></a>Matching Text with Regular Expressions</h1></div></div></div><p>Many of the tools for working with text enable you to use <span class="emphasis"><em>Regular Expressions</em></span>, sometimes referred to as <span class="emphasis"><em>regex</em></span>,
 to identify the text you are looking for based on some pattern. You can
 use these strings to find text within a text editor or use them with 
search commands to scan multiple files for the strings of text you want.<a id="IDX-CHP-5-0499" class="indexterm"></a><a id="IDX-CHP-5-0500" class="indexterm"></a><a id="IDX-CHP-5-0501" class="indexterm"></a></p><p>A RegEx search pattern can include a specific string of text (as in a word such as <span class="emphasis"><em>UNIX</em></span>) or a location (such as end of a line or beginning of a word). It can also be specific (find just the word <span class="emphasis"><em>hello</em></span>) or more inclusive (find any word beginning with <span class="emphasis"><em>h</em></span> and ending with <span class="emphasis"><em>o</em></span>).</p><p><a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apc.html" title="Appendix C. Personal Configuration Files">Appendix C</a>
 includes reference information for shell metacharacters that can be 
used in conjunction with Regular Expressions to do the exact kinds of 
matches you are looking for. This section shows examples of using 
Regular Expressions with several different tools you encounter 
throughout this chapter.</p><p><a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html#matching_using_regular_expressions" title="Table 5-1. Matching Using Regular Expressions">Table 5-1</a> shows some examples using basic Regular Expressions to match text strings.</p><div class="table"><a id="matching_using_regular_expressions"></a><p class="title"><strong>Table 5-1. Matching Using Regular Expressions</strong></p><div class="table-contents">

Expression | Matches
-- | --
a* | a, ab, abc, aecjejich
^a | Any "a" appearing at the beginning of a line
*a$ | Any "a" appearing at the end of a line
a.c | 3-character strings that begin with a and end with c
[bcf]at | bat, cat, or fat
[a-d]at | aat, bat, cat, dat, but not Aat, Bat, and so on
[A-D]at | Aat, Bat, Cat, Dat, but not aat, bat, and so on
1[3–5]7 | 137, 147, and 157
\tHello | A tab character preceding the word Hello
\.[tT][xX][Tt] | .txt, .TXT, .TxT or other case combinations

</div></div></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="graphical_text_editors"></a>Graphical Text Editors</h2></div></div></div><p>Just
 because you are editing text doesn't mean you have to use a text-based 
editor. One advantage of using a graphical text editor is that you can 
use a mouse to select menus, highlight text, cut and copy text, or run 
special plug-ins.<a id="IDX-CHP-5-0535" class="indexterm"></a><a id="IDX-CHP-5-0536" class="indexterm"></a><a id="IDX-CHP-5-0537" class="indexterm"></a><a id="IDX-CHP-5-0538" class="indexterm"></a><a id="IDX-CHP-5-0539" class="indexterm"></a><a id="IDX-CHP-5-0540" class="indexterm"></a><a id="IDX-CHP-5-0541" class="indexterm"></a><a id="IDX-CHP-5-0542" class="indexterm"></a><a id="IDX-CHP-5-0543" class="indexterm"></a><a id="IDX-CHP-5-0544" class="indexterm"></a></p><p>You
 can expect to have the GNOME text editor (gedit) if your BSD system has
 the GNOME desktop installed. Features in gedit enable you to check 
spelling, list document statistics, change display fonts and colors, and
 print your documents. The KDE desktop also has its own KDE text editor 
(kedit in the kdeutils package). It includes similar features to the 
GNOME text editor, along with a few extras, such as the ability to send 
the current document with kmail or another user-configurable KDE 
Component.<a id="IDX-CHP-5-0545" class="indexterm"></a><a id="IDX-CHP-5-0546" class="indexterm"></a></p><p>Vim
 itself comes with an X GUI version. It is launched with the gvim 
command, which is part of the vim6 package. If you'd like to turn GUI 
Vim into a more user-friendly text editor, you can install Cream (<code class="literal">pkg_add -r cream</code>).<a id="IDX-CHP-5-0547" class="indexterm"></a></p><p>Other
 text editors you can install include nedit (with features for using 
macros and executing shell commands) and leafpad (which is similar to 
the Windows Notepad text editor). The Scribes text editor (scribes) 
includes some advanced features for automatic correction, replacement, 
indentation, and word completion.<a id="IDX-CHP-5-0548" class="indexterm"></a><a id="IDX-CHP-5-0549" class="indexterm"></a></p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="listing_comma_sorting_comma_and_changing"></a>Listing, Sorting, and Changing Text</h1></div></div></div><p>Instead
 of just editing a single text file, you can use a variety of BSD 
commands to display, search, and manipulate the contents of one or more 
text files at a time.</p><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="listing_text_files"></a>Listing Text Files</h2></div></div></div><p>The most basic method to display the content of a text file is with the <code class="literal">cat</code> command. The <code class="literal">cat</code> command con<span class="emphasis"><em>cat</em></span>enates
 (in other words, outputs as a string of characters) the contents of a 
text file to your display (by default). You can then use different shell
 metacharacters to <span class="strong"><strong>direct the contents of that file in different ways</strong></span>. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>cat myfile.txt</code></strong>                       <em class="replaceable"><code>Send entire file to the screen</code></em>
$ <strong class="userinput"><code>cat myfile.txt &gt; copy.txt</code></strong>         <em class="replaceable"><code>Direct file contents to another file</code></em>
$ <strong class="userinput"><code>cat myfile.txt &gt;&gt; myotherfile.txt</code></strong>    <em class="replaceable"><code>Append file contents to another file</code></em>
$ <strong class="userinput"><code>cat -s myfile.txt</code></strong>                    <em class="replaceable"><code>Discard multiple consecutive blank lines</code></em>
$ <strong class="userinput"><code>cat -n myfile.txt</code></strong>                    <em class="replaceable"><code>Show line numbers with output</code></em>
$ <strong class="userinput"><code>cat -b myfile.txt</code></strong>                    <em class="replaceable"><code>Show line numbers only on non-blank lines</code></em></pre><p>However, if your block of text is more than a few lines long, using <code class="literal">cat</code>
 by itself becomes impractical. That's when you need better tools to 
look at the beginning, the end, or page through the entire text.</p><p>To <span class="strong"><strong>view the top of a file</strong></span>, use <code class="literal">head</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>head myfile.txt</code></strong>
$ <strong class="userinput"><code>cat myfile.txt | head</code></strong></pre><p>Both of these command lines use the <code class="literal">head</code>
 command to output the top 10 lines of the file. You can specify the 
line count as a parameter to display any number of lines from the 
beginning of a file. For example:</p><pre class="programlisting">$ <strong class="userinput"><code>head -n 50 myfile.txt</code></strong>       <em class="replaceable"><code>Show the first 50 lines of a file</code></em>
$ <strong class="userinput"><code>ps auwx | head -n 15</code></strong>        <em class="replaceable"><code>Show the first 15 lines of ps output</code></em></pre><p>This can also be done using this outdated (but shorter) syntax:</p><pre class="programlisting">$ <strong class="userinput"><code>head −50 myfile.txt</code></strong>
$ <strong class="userinput"><code>ps auwx | head −15</code></strong></pre><p>You can use the <code class="literal">tail</code> command in a similar way to <span class="strong"><strong>view the end of a file or command output</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>tail -n 15 myfile.txt</code></strong>           <em class="replaceable"><code>Display the last 15 lines in a file</code></em>
$ <strong class="userinput"><code>tail −15 myfile.txt</code></strong>             <em class="replaceable"><code>Display the last 15 lines in a file</code></em>
$ <strong class="userinput"><code>ps auwx | tail -n 15</code></strong>            <em class="replaceable"><code>Display the last 15 lines of ps output</code></em></pre><p>The <code class="literal">tail</code> command can also be used to <span class="strong"><strong>continuously watch the end of a file</strong></span>
 as the file is written to by another program. This is very useful for 
reading live log files when troubleshooting Apache, Sendmail, or many 
other system services:</p><pre class="programlisting"># <strong class="userinput"><code>tail -f /var/log/messages</code></strong>           <em class="replaceable"><code>Watch system messages live</code></em>
# <strong class="userinput"><code>tail -f /var/log/maillog</code></strong>            <em class="replaceable"><code>Watch mail server messages live</code></em>
# <strong class="userinput"><code>tail -f /var/log/auth.log</code></strong>           <em class="replaceable"><code>Watch login attempt messages live</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="paging_through_text"></a>Paging Through Text</h2></div></div></div><p>When you have a large chunk of text and need to get to more than just its beginning or end, you need a tool to <span class="strong"><strong>page through the text</strong></span>. The original UNIX system pager was the <code class="literal">more</code> command:<a id="IDX-CHP-5-0550" class="indexterm"></a><a id="IDX-CHP-5-0551" class="indexterm"></a><a id="IDX-CHP-5-0552" class="indexterm"></a><a id="IDX-CHP-5-0553" class="indexterm"></a><a id="IDX-CHP-5-0554" class="indexterm"></a><a id="IDX-CHP-5-0555" class="indexterm"></a><a id="IDX-CHP-5-0556" class="indexterm"></a><a id="IDX-CHP-5-0557" class="indexterm"></a><a id="IDX-CHP-5-0558" class="indexterm"></a><a id="IDX-CHP-5-0559" class="indexterm"></a><a id="IDX-CHP-5-0560" class="indexterm"></a><a id="IDX-CHP-5-0561" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ps auwx | more</code></strong>    <em class="replaceable"><code>Page through the output of ps (press spacebar)</code></em>
$ <strong class="userinput"><code>more myfile.txt</code></strong>   <em class="replaceable"><code>Page through the contents of a file</code></em></pre><p>However, <code class="literal">more</code> has some limitations. For example, in the line with <code class="literal">ps</code> above, <code class="literal">more</code> could not scroll up. The <code class="literal">less</code> command was created as a more powerful and user-friendly <code class="literal">more</code>. The common saying when <code class="literal">less</code> was introduced was: "What is <code class="literal">less</code>? <code class="literal">less</code> is more!" We recommend you no longer use <code class="literal">more</code>, and use <code class="literal">less</code> instead.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>The</em></span> <code class="literal">less</code> <span class="emphasis"><em>command
 has another benefit worth noting. Unlike text editors such as vi, it 
does not read the entire file when it starts. This results in faster 
start-up times when viewing large files</em></span>.</p></div><p>The less command can be used with the same syntax as more in the examples above:<a id="IDX-CHP-5-0562" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ps auwx | less</code></strong>             <em class="replaceable"><code>Page through the output of ps</code></em>
$ <strong class="userinput"><code>cat myfile.txt | less</code></strong>      <em class="replaceable"><code>Page through the contents of a file</code></em>
$ <strong class="userinput"><code>less myfile.txt</code></strong>            <em class="replaceable"><code>Page through a text file</code></em></pre><p>The <code class="literal">less</code> command enables you to <span class="strong"><strong>navigate</strong></span> using the up and down arrow keys, PageUp, PageDown, and the spacebar. If you are using <code class="literal">less</code> on a file (not standard input), press v to open the current file in <code class="literal">vi</code>. As in <code class="literal">vi, G</code> takes you to the end of the file. <code class="literal">F</code> takes you to the end of the file, and then scrolls the file as new input is added, similar to a <code class="literal">tail -f</code>.<a id="IDX-CHP-5-0563" class="indexterm"></a><a id="IDX-CHP-5-0564" class="indexterm"></a></p><p>As in <code class="literal">vi</code>, while viewing a file with <code class="literal">less</code>, you can <span class="strong"><strong>search for a string</strong></span>
 by pressing / (forward slash) followed by the string and Enter. To 
search for further occurrences, press / and Enter repeatedly. To search 
backwards, press ? followed by the search string and Enter.</p><p>To <span class="strong"><strong>scroll forward and back</strong></span> while using <code class="literal">less</code>, use the <code class="literal">f</code> and <code class="literal">b</code> keys, respectively. For example, <code class="literal">1Of</code> scrolls forward ten lines and <code class="literal">15b</code> scrolls back 15 lines. Type <span class="strong"><strong>d</strong></span> to scroll down half a screen and <span class="strong"><strong>u</strong></span> to scroll up half a screen.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="paginating_text_files_with_pr"></a>Paginating Text Files with pr</h2></div></div></div><p>The <code class="literal">pr</code>
 command provides a quick way to format a bunch of text into a form 
where it can be printed. This can be particularly useful if you want to 
print the results of some commands, without having to open up a word 
processor or text editor. With <code class="literal">pr</code>, you can <span class="strong"><strong>format text into pages with header information</strong></span> such as date, time, file name, and page number. Here is an example:<a id="IDX-CHP-5-0565" class="indexterm"></a><a id="IDX-CHP-5-0566" class="indexterm"></a><a id="IDX-CHP-5-0567" class="indexterm"></a><a id="IDX-CHP-5-0568" class="indexterm"></a><a id="IDX-CHP-5-0569" class="indexterm"></a><a id="IDX-CHP-5-0570" class="indexterm"></a><a id="IDX-CHP-5-0571" class="indexterm"></a><a id="IDX-CHP-5-0572" class="indexterm"></a><a id="IDX-CHP-5-0573" class="indexterm"></a><a id="IDX-CHP-5-0574" class="indexterm"></a><a id="IDX-CHP-5-0575" class="indexterm"></a><a id="IDX-CHP-5-0576" class="indexterm"></a><a id="IDX-CHP-5-0577" class="indexterm"></a><a id="IDX-CHP-5-0578" class="indexterm"></a><a id="IDX-CHP-5-0579" class="indexterm"></a><a id="IDX-CHP-5-0580" class="indexterm"></a><a id="IDX-CHP-5-0581" class="indexterm"></a><a id="IDX-CHP-5-0582" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ls /usr/ports | sort | pr −4 | less</code></strong>    <em class="replaceable"><code>Paginate ports directory in 4 cols</code></em></pre><p>In this example, the <code class="literal">ls</code> command lists the contents of the <code class="literal">/usr/ports</code> directory and pipes that list to the <code class="literal">sort</code> command, to be sorted alphabetically. Next, that list is piped to the <code class="literal">pr</code> command, which converts the single-column list into four columns (-4) and paginates it. Finally, the <code class="literal">less</code> command enables you to page through the text.</p><p>Instead of paging through the output, you can <span class="strong"><strong>send the output to a file or to a printer</strong></span>. Here are examples of that:</p><pre class="programlisting">$ <strong class="userinput"><code>ls /usr/ports | sort | pr −4 | less &gt; pkg.txt</code></strong>   <em class="replaceable"><code>Send pr output to a file</code></em>
$ <strong class="userinput"><code>ls /usr/ports | sort | pr −4 | less | lpr</code></strong>          <em class="replaceable"><code>Send pr output to printer</code></em></pre><p>Other <span class="strong"><strong>text manipulation</strong></span> you can do with the pr command includes double-spacing the text (<code class="literal">-d</code>), or offsetting the text a certain number of spaces from the left margin (for example, <code class="literal">-o 5</code> to indent five spaces from the left).<a id="IDX-CHP-5-0583" class="indexterm"></a><a id="IDX-CHP-5-0584" class="indexterm"></a></p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="searching_for_text_with_grep"></a>Searching for Text with grep</h2></div></div></div><p>The <code class="literal">grep</code> command comes in handy when you need to <span class="strong"><strong>perform more advanced string searches in a file</strong></span>. In fact, the phrase <span class="emphasis"><em>to grep</em></span> has actually entered the computer jargon as a verb, just as <span class="emphasis"><em>to Google</em></span> has entered the popular language. Here are examples of the <code class="literal">grep</code> command:<a id="IDX-CHP-5-0585" class="indexterm"></a><a id="IDX-CHP-5-0586" class="indexterm"></a><a id="IDX-CHP-5-0587" class="indexterm"></a><a id="IDX-CHP-5-0588" class="indexterm"></a><a id="IDX-CHP-5-0589" class="indexterm"></a><a id="IDX-CHP-5-0590" class="indexterm"></a><a id="IDX-CHP-5-0591" class="indexterm"></a><a id="IDX-CHP-5-0592" class="indexterm"></a><a id="IDX-CHP-5-0593" class="indexterm"></a><a id="IDX-CHP-5-0594" class="indexterm"></a><a id="IDX-CHP-5-0595" class="indexterm"></a><a id="IDX-CHP-5-0596" class="indexterm"></a><a id="IDX-CHP-5-0597" class="indexterm"></a><a id="IDX-CHP-5-0598" class="indexterm"></a><a id="IDX-CHP-5-0599" class="indexterm"></a><a id="IDX-CHP-5-0600" class="indexterm"></a><a id="IDX-CHP-5-0601" class="indexterm"></a><a id="IDX-CHP-5-0602" class="indexterm"></a><a id="IDX-CHP-5-0603" class="indexterm"></a><a id="IDX-CHP-5-0604" class="indexterm"></a><a id="IDX-CHP-5-0605" class="indexterm"></a><a id="IDX-CHP-5-0606" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>grep francois myfile.txt</code></strong>          <em class="replaceable"><code>Show lines containing francois</code></em>
# <strong class="userinput"><code>grep -i ftp /etc/services</code></strong>         <em class="replaceable"><code>Show lines containing FTP</code></em>
$ <strong class="userinput"><code>ps auwx | grep init</code></strong>               <em class="replaceable"><code>Show init lines from ps output</code></em>
$ <strong class="userinput"><code>ps auwx | grep "\[*\]"</code></strong>            <em class="replaceable"><code>Show bracketed commands</code></em>
$ <strong class="userinput"><code>dmesg | grep "[ ]ata\|^ata"</code></strong>       <em class="replaceable"><code>Show ata kernel device information</code></em></pre><p>These command lines have some particular uses, beyond being examples of the <code class="literal">grep</code> command. By searching <code class="literal">/etc/services</code> for <code class="literal">ftp</code> you can see port numbers associated with FTP services. Displaying bracketed commands that are output from the <code class="literal">ps</code> command is a way to see commands for which <code class="literal">ps</code>
 cannot display options. The last command checks the kernel buffer ring 
for any ATA device information, such as hard disks and CD-ROM drives.</p><p>The <code class="literal">grep</code> command can also <span class="strong"><strong>recursively search a few or a whole lot of files at the same time</strong></span>. The following command recursively searches (<code class="literal">-R</code>) files in the <code class="literal">/usr/local/etc</code> and <code class="literal">/etc</code> directories for the string <code class="literal">ftp</code> (<code class="literal">-i</code> for any case):</p><pre class="programlisting">$ <strong class="userinput"><code>grep -Ri ftp /usr/local/etc /etc | less</code></strong></pre><p>Add line numbers (<code class="literal">-n</code>) to your <code class="literal">grep</code> command to <span class="strong"><strong>find the exact lines</strong></span> where the search terms occur:</p><pre class="programlisting">$ <strong class="userinput"><code>grep -Rin ftp /etc /usr/local/etc | less</code></strong></pre><p>To colorize the searched term in the search results, add the <code class="literal">--color</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>grep --color -Rin ftp /etc/services | less</code></strong></pre><p>By default, in a multi-file search, the file name is displayed for each search result. Use the <code class="literal">-h</code> option to <span class="strong"><strong>disable the display of file names</strong></span>. This example searches for the string <code class="literal">relay</code> in the files <code class="literal">dmesg.today, dmesg.yesterday</code>, and so on:</p><pre class="programlisting"># <strong class="userinput"><code>grep -h acpi /var/log/dmesg*</code></strong></pre><p>If you want to <span class="strong"><strong>ignore case</strong></span> when you search messages, use the <code class="literal">-i</code> option:<a id="IDX-CHP-5-0607" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>grep -i audio /var/log/messages</code></strong>   <em class="replaceable"><code>Search file for audio (any case)</code></em></pre><p>To <span class="strong"><strong>display only the name of the file</strong></span> that includes the search term, add the <code class="literal">-l</code> option:</p><pre class="programlisting">$ <strong class="userinput"><code>grep -Ril FTP /etc</code></strong></pre><p>To <span class="strong"><strong>display all lines that do</strong></span> <em class="replaceable"><code>not</code></em> <span class="strong"><strong>match the string</strong></span>, add the <code class="literal">-v</code> option:</p><pre class="programlisting"># <strong class="userinput"><code>grep -v "#" /etc/ttys | less</code></strong> Show lines that don't contain comments</pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>When piping the output of</em></span> <code class="literal">ps</code> <span class="emphasis"><em>into</em></span> <code class="literal">grep</code>, <span class="emphasis"><em>here's a trick to prevent the</em></span> <code class="literal">grep</code> <span class="emphasis"><em>process from appearing in the</em></span> <code class="literal">grep</code> <span class="emphasis"><em>results:</em></span></p><pre class="programlisting"><em class="replaceable"><code>#</code></em> <strong class="userinput"><code>ps auwx | grep "[i]nit"</code></strong></pre></div><p><span class="strong"><strong>Checking Word Counts with wc</strong></span></p><p>There are times when you need to know the number of lines that match a search string. The <code class="literal">wc</code> command can be used to <span class="strong"><strong>count the lines</strong></span> that it receives. For example, the following command lists how many times a specific IP address appears in log files:</p><pre class="programlisting">$ <strong class="userinput"><code>grep 192.198.1.1 /var/log/* | wc -l</code></strong></pre><p>The <code class="literal">wc</code> command has other uses as well. By default, <code class="literal">wc</code> <span class="strong"><strong>prints the number of lines, words and bytes in a file</strong></span>:</p><pre class="programlisting">$ <strong class="userinput"><code>wc /usr/local/share/doc/jpeg/README</code></strong>  <em class="replaceable"><code>List counts for a single file</code></em>
     385   3006   19945   /usr/local/share/doc/README
$ <strong class="userinput"><code>wc /usr/local/share/doc/jpeg/*</code></strong>       <em class="replaceable"><code>List single counts/totals for many files</code></em>
     385   3006   19945   /usr/local/share/doc/README
     118    813    5364   /usr/local/share/doc/coderules.doc
     ...
    6658  52200  339141   total</pre><p><span class="strong"><strong>Sorting Output with sort</strong></span></p><p>It can also be useful to <span class="strong"><strong>sort the content of a file or the output of a command</strong></span>.
 This can be helpful in bringing order to disorderly output. The 
following examples list the names of all software packages currently 
installed, grabs any with gnome in the name, and sorts the results in 
alphanumeric order (forward and reverse):</p><pre class="programlisting">$ <strong class="userinput"><code>pkg_info | grep gnome | sort</code></strong>       <em class="replaceable"><code>Sort in alphanumeric order</code></em>
$ <strong class="userinput"><code>pkg_info | grep gnome | sort -r</code></strong>    <em class="replaceable"><code>Sort in reverse alphanumeric order</code></em></pre><p>The following command <span class="strong"><strong>sorts processes based on descending memory usage</strong></span> (fourth field of <code class="literal">ps</code> output). The <code class="literal">-k</code>
 option specifies the key field to use for sorting. 4, 4 indicates that 
the fourth field and only the fourth field is a key field.<a id="IDX-CHP-5-0608" class="indexterm"></a><a id="IDX-CHP-5-0609" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ps auwx | sort -r -k 4, 4</code></strong></pre><p>The following command line <span class="strong"><strong>sorts loaded kernel modules in increasing size order</strong></span>. The <code class="literal">n</code> option tells <code class="literal">sort</code> to treat the second field as a number and not a string:<a id="IDX-CHP-5-0610" class="indexterm"></a></p><pre class="programlisting"># <strong class="userinput"><code>kldstat | sort -k 2,2n</code></strong></pre><p><span class="strong"><strong>Finding Text in Binaries with Strings</strong></span></p><p>Sometimes
 you need to read the ASCII text that is inside a binary file. 
Occasionally, you can learn a lot about an executable that way. For 
those occurrences, use <code class="literal">strings</code> to <span class="strong"><strong>extract all the human-readable ASCII text</strong></span>. Here are some examples:</p><pre class="programlisting">$ <strong class="userinput"><code>strings /bin/ls | grep -i libc</code></strong>  <em class="replaceable"><code>Find occurrences of libc in ls</code></em>
$ <strong class="userinput"><code>cat /bin/ls | strings</code></strong>           <em class="replaceable"><code>List all ASCII text in ls</code></em>
$ <strong class="userinput"><code>strings /bin/ls</code></strong>                 <em class="replaceable"><code>List all ASCII text in ls</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="replacing_text_with_sed"></a>Replacing Text with sed</h2></div></div></div><p>Finding text within a file is sometimes the first step towards replacing text. Editing streams of text is done using the <code class="literal">sed</code> command. The <code class="literal">sed</code> command is actually a fullblown scripting language. For the examples in this chapter, we cover basic text replacement with the <code class="literal">sed</code> command.<a id="IDX-CHP-5-0611" class="indexterm"></a><a id="IDX-CHP-5-0612" class="indexterm"></a><a id="IDX-CHP-5-0613" class="indexterm"></a><a id="IDX-CHP-5-0614" class="indexterm"></a><a id="IDX-CHP-5-0615" class="indexterm"></a><a id="IDX-CHP-5-0616" class="indexterm"></a><a id="IDX-CHP-5-0617" class="indexterm"></a><a id="IDX-CHP-5-0618" class="indexterm"></a><a id="IDX-CHP-5-0619" class="indexterm"></a><a id="IDX-CHP-5-0620" class="indexterm"></a><a id="IDX-CHP-5-0621" class="indexterm"></a><a id="IDX-CHP-5-0622" class="indexterm"></a></p><p>If you are familiar with text replacement commands in vi, <code class="literal">sed</code> has some similarities. In the following example, you would <span class="strong"><strong>replace only the first occurrence per line</strong></span> of <span class="emphasis"><em>francois</em></span> with <span class="emphasis"><em>chris</em></span>. Here, <code class="literal">sed</code> takes its input from a pipe, while sending its output to stdout (your screen). The original file itself is not changed:</p><pre class="programlisting">$ <strong class="userinput"><code>cat myfile.txt | sed s/francois/chris/</code></strong></pre><p>Adding a <code class="literal">g</code> to the end of the substitution line, as in the following command, causes every occurrence of <span class="emphasis"><em>francois</em></span> to be changed to <span class="emphasis"><em>chris</em></span>. Also, in the following example, input is directed from the file <code class="literal">myfile.txt</code> and output is directed to <code class="literal">mynewfile.txt</code>:</p><pre class="programlisting">$ <strong class="userinput"><code>sed s/francois/chris/g &lt; myfile.txt &gt; mynewfile.txt</code></strong></pre><p>The next example replaces the first occurrences of <code class="literal">myname</code> on each line in the <code class="literal">/etc/hosts</code> file with <code class="literal">yourname</code>. The output is directed to the <code class="literal">/tmp/hosts</code> file.</p><pre class="programlisting">$ <strong class="userinput"><code>sed 's/myname/yourname/' &lt; /etc/hosts &lt; /tmp/hosts</code></strong></pre><p>Although the forward slash is the <code class="literal">sed</code> command's default delimiter, you can <span class="strong"><strong>change the delimiter</strong></span>
 to any other character of your choice. Changing the delimiter can make 
your life easier when the string contains slashes. For example, the 
previous command line that contains a path could be replaced with either
 of the following commands:</p><pre class="programlisting">$ <strong class="userinput"><code>sed 's-/nsswitch.conf-/nsswitch.conf and stuff-' &lt; /etc/hosts | grep nss</code></strong>
$ <strong class="userinput"><code>sed 'sD/termios.hD/termios.h and stuffD' &lt; /etc/gettytab | grep termios</code></strong></pre><p>In the first line shown, a dash (-) is used as the delimiter. In the second case, the letter D is the delimiter.</p><p>The <code class="literal">sed</code> command can <span class="strong"><strong>run multiple substitutions at once</strong></span>, by preceding each one with <code class="literal">-e</code>. Here, in the text streaming from <code class="literal">myfile.txt</code>, all occurrences of <span class="emphasis"><em>francois</em></span> are changed to <span class="emphasis"><em>FRANCOIS</em></span> and occurrences of <span class="emphasis"><em>chris</em></span> are changed to <span class="emphasis"><em>CHRIS:</em></span><a id="IDX-CHP-5-0623" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>sed -e s/francois/FRANCOIS/g -e s/chris/CHRIS/g &lt; myfile.txt</code></strong></pre><p>You can use <code class="literal">sed</code> to <span class="strong"><strong>add newline characters to a stream of text</strong></span>. The following example is done from the <code class="literal">bash</code> shell. Where <code class="literal">Enter</code> appears, press the Enter key. The &gt; is on the second line and is generated by <code class="literal">bash</code>, not typed in.<a id="IDX-CHP-5-0624" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>echo aaabccc | sed 's/b/\</code></strong> <em class="replaceable"><code>Enter</code></em>
&gt; /'
aaa
ccc</pre><p>The trick just shown does not work on the left side of the <code class="literal">sed</code> substitution command. When you need to substitute newline characters, it's easier to use the <code class="literal">tr</code> command.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="translate_or_remove_characters_with_tr"></a>Translate or Remove Characters with tr</h2></div></div></div><p>The <code class="literal">tr</code> command is an easy way to <span class="strong"><strong>do simple character translations on the fly</strong></span>.
 In the following example, new lines are replaced with spaces, so all 
the files listed from the current directory are output on one line:<a id="IDX-CHP-5-0625" class="indexterm"></a><a id="IDX-CHP-5-0626" class="indexterm"></a><a id="IDX-CHP-5-0627" class="indexterm"></a><a id="IDX-CHP-5-0628" class="indexterm"></a><a id="IDX-CHP-5-0629" class="indexterm"></a><a id="IDX-CHP-5-0630" class="indexterm"></a><a id="IDX-CHP-5-0631" class="indexterm"></a><a id="IDX-CHP-5-0632" class="indexterm"></a><a id="IDX-CHP-5-0633" class="indexterm"></a><a id="IDX-CHP-5-0634" class="indexterm"></a><a id="IDX-CHP-5-0635" class="indexterm"></a><a id="IDX-CHP-5-0636" class="indexterm"></a><a id="IDX-CHP-5-0637" class="indexterm"></a><a id="IDX-CHP-5-0638" class="indexterm"></a><a id="IDX-CHP-5-0639" class="indexterm"></a><a id="IDX-CHP-5-0640" class="indexterm"></a><a id="IDX-CHP-5-0641" class="indexterm"></a><a id="IDX-CHP-5-0642" class="indexterm"></a><a id="IDX-CHP-5-0643" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ls | tr '\n' ' '</code></strong>             Replace newline characters with spaces</pre><p>The <code class="literal">tr</code> command can be used to <span class="strong"><strong>replace one character with another</strong></span>, but does not work with strings as <code class="literal">sed</code> does. The following command replaces all instances of the lowercase letter <code class="literal">f</code> with a capital <code class="literal">F</code>.</p><pre class="programlisting">$ <strong class="userinput"><code>tr f F &lt; myfile.txt</code></strong>        Replace every f in the file with F</pre><p>You can also use the <code class="literal">tr</code> command to simply <span class="strong"><strong>delete characters</strong></span>. Here are two examples:<a id="IDX-CHP-5-0644" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ls | tr -d '\n'</code></strong>             Delete new lines (resulting in one line)
$ <strong class="userinput"><code>tr -d f &lt; myfile.txt</code></strong>     Delete every letter f from the file</pre><p>The <code class="literal">tr</code> command can do some nifty tricks when you <span class="strong"><strong>specify ranges of characters</strong></span> to work on. Here's an example of capitalizing lowercase letters to uppercase letters:</p><pre class="programlisting">$ <strong class="userinput"><code>echo chris | tr a-z A-Z</code></strong>       <em class="replaceable"><code>Translate chris into CHRIS</code></em>
CHRIS</pre><p>The same result can be obtained with the following syntax:</p><pre class="programlisting">$ <strong class="userinput"><code>echo chris | tr '[:lower:]' '[:upper:]'</code></strong>    <em class="replaceable"><code>Translate chris into CHRIS</code></em></pre></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="checking_differences_between_two_files_w"></a>Checking Differences Between Two Files with diff</h2></div></div></div><p>When you have two versions of a file, it can be useful to <span class="strong"><strong>know the differences between the two files</strong></span>.
 For example, when changing a configuration file, people often leave a 
copy of the original configuration file. When that occurs, you can use 
the <code class="literal">diff</code> command to discover which lines 
differ between your new configuration and the original configuration, in
 order to see what you have done. For example:<a id="IDX-CHP-5-0645" class="indexterm"></a><a id="IDX-CHP-5-0646" class="indexterm"></a><a id="IDX-CHP-5-0647" class="indexterm"></a><a id="IDX-CHP-5-0648" class="indexterm"></a><a id="IDX-CHP-5-0649" class="indexterm"></a><a id="IDX-CHP-5-0650" class="indexterm"></a><a id="IDX-CHP-5-0651" class="indexterm"></a><a id="IDX-CHP-5-0652" class="indexterm"></a><a id="IDX-CHP-5-0653" class="indexterm"></a><a id="IDX-CHP-5-0654" class="indexterm"></a><a id="IDX-CHP-5-0655" class="indexterm"></a><a id="IDX-CHP-5-0656" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>cp /etc/sysctl.conf /etc/sysctl.conf.backup</code></strong>
<em class="replaceable"><code>Make some changes to the sysctl.conf file</code></em>
$ <strong class="userinput"><code>diff /etc/sysctl.conf /etc/sysctl.conf.backup</code></strong></pre><p>You can change the output of <code class="literal">diff</code> to what is known as <span class="emphasis"><em>unified format</em></span>.
 Unified format can be easier to read by human beings. It adds three 
lines of context before and after each block of changed lines that it 
reports, and then uses + and - to show the difference between the files.
 The following set of commands creates a file (<code class="literal">f1.txt</code>) containing a sequence of numbers (1–7), creates a file (<code class="literal">f2.txt</code>) with one of those numbers changed (using <code class="literal">sed</code>), and compares the two files using the <code class="literal">diff</code> command (type <code class="literal">pkg_add -r seq2</code> to get the seq2 command):</p><pre class="programlisting">$ <strong class="userinput"><code>seq2 -s 1 -e 7 &gt; fl.txt</code></strong>            <em class="replaceable"><code>Send a sequence of 7 number to f1.txt</code></em>
$ <strong class="userinput"><code>cat f1.txt</code></strong>                            <em class="replaceable"><code>Display contents of f1.txt</code></em>
1
2
3
4
5
6
7
$ <strong class="userinput"><code>sed s/4/FOUR/ &lt; f1.txt &gt; f2.txt</code></strong>    <em class="replaceable"><code>Change 4 to FOUR and send to f2.txt</code></em>
$ <strong class="userinput"><code>diff f1.txt f2.txt</code></strong>
4c4                                 <em class="replaceable"><code>Shows line 4 was changed in file</code></em>
&lt; 4
---
&gt; FOUR
$ <strong class="userinput"><code>diff -u f1.txt f2.txt</code></strong>             <em class="replaceable"><code>Display unified output of diff</code></em>
--- f1.txt 2007-09-07 18:26:06.000000000 −0500
+++ f2.txt 2007-09-07 18:26:39.000000000 −0500
@@ −1,7 +1,7 @@
1
2
3</pre><pre class="programlisting">−4
+FOUR
5
6
7</pre><p>The <code class="literal">diff -u</code> output just displayed adds information such as modification dates and times to the regular <code class="literal">diff</code> output. The <code class="literal">sdiff</code> command can be used to give you yet another view. The <code class="literal">sdiff</code> command can <span class="strong"><strong>merge the output of two</strong></span> files interactively as shown in the following output:</p><pre class="programlisting">$ <strong class="userinput"><code>sdiff f1.txt f2.txt</code></strong>
1                                                            1
2                                                            2
3                                                            3
4                                                          | FOUR
5                                                            5
6                                                            6
7                                                            7</pre><p>Another variation on the <code class="literal">diff</code> theme is <code class="literal">vimdiff</code>, which opens the two files side by side in vim and outlines the differences in color. (As root, type <code class="literal">pkg_add -r vim6</code> to install those commands.) Similarly <code class="literal">gvimdiff</code> opens the two files in gvim.</p><p>The output of <code class="literal">diff -u</code> can be fed into the <code class="literal">patch</code> command. The <code class="literal">patch</code> command takes an old file and a diff file as input and <span class="strong"><strong>outputs a patched file</strong></span>. Following on the example above, use the <code class="literal">diff</code> command between the two files to generate a patch and then apply the patch to the first file:</p><pre class="programlisting">$ <strong class="userinput"><code>diff -u f1.txt f2.txt &gt; patchfile.txt</code></strong>
$ <strong class="userinput"><code>patch f1.txt &lt; patchfile.txt</code></strong>
Hmm... Looks like a unified diff to me...
The text leading up to this was:
$ <strong class="userinput"><code>cat f1.txt</code></strong>
1
2
3
FOUR
5
6
7</pre><p>That is how many OSS developers (including kernel developers) distribute their code patches. The <code class="literal">patch</code> and <code class="literal">diff</code> can also be run on entire directory trees. However, that usage is outside the scope of this book.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="using_awk_and_cut_to_process_columns"></a>Using awk and cut to Process Columns</h2></div></div></div><p>Another massive text processing tool is the <code class="literal">awk</code> command. The <code class="literal">awk</code> command is a full-blown programming language. Although there is much more you can do with the <code class="literal">awk</code> command, the following examples show you a few tricks related to <span class="strong"><strong>extracting columns of text</strong></span>:<a id="IDX-CHP-5-0657" class="indexterm"></a><a id="IDX-CHP-5-0658" class="indexterm"></a><a id="IDX-CHP-5-0659" class="indexterm"></a><a id="IDX-CHP-5-0660" class="indexterm"></a><a id="IDX-CHP-5-0661" class="indexterm"></a><a id="IDX-CHP-5-0662" class="indexterm"></a><a id="IDX-CHP-5-0663" class="indexterm"></a><a id="IDX-CHP-5-0664" class="indexterm"></a><a id="IDX-CHP-5-0665" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>ps auwx | awk '{print $1,$!!}'</code></strong>              <em class="replaceable"><code>Show columns 1, 11 of ps</code></em>
$ <strong class="userinput"><code>ps auwx | awk '/francois/ {print $11}'</code></strong>      <em class="replaceable"><code>Show francois' processes</code></em>
$ <strong class="userinput"><code>ps auwx | grep francois | awk '{print $11}'</code></strong> <em class="replaceable"><code>Same as above</code></em></pre><p>The
 first example displays the contents of the first column (user name) and
 eleventh column (command name) from currently running processes output 
from the <code class="literal">ps</code> command (<code class="literal">ps auwx</code>). The next two commands produce the same output, with one using the <code class="literal">awk</code> command and the other using the <code class="literal">grep</code> command to find all processes owned by the user named <code class="literal">francois</code>. In each case, when processes owned by francois are found, column 11 (command name) is displayed for each of those processes.</p><p>By default, the <code class="literal">awk</code> command assumes the delimiter between columns is spaces. You can <span class="strong"><strong>specify a different delimiter</strong></span> with the <code class="literal">-F</code> option as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>awk -F: '{print $l/$5}' /etc/passwd</code></strong>  <em class="replaceable"><code>Use colon delimiter to print cols</code></em></pre><p>You can get similar results with the <code class="literal">cut</code> command. As with the previous <code class="literal">awk</code> example, we specify a colon (:) as the column delimiter to process information from the <code class="literal">/etc/passwd</code> file:</p><pre class="programlisting">$ <strong class="userinput"><code>cut -d: -f1/5 /etc/passwd</code></strong>               <em class="replaceable"><code>Use colon delimiter to print cols</code></em></pre><p>The <code class="literal">cut</code> command can also be <span class="strong"><strong>used with ranges of fields</strong></span>. The following command prints columns 1 thru 5 of the <code class="literal">/etc/passwd</code> file:</p><pre class="programlisting">$ <strong class="userinput"><code>cut -d: -f1-5 /etc/passwd</code></strong>              <em class="replaceable"><code>Show columns 1 through 5</code></em></pre><p>Instead of using a dash (-) to indicate a range of numbers, you can use it to <span class="strong"><strong>print all columns from a particular column number and above</strong></span>. The following command displays all columns from column 5 and above from the <code class="literal">/etc/passwd</code> file:</p><pre class="programlisting">$ <strong class="userinput"><code>cut -d: -f5- /etc/passwd</code></strong>              <em class="replaceable"><code>Show columns 5 and later</code></em></pre><p>We prefer to use the <code class="literal">awk</code> command when columns are separated by a varying number of spaces, such as the output of the <code class="literal">ps</code> command. And we prefer the <code class="literal">cut</code> command when dealing with files delimited by commas (,) or colons (:), such as the <code class="literal">/etc/passwd</code> file.</p></div><div class="sect2"><div class="titlepage"><div><div><h2 class="title"><a id="converting_text_files_to_different_forma"></a>Converting Text Files to Different Formats</h2></div></div></div><p>Text files in the UNIX world use a different end-of-line character (<code class="literal">\n</code>) than those used in the DOS/Windows world (<code class="literal">\r\n</code>). You can view these special characters in a text file with the <code class="literal">od</code> command:<a id="IDX-CHP-5-0666" class="indexterm"></a><a id="IDX-CHP-5-0667" class="indexterm"></a><a id="IDX-CHP-5-0668" class="indexterm"></a><a id="IDX-CHP-5-0669" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>cp /etc/hosts myfile.txt</code></strong>
$ <strong class="userinput"><code>od -c -t x1 myfile.txt</code></strong></pre><p>So they will appear properly when copied from one environment to the other, it is necessary to <span class="strong"><strong>convert the files</strong></span>. Here are some examples using the <code class="literal">unix2dos</code> and <code class="literal">dos2unix</code> commands (<code class="literal">pkg_add -r unix2dos</code>):</p><pre class="programlisting">$ <strong class="userinput"><code>unix2dos &lt; myfile.txt &gt; mydosfile.txt</code></strong>
$ <strong class="userinput"><code>cat mydosfile.txt | dos2unix &gt; myunixfile.txt</code></strong>
$ <strong class="userinput"><code>file mydosfile.txt myunixfile.txt</code></strong>
mydosfile.txt:   ASCII English text, with CRLF line terminators
myunixfile.txt:  ASCII English text</pre><p>The <code class="literal">unix2dos</code> example just shown above converts a BSD or UNIX plain text file (<code class="literal">myunixfile.txt</code>) to a DOS or Windows text file (<code class="literal">mydosfile.txt</code>). The <code class="literal">dos2unix</code> example does the opposite by converting a DOS/Windows file to a BSD/UNIX file. Both <code class="literal">dos2unix</code> and <code class="literal">unix2dos</code> are in the unix2dos package.</p></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id4"></a>Summary</h1></div></div></div><p>BSD
 and UNIX systems traditionally use plain text files for system 
configuration, documentation, output from commands, and many forms of 
stored information. As a result, many commands have been created to 
search, edit, and otherwise manipulate plain text files. Even with 
today's GUI interfaces, the ability to manipulate plain text files is 
critical to becoming a power BSD user.</p><p>This chapter explores some 
of the most popular commands for working with plain text files in BSD 
systems. Those commands include text editors (such as <code class="literal">vi, nano</code>, and <code class="literal">joe</code>), as well as commands that can edit streaming data (such as <code class="literal">sed</code> and <code class="literal">awk</code> commands). There are also commands sorting text (<code class="literal">sort</code>), counting text (<code class="literal">wc</code>), and translating characters in text (<code class="literal">tr</code>).</p></div>Chapter 5. Manipulating Text

IN THIS CHAPTER

Matching text with Regular Expressions

Editing text files with vi, JOE, or nano

Using graphical text editors

Listing text with cat, head, and tail

Paging text with less and more

Paginating text with pr

Searching for text with grep

Stream editing with sed, tr, cut, and awk

Finding differences in files with diff

Converting text files to different formats

With only a shell available on the first UNIX systems (on which BSD systems were based), using those systems meant dealing primarily with commands and plain text files. Documents, program code, configuration files, e-mail, and almost anything you created or configured was represented by text files. To work with those files, developers created many text manipulation tools.

Despite having graphical tools for working with text, most seasoned BSD users find command line tools to be more efficient and convenient. Text editors such as vi (vim), Emacs, JOE, nano, and Pico are available with most BSD distributions. Commands such as grep, sed, and awk can be used to find, and possibly change, pieces of information within text files.

This chapter explains how to use many popular commands for working with text files in BSD systems. It also explores some of the less common uses of text manipulation commands that you might find interesting.
Matching Text with Regular Expressions

Many of the tools for working with text enable you to use Regular Expressions, sometimes referred to as regex, to identify the text you are looking for based on some pattern. You can use these strings to find text within a text editor or use them with search commands to scan multiple files for the strings of text you want.

A RegEx search pattern can include a specific string of text (as in a word such as UNIX) or a location (such as end of a line or beginning of a word). It can also be specific (find just the word hello) or more inclusive (find any word beginning with h and ending with o).

[Appendix C](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apc.html) includes reference information for shell metacharacters that can be used in conjunction with Regular Expressions to do the exact kinds of matches you are looking for. This section shows examples of using Regular Expressions with several different tools you encounter throughout this chapter.

[Table 5-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html#matching_using_regular_expressions) shows some examples using basic Regular Expressions to match text strings.

Table 5-1. Matching Using Regular Expressions

Expression
	

Matches

a*
	

a, ab, abc, aecjejich

^a
	

Any "a" appearing at the beginning of a line

*a$
	

Any "a" appearing at the end of a line

a.c
	

3-character strings that begin with a and end with c

[bcf]at
	

bat, cat, or fat

[a-d]at
	

aat, bat, cat, dat, but not Aat, Bat, and so on

[A-D]at
	

Aat, Bat, Cat, Dat, but not aat, bat, and so on

1[3–5]7
	

137, 147, and 157

\tHello
	

A tab character preceding the word Hello

\.[tT][xX][Tt]
	

.txt, .TXT, .TxT or other case combinations

Many examples of Regular Expressions are used in examples throughout this chapter. Keep in mind that not every command that incorporates RegEx uses its features the same way.
Editing Text Files

There are many text editors in the BSD/UNIX world. The most common editor is vi, which can be found on virtually any UNIX system available today. That is why knowing how to at least make minor file edits in vi is a critical skill for any BSD administrator. One day, if you find yourself in a minimalist, foreign BSD, Linux, or other UNIX environment, trying to bring a server back online, vi is the tool that will almost always be there.

On FreeBSD, an improved version of vi is available called vim (install the vim6 package to get it). Vim (Vi IMproved) with the vim6 package will provide the most up-to-date, feature-rich, and user-friendly vi editor. For more details about using vi and vim, refer to [Appendix A](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html).

Traditionally, the other popular UNIX text editor has been Emacs and its more graphical variant, XEmacs. Emacs is a powerful multi-function tool that can also act as a mail/ news reader or shell, and perform other functions. Emacs is also known for its very complex series of keyboard shortcuts that require three arms to execute properly.

In the mid-1990s, Emacs was ahead of vi in terms of features. Now that Vim is widely available, both can provide all the text-editing features you'll ever need. If you are not already familiar with either vi or Emacs, we recommend you start by learning vi.

Many other command line and GUI text editors are available for BSD systems. Text-based editors that you may find to be simpler than vi and Emacs include JED, JOE, and nano. Start any of those editors by typing its command name, optionally followed by the file name you want to edit. The following sections offer some quick descriptions of how to use each of those editors.
Using the JOE Editor

If you have used classic word processors such as WordStar that worked with text files, you might be comfortable with the JOE editor. To use JOE, install the joe package (as root, type pkg_add -r joe). To use the spell checker in JOE, install the aspell package.

With JOE, instead of entering a command or text mode, you are always ready to type. To move around in the file, you can use control characters or the arrow keys. To open a text file for editing, just type joe and the file name or use some of the following options:

$ joe memo.txt                    Open memo.txt for editing
$ joe -wordwrap memo.txt          Turn on wordwrap while editing
$ joe -lmargin 5 -tab 5 memo.txt  Set left margin to 5 and tab to 5
$ joe +25 memo.txt                Begin editing on line 25

To add text, just begin typing. You can use keyboard shortcuts for many functions. Use arrow keys to move the cursor left, right, up, or down. Use the Delete key to delete text under the cursor or the Backspace key to erase text to the left of the cursor. Press Enter to add a line break. Press Ctrl+K+H to see the help screen. [Table 5-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html#control_keys_for_editing_with_joe) shows the most commonly used control keys for editing in JOE.

Table 5-2. Control Keys for Editing with JOE

Key Combo
	

Result

Cursor
	 

Ctrl+B
	

Left

Ctrl+P
	

Up

Ctrl+F
	

Right

Ctrl+N
	

Down

Ctrl+Z
	

Previous word

Ctrl+X
	

Next word

Search
	 

Ctrl+K+F
	

Find text

Ctrl+L
	

Find next

Block
	 

Ctrl+K+B
	

Begin

Ctrl+K+K
	

End

Ctrl+K+M
	

Move block

Ctrl+K+C
	

Copy block

Ctrl+K+W
	

Write block to file

Ctrl+K+Y
	

Delete block

Ctrl+K+/
	

Filter

Misc
	 

Ctrl+K+A
	

Center line

Ctrl+T
	

Options

Ctrl+R
	

Refresh

File
	 

Ctrl+K+E
	

Open new file to edit

Ctrl+K+R
	

Insert file at cursor

Ctrl+K+D
	

Save

Goto
	 

Ctrl+U
	

Previous screen

Ctrl+V
	

Next screen

Ctrl+A
	

Line beginning

Ctrl+E
	

End of line

Ctrl+K+U
	

Top of file

Ctrl+K+V
	

End of file

Ctrl+K+L
	

To line number

Delete
	 

Ctrl+D
	

Delete character

Ctrl+Y
	

Delete line

Ctrl+W
	

Delete word right

Ctrl+O
	

Delete word left

Ctrl+J
	

Delete line to right

Ctrl+-
	

Undo

Ctrl+6
	

Redo

Exit
	 

Ctrl+K+X
	

Save and quit

Ctrl+C
	

Abort

Ctrl+K+Z
	

Shell

Spell
	 

Ctrl+[+N
	

Word (install the proper spelling dictionary for this to work)

Ctrl+[+1
	

File (install the proper spelling dictionary for this to work)
Using the Pico and Nano Editors

Pico is a popular, very small text editor, distributed as part of the Pine e-mail client. Although Pico is free, it is not truly open source. Therefore, some BSD distributions don't offer Pico (although FreeBSD does offer Pico: pkg_add -r pico). As an alternative to Pico, you can use an open source clone of Pico called nano (n ano's ano ther editor). This section describes the nano editor (pkg_add -r nano).

Nano (represented by the nano command) is a compact text editor that runs from the shell, but is screen-oriented (owing to the fact that it is based on the curses library). Nano is popular with those who formerly used the Pine e-mail client because nano's editing features are the same as those used by Pine's Pico editor. On the rare occasion that you don't have the vi editor available on a BSD or Linux system (for example, vi isn't available when you are installing a minimal Gentoo Linux), nano may be available. On FreeBSD, nano is part of the nano package and relies on the aspell package for spell checking.

As with the JOE editor, instead of having command and typing modes, you can just begin typing. To open a text file for editing, just type nano and the file name or use some of the following options:

$ nano memo.txt          Open memo.txt for editing
$ nano -B memo.txt       When saving, backup previous to ~. filename
$ nano -m memo.txt       Turn on mouse to move cursor (if supported)
$ nano +83 memo.txt      Begin editing on line 83

As with JOE, to add text, just begin typing. Use arrow keys to move the cursor left, right, up, or down. Use the Delete key to delete text under the cursor or the Backspace to erase text to the left of the cursor. Press Enter to add a line break. Press Ctrl+G to read help text. [Table 5-3](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html#control_keys_for_editing_with_nano) shows the control codes for nano that are described on the help screen.

Table 5-3. Control Keys for Editing with nano

Control Code
	

Function Key
	

Description

Ctrl+G
	

F1
	

Show help text (Press Ctrl+X to exit help)

Ctrl+X
	

F2
	

Exit nano (or close current file buffer)

Ctrl+O
	

F3
	

Save current file

Ctrl+J
	

F4
	

Justify current text in current paragraph

Ctrl+R
	

F5
	

Insert a file into current file

Ctrl+W
	

F6
	

Search for text

Ctrl+Y
	

F7
	

Go to the previous screen

Ctrl+V
	

F8
	

Go to the next screen

Ctrl+K
	

F9
	

Cut (and store) the current line or marked text

Ctrl+U
	

F10
	

Uncut (paste) previously cut line into file

Ctrl+C
	

F11
	

Display current cursor position

Ctrl+T
	

F12
	

Start spell checking

Ctrl+_
	 	

Go to selected line and column numbers

Ctrl+\
	 	

Search and replace text

Ctrl+6
	 	

Mark text, starting at cursor (Ctrl+6 to unset mark)

Ctrl+F
	 	

Go forward one character

Ctrl+B
	 	

Go back one character

Ctrl+Space
	 	

Go forward one word

Alt+Space
	 	

Go backward one word

Ctrl+P
	 	

Go to previous line

Ctrl+N
	 	

Go to next line

Ctrl+A
	 	

Go to beginning of the current line

Ctrl+E
	 	

Go to end of the current line

Alt+9
	 	

Go to beginning of current paragraph

Alt+0
	 	

Go to end of current paragraph

Alt+\
	 	

Go to first line of the file

Alt+/
	 	

Go to last line of the file

Alt+]
	 	

Go to bracket matching current bracket

Alt+=
	 	

Scroll down one line

Alt+-
	 	

Scroll down up line
Graphical Text Editors

Just because you are editing text doesn't mean you have to use a text-based editor. One advantage of using a graphical text editor is that you can use a mouse to select menus, highlight text, cut and copy text, or run special plug-ins.

You can expect to have the GNOME text editor (gedit) if your BSD system has the GNOME desktop installed. Features in gedit enable you to check spelling, list document statistics, change display fonts and colors, and print your documents. The KDE desktop also has its own KDE text editor (kedit in the kdeutils package). It includes similar features to the GNOME text editor, along with a few extras, such as the ability to send the current document with kmail or another user-configurable KDE Component.

Vim itself comes with an X GUI version. It is launched with the gvim command, which is part of the vim6 package. If you'd like to turn GUI Vim into a more user-friendly text editor, you can install Cream (pkg_add -r cream).

Other text editors you can install include nedit (with features for using macros and executing shell commands) and leafpad (which is similar to the Windows Notepad text editor). The Scribes text editor (scribes) includes some advanced features for automatic correction, replacement, indentation, and word completion.
Listing, Sorting, and Changing Text

Instead of just editing a single text file, you can use a variety of BSD commands to display, search, and manipulate the contents of one or more text files at a time.
Listing Text Files

The most basic method to display the content of a text file is with the cat command. The cat command concatenates (in other words, outputs as a string of characters) the contents of a text file to your display (by default). You can then use different shell metacharacters to direct the contents of that file in different ways. For example:

$ cat myfile.txt                       Send entire file to the screen
$ cat myfile.txt > copy.txt         Direct file contents to another file
$ cat myfile.txt >> myotherfile.txt    Append file contents to another file
$ cat -s myfile.txt                    Discard multiple consecutive blank lines
$ cat -n myfile.txt                    Show line numbers with output
$ cat -b myfile.txt                    Show line numbers only on non-blank lines

However, if your block of text is more than a few lines long, using cat by itself becomes impractical. That's when you need better tools to look at the beginning, the end, or page through the entire text.

To view the top of a file, use head:

$ head myfile.txt
$ cat myfile.txt | head

Both of these command lines use the head command to output the top 10 lines of the file. You can specify the line count as a parameter to display any number of lines from the beginning of a file. For example:

$ head -n 50 myfile.txt       Show the first 50 lines of a file
$ ps auwx | head -n 15        Show the first 15 lines of ps output

This can also be done using this outdated (but shorter) syntax:

$ head −50 myfile.txt
$ ps auwx | head −15

You can use the tail command in a similar way to view the end of a file or command output:

$ tail -n 15 myfile.txt           Display the last 15 lines in a file
$ tail −15 myfile.txt             Display the last 15 lines in a file
$ ps auwx | tail -n 15            Display the last 15 lines of ps output

The tail command can also be used to continuously watch the end of a file as the file is written to by another program. This is very useful for reading live log files when troubleshooting Apache, Sendmail, or many other system services:

# tail -f /var/log/messages           Watch system messages live
# tail -f /var/log/maillog            Watch mail server messages live
# tail -f /var/log/auth.log           Watch login attempt messages live

Paging Through Text

When you have a large chunk of text and need to get to more than just its beginning or end, you need a tool to page through the text. The original UNIX system pager was the more command:

$ ps auwx | more    Page through the output of ps (press spacebar)
$ more myfile.txt   Page through the contents of a file

However, more has some limitations. For example, in the line with ps above, more could not scroll up. The less command was created as a more powerful and user-friendly more. The common saying when less was introduced was: "What is less? less is more!" We recommend you no longer use more, and use less instead.
Note

The less command has another benefit worth noting. Unlike text editors such as vi, it does not read the entire file when it starts. This results in faster start-up times when viewing large files.

The less command can be used with the same syntax as more in the examples above:

$ ps auwx | less             Page through the output of ps
$ cat myfile.txt | less      Page through the contents of a file
$ less myfile.txt            Page through a text file

The less command enables you to navigate using the up and down arrow keys, PageUp, PageDown, and the spacebar. If you are using less on a file (not standard input), press v to open the current file in vi. As in vi, G takes you to the end of the file. F takes you to the end of the file, and then scrolls the file as new input is added, similar to a tail -f.

As in vi, while viewing a file with less, you can search for a string by pressing / (forward slash) followed by the string and Enter. To search for further occurrences, press / and Enter repeatedly. To search backwards, press ? followed by the search string and Enter.

To scroll forward and back while using less, use the f and b keys, respectively. For example, 1Of scrolls forward ten lines and 15b scrolls back 15 lines. Type d to scroll down half a screen and u to scroll up half a screen.
Paginating Text Files with pr

The pr command provides a quick way to format a bunch of text into a form where it can be printed. This can be particularly useful if you want to print the results of some commands, without having to open up a word processor or text editor. With pr, you can format text into pages with header information such as date, time, file name, and page number. Here is an example:

$ ls /usr/ports | sort | pr −4 | less    Paginate ports directory in 4 cols

In this example, the ls command lists the contents of the /usr/ports directory and pipes that list to the sort command, to be sorted alphabetically. Next, that list is piped to the pr command, which converts the single-column list into four columns (-4) and paginates it. Finally, the less command enables you to page through the text.

Instead of paging through the output, you can send the output to a file or to a printer. Here are examples of that:

$ ls /usr/ports | sort | pr −4 | less > pkg.txt   Send pr output to a file
$ ls /usr/ports | sort | pr −4 | less | lpr          Send pr output to printer

Other text manipulation you can do with the pr command includes double-spacing the text (-d), or offsetting the text a certain number of spaces from the left margin (for example, -o 5 to indent five spaces from the left).
Searching for Text with grep

The grep command comes in handy when you need to perform more advanced string searches in a file. In fact, the phrase to grep has actually entered the computer jargon as a verb, just as to Google has entered the popular language. Here are examples of the grep command:

$ grep francois myfile.txt          Show lines containing francois
# grep -i ftp /etc/services         Show lines containing FTP
$ ps auwx | grep init               Show init lines from ps output
$ ps auwx | grep "\[*\]"            Show bracketed commands
$ dmesg | grep "[ ]ata\|^ata"       Show ata kernel device information

These command lines have some particular uses, beyond being examples of the grep command. By searching /etc/services for ftp you can see port numbers associated with FTP services. Displaying bracketed commands that are output from the ps command is a way to see commands for which ps cannot display options. The last command checks the kernel buffer ring for any ATA device information, such as hard disks and CD-ROM drives.

The grep command can also recursively search a few or a whole lot of files at the same time. The following command recursively searches (-R) files in the /usr/local/etc and /etc directories for the string ftp (-i for any case):

$ grep -Ri ftp /usr/local/etc /etc | less

Add line numbers (-n) to your grep command to find the exact lines where the search terms occur:

$ grep -Rin ftp /etc /usr/local/etc | less

To colorize the searched term in the search results, add the --color option:

# grep --color -Rin ftp /etc/services | less

By default, in a multi-file search, the file name is displayed for each search result. Use the -h option to disable the display of file names. This example searches for the string relay in the files dmesg.today, dmesg.yesterday, and so on:

# grep -h acpi /var/log/dmesg*

If you want to ignore case when you search messages, use the -i option:

# grep -i audio /var/log/messages   Search file for audio (any case)

To display only the name of the file that includes the search term, add the -l option:

$ grep -Ril FTP /etc

To display all lines that do not match the string, add the -v option:

# grep -v "#" /etc/ttys | less Show lines that don't contain comments

Note

When piping the output of ps into grep, here's a trick to prevent the grep process from appearing in the grep results:

# ps auwx | grep "[i]nit"

Checking Word Counts with wc

There are times when you need to know the number of lines that match a search string. The wc command can be used to count the lines that it receives. For example, the following command lists how many times a specific IP address appears in log files:

$ grep 192.198.1.1 /var/log/* | wc -l

The wc command has other uses as well. By default, wc prints the number of lines, words and bytes in a file:

$ wc /usr/local/share/doc/jpeg/README  List counts for a single file
     385   3006   19945   /usr/local/share/doc/README
$ wc /usr/local/share/doc/jpeg/*       List single counts/totals for many files
     385   3006   19945   /usr/local/share/doc/README
     118    813    5364   /usr/local/share/doc/coderules.doc
     ...
    6658  52200  339141   total

Sorting Output with sort

It can also be useful to sort the content of a file or the output of a command. This can be helpful in bringing order to disorderly output. The following examples list the names of all software packages currently installed, grabs any with gnome in the name, and sorts the results in alphanumeric order (forward and reverse):

$ pkg_info | grep gnome | sort       Sort in alphanumeric order
$ pkg_info | grep gnome | sort -r    Sort in reverse alphanumeric order

The following command sorts processes based on descending memory usage (fourth field of ps output). The -k option specifies the key field to use for sorting. 4, 4 indicates that the fourth field and only the fourth field is a key field.

$ ps auwx | sort -r -k 4, 4

The following command line sorts loaded kernel modules in increasing size order. The n option tells sort to treat the second field as a number and not a string:

# kldstat | sort -k 2,2n

Finding Text in Binaries with Strings

Sometimes you need to read the ASCII text that is inside a binary file. Occasionally, you can learn a lot about an executable that way. For those occurrences, use strings to extract all the human-readable ASCII text. Here are some examples:

$ strings /bin/ls | grep -i libc  Find occurrences of libc in ls
$ cat /bin/ls | strings           List all ASCII text in ls
$ strings /bin/ls                 List all ASCII text in ls

Replacing Text with sed

Finding text within a file is sometimes the first step towards replacing text. Editing streams of text is done using the sed command. The sed command is actually a fullblown scripting language. For the examples in this chapter, we cover basic text replacement with the sed command.

If you are familiar with text replacement commands in vi, sed has some similarities. In the following example, you would replace only the first occurrence per line of francois with chris. Here, sed takes its input from a pipe, while sending its output to stdout (your screen). The original file itself is not changed:

$ cat myfile.txt | sed s/francois/chris/

Adding a g to the end of the substitution line, as in the following command, causes every occurrence of francois to be changed to chris. Also, in the following example, input is directed from the file myfile.txt and output is directed to mynewfile.txt:

$ sed s/francois/chris/g < myfile.txt > mynewfile.txt

The next example replaces the first occurrences of myname on each line in the /etc/hosts file with yourname. The output is directed to the /tmp/hosts file.

$ sed 's/myname/yourname/' < /etc/hosts < /tmp/hosts

Although the forward slash is the sed command's default delimiter, you can change the delimiter to any other character of your choice. Changing the delimiter can make your life easier when the string contains slashes. For example, the previous command line that contains a path could be replaced with either of the following commands:

$ sed 's-/nsswitch.conf-/nsswitch.conf and stuff-' < /etc/hosts | grep nss
$ sed 'sD/termios.hD/termios.h and stuffD' < /etc/gettytab | grep termios

In the first line shown, a dash (-) is used as the delimiter. In the second case, the letter D is the delimiter.

The sed command can run multiple substitutions at once, by preceding each one with -e. Here, in the text streaming from myfile.txt, all occurrences of francois are changed to FRANCOIS and occurrences of chris are changed to CHRIS:

$ sed -e s/francois/FRANCOIS/g -e s/chris/CHRIS/g < myfile.txt

You can use sed to add newline characters to a stream of text. The following example is done from the bash shell. Where Enter appears, press the Enter key. The > is on the second line and is generated by bash, not typed in.

$ echo aaabccc | sed 's/b/\ Enter
> /'
aaa
ccc

The trick just shown does not work on the left side of the sed substitution command. When you need to substitute newline characters, it's easier to use the tr command.
Translate or Remove Characters with tr

The tr command is an easy way to do simple character translations on the fly. In the following example, new lines are replaced with spaces, so all the files listed from the current directory are output on one line:

$ ls | tr '\n' ' '             Replace newline characters with spaces

The tr command can be used to replace one character with another, but does not work with strings as sed does. The following command replaces all instances of the lowercase letter f with a capital F.

$ tr f F < myfile.txt        Replace every f in the file with F

You can also use the tr command to simply delete characters. Here are two examples:

$ ls | tr -d '\n'             Delete new lines (resulting in one line)
$ tr -d f < myfile.txt     Delete every letter f from the file

The tr command can do some nifty tricks when you specify ranges of characters to work on. Here's an example of capitalizing lowercase letters to uppercase letters:

$ echo chris | tr a-z A-Z       Translate chris into CHRIS
CHRIS

The same result can be obtained with the following syntax:

$ echo chris | tr '[:lower:]' '[:upper:]'    Translate chris into CHRIS

Checking Differences Between Two Files with diff

When you have two versions of a file, it can be useful to know the differences between the two files. For example, when changing a configuration file, people often leave a copy of the original configuration file. When that occurs, you can use the diff command to discover which lines differ between your new configuration and the original configuration, in order to see what you have done. For example:

$ cp /etc/sysctl.conf /etc/sysctl.conf.backup
Make some changes to the sysctl.conf file
$ diff /etc/sysctl.conf /etc/sysctl.conf.backup

You can change the output of diff to what is known as unified format. Unified format can be easier to read by human beings. It adds three lines of context before and after each block of changed lines that it reports, and then uses + and - to show the difference between the files. The following set of commands creates a file (f1.txt) containing a sequence of numbers (1–7), creates a file (f2.txt) with one of those numbers changed (using sed), and compares the two files using the diff command (type pkg_add -r seq2 to get the seq2 command):

$ seq2 -s 1 -e 7 > fl.txt            Send a sequence of 7 number to f1.txt
$ cat f1.txt                            Display contents of f1.txt
1
2
3
4
5
6
7
$ sed s/4/FOUR/ < f1.txt > f2.txt    Change 4 to FOUR and send to f2.txt
$ diff f1.txt f2.txt
4c4                                 Shows line 4 was changed in file
< 4
---
> FOUR
$ diff -u f1.txt f2.txt             Display unified output of diff
--- f1.txt 2007-09-07 18:26:06.000000000 −0500
+++ f2.txt 2007-09-07 18:26:39.000000000 −0500
@@ −1,7 +1,7 @@
1
2
3

−4
+FOUR
5
6
7

The diff -u output just displayed adds information such as modification dates and times to the regular diff output. The sdiff command can be used to give you yet another view. The sdiff command can merge the output of two files interactively as shown in the following output:

$ sdiff f1.txt f2.txt
1                                                            1
2                                                            2
3                                                            3
4                                                          | FOUR
5                                                            5
6                                                            6
7                                                            7

Another variation on the diff theme is vimdiff, which opens the two files side by side in vim and outlines the differences in color. (As root, type pkg_add -r vim6 to install those commands.) Similarly gvimdiff opens the two files in gvim.

The output of diff -u can be fed into the patch command. The patch command takes an old file and a diff file as input and outputs a patched file. Following on the example above, use the diff command between the two files to generate a patch and then apply the patch to the first file:

$ diff -u f1.txt f2.txt > patchfile.txt
$ patch f1.txt < patchfile.txt
Hmm... Looks like a unified diff to me...
The text leading up to this was:
$ cat f1.txt
1
2
3
FOUR
5
6
7

That is how many OSS developers (including kernel developers) distribute their code patches. The patch and diff can also be run on entire directory trees. However, that usage is outside the scope of this book.
Using awk and cut to Process Columns

Another massive text processing tool is the awk command. The awk command is a full-blown programming language. Although there is much more you can do with the awk command, the following examples show you a few tricks related to extracting columns of text:

$ ps auwx | awk '{print $1,$!!}'              Show columns 1, 11 of ps
$ ps auwx | awk '/francois/ {print $11}'      Show francois' processes
$ ps auwx | grep francois | awk '{print $11}' Same as above

The first example displays the contents of the first column (user name) and eleventh column (command name) from currently running processes output from the ps command (ps auwx). The next two commands produce the same output, with one using the awk command and the other using the grep command to find all processes owned by the user named francois. In each case, when processes owned by francois are found, column 11 (command name) is displayed for each of those processes.

By default, the awk command assumes the delimiter between columns is spaces. You can specify a different delimiter with the -F option as follows:

$ awk -F: '{print $l/$5}' /etc/passwd  Use colon delimiter to print cols

You can get similar results with the cut command. As with the previous awk example, we specify a colon (:) as the column delimiter to process information from the /etc/passwd file:

$ cut -d: -f1/5 /etc/passwd               Use colon delimiter to print cols

The cut command can also be used with ranges of fields. The following command prints columns 1 thru 5 of the /etc/passwd file:

$ cut -d: -f1-5 /etc/passwd              Show columns 1 through 5

Instead of using a dash (-) to indicate a range of numbers, you can use it to print all columns from a particular column number and above. The following command displays all columns from column 5 and above from the /etc/passwd file:

$ cut -d: -f5- /etc/passwd              Show columns 5 and later

We prefer to use the awk command when columns are separated by a varying number of spaces, such as the output of the ps command. And we prefer the cut command when dealing with files delimited by commas (,) or colons (:), such as the /etc/passwd file.
Converting Text Files to Different Formats

Text files in the UNIX world use a different end-of-line character (\n) than those used in the DOS/Windows world (\r\n). You can view these special characters in a text file with the od command:

$ cp /etc/hosts myfile.txt
$ od -c -t x1 myfile.txt

So they will appear properly when copied from one environment to the other, it is necessary to convert the files. Here are some examples using the unix2dos and dos2unix commands (pkg_add -r unix2dos):

$ unix2dos < myfile.txt > mydosfile.txt
$ cat mydosfile.txt | dos2unix > myunixfile.txt
$ file mydosfile.txt myunixfile.txt
mydosfile.txt:   ASCII English text, with CRLF line terminators
myunixfile.txt:  ASCII English text

The unix2dos example just shown above converts a BSD or UNIX plain text file (myunixfile.txt) to a DOS or Windows text file (mydosfile.txt). The dos2unix example does the opposite by converting a DOS/Windows file to a BSD/UNIX file. Both dos2unix and unix2dos are in the unix2dos package.
Summary

BSD and UNIX systems traditionally use plain text files for system configuration, documentation, output from commands, and many forms of stored information. As a result, many commands have been created to search, edit, and otherwise manipulate plain text files. Even with today's GUI interfaces, the ability to manipulate plain text files is critical to becoming a power BSD user.

This chapter explores some of the most popular commands for working with plain text files in BSD systems. Those commands include text editors (such as vi, nano, and joe), as well as commands that can edit streaming data (such as sed and awk commands). There are also commands sorting text (sort), counting text (wc), and translating characters in text (tr).