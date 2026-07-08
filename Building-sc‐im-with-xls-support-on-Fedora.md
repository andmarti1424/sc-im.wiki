# Building sc-im with all optional dependencies on Fedora

## Install dependencies

```bash
sudo dnf install -y \
    gcc \
    make \
    bison \
    pkgconf-pkg-config \
    ncurses-devel \
    libxls-devel \
    libxml2-devel \
    libzip-devel \
    libxlsxwriter-devel \
    lua-devel \
    yacc \
    gnuplot
```

## (Optional) Verify optional dependencies with pkg-config

Before compiling, you can confirm that the optional libraries are properly detected by pkg-config:

```bash
pkg-config --exists libxls && echo "libxls: found" || echo "libxls: NOT found"
pkg-config --exists libxml-2.0 && echo "libxml2: found" || echo "libxml2: NOT found"
pkg-config --exists libzip && echo "libzip: found" || echo "libzip: NOT found"
pkg-config --exists xlsxwriter && echo "libxlsxwriter: found" || echo "libxlsxwriter: NOT found"
pkg-config --exists lua && echo "lua: found" || echo "lua: NOT found"
```

All should report "found". If any are missing, the corresponding feature will be silently omitted from the build.

You can also check the exact flags the build will use:

```bash
pkg-config --cflags --libs libxls libxml-2.0 libzip xlsxwriter lua
```

## Build sc-im

```bash
# Build
cd src
make

# Install
sudo make install
```