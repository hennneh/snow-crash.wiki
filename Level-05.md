# Abstract

```shell
level05@SnowCrash:/$ find / -user flag05 -print 2>/dev/null
/usr/sbin/openarenaserver
/rofs/usr/sbin/openarenaserver
```

# Steps

```shell
#!/bin/sh

for i in /opt/openarenaserver/* ; do
        (ulimit -t 5; bash -x "$i")
        rm -f "$i"
done
```

Check content and permissions on `/opt/openarenaserver/*` with `ls -lah`
```shell
drwxrwxr-x+ 2 root root  40 Dec  1 02:31 openarenaserver
```

upon login we are greeted by message: You have new mail.
checking /var/mail shows file level05, which contains a cronjob which executes /usr/sbin/openarenaserver
/2 * * * * su -c "sh /usr/sbin/openarenaserver" - flag05

# Resources
# Appendix