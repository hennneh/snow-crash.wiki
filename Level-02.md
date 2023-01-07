# Abstract

```console
level02@SnowCrash:~$ ls
level02.pcap
```

```console
~$ scp -P 4242 level02@192.168.178.44:level02.pcap .
```

Open file `level02.pcap` with Wireshark/Cloudshark and analyze tcp streams:

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206221835-af30c89e-c978-46c9-8b27-a8025d2f8c03.png">

Remove/Apply non-printables leads to password `ft_waNDReL0L` for _flag02_.

```console
level08@SnowCrash:~$ su flag02
Password: 
Don't forget to launch getflag !
flag08@SnowCrash:~$ getflag
Check flag.Here is your token : kooda2puivaav1idi4f57q8iq
```

# Steps

## Initial indications

```console
level02@SnowCrash:~$ ll
total 12
----r--r-- 1 flag02 level02 8302 Aug 30  2015 level02.pcap
```

```console
level02@SnowCrash:~$ find / -user flag02 -print 2>/dev/null
level02@SnowCrash:~$
```

Upon login we find a file called `level02.pcap`. 

To further analyze the [pcap](https://github.com/hennneh/snow-crash/wiki/General-Information#pcap) file we are going to copy it now to our host machine with [scp](https://github.com/hennneh/snow-crash/wiki/General-Information#scp).

```console
~$ scp -P 4242 level02@192.168.178.44:level02.pcap .
```

Once copied we can check it's content with i.e [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information#wireshark) or [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information#cloudsharkorg) (see [Appendix -> Cloudshark](https://github.com/hennneh/snow-crash/wiki/Level-02#cloudshark)).

## Get password with Wireshark

After uploading the file to Wireshark, we can see the following content:

<img width="1440" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/70098821/204372926-b98c9a65-a2b7-40a8-be65-ae8c35d010f2.png">

We can see that 95 packages have been sent. For additional checks of the data transfer we can perform the following: [[1]](https://www.activecountermeasures.com/want-to-see-what-port-is-most-commonly-used-in-a-packet-capture-file-video-blog/)

```console
~$ tcpdump -qtnp -r level02.pcap 2>/dev/null | awk '{print $2 " " $5 "\n" $4 " " $5}' | sed -e 's/: / /' -e 's/^.*\.//' | sort | uniq 
-c | sort -nr
     95 39247 tcp
     95 12121 tcp
```

All transmitted packages concern ports 39247 and 12121 and use the Transmission Control Protocol ([TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)).

To get further information on the stream between the client and server, Wireshark has the possibility to analyze the tcp stream directly (Analyze -> Follow -> TCP Stream). [[2]](https://www.infosecmatter.com/capture-passwords-using-wireshark/), [[3]](https://hub.packtpub.com/wireshark-working-packet-streams/) By default, Wireshark displays both client and server data. You can select the entire conversation to switch between both, client to server, or server to client data. [[4]](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html).

The entire conversation looks as follows:

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206221835-af30c89e-c978-46c9-8b27-a8025d2f8c03.png">

The filter on only the client data gives us the following:

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206220900-a127a202-e080-4c61-9659-e57854ccf165.png">

The `.` are non-printables and by changing the view from ASCII to Hex Dump we can see, that in this case they refer to the hex code 7f. 

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206223748-14541205-0b0a-4c56-93c0-cbf916722b9a.png">

7f is the ASCII Code 127 and represents the delete control character (also called DEL). [[5]](https://en.wikipedia.org/wiki/Delete_character)

So the password is `ft_waNDReL0L`.

```console
level02@SnowCrash:~$ su flag02
Password:
Don't forget to launch getflag !
flag02@SnowCrash:~$ getflag
Check flag.Here is your token : kooda2puivaav1idi4f57q8iq
```

# Sources

[1] https://www.activecountermeasures.com/want-to-see-what-port-is-most-commonly-used-in-a-packet-capture-file-video-blog/

[2] https://www.infosecmatter.com/capture-passwords-using-wireshark/

[3] https://hub.packtpub.com/wireshark-working-packet-streams/

[4] https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html

[5] https://en.wikipedia.org/wiki/Delete_character

# Appendix

## Additional information on Wireshark

Once we follow the stream of our pcap file the filter `tcp.stream eq 0` is set. This index is set by Wireshark automatically. [[fff]](https://stackoverflow.com/questions/6076897/follow-tcp-stream-where-does-field-stream-index-come-from)

[Additional TCP Analysis](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTCPAnalysis.html)

## Cloudshark

The approach is almost identical to [Wireshark](https://github.com/hennneh/snow-crash/wiki/Level-02#get-password-with-wireshark), except that we work directly in the browser.
Upload file -> Analysis tools -> Follow Stream
Filter conversations and change radio box to Hex dump leads to:

<img width="60%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/206230643-2be899ed-bc3f-48eb-93c2-eecef5785ed8.png">

Also here we can see, that after removing/applying the delete control character the password is `ft_waNDReL0L`.

```console
level02@SnowCrash:~$ su flag02
Password:
Don't forget to launch getflag !
flag02@SnowCrash:~$ getflag
Check flag.Here is your token : kooda2puivaav1idi4f57q8iq
```
