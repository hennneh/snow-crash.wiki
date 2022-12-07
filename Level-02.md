# Abstract

# Steps

# Resources

# Appendix

https://wiki.wireshark.org/SampleCaptures

https://www.reviversoft.com/en/file-extensions/pcap

http://mikiwiki.org/wiki/scp_(Shell-Befehl)

https://www.infosecmatter.com/capture-passwords-using-wireshark/

https://www.wireshark.org/docs/wsug_html/#ChAdvFollowStreamSection

<img width="1440" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/70098821/204372926-b98c9a65-a2b7-40a8-be65-ae8c35d010f2.png">

cloudshark:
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
7f is the ASCII Code for del. So the password is `ft_waNDReL0L`
