1. Install command line tools from Xcode.

2. Install [libxls](https://github.com/libxls/libxls) with make:

```bash
wget https://github.com/libxls/libxls/releases/download/v1.6.2/libxls-1.6.2.tar.gz
tar -zxvf $_ && cd $_
make
sudo make install
```

3. Install libxml2:

```bash
brew install libxml2
```

4. Link libxml2 to pkgconfig with:

```bash
sudo ln -s /usr/local/Cellar/libxml2/2.9.7/lib/pkgconfig/libxml-2.0.pc /usr/local/lib/pkgconfig/libxml-2.0.pc
```

5. Clone SC-IM:

```bash
git clone https://github.com/andmarti1424/sc-im
```

6. Add additional config to SC-IM src/Makefile:

```makefile
CFLAGS  += -DXLS -I/usr/local/libxls/include
LDFLAGS += -L/usr/local/libxls/lib
LDLIBS  += -lxlsreader
```

7. Install SC-IM:

```bash
make clean
make
sudo make install
```