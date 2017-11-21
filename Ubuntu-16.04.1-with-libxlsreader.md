You can compile scim with libxls. Just compile the xls library from sourceforge. 
 libxlsreader
[http://libxls.sourceforge.net/](http://libxls.sourceforge.net/)
Note that this instructions may be out of date.


in the makefile
---------------
1)add this line 
`LDFLAGS="-L/usr/local/libxls/lib"
`

2) change CFLAGS  to 
`CFLAGS := -O2 -Wall -pipe -g -I/usr/include/libxml2 -I/usr/local/libxls/include/libxls -I/usr/local/libxls/include
`

3)and change LDLIBS to : 
`LDLIBS := -lm -lncursesw -lxlsreader -lzip -lxml2
`