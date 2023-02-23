<div class="titlepage"><div><div><h1 class="title">Appendix A. Using vi or Vim Editors</h1></div></div></div><div class="sidebar"><a id="in_this_appendix"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS APPENDIX</strong></p></div></div></div><p><span class="strong"><strong>Using the vi editor</strong></span></p><p><span class="strong"><strong>Starting/quitting the vi editor</strong></span></p><p><span class="strong"><strong>Moving around in vi</strong></span></p><p><span class="strong"><strong>Changing and deleting text</strong></span></p><p><span class="strong"><strong>Using Ex commands</strong></span></p><p><span class="strong"><strong>Using visual mode</strong></span></p></div><p>Although easy-to-use graphical text editors (such as <code class="literal">gedit</code> and <code class="literal">kedit</code>)
 are readily available with BSD systems, most power users still use vi 
or Emacs to edit text files. Besides the fact that vi and Emacs will 
work from any shell (no GUI required), they offer other advantages such 
as your hands never having to leave the keyboard and integration with 
useful utilities. And unlike GUI editors, text-based editors are usable 
over slow Internet connections such as dial-up or satellite.</p><p>This 
appendix focuses on features of the vi editor that can not only help you
 with basic editing, but also help you do some advanced text 
manipulation. We chose to cover vi rather than Emacs because vi is more 
universal and leaner, and also because vi keyboard shortcuts only 
require two arms. Because some UNIX-like systems use the Vim (Vi 
IMproved) editor in the place of the older vi editor, the descriptions 
in this appendix are extended to cover Vim as well. Some features in Vim
 that are not in vi include multiple undo levels, syntax highlighting, 
and online help.</p><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>If you have never used vi or Vim before, try out the tutor that comes with the</em></span> <code class="literal">vim6</code> <span class="emphasis"><em>package. Run the</em></span> <code class="literal">vimtutor</code> <span class="emphasis"><em>command
 and follow the instructions to step through many of the key features of
 vi and Vim. To see the differences between vi and Vim, type</em></span> <code class="literal">: help vi_diff.txt</code> <span class="emphasis"><em>while running the</em></span> <code class="literal">vim</code> <span class="emphasis"><em>command. To install the vim6 package, type the following as root user:</em></span> <code class="literal">pkg_add -r vim6</code>.</p></div><p>Depending
 on how your vim6 package was built, you may or may not get all the 
latest vim features working at first. In many cases, the <code class="literal">compatible</code> option is on, which causes conflicting behaviors between <code class="literal">vi</code> and <code class="literal">vim</code> to behave like <code class="literal">vi</code> (see the text on undo later in this appendix). To turn on the latest vim features type <code class="literal">:set incompatible</code> while editing with <code class="literal">vim</code> or add this to your <code class="literal">-/.vimrc</code> file:</p><pre class="programlisting">set incompatible</pre><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="starting_and_quitting_the_vi_editor"></a>Starting and Quitting the vi Editor</h1></div></div></div><p>If you want to experiment with using vi, you should copy a text file to practice on. For example, type:<a id="IDX-APP-A-1854" class="indexterm"></a><a id="IDX-APP-A-1855" class="indexterm"></a><a id="IDX-APP-A-1856" class="indexterm"></a><a id="IDX-APP-A-1857" class="indexterm"></a><a id="IDX-APP-A-1858" class="indexterm"></a><a id="IDX-APP-A-1859" class="indexterm"></a><a id="IDX-APP-A-1860" class="indexterm"></a><a id="IDX-APP-A-1861" class="indexterm"></a><a id="IDX-APP-A-1862" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>cp /etc/services /tmp</code></strong></pre><p>Then open that file using the <code class="literal">vi</code> command as follows:</p><pre class="programlisting">$ <strong class="userinput"><code>vi /tmp/services</code></strong></pre><p>To benefit from all the improvements of Vim, make sure you have the FreeBSD vim6 package installed. On many systems, <code class="literal">vi</code> is aliased to the <code class="literal">vim</code> command. You may want to double-check that, using the <code class="literal">alias</code> command. If you want to use <code class="literal">vim</code> directly, type <code class="literal">/usr/local/bin/vim</code>. If you specifically want to use the older-style <code class="literal">vi</code> command, use the full path to the <code class="literal">vi</code> command instead:</p><pre class="programlisting">/bin/vi /tmp/text.txt</pre><p>Here are a few other ways you can <span class="strong"><strong>start vi:</strong></span></p><pre class="programlisting">$ <strong class="userinput"><code>vi +25 /tmp/services</code></strong> <em class="replaceable"><code>Begin on line 25</code></em>
$ <strong class="userinput"><code>vi + /tmp/services</code></strong> <em class="replaceable"><code>Begin editing file on the last line</code></em>
$ <strong class="userinput"><code>vi +/tty /tmp/services</code></strong> <em class="replaceable"><code>Begin on first line with word "tty"</code></em>
$ <strong class="userinput"><code>vi -r /tmp/services</code></strong> <em class="replaceable"><code>Recover file from crashed edit session</code></em>
$ <strong class="userinput"><code>view /tmp/services</code></strong> <em class="replaceable"><code>Edit file in read-only mode</code></em></pre><p>When you are done with your vi session, you have several different ways to save and quit. To <span class="strong"><strong>save the file before you are ready to quit</strong></span>, type <span class="strong"><strong>:w</strong></span>. To <span class="strong"><strong>quit and save changes</strong></span>, type either <span class="strong"><strong>ZZ</strong></span> or <span class="strong"><strong>:wq</strong></span>. To <span class="strong"><strong>quit without saving changes</strong></span>, type <span class="strong"><strong>:q!</strong></span>.
 If you find that you can't write to the file you are editing, it may be
 opened in read-only mode. If that's the case, you can try forcing a 
