# Abstract

```shell
level13@SnowCrash:~$ gdb level13
```

```shell
(gdb) break *0x0804859a
Breakpoint 1 at 0x804859a
(gdb) run
Starting program: /home/user/level13/level13

Breakpoint 1, 0x0804859a in main ()
(gdb) set $eax=0x1092
(gdb) s
Single stepping until exit from function main,
which has no line number information.
your token is 2A31L79asukciNyi8uppkEuSx
0xb7e454d3 in __libc_start_main () from /lib/i386-linux-gnu/libc.so.6
```

***

# Steps

## Initial indications

```shell
level13@SnowCrash:~$ ls -l
total 8
-rwsr-sr-x 1 flag13 level13 7303 Aug 30  2015 level13
```

```shell
level13@SnowCrash:~$ find / -user flag13 -print 2>/dev/null
level13@SnowCrash:~$
```

```shell
level13@SnowCrash:~$ ltrace ./level13
__libc_start_main(0x804858c, 1, 0xbffff794, 0x80485f0, 0x8048660 <unfinished ...>
getuid()                                                                                = 2013
getuid()                                                                                = 2013
printf("UID %d started us but we we expe"..., 2013UID 2013 started us but we we expect 4242
)                                     = 42
exit(1 <unfinished ...>
+++ exited (status 1) +++
```

After the `ltrace` call we know that the program does a `getuid` call and expects the value to be 4242. 

## GDB

We can use GDB to take a closer look at the values while running the program. 

```shell
level13@SnowCrash:~$ gdb level13
GNU gdb (Ubuntu/Linaro 7.4-2012.04-0ubuntu2.1) 7.4-2012.04
Copyright (C) 2012 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "i686-linux-gnu".
For bug reporting instructions, please see:
<http://bugs.launchpad.net/gdb-linaro/>...
Reading symbols from /home/user/level13/level13...(no debugging symbols found)...done.
(gdb)
```

Now we can disassemble the main function and see which assembly functions are being invoked. 

```shell
(gdb) disassemble main
Dump of assembler code for function main:
   0x0804858c <+0>:	push   %ebp
   0x0804858d <+1>:	mov    %esp,%ebp
   0x0804858f <+3>:	and    $0xfffffff0,%esp
   0x08048592 <+6>:	sub    $0x10,%esp
   0x08048595 <+9>:	call   0x8048380 <getuid@plt>
   0x0804859a <+14>:	cmp    $0x1092,%eax
   0x0804859f <+19>:	je     0x80485cb <main+63>
   0x080485a1 <+21>:	call   0x8048380 <getuid@plt>
   0x080485a6 <+26>:	mov    $0x80486c8,%edx
   0x080485ab <+31>:	movl   $0x1092,0x8(%esp)
   0x080485b3 <+39>:	mov    %eax,0x4(%esp)
   0x080485b7 <+43>:	mov    %edx,(%esp)
   0x080485ba <+46>:	call   0x8048360 <printf@plt>
   0x080485bf <+51>:	movl   $0x1,(%esp)
   0x080485c6 <+58>:	call   0x80483a0 <exit@plt>
   0x080485cb <+63>:	movl   $0x80486ef,(%esp)
   0x080485d2 <+70>:	call   0x8048474 <ft_des>
   0x080485d7 <+75>:	mov    $0x8048709,%edx
   0x080485dc <+80>:	mov    %eax,0x4(%esp)
   0x080485e0 <+84>:	mov    %edx,(%esp)
   0x080485e3 <+87>:	call   0x8048360 <printf@plt>
   0x080485e8 <+92>:	leave
   0x080485e9 <+93>:	ret
End of assembler dump.
```

Here we can see that in line 9 we call `getuid` and in line 14 we compare a value with the `%eax` register. The value of `0x1092` in decimal is 4242, which is exactly the value we need, but as we know we have a different one. So let's create a breakpoint here and dive deeper. 

```shell
(gdb) break *0x0804859a
Breakpoint 1 at 0x804859a
```

We can run the program with `run` now. 

```shell
(gdb) run
Starting program: /home/user/level13/level13

Breakpoint 1, 0x0804859a in main ()
```

Let's see which value our `$eax` register actually has. 

```shell
(gdb) display $eax
1: $eax = 2013
```

As expected, the value is not 4242. Thankfully we can update it with GDB. 

```shell
(gdb) set $eax=0x1092
```

If we check again now, the value is updated to 4242. 

```shell
(gdb) display $eax
2: $eax = 4242
```

Now we can continue running our program!

```shell
(gdb) step
Single stepping until exit from function main,
which has no line number information.
your token is 2A31L79asukciNyi8uppkEuSx
0xb7e454d3 in __libc_start_main () from /lib/i386-linux-gnu/libc.so.6
2: $eax = 40
1: $eax = 40
```

There is our token! We can exit GDB with `q` now.

***

# Sources

***

# Appendix

