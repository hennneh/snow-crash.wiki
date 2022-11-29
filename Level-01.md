# Abstract

```shell
level01@SnowCrash:~$ cat /etc/passwd
[...]
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
[...]
```

```shell
~$ hashcat --force -m 1500 -a 3 42hDRfypTqqnw -O
[...]
```
![hashcat](https://user-images.githubusercontent.com/70098821/204557038-f0df3852-8d01-4ea4-a1f4-b3ba2669b13f.JPG)


Optional:
```shell
~$ cd .hashcat/
~/.hashcat$ cat hashcat.potfile 
42hDRfypTqqnw:abcdefg
```


# Steps
# Resources
[1] https://www.linode.com/docs/guides/linux-users-and-groups/

[2] https://man7.org/linux/man-pages/man5/shadow.5.html

[3] https://man7.org/linux/man-pages/man3/crypt.3.html

[4] https://en.wikipedia.org/wiki/Data_Encryption_Standard

[5] https://en.wikipedia.org/wiki/Salt_(cryptography)

[6] https://null-byte.wonderhowto.com/how-to/crack-shadow-hashes-after-getting-root-linux-system-0186386/

[7] https://infosecscout.com/install-hashcat-on-ubuntu/

[8] https://linuxhint.com/hashcat-tutorial/

[9] https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-3-using-hashcat-0156543/

[10] https://hashcat.net/wiki/doku.php?id=frequently_asked_questions#what_is_a_potfile
**********************************************************************************
# Searching standard locations for passwords
https://www.linode.com/docs/guides/linux-users-and-groups/

## What kind of encryption is used
https://man7.org/linux/man-pages/man5/shadow.5.html

https://man7.org/linux/man-pages/man3/crypt.3.html

### Details on used encryption
https://en.wikipedia.org/wiki/Data_Encryption_Standard

https://en.wikipedia.org/wiki/Salt_(cryptography)

# Tools for decrypting
https://null-byte.wonderhowto.com/how-to/crack-shadow-hashes-after-getting-root-linux-system-0186386/

## Hashcat

### Installation
https://infosecscout.com/install-hashcat-on-ubuntu/

### How to use Hashcat

https://linuxhint.com/hashcat-tutorial/

https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-3-using-hashcat-0156543/

![hashcat](https://user-images.githubusercontent.com/70098821/204557038-f0df3852-8d01-4ea4-a1f4-b3ba2669b13f.JPG)


### 

https://hashcat.net/wiki/doku.php?id=example_hashes

https://hashcat.net/forum/thread-8980.html

https://hashcat.net/wiki/doku.php?id=mask_attack


### View already decrypted hashes
https://hashcat.net/wiki/doku.php?id=frequently_asked_questions#what_is_a_potfile

/home/xxx/.hashcat

![image](https://user-images.githubusercontent.com/64751701/204439541-89a2bcaa-2884-4b31-82cb-326c0bc9390a.png)


## John the Ripper (tba)