write by typing <span class="strong"><strong>:w!</strong></span> or you can <span class="strong"><strong>save the contents of the file to a different name</strong></span>. For example, type the following to save the contents of the current file to a file named <code class="literal">myfile.txt:</code><a id="IDX-APP-A-1863" class="indexterm"></a></p><pre class="programlisting"><strong class="userinput"><code>:w /tmp/myfile.txt</code></strong></pre><div class="note" style="margin-left: 0.5in; margin-right: 0.5in;"><h3 class="title">Note</h3><p><span class="emphasis"><em>It's important to understand that</em></span> <code class="literal">:w</code> <span class="emphasis"><em>writes
 the current file out to another file. So if you continue editing, you 
are still editing the original file. In the example above, if you 
started editing the</em></span> <code class="literal">services</code> <span class="emphasis"><em>file, then wrote the contents to</em></span> <code class="literal">myfile.txt</code> <span class="emphasis"><em>, to continue editing</em></span> <code class="literal">myfile.txt</code> <span class="emphasis"><em>you would have to change to it by typing the following:</em></span> <code class="literal">:e /tmp/myfile.txt</code> .</p></div><p>The vi editor also enables you to <span class="strong"><strong>line up several files at a time to edit</strong></span>. For example, type:<a id="IDX-APP-A-1864" class="indexterm"></a><a id="IDX-APP-A-1865" class="indexterm"></a></p><pre class="programlisting">$ <strong class="userinput"><code>cd /tmp</code></strong>
$ <strong class="userinput"><code>touch a.txt b.txt c.txt</code></strong>
$ <strong class="userinput"><code>vi a.txt b.txt c.txt</code></strong></pre><p>In this example, <code class="literal">vi</code> will open the <code class="literal">a.txt</code> file first. You can <span class="strong"><strong>move to the next file</strong></span> by typing <span class="strong"><strong>:n</strong></span>. You may want to <span class="strong"><strong>save changes before moving to the next file</strong></span> (<span class="strong"><strong>:w</strong></span>) or <span class="strong"><strong>save changes as you move to the next file</strong></span> (<span class="strong"><strong>:wn</strong></span>). To <span class="strong"><strong>abandon changes_while moving to the next file</strong></span>, type <span class="strong"><strong>:n!</strong></span>. To go back to the previous file, type <span class="strong"><strong>:prev</strong></span>.</p><p>You will probably find it easier to open multiple files using the <code class="literal">vim</code> feature for splitting your screen. When you're in <code class="literal">vim</code> and have a file open, you can <span class="strong"><strong>split your screen multiple times</strong></span> either horizontally or vertically:</p><pre class="programlisting"><strong class="userinput"><code>:split /etc/services</code></strong>
<strong class="userinput"><code>tvsplit /etc/hosts</code></strong></pre><p>Use <span class="emphasis"><em>&lt;Tab&gt;</em></span> to complete the path to the files, just as you would in a <code class="literal">bash</code> shell. To <span class="strong"><strong>navigate between split windows</strong></span>, press Ctrl+W, followed by the W key. To close the current window, use the usual <code class="literal">vim</code> exit command (<span class="strong"><strong>:q</strong></span>).</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="moving_around_in_vi"></a>Moving Around in vi</h1></div></div></div><p>The
 first thing to get used to with vi is that you can't just start typing.
 Vi has multiple modes that enable you to perform a different set of 
