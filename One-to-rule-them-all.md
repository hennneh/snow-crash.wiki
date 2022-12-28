The following describes a way to execute the `getflag` command with the corresponding SUID of the respective user _flagXX_ with only one approach for each level.

First we need to get the binary `getflag` into an environment where we can make a further analysis of it with i,e [IDA](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#ida).
To do so we search for the file with `whereis` and then transfer it i.e. to our host machine with [`scp`](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#scp):

```shell
level05@SnowCrash:~$ whereis getflag
getflag: /bin/getflag
```

Going through the sections we see the following two potential prints:
![image](https://user-images.githubusercontent.com/64751701/209864974-749a7a47-8b06-49f0-bb93-247ea56d4b52.png)

![image](https://user-images.githubusercontent.com/64751701/209865097-6a9d958e-2661-4ec3-b175-fe91b3613bef.png)

Together with the call of getuid that indicates that all the flags here are hardcoded and can be called from this binary.

When looking up the other boxes we can see different strings. Unfortunately they seem to be encrypted.
![image](https://user-images.githubusercontent.com/64751701/209864638-795f6937-b208-45bd-a49e-d4a0c54bd22d.png)

But knowing that the UID are stored in the passwd file and can also be modified with sudo rights, this shows the vulnerability of the file.

Next we will need the SUIDs for all the users _flagXX_:

```shell
level05@SnowCrash:~$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
[...]
flag00:x:3000:3000::/home/flag/flag00:/bin/bash 
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
flag02:x:3002:3002::/home/flag/flag02:/bin/bash 
flag03:x:3003:3003::/home/flag/flag03:/bin/bash 
flag04:x:3004:3004::/home/flag/flag04:/bin/bash 
flag05:x:3005:3005::/home/flag/flag05:/bin/bash 
flag06:x:3006:3006::/home/flag/flag06:/bin/bash 
flag07:x:3007:3007::/home/flag/flag07:/bin/bash 
flag08:x:3008:3008::/home/flag/flag08:/bin/bash 
flag09:x:3009:3009::/home/flag/flag09:/bin/bash 
flag10:x:3010:3010::/home/flag/flag10:/bin/bash 
flag11:x:3011:3011::/home/flag/flag11:/bin/bash 
flag12:x:3012:3012::/home/flag/flag12:/bin/bash 
flag13:x:3013:3013::/home/flag/flag13:/bin/bash 
flag14:x:3014:3014::/home/flag/flag14:/bin/bash 
```

We now create a new user on our host machine. With our sudo privileges, we change the suid of the created user to the suid of the user _flagXX_ (flag00:3000, flag01:3001, ..., flag14:3014).
Once changed we just use `su [NEWUSER]` and execute the binary `./PATH/getflag`.
This can be done for every level. Just keep in mind that you need to enter a new shell with the dummy user after updating the SUID.

