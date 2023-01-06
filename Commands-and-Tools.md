# CLI Tools

## scp

**scp** copies files between hosts on a network. It uses ssh for data transfer, and uses the same authentication and provides the same security as a login session. [[1]](https://man7.org/linux/man-pages/man1/scp.1.html)

The syntax for copying a file from the remote machine to the host machines current directory is `scp -P [Port] [Username]@[Remotehost]:[Path/Filename] [Destination] `. If you want the copy to be stored in the directory you are currently in, just choose `.` as destination. [[2]](http://mikiwiki.org/wiki/scp_(Shell-Befehl))


## hashcat

**hashcat** is a free advanced password recovery tool with over 350+ hash-types. [[vvv]](https://hashcat.net/hashcat/)
You can specifically choose from different hash-types and define the mode of attack, like Brute-Force attack, dictionary attack etc. [[ddd]](https://hashcat.net/wiki/doku.php?id=hashcat)

For Ubuntu hashcat can be installed via package manager (APT) by using the following command [[9]](https://infosecscout.com/install-hashcat-on-ubuntu/):
```shell
sudo apt install hashcat
```

Basic tutorials give a rough overview on how hashcat can be used, in example modifying charsets, how to use different attack modes and define wordlists. [[10]](https://linuxhint.com/hashcat-tutorial/), [[11]](https://null-byte.wonderhowto.com/how-to/hack-like-pro-crack-passwords-part-3-using-hashcat-0156543/), [[12]](https://null-byte.wonderhowto.com/how-to/crack-shadow-hashes-after-getting-root-linux-system-0186386/)

For finding the right encryption mode the example hashes provided in the hashcat documentation come in quite handy. [[jjj]](https://hashcat.net/wiki/doku.php?id=example_hashes)

### hashcat standard decryption

If not specified, the hashcat standard decryption will try to find valid password for 1-8 characters. Each attempt has it's own guess mask, that defines a seperate charset for every character at this specific password length.
The default Guess.mask and Guess.Charset look as follows (example password length 7):

```shell
Guess.Mask.......: ?1?2?2?2?2?2?2 [7]
Guess.Charset....: -1 ?l?d?u, -2 ?l?d, -3 ?l?d*!$@_, -4 Undefined
```

For every possible amount of characters (1 -8) hashcat starts a separate attempt.
The mask itself can be also explicitly defined with the notation `?x`
for every character. `x` here stands for a defined charset. It can be directly modified in the mask provided within the used hashcat command. For example `?u?ld?ld` searches for a 3 character long password where the first character is an uppercase letter and the second and third character are lowercase letters or digits between 0 and 9.
Hashcat itself uses defined charsets (between 1 and 4) where i.e. `1` is defined as `?u` and `2` as `?ld`. In our example it would look as follows: `?1?2?2`.[[14]](https://hashcat.net/wiki/doku.php?id=mask_attack), [[15]](https://hashcat.net/forum/thread-8980.html)

### hashcat potfiles

If the password got decrypted it will be stored in the `hashcat.potfile`. [[16]](https://hashcat.net/wiki/doku.php?id=frequently_asked_questions#what_is_a_potfile
) If you try to decrypt it again, hashcat will not start the decryption but instead inform you that you could just simply check the password, i.e. with `cat PATH/hashcat.potfile`.

## hydra

**hydra** is a parallelized login cracker which supports numerous protocols to attack. It is very fast and flexible, and new modules are easy to add. [[xxx]](https://github.com/vanhauser-thc/thc-hydra)

With `dpl4hydra` we can also generate password lists to bruteforce user credentials. [[xxx]](https://www.kali.org/tools/hydra/)

## Netcat (nc)

**Netcat** is a computer networking utility for reading from and writing to network connections using TCP or UDP. [[eee]](https://en.wikipedia.org/wiki/Netcat) It can open TCP connections, send UDP packets, listen on arbitrary TCP and UDP ports, perform port scans and handle both IPv4 and IPv6.[[hhh]](https://linux.die.net/man/1/nc)

### Netcat port scanning

The command to scan for open ports is of form `nc -z -v [IP] [PORTS] 2>&1 | grep "succeeded"`. The `-z` flag can be used to tell nc to report open ports, rather than initiate a connection. with `-v` we will get more verbose output. As netcat prints the port scanning output to the `stderr` file descriptor, we need to [redirect](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#file-descriptor-redirection) it to the `stdout` one so that `grep` can filter the desired information. [[yyy]](https://www.cyberciti.biz/faq/linux-port-scanning/), [[xxx]](https://unix.stackexchange.com/questions/292844/how-to-filter-the-success-message-when-using-nc-port-scan)

### Netcat port listening

If we have identified open ports, we can also try to listen to them with `nc -l -k [PORT]`.
`-l` is to specify that `nc` should listen for an incoming connection rather than initiate a connection to a remote host. `-k` forces `nc` to stay listening for another connection after its current connection is completed. It can't be used without the `-l` option. This combination might come in handy when i.e. there is only a minimal timeframe for an exploit that is repeated in an endless loop.

## nmap

`nmap` is a network exploration tool than can be used to do security and port scans. It is developed to scan large networks with raw IP packets and provide information over available hosts, their OS and the services they are running. [[xxx]](https://linux.die.net/man/1/nmap)

We can use `nmap` to check on a single host which ports `-p-` are accessible and determine their services/versions `-sV`. Therefore we simply have to run it in port scanning and verbose mode on the host we want more information on: `sudo nmap -p- -sV -O 127.0.0.1`. The `-O` switch actives the OS detection, which might come in handy for further vulnerability analysis.

## ltrace/strace

`ltrace` and `strace` are programs that intercept and record system calls, signals and dynamic library calls of the specified command. The parameters of the invoked functions and system calls will then be shown. [[xxx]](https://man7.org/linux/man-pages/man1/ltrace.1.html) [[xxx]](https://man7.org/linux/man-pages/man1/strace.1.html)

To run it simply use the program you want to trace as the argument after the `ltrace` or `strace` call: `ltrace ./myprogram arg1`

## find

`find` is searching for files in a directory hierarchy. It does that beginning from the provided starting point and moves down all the subdirectories. If no starting point is provided it assumes the current working directory. [[xxx]](https://man7.org/linux/man-pages/man1/find.1.html)

To look for files that are owned by a specific user we can utilize the `-user` option and filter the output with the `-print` option where we redirect all error output into the void. This would be one example `find / -user flag00 -print 2>/dev/null`. [[lll]](https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/), [[bbb]](https://www.cyberciti.biz/faq/bash-find-exclude-all-permission-denied-messages/)

## ls

`ls` lists the contents of a directory. [[xxx]](https://man7.org/linux/man-pages/man1/ls.1.html)

It is used as follows: `ls [OPTIONS] [FILE]`
For convenience we us the alias `ll` for `ls -l` where the flag `-l` provides us with more information and a list view.

## ln

`ln` is used to create links to files. They can either be the default hard links or they can be symbolic links. Hard links are simply another name for an existing file and they are indistinguishable from the file they are linking to. Symbolic links (`-s`) however are only referring to the linked file by name and not always dereferenced for all operations; e.g. deletion. [[xxx]](https://man7.org/linux/man-pages/man1/ln.1.html)
To overwrite an already existing symbolic link the switch `-f` has to be set.

The most common usage is `ln [OPTIONS] [TARGET] [LINKNAME]` [[xxx]](https://www.gnu.org/software/coreutils/manual/html_node/ln-invocation.html#ln-invocation)

## gdb

**GDB** stands for the **G**nu **D**e**B**ugger. It is a powerful source-level debugging package that offers extensive facilities for tracing and altering the execution of computer programs. It is possible to step through the code, set breakpoints, examine and change the values of programs' internal variables, and even call functions independently of the program's normal behavior. [[4]](https://en.wikipedia.org/wiki/GNU_Debugger), [[5]](https://www.sciencedirect.com/topics/computer-science/gnu-debugger)

## file descriptor redirection

Sometimes is is useful to filter the output of a command or make it accessible to other commands via file descriptor redirection. [[hhh]](https://tldp.org/LDP/abs/html/io-redirection.html)

I.e. certain outputs in netcat go to `stderr` what makes it impossible to search for specific parts with `grep` without using a file redirection from `stderr` to `stdout` with `2>&1`. The `&` is important, so that the output goes to the `stdout` file desriptor and not to a file with the name _1_. [[rrr]](https://stackoverflow.com/questions/818255/what-does-21-mean)

Also some commands generate a bunch of `stderr` output that is unnecessary and we are most of the time only interested in the successful ones that can be seen in `stdout`. For that we can just redirect the `stderr` into the void with `2>/dev/null`.

# Scripting Languages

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

## AWK Scripting

AWK is a scripting language designed for text extraction and processing. [[eee]](https://snipcademy.com/shell-scripting-awk)

AWK is line orientated, what means that every line from the input is read separately and an action on it is executed. 
The essential organization of an AWK program follows the form `pattern { action }`
The basic structure of the script is defined as

```console
BEGIN { print "START" }
      { print         }
END   { print "STOP"  }
```
The action of the `BEGIN` pattern is executed before the first line of the input is read, the action of the `END` pattern is executed after the last line was read (and an action on was executed). The pattern we can see in the middle line is the default pattern, which is something that matches every line. It is also called the blank or null pattern. [[qqq]](https://www.grymoire.com/Unix/Awk.html#uh-1)



# Browser Applications

## cloudshark.org

**CloudShark** enables network and security teams to organize, analyze, and collaborate on packet captures. [[18]](https://www.qacafe.com/analysis-tools/cloudshark/)

It is essentially a lightweight mock-up of the [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#wireshark) packet analysis interface ported to be completely web-based. To open a capture file in CloudShark, you can upload it directly, reference it by URL, or email it. [[19]](https://packetlife.net/blog/2010/jun/22/cloudshark-brings-wireshark-web/)

As CloudShark is not for free (except of a first trial month) it was only used once in that project, to get some experience and compare the functionalities with [Wireshark](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#wireshark).

## dcode.fr

[dCode](https://www.dcode.fr/en) automatically decodes a large variety of encryptions. It has a huge library of scripts for decoding or encoding messages with standard cryptography techniques.
In addition dCode provides theoretical background on different encryption algorithms and also useful tools like its cipher identifier (that recognizes automatically more than 200 ciphers).

# Desktop Applications

## Wireshark

**Wireshark** is a free and open-source packet analyzer for graphical packet-capture and protocol-analysis. It comes with a graphical front-end and integrated sorting and filtering options. [[4]](https://en.wikipedia.org/wiki/Wireshark)

In this project it is used as an alternative to [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#cloudsharkorg) for analyzing [pcap files](https://github.com/hennneh/snow-crash/wiki/General-Information/_edit#pcap).

## IDA

# Other

## pcap

In the field of computer network administration, **pcap** is an application programming interface (API) for capturing network traffic. [[3]](https://en.wikipedia.org/wiki/Pcap)

pcap files can be opened with tools like [Wireshark](https://github.com/hennneh/snow-crash/wiki/General-Information#wireshark) or [Cloudshark](https://github.com/hennneh/snow-crash/wiki/General-Information#cloudsharkorg). [[xxx]](https://www.reviversoft.com/en/file-extensions/pcap)