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


[s]tatus [p]ause [b]ypass [c]heckpoint [q]uit => s
                                                                                                                                                                                                                                                                                                                                                                                                                                          Session..........: hashcat
                                                                                                                                                                                                                    Status...........: Running
                                                                                                                                                                                                                    Hash.Type........: descrypt, DES (Unix), Traditional DES
                                                                                                                                                                                      Hash.Target......: 42hDRfypTqqnw
                                                                                                                                                                                                              Time.Started.....: Tue Nov 29 13:57:40 2022 (19 mins, 26 secs)
                                                                                                                                                                                Time.Estimated...: Tue Nov 29 17:05:39 2022 (2 hours, 48 mins)
                                                                                                                                                                                Guess.Mask.......: ?1?2?2?2?2?2?2 [7]
                                                                                                                                                                                                         Guess.Charset....: -1 ?l?d?u, -2 ?l?d, -3 ?l?d*!$@_, -4 Undefined
                                                                                                                                                                             Guess.Queue......: 7/8 (87.50%)
                                                                                                                                                                                                               Speed.#1.........: 11976.2 kH/s (9.66ms) @ Accel:8 Loops:1024 Thr:1 Vec:8
                                                                                                                                                                     Recovered........: 0/1 (0.00%) Digests, 0/1 (0.00%) Salts
                                                                                                                                                                                     Progress.........: 13845651456/134960504832 (10.26%)
                                                                                                                                                                                          Rejected.........: 0/13845651456 (0.00%)
                                                                                                                                                                                                      Restore.Point....: 172288/1679616 (10.26%)
                                                                                                                                                                                                    Restore.Sub.#1...: Salt:0 Amplifier:15360-16384 Iteration:0-1024
                                                                                                                                                                              Candidates.#1....: Rws8zbi -> httkiy2
                                                                                                                                                                                                                                                                                                                                                                                                                                                       42hDRfypTqqnw:abcdefg

                                                                                                                                                                                                                                                                                                                                                                                                                                                                       Session..........: hashcat
                                                                                                                                                                                                                    Status...........: Cracked
                                                                                                                                                                                                                    Hash.Type........: descrypt, DES (Unix), Traditional DES
                                                                                                                                                                                      Hash.Target......: 42hDRfypTqqnw
                                                                                                                                                                                                              Time.Started.....: Tue Nov 29 13:57:40 2022 (45 mins, 52 secs)
                                                                                                                                                                                Time.Estimated...: Tue Nov 29 14:43:32 2022 (0 secs)
                                                                                                                                                                                          Guess.Mask.......: ?1?2?2?2?2?2?2 [7]
                                                                                                                                                                                                         Guess.Charset....: -1 ?l?d?u, -2 ?l?d, -3 ?l?d*!$@_, -4 Undefined
                                                                                                                                                                             Guess.Queue......: 7/8 (87.50%)
                                                                                                                                                                                                               Speed.#1.........: 11525.6 kH/s (10.14ms) @ Accel:8 Loops:1024 Thr:1 Vec:8
                                                                                                                                                                    Recovered........: 1/1 (100.00%) Digests, 1/1 (100.00%) Salts
                                                                                                                                                                                 Progress.........: 32490622976/134960504832 (24.07%)
                                                                                                                                                                                          Rejected.........: 0/32490622976 (0.00%)
                                                                                                                                                                                                      Restore.Point....: 404352/1679616 (24.07%)
                                                                                                                                                                                                    Restore.Sub.#1...: Salt:0 Amplifier:0-1024 Iteration:0-1024
                                                                                                                                                                                   Candidates.#1....: sarer93 -> 6bcgo09
                                                                                                                                                                                                                                                                                                                                                                                                                                                       Started: Tue Nov 29 13:47:44 2022
                                                                                                                                                                                                             Stopped: Tue Nov 29 14:43:34 2022 


***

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


Optional:
```shell
~$ cd .hashcat/
~/.hashcat$ cat hashcat.potfile 
42hDRfypTqqnw:abcdefg
```

## John the Ripper


***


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


***

Appendix