tasks. You start a vi session in normal mode, where vi is waiting for 
you to type a command to get started. While you are in normal mode, you 
can move around the file, to position where you want to be in the file. 
To enter or modify text, you need to go into insert or replace modes.<a id="IDX-APP-A-1866" class="indexterm"></a><a id="IDX-APP-A-1867" class="indexterm"></a><a id="IDX-APP-A-1868" class="indexterm"></a><a id="IDX-APP-A-1869" class="indexterm"></a><a id="IDX-APP-A-1870" class="indexterm"></a></p><p>Assuming vi is open with a file that contains several pages of text, <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#keystroke_commands_for_moving_around" title="Table A-1. Keystroke Commands for Moving Around">Table A-1</a> shows some keys and combinations you can type to <span class="strong"><strong>move around the file while in normal mode</strong></span>.</p><div class="table"><a id="keystroke_commands_for_moving_around"></a><p class="title"><strong>Table A-1. Keystroke Commands for Moving Around</strong></p><div class="table-contents">

Key | Result | Key | Result
-- | -- | -- | --
PageDown or Ctrl+f | Move down one page | PageUp or Ctrl+b | Move up one page
Ctrl+d | Move down half page | Ctrl+u | Move up half page
G | Go to last line of file | :1 | Go to first line of file (use any number to go to that line)
H | Move cursor to screen top | L | Move cursor to screen bottom
M | Move cursor to middle of screen | Ctrl+L | Redraw screen (if garbled)
Enter | Move cursor to beginning of the next line | - | Move cursor to beginning of the previous line
End or $ | Move cursor to end of line | Home or ^ or 0 | Move cursor to line beginning
( | Move cursor to beginning of previous sentence | ) | Move cursor to beginning of next sentence
{ | Move cursor to beginning of previous paragraph | } | Move cursor to beginning of next paragraph
w | Move cursor to next word (space, new line or punctuation) | W | Move cursor to next word (space or new line)
b | Move cursor to previous word (space, new line or punctuation) | B | Move cursor to previous word (space or new line)
e | Move cursor to end of next word (space, new line or punctuation) | E | Move cursor to end of next word (space or new line)
Left arrow or Backspace or h | Move cursor left one letter | Right arrow or l | Move cursor right one letter
k or up arrow | Move cursor up one line | j or down arrow | Move cursor down one line
/string | Find next occurrence of string | ?string | Find previous occurrence of string
n or / | Find same string again (forward) | N or ? | Find same string again (backwards)

</div></div></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="working_in_visual_mode"></a>Working in Visual Mode</h1></div></div></div><p>The Vim editor provides a more intuitive means of selecting text called <span class="emphasis"><em>visual mode</em></span>. To begin visual mode, move the cursor to the first character of the text you want to select and press the <code class="literal">v</code> key.<a id="IDX-APP-A-1877" class="indexterm"></a></p><p>At
 this point, you can use any of your cursor movement keys (arrow keys, 
Page Down, End, and so on) to move the cursor to the end of the text you
 want to select. As the page and cursor move, you will see text being 
highlighted. When all the text you want to select is highlighted, you 
can press keys to act on that text. For example, <code class="literal">d</code> deletes the text, <code class="literal">c</code> lets you change the selected text, <code class="literal">:w /tmp/test.txt</code> saves selected text to a file, and so on.</p></div><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="summary-id14"></a>Summary</h1></div></div></div><p>The <code class="literal">vi</code>
 command is one of the most popular text editors used for FreeBSD and 
UNIX systems. Using keystrokes, you go back and forth between command 
mode (where you can move around the file) and insert or replace modes. 
For a <code class="literal">vi</code> that is more advanced, you can use the <code class="literal">vim</code>
 command. Using ex mode, you can read and write text from files, do 
