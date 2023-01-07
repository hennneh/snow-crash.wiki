# Abstract

```console
level09@SnowCrash:~$ vim /tmp/reverse.sh
```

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

```console
level09@SnowCrash:~$ vim /tmp/parks.awk
```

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

```console
level09@SnowCrash:~$ bash /tmp/reverse.sh
f3iji1ju5yuevaus41q1afiuq
level09@SnowCrash:~$ su flag09
Password: 
Don't forget to launch getflag !
flag09@SnowCrash:~$ getflag
Check flag.Here is your token : s5cAJpM8ev6XHw998pRWG728z
```

***

# Steps

## Initital indications

```console
level09@SnowCrash:~$ ll
total 12
-rwsr-sr-x 1 flag09 level09 7640 Mar  5  2016 level09
----r--r-- 1 flag09 level09   26 Mar  5  2016 token
```

When running ls we can find an executable called `level09` with SUID bit and owner flag09. As already seen in previous levels, that means, that the binary will executed with the owners userid, not matter who starts the execution.
In addition we have a file called `token`. We only have reading rights through our group permissions for _level09_.

The file's content is `f4kmm6p|=<82>^?p<82>n<83><82>DB<83>Du{^?<8c><89>`. So probably we have some non-printables here.

find / -user flag09 -print 2>/dev/null gives no results.

While execution we get the following: 

```console
level09@SnowCrash:~$ ./level09
You need to provied only one arg.
```

So the next step would be to try it with the `token` content:

```console
level09@SnowCrash:~$ ./level09 `cat -v token`
f5mpq;vEV7iNkM]>pUbCu[fGy^a`lMegfuVwyZx
```

Unfortunately this isn't the required password and doesn't give any additional information, except the vague hint that it might be an encryption.
Maybe a further analysis of the binary with [ltrace](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#ltracestrace) will give us additional hints:

```console
level09@SnowCrash:~$ ltrace ./level09 token
__libc_start_main(0x80487ce, 2, 0xbffff7d4, 0x8048aa0, 0x8048b10 <unfinished ...>
ptrace(0, 0, 1, 0, 0xb7e2fe38)                              = -1
puts("You should not reverse this"You should not reverse this
)                         = 28
+++ exited (status 1) +++
```

At the current time, unfortunately, this message does not give much information.

## Further indications

It seems that we need a few additional test. First we are going to try some simple words:

```console
level09@SnowCrash:~$ ./level09 Hi
Hj
level09@SnowCrash:~$ ./level09 Hello
Hfnos
```

This seems to be enough to see a pattern on the output of the binary with a given input. Every character within the given input string is incremented by its index regarding the ASCII table.

Together with the `ltrace` output string `"You should not reverse this"` our next step would be to do the exact opposite and reverse the applied algorithm on the content of `token`.

## Decryption script

Crate a file `/tmp/reverse.sh` with the following script:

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

The script reads the the string in 'token' character by character. [[1]](https://www.unix.com/shell-programming-and-scripting/45469-can-i-read-file-character-character.html) With every new character a variable is incremented. [[2]](https://stackoverflow.com/questions/20681210/incrementing-a-variable-inside-a-bash-loop)

`nawk` is just an newer version of `awk`. [[3]](https://www.grymoire.com/Unix/Awk.html#uh-1)

The [AWK script](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#awk-scripting) needs to be created in `/tmp/parks.awk`:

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

The AWK script simply left shifts the character we are actually looking at by the incremented variable and appends our result file with this new character. [[4]](https://www.unix.com/shell-programming-and-scripting/154486-incrementing-ascii-values.html)

Then run the script:
```console
level09@SnowCrash:~$ bash /tmp/reverse.sh
f3iji1ju5yuevaus41q1afiuq
```

```console
level09@SnowCrash:~$ su flag09
Password: 
Don't forget to launch getflag !
flag09@SnowCrash:~$ getflag
Check flag.Here is your token : s5cAJpM8ev6XHw998pRWG728z
```

***

# Sources

[1] https://www.unix.com/shell-programming-and-scripting/45469-can-i-read-file-character-character.html

[2] https://stackoverflow.com/questions/20681210/incrementing-a-variable-inside-a-bash-loop

[3]https://www.grymoire.com/Unix/Awk.html#uh-1

[4] https://www.unix.com/shell-programming-and-scripting/154486-incrementing-ascii-values.html

# Appendix