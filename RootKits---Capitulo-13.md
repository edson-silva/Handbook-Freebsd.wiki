<div class="titlepage"><div><div><h1 class="title">Common System Call Hooks</h1></div></div></div><p>For the sake of being thorough, <a class="xref" href="https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch02s04.html#common_system_call_hooks-id1" title="Table 2-1. Common System Call Hooks">Table 2-1</a> outlines some of the most common system call hooks.<a id="IDX-CHP-2-0125" class="indexterm"></a><a id="IDX-CHP-2-0124" class="indexterm"></a></p><div class="table"><a id="common_system_call_hooks-id1"></a><p class="title">Table 2-1. Common System Call Hooks</p><div class="table-contents">

System Call | Purpose of Hook
-- | --
read, readv, pread, preadv | Logging input
write,writev,pwrite, pwritev | Logging output
open | Hiding file contents
unlink | Preventing file removal
chdir | Preventing directory traversal
chmod | Preventing file mode modification
chown | Preventing ownership change
kill | Preventing signal sending
ioctl | Manipulating ioctl requests
execve | Redirecting file execution
rename | Preventing file renaming
rmdir | Preventing directory removal
stat, lstat | Hiding file status
getdirentries | Hiding files
truncate | Preventing file truncating or extending
kldload | Preventing module loading
kldunload | Preventing module unloading

</div></div><p>Now let's look at some of the other kernel functions that you can hook.</p>Common System Call Hooks

For the sake of being thorough, [Table 2-1](https://learning.oreilly.com/library/view/designing-bsd-rootkits/9781593271428/ch02s04.html#common_system_call_hooks-id1) outlines some of the most common system call hooks.

Table 2-1. Common System Call Hooks

System Call
	

Purpose of Hook

read, readv, pread, preadv
	

Logging input

write,writev,pwrite, pwritev
	

Logging output

open
	

Hiding file contents

unlink
	

Preventing file removal

chdir
	

Preventing directory traversal

chmod
	

Preventing file mode modification

chown
	

Preventing ownership change

kill
	

Preventing signal sending

ioctl
	

Manipulating ioctl requests

execve
	

Redirecting file execution

rename
	

Preventing file renaming

rmdir
	

Preventing directory removal

stat, lstat
	

Hiding file status

getdirentries
	

Hiding files

truncate
	

Preventing file truncating or extending

kldload
	

Preventing module loading

kldunload
	

Preventing module unloading

Now let's look at some of the other kernel functions that you can hook.