In order to get first indications, there are some steps that are carried out at the beginning of each level. In most cases, the results provide us with further opportunities for analysis and/or clues to research topics.

1. [`ls`](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#ls) with the flag `-l` to use a long listing format with additional details on file/folder permissions. For convenience we us the alias `ll` for it.

2. [`find`](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#find) to look for files that are owned by the specific user _flagXX_ we want to have the **flag** from. The form is `find / -user flag00 -print 2>/dev/null`.

3. [`ltrace`](https://github.com/hennneh/snow-crash/wiki/Commands-and-Tools#find) in case we have binaries to have a detailed look on the library calls and functions used by the program. Often additional information on vulnerabilities then are given by the respective man pages.

4. `cat` or `vim` on scripts in case we found some with "Step 1" or "Step 2" for further analysis.