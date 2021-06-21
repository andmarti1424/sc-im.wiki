You can compile scim with libxls. Just compile the xls library from sourceforge.

[libxlsreader](http://libxls.sourceforge.net/)

*Note that this instructions may be out of date.*


In the makefile
---------------

1. add this line:

```makefile
LDFLAGS="-L/usr/local/libxls/lib"
```

2. change CFLAGS to:

```makefile
CFLAGS := -O2 -Wall -pipe -g -I/usr/include/libxml2 -I/usr/local/libxls/include/libxls -I/usr/local/libxls/include
```

3. and change LDLIBS to:

```makefile
LDLIBS := -lm -lncursesw -lxlsreader -lzip -lxml2
```