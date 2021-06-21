
    Installing command line tools from Xcode.
    Installing libxls via make from https://sourceforge.net/projects/libxls/files/libxls-1.4.0.zip/download
    Installing libxml2 via brew at brew install libxml2
    Linking libxml2 to pkgconfig with:

sudo ln -s /usr/local/Cellar/libxml2/2.9.7/lib/pkgconfig/libxml-2.0.pc /usr/local/lib/pkgconfig/libxml-2.0.pc

    Cloning SC-IM:

git clone git@github.com:andmarti1424/sc-im.git

    Adding additional config to SC-IM src/Makefile:

CFLAGS += -DXLS -I/usr/local/libxls/include
LDFLAGS+= -L/usr/local/libxls/lib
LDLIBS += -lxlsreader

    Installing SC-IM:

make clean
make
make install