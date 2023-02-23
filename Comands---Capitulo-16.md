<div class="titlepage"><div><div><h1 class="title">Appendix B. Shell Special Characters and Variables</h1></div></div></div><div class="sidebar"><a id="in_this_appendix-id1"></a><div class="titlepage"><div><div><p class="title"><strong>IN THIS APPENDIX</strong></p></div></div></div><p><span class="strong"><strong>Using special shell characters</strong></span></p><p><span class="strong"><strong>Using shell variables</strong></span></p></div><p>BSD systems offer several different shells you can use to enter commands and run scripts. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html" title="Chapter 3. Using the Shell">Chapter 3</a>
 helps you become comfortable working in the shell. This appendix 
provides a reference of the numerous characters and variables that have 
special meaning to particular shells (such as the <code class="literal">bash</code> shell) or are available on most shells. Many of those elements are referenced in <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_special_characters" title="Table B-1. Shell Special Characters">Table B-1</a> (Shell Special Characters) and <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_variables" title="Table B-2. Shell Variables">Table B-2</a> (Shell Environment Variables).</p><div class="sect1"><div class="titlepage"><div><div><h1 class="title"><a id="using_special_shell_characters"></a>Using Special Shell Characters</h1></div></div></div><p>You can use special characters from the shell to match multiple files, save some keystrokes, or perform special operations. <a class="link" href="https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_special_characters" title="Table B-1. Shell Special Characters">Table B-1</a> shows some shell special characters that you may find useful.<a id="IDX-APP-B-1878" class="indexterm"></a></p><div class="table"><a id="shell_special_characters"></a><p class="title"><strong>Table B-1. Shell Special Characters</strong></p><div class="table-contents">

