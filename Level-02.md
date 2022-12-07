# Abstract

```shell
level02@SnowCrash:~$ ls
level02.pcap
```

```shell
~$ scp -P 4242 level02@192.168.178.44:level02.pcap .
```

Open file `level02.pcap` with Wireshark/Cloudshark and analyze tcp streams:

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206206281-7c859f29-e75c-4963-8092-a078a3688c81.png">

Remove non-printables leads to password `ft_waNDReL0L` for _flag02_.

# Steps

When checking the content of level02 home folder with `ls`, we can see the file `level02.pcap`. 

```shell
level02@SnowCrash:~$ ls
level02.pcap
```

To further analyze the [pcap](https://github.com/hennneh/snow-crash/wiki/General-Information#pcap) file we are going to copy it now to our host machine with [scp](https://github.com/hennneh/snow-crash/wiki/General-Information#scp).

```shell
~$ scp -P 4242 level02@192.168.178.44:level02.pcap .
```

Once copied we can check it's content with i.e [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information#wireshark) or [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information#cloudsharkorg) (see [Appendix -> Cloudshark](https://github.com/hennneh/snow-crash/wiki/Level-02#cloudshark)).

# Resources

# Appendix

https://wiki.wireshark.org/SampleCaptures

https://www.reviversoft.com/en/file-extensions/pcap

http://mikiwiki.org/wiki/scp_(Shell-Befehl)

https://www.infosecmatter.com/capture-passwords-using-wireshark/

https://www.wireshark.org/docs/wsug_html/#ChAdvFollowStreamSection

<img width="1440" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/70098821/204372926-b98c9a65-a2b7-40a8-be65-ae8c35d010f2.png">

# Cloudshark
Upload file -> Analysis tools -> Follow Stream
Filter conversations and change radio box to Hex dump

Follow TCP: tcp.stream eq 0 in level02.pcap

```shell
[...]
000000B2 6c                      　                       l
000000B3 65                      　                       e
000000B4 76                      　                       v
000000B5 65                      　                       e
000000B6 6c                      　                       l
000000B7 58                      　                       X
000000B8 0d                      　                       .
000000B9 66                      　                       f
000000BA 74                      　                       t
000000BB 5f                      　                       _
000000BC 77                      　                       w
000000BD 61                      　                       a
000000BE 6e                      　                       n
000000BF 64                      　                       d
000000C0 72                      　                       r
000000C1 7f                      　                       .
000000C2 7f                      　                       .
000000C3 7f                      　                       .
000000C4 4e                      　                       N
000000C5 44                      　                       D
000000C6 52                      　                       R
000000C7 65                      　                       e
000000C8 6c                      　                       l
000000C9 7f                      　                       .
000000CA 4c                      　                       L
000000CB 30                      　                       0
000000CC 4c                      　                       L
000000CD 0d                      　                       .
```
7f is the ASCII Code for del. So the password is `ft_waNDReL0L`.

```shell
level02@SnowCrash:~$ su flag02
Password:
Don't forget to launch getflag !
flag02@SnowCrash:~$ getflag
Check flag.Here is your token : kooda2puivaav1idi4f57q8iq
```
