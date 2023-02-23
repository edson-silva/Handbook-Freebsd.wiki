Chapter 14. Locking Down Security

IN THIS CHAPTER

Add user accounts and change user settings with adduser

Delete users with rmuser

Add and change passwords with passwd

See who's logged in with last and who

Configure firewalls with ipfw

Manage log files Syslog

Check out advanced security with tripwire and chkrootkit

Securing your BSD system means many things. To be secure, you need to restrict access to the user accounts and services on the system. However, after that, security means checking that no one has gotten around the defenses you have set up.

FreeBSD, NetBSD, OpenBSD, and other systems based on BSD distributions are designed in many ways to be secure by default. That means that there are no user accounts with blank passwords, that the firewall is restrictive by default, and that most network services (Web, FTP, and so on) are off by default (even if the service's software is installed).

As someone setting up a BSD system, you can go beyond the default settings to make your system even more secure. For example, by setting up services in chrooted jails you can prevent an intruder from accessing parts of the computer system that are outside the compromised service. By encrypting critical data, you can make it nearly impossible for someone to use stolen data.

Although many of the commands covered in this book can be used to check and improve the security of your BSD system, some basic BSD features are particularly geared toward security. For example, secure user accounts with good password protection, a solid firewall, and consistent logging (and log monitoring) are critical to having a secure BSD system. Commands related to those features, plus some advanced features related to protecting network services, are covered in this chapter.
Note

Although a lot of computer security efforts focus on protecting computers from outside attackers, policies protecting data from those inside a company have become a growing issue. Procedures in this chapter should be enhanced with policies that restrict internal users from accessing data they don't need for their jobs and tracking improper access from those users.
Working with Users and Groups

During most BSD installation procedures you are asked to assign a password to the root user (for system administration). Then you might be asked to create a user name of your choice and assign a password to that as well (for everyday computer use).

We encourage you to always log in as a regular user and only su or sudo to the root account when necessary. (In fact, by default, you are not allowed to log in remotely using ssh to a BSD system as root user.) When FreeBSD is installed, you can use commands or graphical tools to add more users, modify user accounts, and assign and change passwords.
Managing Users the GUI Way

For a GNOME desktop system with X, you can manage users and groups with the User Manager window (System
Managing Users the GUI Way

The most commonly used general-purpose tool is Webmin (www.webmin.com). Make sure you do not run Webmin on its default port (10000) for security reasons. Or, better yet, run services such as Webmin over SSH tunnels, so communication is encrypted. You can also use special-purpose web interfaces. For example, there are many web-hosting automation GUIs, such as cPanel (www.cpanel.com), Plesk (www.swsoft.com/plesk), or Ensim (www.ensim.com).
Adding User Accounts

To add new users you can use the adduser command. With no options, adduser steps you through the information you need to enter to add a user account. Here's an example of using adduser to add a user interactively:

# adduser                Start an interactive session to add a user
Username: jimbo
Full name: James Bolatter
Uid (Leave empty for default):
Login group [jimbo]:
Login group is jimbo. Invite jimbo into other groups? []:
Login class [default]:
Shell (sh csh tcsh bash ksh nologin) [sh]: bash
Home directory [/home/jimbo]:
Use password-based authentication? [yes]:
Use an empty password? (yes/no) [no]:
Use a random password? (yes/no) [no]:
Enter password: *********
Enter password again: *********
Lock out the account after creation? [no]:

The user name must be from one to 16 characters. Most people use lowercase letters and digits, with the first character being a letter. Default user IDs (Uid) start at 1001. The default group is a new group with the same name as the user name.

Login class is something that not all UNIX-like systems have. The default class is best for regular users (more on login classes a bit later). Password-based authentication (yes) is the normal authentication. Select a good password (more on passwords later as well).

After you have answered all the questions, you have a chance to see and approve of the resulting account information.

Username   : jimbo
Password   : *****
Full Name  : James Bolatter
Uid        : 1005
Class      :
Groups     : jimbo
Home       : /home/jimbo
Shell      : /usr/local/bin/bash
Locked     : no
OK? (yes/no):
Add another user? (yes/no): no
Goodbye!

As you can see, the home directory is /home/jimbo. The bash shell was assigned, to replace sh as the default shell (some like bash for its more diverse features). Apparently this is the fifth user configured on this system (Uid 1005).

Depending on the login class of the user you just added, several things will happen. For the default user class, an entry for the user is added to the /etc/passwd file and the user's home directory is created. After that, files from the /usr/share/skel directory are added to the user's home directory and the user is added to the selected group account in the /etc/group file. A mail file in the user's name is also added to the /var/mail directory.

This is a simple example. Later examples show other features you might want to take advantage of, such as password aging or assigning different login classes. The next example, however, shows how to add a bunch of users at once.
Adding Batches of Users

If you want to add a bunch of users to your system at once, you can create an account list file and feed that to the adduser command. This can be useful if you need to add a lot of users at once or if you want the same set of users on multiple machines.

In the configuration file used by adduser, each user is represented by a 10-field, one-line, colon-separated entry. The file can be any name you like. You just have to identify it to the adduser command using the -f option. Here's an example of a file I created named users.txt:

wnelson:2001:2001::::Walter Nelson:/home/wnelson:/usr/local/bin/bash:myKulPw
jbing:2002:2002::::James Bing:/home/jbing:/bin/csh:Nmaikar
sjohnson:2003:2003::::Sara Johnson:/home/sJohnson:/bin/sh:dwzdwN
njames:2004:2004::::Nick James:/home/njames:/usr/local/bin/bash:MkMydaE

The format of the file that can be passed to the adduser command has 10 colon-separated fields. The fields are user name, user ID, group ID, login class, password aging, account expiration, full user name, home directory, default shell, and password.

As you can see, you don't need to fill in every field (just add a colon to indicate that you are stepping to the next field). I started with user ID 2001, so not to conflict with existing accounts that started at 1001. The group id (third field) was set to match the user ID in each case.

We skipped several of the fields, which we will describe later, before adding the full user name (field 7). Home directories are assigned to a subdirectory of the /home directory that is named with the user name. Several different shells are assigned (bash, csh, and sh), with the full path to each shell shown. Note that the last field contains initial passwords for each user. Plain text passwords are made to be hard to guess, but easy to remember (fashioned after phrases such as my cool password and Not my car).
Warning

Although the passwords in the users.txt file we just created were plain text, they are actually stored in encrypted form in the /etc/master.passwd file. If you create a users.txt file, like the one shown, be sure to restrict permission on that file (or just delete it when you are done). Otherwise, others might be able to see the passwords assigned to your user accounts.

Before you can add a user, the group you add that user to must exist. So before running the adduser command in this example, you would have to add the following lines (as root user) to the /etc/group file:

wnelson:*:2001:
jbing:*:2002:
sjohnson:*:2003:
njames:*:2004:

When the file is created and the groups have been added, run the adduser -f command as follows to add the batch of accounts.

# adduser -f /root/users.txt            Add all users listed in users.txt file
adduser: INFO: Successfully added (wnelson) to the user database.
adduser: INFO: Successfully added (jbing) to the user database.
adduser: INFO: Successfully added (sjohnson) to the user database.
adduser: INFO: Successfully added (njames) to the user database.

Setting User Account Defaults

You can create your own defaults for adduser by placing those default settings in the /etc/adduser.conf file. The best way to create the adduser.conf file initially is with the adduser command itself as follows (note that any additional groups you add must already exist):

# adduser -C            Create adduser defaults and add to /etc/adduser.conf
Uid (leave empty for default):
Login group []: sales
Enter additional groups []: acme
Login class [default]:
Shell (sh csh tcsh bash ksh nologin) [sh]: bash
Home directory [/home/]: /usr/people
Use password-based authentication? [yes]: yes
Use an empty password? (yes/no) [no]: no
Use a random password? (yes/no) [no]: no
Lock out the account after creation? [no]: no
Pass Type  : yes
Class      :
Groups     : sales acme
Home       : /usr/people
Shell      : /usr/local/bin/bash
Locked     : no
OK? (yes/no): yes
Re-edit the default configuration? (yes/no): no
Goodbye!

Don't feel that you have to change every setting. The defaults are fine in most cases. The result of the command just shown is an /etc/adduser.conf file that looks like the following:

# Configuration file for adduser(8).
# NOTE: only *some* variables are saved.
# Last Modified on Wed Feb 13 11:14:01 CST 2008.
defaultLgroup=sales
defaultclass=
defaultgroups=acme
passwdtype=yes
homeprefix=/usr/people
defaultshell=/usr/local/bin/bash
udotdir=/usr/share/skel
msgfile=/etc/adduser.msg
disableflag=

In most cases, the settings in /etc/adduser.conf define what is offered to use for the user account when the administrator runs adduser to add an account. You can edit the adduser.conf file manually, to change any of those setting at a later date. Type man adduser.conf to see descriptions of available settings for this file. Here are some examples of settings you may want to add to adduser.conf (these are meant to be examples so don't use any setting more than once):

defaultgroups="sales market acme"       # You can have multiple extra groups
passwdtype=no                           # Disable user's password, so can't login
passwdtype=none                         # No password, can login without password
passwdtype=random                       # adduser makes password and displays it
defaultshell=/bin/sh                    # Must be a shell listed in /etc/shells
upwexpire=12Od                          # User password expires in 120 days
upwexpire=31-12-2008                    # Password expires on December 31, 2008
uuid=1500                               # Default userid (between 1000 and 65534)

Overriding these options when you use the adduser command can be done in a couple of ways. If you are prompted to use the default value while creating a user interactively just type a new value if you want to not use the default. However, you can also override many of the default values by adding options to the adduser command line. The next section shows examples of options to adduser.
Using Options When Adding Users

There are command line options to adduser that you can use to override the default settings. For example, you can change the default location where home directories are placed as follows:

# adduser -d /usr/people         Assign /usr/people to create home directories in

To use a different default shell, use the -s option as follows:

# adduser -s /bin/csh              Assign /bin/csh as the default shell

Type ls -a /usr/share/skel to see the files that will be copied in each user's home directory when that user's account is created. You can add any files or directories you like to that directory that you would want to be copied to users' home directories when their account is created. To change the location of the skel directory, type the following:

# adduser -k /usr/share/myskel  Use myskel directory to hold initial user files

To bypass the defaults in your /etc/adduser.conf file, and use the system defaults instead, use the -N option as follows:

# adduser -N                       Don't use defaults from your adduser.conf file

Usually, adduser will try to create the home directory for the new user you are adding. If you want to explicitly not create the new home directory, type the following:

# adduser -D                        Don't create the new user's home directory

Instead of just using the default login class (called default), you can create or enable other login classes. For example, to change the default login class to use the dialer login class instead of default, type the following:

# adduser -L dialer                User a different login class (dialer)

Only the default and root dialer classes are enabled when you start out (actually there are a few other login class names, but they all simply point to default). The next section describes some ways in which you can explore the use of login classes further.
Using Login Classes

A potentially useful feature in FreeBSD that is not in other UNIX-like systems is the login class feature. When you create a normal user account, that account is assigned to the default login class, based on an entry in the /etc/login.conf file. That login class provides a lot of initial settings for the user. By creating other login classes, you can create sets of users with different attributes.

Here is how the default login class is defined in the /etc/login.conf file:

default:\
        :passwd_format=md5:\
        :copyriCfht=/etc/COPYRIGHT:\
        :welcome=/etc/motd:\
        :setenv=MAIL=/var/mail/$,BLOCKSIZE=K,FTP_PASSIVE_MODE=YES:\
        :path=/sbin /bin /usr/sbin /usr/bin /usr/games /usr/local/sbin
              /usr/local/bin /usr/XHR6/bin ~/bin:\
        :nologin=/var/run/nolocfin:\
        :cputime=unlimited:\
        :datasize=unlimited:\
        :stacksize=unlimited:\
        :memorylocked=unlimited:\
        :memoryuse=unlimited:\
        :filesize=unlimited:\
        :coredumpsize=unlimited:\
        :openfiles=unlimited:\
        :maxproc=unlimited:\
        :sbsize=unlimited:\
        :vmemoryuse=unlimited:\
        :priority=0:\
        :ignoretime@:\
        :umask=022:

Seeing the default login class may answer some of your questions about where some of the initial settings each user has came from. Here are descriptions of how features are set and how you might change them:

    passwd_format=md5: New or changed passwords will use md5 encryption. You could also set this value to des or blf to use those encryption types.

    copyright=/etc/COPYRIGHT: Indicates a file containing additional copyright information. You could add your own copyright information to this file if your system contains other copyrighted code.

    welcome=/etc/motd: Assigns the message of the day to /etc/motd. Text from this file is displayed when the user first logs in.

    setenv...: Sets several shell variables (such as the location of the user's mailbox).

    path...: Sets the user's initial path. (Expect this path to be replaced by settings from other configuration files.)

    nologin=/var/run/nologin: Tells the user account that if the /var/run/nologin file exists, the user should be prevented from logging in. (A system administrator can create this file to temporarily prevent users from logging in.)

    priority=0: This is the initial nice level set for the user.

    umask=022: Sets the umask so that, by default, when the user creates a file it has 644 permission, or if it is a directory it has 755 permission. In other words, other users and groups can see and read from those files and directories, but not write to them.

The rest of the settings in this login class could be used to limit resources available to the user. However, all of them are set to unlimited. So users will not be limited in the size of files they can create, how much memory they can use, how many processes they can run, and so on. Refer to the login.conf man page for information on how to set resource limits, or for that matter, any other settings you might want to add or change in the login.conf file.

To create your own login classes you can simply uncomment some of the classes in the login.conf file or add your own to that file. If you make changes to login.conf, you need to rebuild the login database as follows:

# cap_mkdb /etc/login.conf                      Create the login.conf.db database

The login process uses the settings in the login.conf.db file each time the user logs in to your BSD system.
Modifying User Accounts

After a user account is created, places for changing some of those initial settings are spread across multiple locations. Check the dot files (files beginning with a period) in the user's home directory for settings specific to the user's shell and applications. To change basic user account information, stored in the /etc/passwd file, you can use the vipw command as follows:

# vipw            Safely edit the /etc/passwd file

The reason for using the vipw file, instead of just opening the file in a regular text editor, is that vipw will lock the passwd file so that its contents can't get out of sync. Only the root user can edit this file. Here's an example of an entry in the /etc/passwd file:

mike:*:1006:1006:Mike Smith:/home/mike:/bin/csh

In this example, the user name is mike, with a user ID and group ID of 1006. The user's full name is Mike Smith. The home directory is /home/mike and his default shell is /bin/csh. The asterisk in the second field indicates that the user's password is stored in the /etc/master.passwd file.
Warning

Be careful changing user ID and group ID numbers. Although you can do it, it will probably result in the user not being able to access files in his or her own directory.
Deleting User Accounts

With the rmuser command you can remove user accounts from the system, as well as other files (home directories, mail spool files and so on) if you choose. Here are examples:

# rmuser jjones             Delete user account
Matching password entry:
jjones:*:1009:1009::0:0:John W. Jones:/home/jjones:/bin/csh

Is this the entry you wish to remove? yes
Remove user's home directory (/home/jjones)? yes
Removing user (jjones): mailspool home passwd.

As you can see, besides removing the entry from the /etc/passwd file, you also have the opportunity to remove the user's home directory. If you say yes, rmuser removes the passwd entry, home directory, and mail spool file (in this case, /var/mail/jjones).

Besides the things the rmuser command just told you about, it also does some other things. Those things include: removing the crontab, killing queued at jobs, killing all processes, removing tmp files, and removing group memberships for the user. Here are some other options for removing user accounts:

# rmuser -y jjones         Delete user account, answer yes to all questions
Removing user (jjones): mailspool home passwd.
# rmuser -v jjones         Provide much more verbose output when removing user
Matching password entry:
jjones:*:1009:1009::0:0:John W. Jones:/home/jjones:/bin/csh

 Is this the entry you wish to remove? yes
Remove user's home directory (/home/jjones)? yes
Removing crontab for (jjones):.
Removing at(1) jobs owned by (jjones): 0 removed

Removing IPC mechanisms
Terminating all processes owned by (jjones): -KILL signal sent to 3 processes.
Removing files owned by (jjones) in /tmp: 28 removed
Removing files owned by (jjones) in /var/tmp: 3 removed
Removing mail spool(s) for (jjones): /var/mail/jjones
Removing user (jjones) (including home directory) from system: Done.

Managing Passwords

Adding or changing a password is usually done quite simply with the passwd command. Besides passwd there are commands such as chfn and vipw (described earlier) for working with user passwords.

Regular users can change only their own passwords, whereas the root user can change the password for any user. For example:

$ passwd                           Change a regular user's own password
Changing local password for chris
Old Password: ********
New Password: *********
Retype New Password: *********
# passwd Joseph                    Root can change any user's password
Changing local password for joseph
New Password: *******
Retype New Password: *******

In the first example, a regular user (chris) changes his own password. Even while logged in, the user must type the current password before entering a new one. Unlike other UNIX-like systems, however, passwd doesn't prevent users from setting a password that is too short, based on a dictionary word, doesn't have enough different characters, or is otherwise easy to guess. So it is important that users choose good passwords on their own.

The root user, in the second example, can change any user password without the old password. Likewise, the root user can assign a short or easy-to-guess password, so diligence should be exercised there as well in choosing a good password.

Passwords should be at least eight characters, a combination of letters and other characters (numbers, punctuation, and so on), and not include real words. As noted earlier in this chapter, make passwords easy to remember but hard to guess.
Adding Groups

Each new user is assigned to one or more groups. You can create groups at any time and add users to those groups. The permissions that each group has to use files and directories in your BSD system depend on how the group permission bits are set on each item. Assigning users to a group enables you to attach ownership to files, directories, and applications so that those users can work together on a project or have common access to resources.

Although there are graphical tools for adding, removing, and modifying groups (such as the Users and Groups window in GNOME), most administrators just manually edit the /etc/group file to work with groups. The format of the /etc/group file is like a shortened /etc/passwd file.

Here is a shortened version of the /etc/group file to illustrate a few different groups:

wheel:*:0:
tty:*:4:
operator:*:5:root
mail:*:6:
bin:*:7:
www:*:80:
nogroup:*:65533:
nobody:*:65534:
cups:*:193:
sales:*:1001:curt,mike,sally
wnelson:*:2001:
jbing:*:2002:mike,sally

The structure of the /etc/group file is group name, password (optional), group ID, and users assigned to that group. Normally, the password field simply has an asterisk (*) in it. Users are assigned to a group in a comma-separated list.

The group conventions with FreeBSD include starting regular user accounts at 1001 and above. Accounts below 100 are administrative groups. Special groups, typically used for mapping group permissions for users across network interfaces, include nogroup (GID 65533) and nobody (GID 65534).

When you add a user with the adduser command, the default is to also create a new group and assign the user's name and ID to that group. This approach ensures that less care needs to be taken when protecting the permissions of a file the user creates. Other users can be added to a user's group if they need to work on a project together.

If you use any of the existing groups, the wheel group is the one you will most likely be interested in. Adding a user to the wheel group is a common way to provide root privilege to that user.

Keep in mind that removing a group or user doesn't remove the files, directories, devices or other items owned by that group or user. If you do a long listing (ls -l) of a file or directory assigned to a user or group that was deleted, the UID or GID of the deleted user or group is displayed, instead of a user or group name.
Checking on Users

After you have created user accounts, and let those users loose on your computer, you can use several commands to keep track of how they are using your computer.

Commands for checking on user activity on your BSD system that are covered in other chapters include the following:

    The find command to search the system for files anywhere on the system that are owned by selected users (see [Chapter 4](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch04.html)).

    The du command to see how much disk space has been used in selected users' home directories (see [Chapter 7](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch07.html)).

    Commands such as fuser, ps, and top to find out which processes users are running (see [Chapter 9](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch09.html)).

Aside from the commands just mentioned, there are commands for checking such things as who is logged into your system and getting general information about the users with accounts on your system. Here are examples of commands for getting information about people logging into your system:

$ last                 List the most recent successful logins
greek    ttyv3                    Sun Oct 5 18:05   still logged in
chris    ttyv1                    Sun Oct 4 13:39   still logged in
jjones   ttyp0    thompson        Sun Oct 5 14:02   still logged in
chris    ttyp3    :0.0            Sat Oct 4 15:47   still logged in
jim      ttyp0    10.0.0.50       Fri Oct 3 13:46 - 15:40  (01:53)
francois ttyp4                        Thu Oct 2 11:14 - 13:38 (2+02:24)
$ last -h thompson    List logins from host computer thompson
julian   ttyp0    thompson        Mon Oct  6 12:28 - 12:28  (00:00)
morris   ttyp0    thompson        Tue Sep 31 13:08 - 13:08  (00:00)
baboon   ttyp0    thompson        Sun Sep  8 09:40 - 09:40  (00:00)
francois ttyp0    thompson        Fri Aug 22 17:23 - 17:23  (00:00)
$ who -u           List who is currently logged in (long form)
greek    ttyv3   Oct 13 18:05 17:24
jim      ttyp0   Oct 13 12:29   .
root     ttyp3   Oct 13 18:18 13:46
francois ttyp2   Oct 13 23:05  old   (:0.0)
chris    ttyp1   Oct 13 15:47  old
$ users            List who is currently logged in (short form)
chris francois greek jim root

With the last command, you can see when each user logged in (or opened a new shell) and either how long they were logged in or a note that they are still logged in. The ttyv1 and ttyv3 terminal lines show users working from virtual terminals on the console. The ttyp ? lines indicate a person opening a shell from a remote computer (thompson) or local X display (:0.0). The -h option to the last command lets you see who logged in most recently from a particular host computer. The who -u and users commands show information on currently logged-in users.

Here are some commands for finding out more about individual users on your system:

$ id                Your identity (UID, GID and group for current shell)
uid=1001(chris) gid=1001(chris) groups=0(wheel)
$ who am i          Your identity (user, tty, login date, location)
chris    ttyp2      Oct 3 2140 (:0.0)

Note

If you were to log in as a regular user such as chris, then use su to get root permission, the output of id and who would show different users. That's because id reflects the permission you switched to (root) and who shows the user who logged in originally (chris).

$ finger -s chris   User information (short)
Login   Name         TTy   Idle   Login Time    Office    Office Phone
chris   Chris Negus  p2      1d   Oct  4 13:39  A-111     555-1212
$ finger -l chris   User information (long)
Login: chris                            Name: Chris Negus
Directory: /home/chris                  Shell: /bin/bash
Office: A-111, 555-1212                 Home Phone: 555-2323
On since Sat Oct  4 13:39 (CDT) on tty1    2 days idle
New mail received Mon Oct  6 13:46 2008 (CDT)
     Unread since Sat Oct  4 09:32 2008 (CDT)
No Plan.

Besides displaying basic information about the user (login, name, home directory, shell, and so on), the finger command will also display any information stored in special files in the user's home directory For example, the contents of the user's ~/.plan and ~/.project files, if those files exist, are displayed at the end of the finger output. With a one-line .project file and multi-line .plan file, output could appear as follows:

$ finger -l chris    User information (long, .project and .plan files)
       ...
Project:
My project is to take over the world.
Plan:
My grand plan is
to take over the world
by installing BSD on every computer

Securing Network Services

Even a computer system with all the security features in the world won't be secure if the system administrator doesn't enable those features. Although some level of security is achieved in BSD systems by the fact that network services are not turned on or even installed by default, some of the best ways of securing network services require some extra work.

This section tells how to start various network services. Then it describes ways of configuring and securing those services.

In FreeBSD, most network services are secured by adding settings to configuration files in the /etc directory and by configuring how the network services start. Network services that start when you boot your computer do so based primarily on two features:

    /etc/rc.d/ scripts: Most network services are handled by daemon processes (such as sshd, named, and nfsd). However, those services are actually launched from scripts in the /etc/rc.d directory. Those scripts can be run with simple arguments, such as start, stop, or restart in order to get the services they provide running.

    rc.conf files: When and how each of the rc.d scripts runs is determined by entries in rc.conf files. The /etc/defaults/rc.conf file contains the default setting of available services. However, it also holds tons of commented lines that can be uncommented and modified to configure and launch the service scripts in the /etc/rc.d directory. To change how services start from the default, you can create an /etc/rc.conf file, then copy and uncomment entries from the original rc.conf file.

When FreeBSD and other BSD systems boot up, the rc.conf files are read and the appropriate services (with appropriate settings) are started. The rest of this section is devoted to showing you entries you can add to your /etc/rc.conf file to start and secure a variety of network services. (Refer to [Chapter 12](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch12.html) for some basic ways of enabling NFS and Samba network services.)
Warning

If you make a mistake in your /etc/rc.conf file, it is possible for that mistake to keep your system from booting completely. Be very careful editing your /etc/rc.conf file (and have a rescue disk handy just in case).

The examples below are taken from the Network Configuration Sub-Section of the /etc/defaults/rc.conf file. By adding the following settings to your own /etc/rc.conf file, you can enable the services described. To start the service immediately, run the related startup script. For example:

# /etc/rc.d/ftpd start          Start the FTP service after it has been enabled

The start-up script usually starts a service daemon (ftpd in this case). Examples in the sections below show how the resulting service daemons are run after you add different flags to the /etc/rc.conf file.

    Syslog Daemon (syslogd): Add these settings to /etc/rc.conf to configure syslogd to start at boot time:

    syslogd_enable="YES"                # Run syslog daemon (or NO).
    syslogd_program="/usr/sbin/syslogd" # path to syslogd,
    syslogd_flags="-s"                  # Flags to syslogd (if enabled).

    By specifying other options in quotes with syslogd_flags, you can change how the syslogd daemon operates. The following illustrates resulting syslogd command lines:

    # /usr/sbin/syslogd -s         Default. Only log local messages (secure mode)
    # /usr/sbin/syslogd −4         Log data only on IPv4 addresses
    # /usr/sbin/syslogd -a 192.168.0.5/24
                                                          Let syslogd take datagrams from 192.168.0.5
    # /usr/sbin/syslogd -b 192.168.0.1/24
                                                          Have syslogd bind to address 192.168.0.1
    # /usr/sbin/syslogd -d         syslogd in debug mode (look if syslogd is broken)
    # /usr/sbin/syslogd -m 10      Change mark message from 20 to 10 minutes

    For more information on syslogd, see the description of system logs later in this chapter.

    Internet Super Server Daemon (inetd): Add these settings to /etc/rc.conf to configure the inetd super server. If inetd_enable="YES" is set, the inetd daemon starts at boot time to listen for requests for a variety of services (many of which are legacy UNIX services, though others can be enabled here as well). Individual services (such as rlogind, tftp, or bootpd) can be enabled by removing the comment in front of that service in the /etc/inetd.conf file):

    inetd_enable="YES"               # Run the network daemon dispatcher (YES/NO).
    inetd_program="/usr/sbin/inetd"  # Path to inetd, if you want a different one.
    inetd_flags="-wW -C 60"          # Optional flags to inetd

    By specifying other options in quotes with inetd_flags you can change how the inetd daemon operates. The following illustrates resulting inetd command lines:

    # /usr/sbin/inetd -wW -C 60   Default. Use TCP wrappers for internal/external
                                   Service can be invoked only 60 times from IP addr
    # /usr/sbin/inetd -wW -C 60 -R 128    Limit number of times service
                                          can be invoked in one minute to 128
    # /usr/sbin/inetd -wW -a 192.168.0.1  Bind to a specific IP address
    # /usr/sbin/inetd -wW -o Linux  Report system as Linux, to confuse intruders

    Domain Name System service (named): Add these settings to /etc/rc.conf to configure the named service, so your system can act as a DNS server. Some of the named settings shown here are on by default, but are here for your information. If named_enable="YES" is set, the named daemon starts at boot time to listen for requests for DNS service:

    named_enable="YES"                 # Run named, the DNS server (or NO)
    named_program="/usr/sbin/named"    # Path to named, if you want a different one
    #named_flags=""                    # Flags for named
    named_pidfile="/var/run/named/pid" # Must set this in named.conf as well
    named_uid="bind"                   # User to run named as
    named_chrootdir="/var/named"       # Chroot directory (or "" not to auto-chroot)
    named_chroot_autoupdate="YES"      # Automatically install/update chrooted
                                       # components of named. See /etc/rc.d/named
    named_symlink_enable="YES"         # Symlink the chrooted pid file

    DNS service is a complex and potentially dangerous (from a security standpoint) service to enable. One thing to note from a security standpoint is that named is run in a chroot environment (/var/named) by default. This makes it more secure than other services by the fact that, if the service is cracked, the intruder cannot necessarily access other services from the same location.

    The service must be configured using files in the /var/named/etc/namedb directory (starting with named.conf). Whole books are written on the proper setup and maintenance of DNS service. For our purposes (commands, silly), we'll just show you a few different ways of running the named daemon which result from uncommenting and adding options to the named_flags entry:

    # /usr/sbin/named -p 34690   Run named on alternate port (not default 53)
    # /usr/sbin/named -v         Just report version of named and exit

    BIND 9.3.3
    # /usr/sbin/named −4        Only use IPv4 protocols
    # /usr/sbin/named −6        Only use IPv6 protocols
    # /usr/sbin/named -n 3      Tell named to use 3 CPUs, creating one thread each

    Secure Shell service (sshd): The Secure Shell service is one that is often enabled in BSD and other UNIX-like systems. There are many ways to use the SSH service (see [Chapter 13](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch13.html) for details). However, to enable SSH you need only set the ssh_enable="YES" entry. Here are values associated with the SSH service that you can add to the /etc/rc.conf file:

    sshd_enable="YES"                # Enable sshd
    sshd_program="/usr/sbin/sshd"    # Path to sshd, if you want a different one
    sshd_flags=""                    # Additional flags for sshd.

    To configure the sshd service, you need to modify files in the /etc/ssh directory (particularly the sshd_config file). By specifying other options in quotes with sshd_flags you can change how the sshd daemon operates. The following illustrates resulting sshd command lines:

    # /usr/sbin/sshd -f /root/my_cfg Specify new sshd_config file (to test)
    # /usr/sbin/sshd -g 60           Change client login time from 120 to 60 secs
    # /usr/sbin/sshd -p 53943        Change listening port to 53943 (for security)

    File Transfer Protocol service (ftpd): The FTP service is one of the oldest, and still active, services for sharing files over the Internet or other network. To enable FTP service you need only set the ftpd_enable="YES" entry. Here are values associated with the FTP service that you can add to the /etc/rc.conf file:

    ftpd_enable="YES"                   # Enable stand-alone ftpd.
    ftpd_program="/usr/libexec/ftpd"    # Path to ftpd, if you want a different one
    ftpd_flags=""                       # Additional flags to stand-alone ftpd

    Several files in the /etc directory control access to the FTP service: ftpusers, ftpchroot, ftphosts, ftpwelcome, and ftpmotd. By specifying options in quotes with ftpd_flags you can change how the ftpd daemon operates. The following illustrate resulting ftpd command lines:

    # /usr/sbin/ftpd -D            Default. Run ftpd as a daemon process
    # /usr/sbin/ftpd -D -A         Only allow anonymous access to FTP service
    # /usr/sbin/ftpd -D -A -m      Let anonymous user write files (given file perms)
    # /usr/sbin/ftpd -D -a example.com    Listen for FTP requests to example.com

Another service you can configure from the /etc/rc.conf file is your BSD firewall. Configuring firewalls, however, requires more explanation. Read on.
Configuring the Built-In Firewall

A firewall is a critical tool for keeping your computer safe from intruders over the Internet or other network. It can protect your computer by checking every packet of data that comes to your computer's network interfaces, then making a decision about what to do with that packet based on the parameters you set.

Three firewall facilities are built into FreeBSD: IPFILTER, IPFIREWALL, and PacketFilter. This section focuses on the IPFILTER firewall features. There are ports of IPFILTER available not only on FreeBSD, but also on NetBSD and OpenBSD. You can learn more about IPFILTER from the official FAQ: www.phildev.net/ipf.

When you build a firewall, there are a few things you should think about. If possible, work from the console terminal, because as you develop your firewall rules it's possible that you might lock yourself out by mistake. In your rules, be sure to handle loop-back (lo and 127.0.0.0 interface) situations.

To enable IPFILTER firewall, add the following settings to the /etc/rc.conf file, create a rules file, and start the firewall. Here's an example of settings to add to the /etc/rc.conf file:

firewall_enable="YES"              # Set to YES to enable firewall functionality
firewall_type="/etc/ipf.rules"     # Use /etc/ipf.rules for firewall rules
firewall_logging="YES"             # Set to YES to enable events logging
firewall_script="/etc/rc.firewall" # Which script to run to set up the firewall
firewall_quiet="NO"                # Set to YES to suppress rule display
firewall_flags=""                  # Flags passed to ipfw when type is a file
ipfilter_enable="YES"              # Set to YES to enable ipfilter functionality
ipfilter_program="/sbin/ipf"       # Where the ipfilter program lives
ipfilter_rules="/etc/ipf.rules"    # Rules definition file for ipfilter, see
                                   # /usr/src/contrib/ipfilter/rules for example
ipfilter_flags=""                  # Additional flags for ipfilter

Note that firewall_enable, firewall_logging, and ipfilter_enable are all set to YES. The next important thing to notice is that the /etc/ipf.rules file is where the rules that define how your firewall behaves are stored. Here is an example of a set of firewall rules added to the /etc/ipf.rules file:

add allow all from any to any via lo0
add allow all from any to 127.0.0.0/8
add allow all from 127.0.0.0/8 to any
add check-state
add allow tcp from any to any established
add allow all from any to any out keep-state
add allow icmp from any to any
add allow tcp from any to any 22 setup keep-state
add allow tcp from any to any 25 setup keep-state
add allow tcp from any to any 53 setup keep-state
add allow udp from any to any 53 keep-state
add allow tcp from any to any 80 setup keep-state
add allow tcp from any to any 110 setup keep-state
add allow tcp from any to any 123 setup keep-state
add allow udp from any to any 123 setup keep-state
add allow tcp from any to any 143 setup keep-state
add deny log all from any to any

The first three lines above allow whatever you want to do from the local system (lo0 and 127.0.0.1). The check-state option causes packets to be checked against the dynamic ruleset. The next two lines allow packets from established connections and keep-state state. The icmp line allows other computers to ping your computer.

The rest of the lines have to do with packets that request services from your system. This machine allows connections to requests for SSH (port 22), SMTP mail (port 25), DNS service (port 53), web service (port 80), Post Office Protocol v3 (port 110), and IMAP mail v2 (143). The last line says to log services from any other ports that are denied.

To get the firewall settings in rc.conf working and the firewall rules in ipf.rules, you need to start the ipfw firewall service. Here's how to do that:

# /etc/rc.d/ipfw start         Starts the ipfw firewall service
Flushed all rules.
Starting divert daemons:Flushed all rules.
00100 allow ip from any to any via lo0
00200 allow ip from any to 127.0.0.0/8
00300 allow ip from 127.0.0.0/8 to any
00400 check-state
00500 allow tcp from any to any established
00600 allow ip from any to any out keep-state
00700 allow icmp from any to any
00800 allow tcp from any to any dst-port 22 setup keep-state
00900 allow tcp from any to any dst-port 25 setup keep-state
01000 allow tcp from any to any dst-port 53 setup keep-state
01100 allow udp from any to any dst-port 53 keep-state
01200 allow tcp from any to any dst-port 80 setup keep-state
01300 allow tcp from any to any dst-port 110 setup keep-state
01400 allow tcp from any to any dst-port 123 setup keep-state
01500 allow udp from any to any dst-port 123 setup keep-state
01600 allow tcp from any to any dst-port 143 setup keep-state
01700 deny log ip from any to any
Firewall rules loaded.
Firewall logging enabled
net.inet.ip.fw.enable: 0 -> 1

Once you have a working firewall, which you should at this point, you can use a variety of IPFILTER commands to work with that firewall. Keep in mind that changes you make to the firewall live will be lost at the next reboot if you don't save those changes. So, in general, it's best to make rule changes to the ipf.rules file and simply restart the service to test them out.

Here are some commands for checking out the state of your firewall:

# ipfw list     List the current set of firewall rules
00100 allow ip from any to any via lo0
00200 allow ip from any to 127.0.0.0/8
 ...

# ipfw show     Show statistics for each matching packet rule
# ipfw -at list List the current rules with statistics and timestamps
# ipfw zero     Zeros the counters so you can start with fresh statistics

If you want to add a rule directly to the firewall (until the next reboot), you can run the ipfw command directly with the add option. You should choose a rule number that is appropriate for the type of rule.

# ipfw -q add 1550 allow tcp from any to 21 setup keep-state
                 Allow outside connections to FTP service (port 21)
# ipfw -q delete 1550  Delete rule number 1550

There are many other features in ipfw for setting up and working with firewall rules. Refer to the ipfw man page for details.
Working with System Logs

Most BSD systems are configured to log many of the activities that occur on those systems. Those activities are then written to log files located in the /var/log directory or its subdirectories. This logging is done by the Syslog facility.

FreeBSD uses the syslogd (system log daemon) as part of the basic installed system to manage system logging. That daemon is started automatically from the syslogd initialization script (/etc/rc.d/syslogd). Information about system activities is then directed to files in the /var/log directory such as messages, security, cron, auth.log, and others, based on settings in the /etc/syslog.conf file.

You can check any of the log files manually (using vi or another favorite text editor).

You can send your own messages to the syslogd logging facility using the logger command. Here are a couple of examples:

# logger Added new video card             Message added to messages file
# logger -p warn -t CARD -f /tmp/my.txt   Priority, tag, message file

In the first example, the words Added new video card are sent to the messages file. In the second example, priority of the message is set to info and a tag of CARD is added to each line in the message. The message text is taken from the /tmp/my.txt file that I created before running the command. To see these log entries in real time, use tail -f or less as described in [Chapter 5](https://learning.oreilly.com/library/view/bsd-unix-r-toolbox/9780470376034/ch05.html).
Using Advanced Security Features

A dozen or so pages covering security-related commands are not nearly enough to address the depth of security tools available to you as a BSD system administrator.

Beyond the commands covered in this chapter, here are descriptions of some features you may want to look into to further secure your BSD system:

    Central logging: If you're managing more than a couple of BSD servers, it becomes preferable to have all your systems log to a central syslog server. When you implement your syslog server, you may want to explore using syslog-ng. (As root, type pkg_add -r syslog-ng).

    Tripwire: Using the tripwire package, you can take a snapshot of all the files on your system, then later use that snapshot to find if any of those files have been changed. This is particularly useful to find out if any applications have been modified that should not have been. First, you take a baseline of your system file. Then at regular intervals, you run a tripwire integrity check to see if any of your applications or configuration files have been modified.

    chkrootkit: If you suspect your system has been compromised, download and build chkrootkit from www.chkrootkit.org. To install it in FreeBSD, type pkg_add -r chkrootkit. This will help you detect rootkits that may have been used to take over your machine. We recommend you run chkrootkit from a LiveCD or after mounting the suspected drive on a clean system.

Summary

Although there are many tools available for securing your BSD system, the first line of security starts with securing the user accounts on your system and the services that run on your system. Commands such as adduser, rmuser, and passwd are standard tools for setting up user and group accounts.

Because most serious security breaches outside your organization can come from intruders accessing your systems on public networks, setting up secure firewalls is important for any system connected to the Internet. The ipfw facility is one of several facilities in FreeBSD that provides the firewall features you can configure to meet your needs.

To keep track of activities on your system, the Syslog facility logs information about nearly every aspect of the actions that take place on your system. There are also many other software packages you can add to help check the security of your system, such as chkrootkit and tripwire.