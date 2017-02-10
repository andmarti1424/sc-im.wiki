
#Follow these steps to get SC-IM built in FreeBSD
```
pkg install gmake
pkg install bison
pkg install git
pkg install pkgconf
```

**clone latest commit in depgraph branch**

```git clone https://github.com/andmarti1424/sc-im```

**edit src/Makefile**

**build it**

```
make
```

**execute it**

```
./scim
```