complex search and replace commands, and temporarily exit to a shell or 
other command.</p></div>Appendix A. Using vi or Vim Editors

IN THIS APPENDIX

Using the vi editor

Starting/quitting the vi editor

Moving around in vi

Changing and deleting text

Using Ex commands

Using visual mode

Although easy-to-use graphical text editors (such as gedit and kedit) are readily available with BSD systems, most power users still use vi or Emacs to edit text files. Besides the fact that vi and Emacs will work from any shell (no GUI required), they offer other advantages such as your hands never having to leave the keyboard and integration with useful utilities. And unlike GUI editors, text-based editors are usable over slow Internet connections such as dial-up or satellite.

This appendix focuses on features of the vi editor that can not only help you with basic editing, but also help you do some advanced text manipulation. We chose to cover vi rather than Emacs because vi is more universal and leaner, and also because vi keyboard shortcuts only require two arms. Because some UNIX-like systems use the Vim (Vi IMproved) editor in the place of the older vi editor, the descriptions in this appendix are extended to cover Vim as well. Some features in Vim that are not in vi include multiple undo levels, syntax highlighting, and online help.
Note

If you have never used vi or Vim before, try out the tutor that comes with the vim6 package. Run the vimtutor command and follow the instructions to step through many of the key features of vi and Vim. To see the differences between vi and Vim, type : help vi_diff.txt while running the vim command. To install the vim6 package, type the following as root user: pkg_add -r vim6.

Depending on how your vim6 package was built, you may or may not get all the latest vim features working at first. In many cases, the compatible option is on, which causes conflicting behaviors between vi and vim to behave like vi (see the text on undo later in this appendix). To turn on the latest vim features type :set incompatible while editing with vim or add this to your -/.vimrc file:

set incompatible

Starting and Quitting the vi Editor

If you want to experiment with using vi, you should copy a text file to practice on. For example, type:

$ cp /etc/services /tmp

Then open that file using the vi command as follows:

$ vi /tmp/services

To benefit from all the improvements of Vim, make sure you have the FreeBSD vim6 package installed. On many systems, vi is aliased to the vim command. You may want to double-check that, using the alias command. If you want to use vim directly, type /usr/local/bin/vim. If you specifically want to use the older-style vi command, use the full path to the vi command instead:

/bin/vi /tmp/text.txt

Here are a few other ways you can start vi:

$ vi +25 /tmp/services Begin on line 25
$ vi + /tmp/services Begin editing file on the last line
$ vi +/tty /tmp/services Begin on first line with word "tty"
$ vi -r /tmp/services Recover file from crashed edit session
$ view /tmp/services Edit file in read-only mode

When you are done with your vi session, you have several different ways to save and quit. To save the file before you are ready to quit, type :w. To quit and save changes, type either ZZ or :wq. To quit without saving changes, type :q!. If you find that you can't write to the file you are editing, it may be opened in read-only mode. If that's the case, you can try forcing a write by typing :w! or you can save the contents of the file to a different name. For example, type the following to save the contents of the current file to a file named myfile.txt:

:w /tmp/myfile.txt

Note

It's important to understand that :w writes the current file out to another file. So if you continue editing, you are still editing the original file. In the example above, if you started editing the services file, then wrote the contents to myfile.txt , to continue editing myfile.txt you would have to change to it by typing the following: :e /tmp/myfile.txt .

The vi editor also enables you to line up several files at a time to edit. For example, type:

$ cd /tmp
$ touch a.txt b.txt c.txt
$ vi a.txt b.txt c.txt

In this example, vi will open the a.txt file first. You can move to the next file by typing :n. You may want to save changes before moving to the next file (:w) or save changes as you move to the next file (:wn). To abandon changes_while moving to the next file, type :n!. To go back to the previous file, type :prev.

You will probably find it easier to open multiple files using the vim feature for splitting your screen. When you're in vim and have a file open, you can split your screen multiple times either horizontally or vertically:

:split /etc/services
tvsplit /etc/hosts

Use <Tab> to complete the path to the files, just as you would in a bash shell. To navigate between split windows, press Ctrl+W, followed by the W key. To close the current window, use the usual vim exit command (:q).
Moving Around in vi

