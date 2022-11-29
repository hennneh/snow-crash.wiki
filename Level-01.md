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
Password information (together with other ones) of all users are stored in the passwd and shadows file and can be read with the respective permissions. [[1]](https://www.linode.com/docs/guides/linux-users-and-groups/)

In our case shadows read permissions are not granted, but we can go through the passwd file. For user flag01 the encrypted password is directly stored in that file.

```shell
level01@SnowCrash:~$ cat /etc/passwd
[...]
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
[...]
```

The encryption used can then be found on the man page of shadow [[3]](https://man7.org/linux/man-pages/man5/shadow.5.html) and crypt [[4]](https://man7.org/linux/man-pages/man3/crypt.3.html).

As the value only contains 13 characters, it can be assumed that the default encryption was used, which is the Data Encryption Standard (DES). [[5]](https://en.wikipedia.org/wiki/Data_Encryption_Standard)

To decrypt the password we can use either hashcat or Jack the ripper. [[6]](https://null-byte.wonderhowto.com/how-to/crack-shadow-hashes-after-getting-root-linux-system-0186386/)

In the following both approaches will be described.

## Hashcat
For Ubuntu hascat can be installed as described in [[6]](https://infosecscout.com/install-hashcat-on-ubuntu/)
Basic tutorials ([[8]](https://linuxhint.com/hashcat-tutorial/), [[9]](https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-3-using-hashcat-0156543/)) give a rough overview on how hashcat can be used.

First of all we need to figure out the hash mode that is necessary to decrypt the given password. To see all modes available the --help functionality can be used.
```shell
~$ hashcat --help
```
When searching for DES. we get two possible results:
```shell
[...]
14000 | DES (PT = $salt, key = $pass)                    | Raw Cipher, Known-Plaintext attack
[...]
```
and
```shell
[...]
1500 | descrypt, DES (Unix), Traditional DES            | Operating Systems
[...]
```
If you are unsure, which one to use, you can have a look at the example hashes on the hashcat wiki. [[10]](https://hashcat.net/wiki/doku.php?id=example_hashes)

Also the available attack modes can bee found here.
```shell
- [ Attack Modes ] -

  # | Mode
 ===+======
  0 | Straight
  1 | Combination
  3 | Brute-force
  6 | Hybrid Wordlist + Mask
  7 | Hybrid Mask + Wordlist
```

The mode 1500 seems to be the right fit and as we have no clue about the nature of the password we just take the attack type for brute-forcing [[11]](https://en.wikipedia.org/wiki/Brute-force_search) the password.

```shell
~$ hashcat --force -m 1500 -a 3 42hDRfypTqqnw -O
[...]
```
With that modes Hashcat will now try to find valid passwords for 1-8 characters.

Guess.mask and Guess.charset can be modified, but also here the lack of knowledge about the password (lowercase, uppercase, digits etc.) would probably not add any value compared to the hashcat standard decryption, which is as follows:

For every possible amount of characters (1 -8) hashcat starts a separate attempt.
The mask itself can be also explicitly defined with the notation
```?x```
for every character. 'x' here stands for a defined charset. It can be directly modified in the mask provided within the used hascat command. For example '?u?ld?ld' searches for a 3 character long password where the first character is an uppercase letter and the second and third character are lowercase letters or digits between 0 and 9.
Hashcat itself uses defined charsets (between 1 and 4) where i.e. 1 is defined as '?u' and 2 as '?ld'. In our example it would look as follows: '?1?2?2'.[[12]](https://hashcat.net/wiki/doku.php?id=mask_attack)


https://hashcat.net/forum/thread-8980.html

## Jack the Ripper


# Resources
[1] https://www.linode.com/docs/guides/linux-users-and-groups/

[2] https://linux.die.net/man/5/passwd

[3] https://man7.org/linux/man-pages/man5/shadow.5.html

[4] https://man7.org/linux/man-pages/man3/crypt.3.html

[5] https://en.wikipedia.org/wiki/Data_Encryption_Standard

[6] https://null-byte.wonderhowto.com/how-to/crack-shadow-hashes-after-getting-root-linux-system-0186386/

[7] https://infosecscout.com/install-hashcat-on-ubuntu/

[8] https://linuxhint.com/hashcat-tutorial/

[9] https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-3-using-hashcat-0156543/

[10] https://hashcat.net/wiki/doku.php?id=example_hashes

[11] https://en.wikipedia.org/wiki/Brute-force_search

[12] https://hashcat.net/wiki/doku.php?id=mask_attack

[13] https://hashcat.net/forum/thread-8980.html

[14] https://hashcat.net/wiki/doku.php?id=frequently_asked_questions#what_is_a_potfile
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
