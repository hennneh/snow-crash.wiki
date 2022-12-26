# Subject

An ISO, that has to be started within a VM(64bits), is supplied with the project task.
On login you have to provide the **User** of form _levelXX_ with `XX` = {00, 01, ..., 14} with the respective password for that level.
You will find all necessary things for logging in as user _flagXX_ and run the command `getflag`, that will provide you the password for the next level (`LvlPW`).

```shell
level00@SnowCrash:~$ su flag00
Password:
Dont forget to launch getflag !
flag00@SnowCrash:~$ getflag
Check flag.Here is your token : LvlPW
flag00@SnowCrash:~$ su level01
Password:
level01@SnowCrash:~$ _
```

It will not always be possible to log in as _flagXX_. Then other ways like i.e. command injection could be a possible alternative.

The usage of external software is allowed. Also it is recommended to connect via SSH (Port 4242) and make use of the command SCP.