The first thing to get used to with vi is that you can't just start typing. Vi has multiple modes that enable you to perform a different set of tasks. You start a vi session in normal mode, where vi is waiting for you to type a command to get started. While you are in normal mode, you can move around the file, to position where you want to be in the file. To enter or modify text, you need to go into insert or replace modes.

Assuming vi is open with a file that contains several pages of text, [Table A-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#keystroke_commands_for_moving_around) shows some keys and combinations you can type to move around the file while in normal mode.

Table A-1. Keystroke Commands for Moving Around

Key
	

Result
	

Key
	

Result

PageDown or Ctrl+f
	

Move down one page
	

PageUp or Ctrl+b
	

Move up one page

Ctrl+d
	

Move down half page
	

Ctrl+u
	

Move up half page

G
	

Go to last line of file
	

:1
	

Go to first line of file (use any number to go to that line)

H
	

Move cursor to screen top
	

L
	

Move cursor to screen bottom

M
	

Move cursor to middle of screen
	

Ctrl+L
	

Redraw screen (if garbled)

Enter
	

Move cursor to beginning of the next line
	

-
	

Move cursor to beginning of the previous line

End or $
	

Move cursor to end of line
	

Home or ^ or 0
	

Move cursor to line beginning

(
	

Move cursor to beginning of previous sentence
	

)
	

Move cursor to beginning of next sentence

{
	

Move cursor to beginning of previous paragraph
	

}
	

Move cursor to beginning of next paragraph

w
	

Move cursor to next word (space, new line or punctuation)
	

W
	

Move cursor to next word (space or new line)

b
	

Move cursor to previous word (space, new line or punctuation)
	

B
	

Move cursor to previous word (space or new line)

e
	

Move cursor to end of next word (space, new line or punctuation)
	

E
	

Move cursor to end of next word (space or new line)

Left arrow or Backspace or h
	

Move cursor left one letter
	

Right arrow or l
	

Move cursor right one letter

k or up arrow
	

Move cursor up one line
	

j or down arrow
	

Move cursor down one line

/string
	

Find next occurrence of string
	

?string
	

Find previous occurrence of string

n or /
	

Find same string again (forward)
	

N or ?
	

Find same string again (backwards)
Changing and Deleting Text in vi

To begin changing or adding to text with vi, you can enter insert or replace modes, as shown in [Table A-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#commands_for_changing_text). When you enter insert or replace mode, the characters you type will appear in the text document (as opposed to being interpreted as commands).

Press the Esc key to exit to normal mode after you are done inserting or replacing text.

Table A-2. Commands for Changing Text

Key
	

Result
	

Key
	

Result

i
	

Typed text appears before current character
	

I
	

Typed text appears at the beginning of current line

a
	

Typed text appears after current character
	

A
	

Typed text appears at the end of current line

o
	

Open a new line below current line to begin typing
	

O
	

Open a new line above current line to begin typing

s
	

Erase current character and replace with new text
	

S
	

Erase current line and enter new text

c?
	

Replace ? with l, w, $, c to change the current letter, word, end of line or line
	

C
	

Erase from cursor to end of line and enter new text.

r
	

Replace current character with the next one you type
	

R
	

Overwrite as you type from current character going forward

[Table A-3](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#commands_for_deleting_and_pasting_text) contains keys you type to delete or paste text.

Table A-3. Commands for Deleting and Pasting Text

Key
	

Result
	

Key
	

Result

x
	

Delete character under cursor
	

X
	

Delete character to left of cursor

d?
	

Replace ? with l, w, $, d to cut the current letter, word, end of line from cursor or entire line
	

D
	

Cut from cursor to end of line

y?
	

Replace ? with l, w, $ to copy (yank) the current letter, word, or end of line from cursor
	

Y
	

Yank current line

p
	

Pastes cut or yanked text after cursor
	

P
	

Pastes cut or yanked text before cursor
Using Miscellaneous Commands

[Table A-4](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#miscellaneous_commands) shows a few miscellaneous, but important, commands you should know.

Table A-4. Miscellaneous Commands

Key
	

Result

u
	

Type u to undo the previous change. Multiple u commands toggles the previous undo on and off. (In vim, typing :set nocompatible will allow multi-level undos. Use Ctrl-r to undo your undos.)

.
	

Typing a period (.) will repeat the previous command. So, if you deleted a line, replaced a word, changed four letters, and so on, the same command will be done wherever the cursor is currently located. (Entering input mode again resets it.)

J
	

Join the current line with the next line.

Esc
	

If you didn't catch this earlier, the Esc key returns you from an input mode back to command mode. This is one of the keys you will use most often.
Modifying Commands with Numbers

Nearly every command described so far can be modified with a number. In other words, instead of deleting a word, replacing a letter or changing a line, you can delete six words, replace 12 letters and change nine lines. [Table A-5](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#modifying_commands_with_numbers-id1) shows some examples.

Table A-5. Modifying Commands with Numbers

Command
	

Result

7cw
	

Erase the next seven words and replace them with text you type.

d5d
	

Cut the next five lines (including the current line).

3p
	

Paste the previously deleted text three times after the current cursor.

9db
	

Cut the nine words before the current cursor.

10j
	

Move the cursor down 10 lines.

y2)
	

Copy (yank) text from cursor to end of next two sentences.

5Ctrl+F
	

Move forward five pages.

6J
	

Join together the next six lines.

From these examples, you can see that most vi keystrokes for changing text, deleting text, or moving around in the file can be modified using numbers.
Using Ex Commands

The vi editor was originally built on an editor called Ex. Some of the vi commands you've seen so far start with a semicolon and are known as Ex commands. To enter Ex commands, start from normal mode and type a semicolon (:). This switches you to command line mode. In this mode, you can use the Tab key to complete your command or file name, and the arrow keys to navigate your command history, as you would in a bash shell. When you press Enter at the end of your command, you are returned to normal mode.

[Table A-6](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#ex_command_examples) shows some examples of Ex commands.

Table A-6. Ex Command Examples

Command
	

Result

: !bash
	

Escape to a bash shell. When you are done, type exit to return to vi.

:!date
	

Run date (or any command you choose). Press Enter to return.

:!!
	

Rerun the command previously run.

:20
	

Go to line 20 in the file.

:5,lOw abc.txt
	

Write lines 5 through 10 to the file abc.txt.

:e abc.txt
	

Leave the current file and begin editing the file abc.txt.

:.r def.txt
	

Read the contents of def.txt into the file below the current line.

:s/UNIX/FreeBSD
	

Substitute FreeBSD for the first occurrence of UNIX on the current line.

:s/UNIX/FreeBSD/g
	

Substitute FreeBSD for all occurrences of UNIX on the current line.

:%s/UNIX/FreeBSD/g
	

Substitute FreeBSD for the all occurrences of UNIX in the entire file.

:g/FreeBSD /p
	

List every line in the file that contains the string FreeBSD.

:g/gaim/s//pidgin/gp
	

Find every instance of gaim and change it to pidgin.

From the ex prompt you can also see and change settings related to your vi session using the set command. [Table A-7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apa.html#set_commands_in_ex_mode) shows some examples.

Table A-7. set Commands in ex Mode

Command
	

Result

:set all
	

List all settings.

:set
	

List only those settings that have changed from the default.

:set number
	

Have line numbers appear left of each line. (Use set nonu to unset.)

:set ai
	

Sets autoindent, so opening a new line follows the previous indent.

:set ic
	

Sets ignore case, so text searches will match regardless of case.

:set list
	

Show $ for end of lines and ^I for tabs.

:set wm
	

Causes vi to add line breaks between words near the end of a line.
Working in Visual Mode

The Vim editor provides a more intuitive means of selecting text called visual mode. To begin visual mode, move the cursor to the first character of the text you want to select and press the v key.

At this point, you can use any of your cursor movement keys (arrow keys, Page Down, End, and so on) to move the cursor to the end of the text you want to select. As the page and cursor move, you will see text being highlighted. When all the text you want to select is highlighted, you can press keys to act on that text. For example, d deletes the text, c lets you change the selected text, :w /tmp/test.txt saves selected text to a file, and so on.
Summary

The vi command is one of the most popular text editors used for FreeBSD and UNIX systems. Using keystrokes, you go back and forth between command mode (where you can move around the file) and insert or replace modes. For a vi that is more advanced, you can use the vim command. Using ex mode, you can read and write text from files, do complex search and replace commands, and temporarily exit to a shell or other command.