
Follow these steps to get SC-IM built in FreeBSD
------------------------------------------------
```
pkg install gmake
pkg install bison
pkg install git
pkg install gcc (this installed binutils as well)
pkg install pkgconf
pkg install ncurses
```

clone latest commit in depgraph branch..
----------------------------------------
```git clone https://github.com/andmarti1424/sc-im```

edit src/Makefile
-----------------
uncomment ```FREEBSD := -DFREEBSD``` line
and comment the LINUX one.

build it
--------
```gmake```

execute it
----------
```./scim```