Character | Description
-- | --
* | Match any string of characters.
? | Match any one character.
[ ... ] | Match any character enclosed in the braces.
' ... ' | Remove special meaning of characters between quotes. Variables are not expanded.
" ... " | Same as simple quotes except for the escape characters ($ 'and \) that preserve their special meaning.
\ | Escape character to remove the special meaning of the character that follows.
~ | Refers to the $HOME directory.
~+ | Value of the shell variable PWD or working directory (bash only).
~- | Refers to the previous working directory (bash only).
. | Refers to the current working directory.
.. | Refers to the directory above the current directory. Can be used repeatedly to reference several directories up.
$param | Used to expand a shell variable parameter.
cmdl `cmd2` or cmdl $(cmd2) | cmd2 is executed first. Then the call to cmd2 is substituted with the output of cmd2 and cmdl is executed.
cmdl > | Redirects standard output from command.
cmdl< | Redirects standard input to command.
cmdl>> | Append standard output to file from command, without erasing its current contents.
cmdl\| cmd2 | Pipe the output of one command to the input of the next.
cmd& | Run the command in the background.
cmdl&& cmd2 | Run first command, then, if it returns a zero exit status, run the second command.
cmdl \|\| cmd2 | Run first command, then, if it returns a non-zero exit status, run the second command.
cmdl; cmd2 | Run the first command and, when it completes, run the second.

</div></div></div>Appendix B. Shell Special Characters and Variables

IN THIS APPENDIX

Using special shell characters

Using shell variables

BSD systems offer several different shells you can use to enter commands and run scripts. [Chapter 3](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch03.html) helps you become comfortable working in the shell. This appendix provides a reference of the numerous characters and variables that have special meaning to particular shells (such as the bash shell) or are available on most shells. Many of those elements are referenced in [Table B-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_special_characters) (Shell Special Characters) and [Table B-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_variables) (Shell Environment Variables).
Using Special Shell Characters

You can use special characters from the shell to match multiple files, save some keystrokes, or perform special operations. [Table B-1](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_special_characters) shows some shell special characters that you may find useful.

Table B-1. Shell Special Characters

Character
	

Description

*
	

Match any string of characters.

?
	

Match any one character.

[ ... ]
	

Match any character enclosed in the braces.

' ... '
	

Remove special meaning of characters between quotes. Variables are not expanded.

" ... "
	

Same as simple quotes except for the escape characters ($ 'and \) that preserve their special meaning.

\
	

Escape character to remove the special meaning of the character that follows.

~
	

Refers to the $HOME directory.

~+
	

Value of the shell variable PWD or working directory (bash only).

~-
	

Refers to the previous working directory (bash only).

.
	

Refers to the current working directory.

..
	

Refers to the directory above the current directory. Can be used repeatedly to reference several directories up.

$param
	

Used to expand a shell variable parameter.

cmdl `cmd2` or cmdl $(cmd2)
	

cmd2 is executed first. Then the call to cmd2 is substituted with the output of cmd2 and cmdl is executed.

cmdl >
	

Redirects standard output from command.

cmdl<
	

Redirects standard input to command.

cmdl>>
	

Append standard output to file from command, without erasing its current contents.

cmdl| cmd2
	

Pipe the output of one command to the input of the next.

cmd&
	

Run the command in the background.

cmdl&& cmd2
	

Run first command, then, if it returns a zero exit status, run the second command.

cmdl || cmd2
	

Run first command, then, if it returns a non-zero exit status, run the second command.

cmdl; cmd2
	

Run the first command and, when it completes, run the second.
Using Shell Variables

You identify a string of characters as a parameter (variable) by placing a $ in front of it (as in $HOME). Shell environment variables can hold information that is used by the shell itself, as well as by commands you run from the shell. Not all environment variables will be populated by default. Some of these variables you can change (such as the default printer in $PRINTER or your command prompt in $PS1). Others are managed by the shell (such as $OLDPWD). [Table B-2](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/apb.html#shell_variables) contains a list of many useful shell variables.

Table B-2. Shell Variables

Shell Variable
	

Description

BASH
	

Shows path name of the bash command (/bin/bash).

BASH_COMMAND
	

The command that is being executed at the moment.

BASH_VERSION
	

The version number of the bash command.

COLUMNS
	

The width of the terminal line (in characters).

DISPLAY
	

Identifies the X display where commands launched from the current shell will be displayed (such as :0.0). Can be a display on a remote host (such as example.com:0.0).

EUID
	

Effective user ID number of the current user. It is based on the user entry in /etc/passwd for the user that is logged in.

FCEDIT
	

Determines the text editor used by the fc command to edit history commands. The vi command is used by default.

GROUPS
	

Lists primary group of which current user is a member.

HISTCMD
	

Shows the current command's history number.

HISTFILE
	

Shows the location of your history file (usually located at $HOME/.bash_history).

HISTFILESIZE
	

Total number of history entries that will be stored (default, 1000). Older commands are discarded after this number is reached.

HOME
	

Location of the current user's home directory. Typing the cd command with no options returns the shell to the home directory.

HOSTNAME
	

The current machine's hostname.

HOSTTYPE
	

Contains the computer architecture on which the BSD system is running (i386, i486, i586, i686, x86_64, ppc, or ppc64).

LESSOPEN
	

Set to a command that converts content other than plain text (images, zip files and so on) so it can be piped through the less command.

LINES
	

Sets the number of lines in the current terminal.

LOGNAME
	

Holds the name of the current user.

MACHTYPE
	

Displays information about the machine architecture, company and operating system (such as i686-portbld-freebsd6.2).

MAIL
	

Indicates the location of your mailbox file (typically the user name in the /var/mail directory).

MAILCHECK
	

Checks for mail in the number of seconds specified (default is 60).

OLDPWD
	

Directory that was the working directory before changing to the current working directory.

OSTYPE
	

Name identifying the current operating system (such as freebsd6.2).

PAGER
	

The program to use for man page display.

PATH
	

Colon-separated list of directories used to locate commands that you type (/bin, /usr/bin, and $HOME/bin are usually in the PATH).

PPID
	

Process ID of the command that started the current shell.

PRINTER
	

Sets the default printer, which is used by printing commands such as lpr and lpq.

PROMPT_COMMAND
	

Set to a command name to run that command each time before your shell prompt is displayed. (For example, PROMPT_COMMAND=ls lists commands in current directory before showing the prompt.)

PS1
	

Sets the shell prompt. Items in the prompt can include date, time, user name, hostname, and others. Additional prompts can be set with PS2, PS3, and so on.

PWD
	

The directory assigned as your current directory.

RANDOM
	

Accessing this variable generates a random number between 0 and 32767.

SECONDS
	

The number of seconds since the shell was started.

SHELL
	

Contains the full path to the current shell.

SHELLOPTS
	

Lists enabled shell options (those set to on).

SHLVL
	

Lists the shell levels associated with the current shell session.

TERM
	

Indicates the type of shell terminal window you are using. The default is xterm.

TMOUT
	

Set to a number representing the number of seconds the shell can be idle without receiving input. After the number of seconds is reached, the shell exits.

UID
	

The user ID number assigned to the current user name. The user ID number is stored in the /etc/password file.

USER
	

The current user name.