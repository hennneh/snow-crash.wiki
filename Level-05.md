# Abstract

```shell
level05@SnowCrash:~$ echo "getflag > /tmp/file" > /opt/openarenaserver/script.sh
level05@SnowCrash:~$ cat /tmp/file
Check flag.Here is your token : viuaaale9huek52boumoomioc
```

***

# Steps

## Initial indications

```shell
level05@SnowCrash:~$ ls -lah
total 12K
dr-xr-x---+ 1 level05 level05  100 Mar  5  2016 .
d--x--x--x  1 root    users    340 Aug 30  2015 ..
-r-x------  1 level05 level05  220 Apr  3  2012 .bash_logout
-r-x------  1 level05 level05 3.5K Aug 30  2015 .bashrc
-r-x------  1 level05 level05  675 Apr  3  2012 .profile
level05@SnowCrash:~$ find / -user flag05 -print 2>/dev/null
/usr/sbin/openarenaserver
/rofs/usr/sbin/openarenaserver
```
There is no file to explore in the home folder, but the `find` commands shows that there is a file `/usr/sbin/openarenaserver` that is owned by user _flag05_.

`/rofs` is a read-only filesystem that allows you to create a read-only mountpoint of a read-write directory on your system. [[8]](https://launchpad.net/ubuntu/trusty/+package/rofs), [[9]](https://manpages.ubuntu.com/manpages/trusty/man1/rofs.1.html)

## Further indications

In addition, upon login we are greeted by message: `You have new mail.`. The content of such mails can be displayed in terminal by calling the command `less $MAIL`. [[2]](https://superuser.com/questions/306163/what-is-the-you-have-new-mail-message-in-linux-unix).
```shell
*/2 * * * * su -c "sh /usr/sbin/openarenaserver" - flag05
```

We can also check the folder `/var/mail` which shows the file `level05` that contains the above content. 

The *mail* contains a cron job. [[1]](https://www.cherryservers.com/blog/how-to-use-cron-to-automate-linux-jobs-on-ubuntu-20-04)

When checking the cron jobs of user _level05_ with `crontab -e` we can see, that there are no active jobs. So the above cron job belongs probably to another user (i.e. _root_). Let's have a look on what the job is doing.

There is a job, that runs every second minute [[10]](https://crontab.guru/every-2-minutes) and runs the script we previously discovered (`-c` "sh /usr/sbin/openarenaserver") as user _flag05_ (`su [...] flag05`)[[5]](https://man7.org/linux/man-pages/man1/su.1.html), [[4]](https://explainshell.com/explain/1/su) with the respective environment of that user (`-`) [[5]](https://man7.org/linux/man-pages/man1/su.1.html), [[6]](https://linoxide.com/understand-linux-su-command-function-with-example/), [[7]](https://www.folkstalk.com/2022/09/difference-between-su-and-su-with-code-examples.html).

Therefore let us take a closer look at the script file.

```shell
level05@SnowCrash:~$ ls -lah /usr/sbin/openarenaserver
-rwxr-x---+ 1 flag05 flag05 94 Mar  5  2016 /usr/sbin/openarenaserver
```

When having a closer look at the file `/usr/sbin/openarenaserver` we can see that it is owned by the user _flag05_, but not with the suid bit. So we can't run this file directly as _flag05_ when logged in as _level05_. The previously mentioned cronjob on the other hand executes the script directly as user _flag05_ (if the user who owns the cron job also has the permission to run the script as user _flag05_). Further investigation on the content of the script will be necessary.

## Script analysis

```shell
#!/bin/sh

for i in /opt/openarenaserver/* ; do
        (ulimit -t 5; bash -x "$i")
        rm -f "$i"
done
```

We are dealing with a [shell script](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#shell-scripting) here.
It goes to the folder `/opt/openarenaserver/` and executes on every item `$i` the command `bash -x` and previously calls `ulimit -t 5`.
The latter provides control over the resources available to the shell and the processes started by it, on systems that allow such control for the maximum amount of cpu time of 5 seconds. 

The first-mentioned is an sh-compatible command language interpreter that in our case executes commands read from a file.
Here the first argument after the options is assumed to be the name of a file containing shell commands. Bash reads and executes commands from this file, then exits.
The option `-x`starts the execution in xtrace mode, that will print the trace of commands for each line after they are expanded but before they are executed. It is for debugging purposes and won't be seen by us. [[11]](https://man7.org/linux/man-pages/man1/bash.1.html)

After execution file is then deleted from the folder.

To summarize the script: it will execute every script in the folder `/opt/openarenaserver/` and afterwards delete it.

## Command injection via cron and shell script

Our next step is to check content and permissions on `/opt/openarenaserver/*` with `ls -lah`
```shell
drwxrwxr-x+ 2 root root  40 Dec  1 02:31 openarenaserver
```

We are allowed to create a script and store it in that folder. It then will be executed within the next 2 minutes and deleted. The execution takes place as user _flag05_.

With all the information we can now create a bash script in `/opt/openarenaserver` that executes `getflag` and writes its content to a file (i.e. in `/tmp/flag.txt`):

```shell
echo "getflag > /tmp/flag.txt" > /opt/openarenaserver/execute.sh
```

After the cron job executed, we can have a look at the content of the created file with `cat /tmp/flag.txt` and get the passowrd `viuaaale9huek52boumoomioc` for _level06_.

***

# Sources

[1] https://www.cherryservers.com/blog/how-to-use-cron-to-automate-linux-jobs-on-ubuntu-20-04

[2] https://superuser.com/questions/306163/what-is-the-you-have-new-mail-message-in-linux-unix

[3] https://man7.org/linux/man-pages/man1/bash.1.html

[4] https://explainshell.com/explain/1/su

[5] https://man7.org/linux/man-pages/man1/su.1.html

[6] https://linoxide.com/understand-linux-su-command-function-with-example/

[7] https://www.folkstalk.com/2022/09/difference-between-su-and-su-with-code-examples.html

[8] https://launchpad.net/ubuntu/trusty/+package/rofs

[9] https://manpages.ubuntu.com/manpages/trusty/man1/rofs.1.html

[10] https://crontab.guru/every-2-minutes

[11] https://man7.org/linux/man-pages/man1/bash.1.html

***

# Appendix