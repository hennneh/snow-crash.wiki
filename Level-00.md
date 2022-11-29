## Steps
Launch the VM

Login as user level00 with password level00 (ideally through SSH)

Check for all the files owned by the user flag00

find / -user flag00

With this we now know about the file /usr/sbin/john

It contains cdiiddwpgswtgt

Trying this as the password for flag00 does not work

Try a shift cipher on it

Either run caesar.sh on it or try dcode.fr

Rotating gives us nottoohardhere

Trying this as the password for user flag00 works

***

## Resources

https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/

https://www.dcode.fr/cipher-identifier

https://www.dcode.fr/cipher-disk

https://www.dcode.fr/shift-cipher

https://www.dcode.fr/caesar-cipher

https://www.dcode.fr/rot-cipher