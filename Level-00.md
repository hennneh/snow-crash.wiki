# Abstract

```console
level00@SnowCrash:~$ find / -user flag00 -print 2>/dev/null
/usr/sbin/john
/rofs/usr/sbin/john
level00@SnowCrash:~$ cat /usr/sbin/john
cdiiddwpgswtgt
level00@SnowCrash:~$ cat /usr/sbin/john | tr "[a-z]" "[l-za-k]"
nottoohardhere
level08@SnowCrash:~$ su flag00
Password: 
Don't forget to launch getflag !
flag08@SnowCrash:~$ getflag
Check flag.Here is your token : x24ti5gi3x0ol2eh4esiuxias
```

***

# Steps

## Initial indications

```console
level00@SnowCrash:~$ ll
total 0
```

```console
level00@SnowCrash:~$ find / -user flag00 -print 2>/dev/null
/usr/sbin/john
/rofs/usr/sbin/john
```

The only interesting file we find is `/usr/sbin/john` which contains `cdiiddwpgswtgt`. Unfortunately this doesn't work as the password for _flag00_.

## Decypher

Maybe it's encrypted? Let's try a simple caesar shift! We could use a website like dcode.fr or write our own little [script](https://github.com/hennneh/snow-crash/blob/master/level00/caesar.sh). [[1]](http://practicalcryptography.com/cryptanalysis/text-characterisation/identifying-unknown-ciphers/), [[2]](http://practicalcryptography.com/cryptanalysis/text-characterisation/monogram-bigram-and-trigram-frequency-counts/#monogram-counts), [[3]](http://practicalcryptography.com/cryptanalysis/text-characterisation/index-coincidence/), [[4]](https://www.dcode.fr/index-coincidence#:~:text=What%20is%20the%20index%20of,index%20of%20coincidence%20of%200.0667.)

```shell
for i in {0..25}; do
	echo $1 | tr $(printf %${i}s | tr ' ' '.')\a-z a-za-z
done
```

The script simply loopes over our input character by character and uses `tr` to replace or "translate" the current character with another character, which is the amount of `i` higher in the ascii table. As we know that the input only contains letters, we can then loop back around to the beginning of the alphabet after reaching the last letter. We repeat this process 26 times, so that we have all the possible shifts. Then we only need to take a closer look at which output might be fitting as our password. [[5]](https://gist.github.com/IQAndreas/030b8e91a8d9a407caa6), [[6]](https://chris-lamb.co.uk/posts/decrypting-caesar-cipher-using-shell)
 
After shifting the contents of the file we get `nottoohardhere` as the output. [[7]](https://www.dcode.fr/cipher-identifier), [[8]](https://www.dcode.fr/cipher-disk), [[9]](https://www.dcode.fr/shift-cipher), [[10]](https://www.dcode.fr/caesar-cipher), [[11]](https://www.dcode.fr/rot-cipher)

Let's try switching the user to _flag00_ with this as the password.

```shell
su flag00
```

And we're in! Let's get the flag.

```shell
getflag
```

With `x24ti5gi3x0ol2eh4esiuxias` as the password we can move on to _level01_. 

```shell
su level01
```

***

# Sources

[1] http://practicalcryptography.com/cryptanalysis/text-characterisation/identifying-unknown-ciphers/

[2] http://practicalcryptography.com/cryptanalysis/text-characterisation/monogram-bigram-and-trigram-frequency-counts/#monogram-counts

[3] http://practicalcryptography.com/cryptanalysis/text-characterisation/index-coincidence/

[4] https://www.dcode.fr/index-coincidence#:~:text=What%20is%20the%20index%20of,index%20of%20coincidence%20of%200.0667.

[5] https://gist.github.com/IQAndreas/030b8e91a8d9a407caa6

[6] https://chris-lamb.co.uk/posts/decrypting-caesar-cipher-using-shell

[7] https://www.dcode.fr/cipher-identifier

[8] https://www.dcode.fr/cipher-disk

[9] https://www.dcode.fr/shift-cipher

[10] https://www.dcode.fr/caesar-cipher

[11] https://www.dcode.fr/rot-cipher



***

# Appendix

## What didn't work

Using the `groups` command to list all the groups _level00_ and _flag00_ are part of didn't bear any promising results. 