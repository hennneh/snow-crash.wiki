# Abstract

```shell
level09@SnowCrash:~$ vim /tmp/reverse.sh
```

Input the following script:

```shell
#!/bin/bash
rm -f /tmp/result.txt;
while read -n1 char;
 do
   echo "$char" | nawk -v shift=$x -f /tmp/parks.awk >> /tmp/result.txt
   x=$(expr $x + 1)
done < /home/user/level09/token
echo >> /tmp/result.txt
cat /tmp/result.txt
```

```shell
level09@SnowCrash:~$ vim /tmp/parks.awk
```

Now enter:

```shell
function initascii2dec()
{
  for(i=0;i<=255;i++) {
    ch=sprintf("%c", i)
    ascii2dec[ch] = i
  }
}
BEGIN {
  initascii2dec()
  if (!shift) shift=0
}
{
  printf("%c", ascii2dec[$1]-shift)
}
```

Then run the script:
```shel
level09@SnowCrash:~$ bash /tmp/reverse.sh
f3iji1ju5yuevaus41q1afiuq
```

```shell
level09@SnowCrash:~$ su flag09
Password: 
Don't forget to launch getflag !
flag09@SnowCrash:~$ getflag
Check flag.Here is your token : s5cAJpM8ev6XHw998pRWG728z
```

# Steps

# Sources

# Appendix