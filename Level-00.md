# Abstract
```shell
level00@SnowCrash:~$ find / -user flag00 -print 2>/dev/null
/usr/sbin/john
/rofs/usr/sbin/john
level00@SnowCrash:~$ cat /usr/sbin/john
cdiiddwpgswtgt
level00@SnowCrash:~$ cat /usr/sbin/john | tr "[a-z]" "[l-za-k]"
nottoohardhere
```

***


# Steps
Upon login we're greeted by an empty home directory. The hidden files aren't of much use and our user isn't part of any interesting group. We also can't see the other users home directories and the user _flag00_ is also in no special group. Let's see which files they own! [[1]](https://www.cyberciti.biz/faq/bash-find-exclude-all-permission-denied-messages/) [[11]](https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/)

```shell
find / -user flag00 -print 2>/dev/null
```
The only interesting file we find is `/usr/sbin/john` which contains `cdiiddwpgswtgt`. Unfortunately this doesn't work as the password for _flag00_.

Maybe it's encrypted? Let's try a simple caesar shift! We could use [dcode](https://www.dcode.fr/caesar-cipher) or write our own little [script](https://github.com/hennneh/snow-crash/blob/master/level00/caesar.sh). [[2]](http://practicalcryptography.com/cryptanalysis/text-characterisation/identifying-unknown-ciphers/) [[3]](http://practicalcryptography.com/cryptanalysis/text-characterisation/monogram-bigram-and-trigram-frequency-counts/#monogram-counts) [[4]](http://practicalcryptography.com/cryptanalysis/text-characterisation/index-coincidence/) [[5]](https://www.dcode.fr/index-coincidence#:~:text=What%20is%20the%20index%20of,index%20of%20coincidence%20of%200.0667.)

```shell
for i in {0..25}; do
	echo $1 | tr $(printf %${i}s | tr ' ' '.')\a-z a-za-z
done
```

The script simply loopes over our input character by character and uses `tr` to replace or "translate" the current character with another character, which is the amount of `i` higher in the ascii table. As we know that the input only contains letters, we can then loop back around to the beginning of the alphabet after reaching the last letter. We repeat this process 26 times, so that we have all the possible shifts. Then we only need to take a closer look at which output might be fitting as our password. [[12]](https://gist.github.com/IQAndreas/030b8e91a8d9a407caa6) [[13]](https://chris-lamb.co.uk/posts/decrypting-caesar-cipher-using-shell)
 
After shifting the contents of the file we get `nottoohardhere` as the output. [[6]](https://www.dcode.fr/cipher-identifier) [[7]](https://www.dcode.fr/cipher-disk) [[8]](https://www.dcode.fr/shift-cipher) [[9]](https://www.dcode.fr/caesar-cipher) [[10]](https://www.dcode.fr/rot-cipher)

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

[1] [https://www.cyberciti.biz/faq/bash-find-exclude-all-permission-denied-messages/](https://www.cyberciti.biz/faq/bash-find-exclude-all-permission-denied-messages/)

[2] [http://practicalcryptography.com/cryptanalysis/text-characterisation/identifying-unknown-ciphers/](http://practicalcryptography.com/cryptanalysis/text-characterisation/identifying-unknown-ciphers/)

[3] [http://practicalcryptography.com/cryptanalysis/text-characterisation/monogram-bigram-and-trigram-frequency-counts/#monogram-counts](http://practicalcryptography.com/cryptanalysis/text-characterisation/monogram-bigram-and-trigram-frequency-counts/#monogram-counts)

[4] [http://practicalcryptography.com/cryptanalysis/text-characterisation/index-coincidence/](http://practicalcryptography.com/cryptanalysis/text-characterisation/index-coincidence/)

[5] [https://www.dcode.fr/index-coincidence#:~:text=What%20is%20the%20index%20of,index%20of%20coincidence%20of%200.0667.](https://www.dcode.fr/index-coincidence#:~:text=What%20is%20the%20index%20of,index%20of%20coincidence%20of%200.0667.)

[6] [https://www.dcode.fr/cipher-identifier](https://www.dcode.fr/cipher-identifier)

[7] [https://www.dcode.fr/cipher-disk](https://www.dcode.fr/cipher-disk)

[8] [https://www.dcode.fr/shift-cipher](https://www.dcode.fr/shift-cipher)

[9] [https://www.dcode.fr/caesar-cipher](https://www.dcode.fr/caesar-cipher)

[10] [https://www.dcode.fr/rot-cipher](https://www.dcode.fr/rot-cipher)

[11] [https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/](https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/)

[12] [https://gist.github.com/IQAndreas/030b8e91a8d9a407caa6](https://gist.github.com/IQAndreas/030b8e91a8d9a407caa6)

[13] [https://chris-lamb.co.uk/posts/decrypting-caesar-cipher-using-shell](https://chris-lamb.co.uk/posts/decrypting-caesar-cipher-using-shell)

***

# Appendix

## What didn't work

Using the `groups` command to list all the groups _level00_ and _flag00_ are part of didn't bear any promising results. 