# Abstract

# Steps

level06.txt

```shell
#!/usr/bin/php
<?php
function y($m)
{
        $m = preg_replace("/\./", " x ", $m);
        $m = preg_replace("/@/", " y", $m);
        return $m;
}

function x($y, $z)
{
        $a = file_get_contents($y);
        $a = preg_replace("/(\[x (.*)\])/e", "y(\"\\2\")", $a);
        $a = preg_replace("/\[/", "(", $a);
        $a = preg_replace("/\]/", ")", $a);
        return $a;
}

$r = x($argv[1], $argv[2]);
print $r;
?>
```

# Resources
https://www.w3schools.com/php/php_regex.asp

https://www.php.net/manual/en/function.file-get-contents.php

Regex:

http://xenon.stanford.edu/~xusch/regexp/

# Appendix