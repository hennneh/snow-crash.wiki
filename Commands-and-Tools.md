# Recommended Commands and Tools from [Subject](https://cdn.intra.42.fr/pdf/pdf/67418/en.subject.pdf) 

## scp

**scp** copies files between hosts on a network. It uses ssh for data transfer, and uses the same authentication and provides the same security as a login session. [[1]](https://man7.org/linux/man-pages/man1/scp.1.html)

The syntax for copying a file from the remote machine to the host machines current directory is `scp -P "Port" "Username"@"Remotehost":"Path/Filename" . `. [[2]](http://mikiwiki.org/wiki/scp_(Shell-Befehl))


# Recommended Commands and Tools from [Intra Video](https://elearning.intra.42.fr/notions/snow-crash/subnotions/snow-crash/videos/snow-crash) 

<img width="30%" alt="Screenshot 2022-11-28 at 20 04 06" src="https://user-images.githubusercontent.com/64751701/204431152-d93d1c18-b69e-4c6f-a8ad-948da99f7312.png">

## pcap

In the field of computer network administration, **pcap** is an application programming interface (API) for capturing network traffic. [[3]](https://en.wikipedia.org/wiki/Pcap)

pcap files can be opened with tools like [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information#wireshark) or [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information#cloudsharkorg). [[xxx]](https://www.reviversoft.com/en/file-extensions/pcap)

## gdb

**GDB** stands for the **G**nu **D**e**B**ugger. It is a powerful source-level debugging package that offers extensive facilities for tracing and altering the execution of computer programs. It is possible to step through the code, set breakpoints, examine and change the values of programs' internal variables, and even call functions independently of the program's normal behavior. [[4]](https://en.wikipedia.org/wiki/GNU_Debugger), [[5]](https://www.sciencedirect.com/topics/computer-science/gnu-debugger)

## John

**John the Ripper** is an Open Source password security auditing and password recovery tool available for many operating systems. [[6]](https://www.openwall.com/john/)

## Python/Ruby scripting

**Python** is a high-level, general-purpose programming language. [[7]](https://en.wikipedia.org/wiki/Python_(programming_language)) Python is developed under an OSI-approved open source license, making it freely usable and distributable, even for commercial use. [[8]](https://www.python.org/)

**Ruby** is an interpreted, high-level, general-purpose programming language which supports multiple programming paradigms. [[9]](https://en.wikipedia.org/wiki/Ruby_(programming_language)) It is also free to use, copy, modify, and distribute. [[10]](https://www.ruby-lang.org/en/)

## php/perl/lua scripting

**PHP** (recursive acronym for PHP: Hypertext Preprocessor) is a widely-used open source general-purpose scripting language that is geared toward web development and can be embedded into HTML. [[11]](https://www.php.net/manual/en/intro-whatis.php), [[12]](https://en.wikipedia.org/wiki/PHP)

**Perl** is a high-level, general-purpose, interpreted, dynamic programming languages with over 30 years of development. Perl 5 gained widespread popularity in the late 1990s as a CGI scripting language, in part due to its powerful regular expression and string parsing abilities
In addition to CGI, Perl 5 is also used for system administration and network programming. [[13]](https://en.wikipedia.org/wiki/Perl), [[14]](https://www.perl.org/)

**Lua** is a lightweight, high-level, multi-paradigm programming language designed primarily for embedded use in applications.
A dynamically typed language intended for use as an extension language or scripting language, Lua is compact enough to fit on a variety of host platforms. [[15]](https://en.wikipedia.org/wiki/Lua_(programming_language)), [[16]](https://www.lua.org/about.html)

## shell scripting

A shell script is a computer program designed to be run by the Unix shell, a command-line interpreter.
Many modern shells also supply various features usually found only in more sophisticated general-purpose programming languages, such as control-flow constructs, variables, comments, arrays, subroutines and so on. With these sorts of features available, it is possible to write reasonably sophisticated applications as shell scripts. However, they are still limited by the fact that most shell languages have little or no support for data typing systems, classes, threading, complex math, and other common full language features, and are also generally much slower than compiled code or interpreted languages written with speed as a performance goal.
[Perl](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#phpperllua-scripting) can also be embedded in shell scripts. [[17]](https://en.wikipedia.org/wiki/Shell_script)

## cloudshark.org

CloudShark enables network and security teams to organize, analyze, and collaborate on packet captures. [[18]](https://www.qacafe.com/analysis-tools/cloudshark/)

It is essentially a lightweight mock-up of the [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#wireshark) packet analysis interface ported to be completely web-based. To open a capture file in CloudShark, you can upload it directly, reference it by URL, or email it. [[19]](https://packetlife.net/blog/2010/jun/22/cloudshark-brings-wireshark-web/)

## dcode.fr

[dCode](https://www.dcode.fr/en) automatically decodes a large variety of encryptions. It has a huge library of scripts for decoding or encoding messages with standard cryptography techniques.
In addition dCode provides theoretical background on different encryption algorithms and also useful tools like its cipher identifier (that recognizes automatically more than 200 ciphers).

## duckduckgo.com

The [DuckDuckGo](https://duckduckgo.com/) Privacy Essentials desktop extension comes with a tracker blocker, encryption enforcer, and private search engine to gives key privacy protection tools to search and browse privately, curbing the constant monitoring of your Internet activity by companies like Google and Facebook.

# Other Commands and Tools

## hashcat

## Hydra

## wireshark

Wireshark is a free and open-source packet analyzer for graphical packet-capture and protocol-analysis. It comes with a graphical front-end and integrated sorting and filtering options. [[4]](https://en.wikipedia.org/wiki/Wireshark)

In this project it is used as an alternative to [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#cloudsharkorg) for analyzing [pcap files](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#pcap).

## IDA

## ltrace/strace

## find

## ls

## ln

## filedescriptor redirection

2>/dev/null

https://stackoverflow.com/questions/818255/what-does-21-mean
2>&1

## AWK Scripting

https://snipcademy.com/shell-scripting-awk

## netcat