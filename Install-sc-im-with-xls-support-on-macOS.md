1. Install command line tools from Xcode.

```bash
xcode-select --install
```

2. Clone SC-IM:

```bash
git clone https://github.com/andmarti1424/sc-im
cd sc-im
```

3. Install [libxls](https://github.com/libxls/libxls) with make:

```bash
curl -L https://github.com/libxls/libxls/releases/download/v1.6.3/libxls-1.6.3.tar.gz | tar -zxvf -
cd libxls-1.6.3
./configure
make
sudo make install
cd ..
```

4. Install libxml2 (requires [Homebrew](https://brew.sh)):

```bash
brew install libxml2
```

5. Move to src directory:
```bash
cd src
```

6. Add the following to the Makefile (under `name` is a good spot):

```makefile
CFLAGS  += -DXLS $(shell pkg-config --cflags libxml-2.0 libxls)
LDFLAGS += $(shell pkg-config --libs libxml-2.0 libxls)
LDLIBS  += -lxlsreader
```

7. Install SC-IM:

```bash
make clean
make
sudo make install
```