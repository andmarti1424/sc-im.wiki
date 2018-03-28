# Dependencies

To install the dependencies for this package, run

```bash
sudo dnf install libzip-devel libxml2-devel ncurses-devel byacc git gcc
```

# Clone Repo

```bash
git clone https://github.com/andmarti1424/sc-im.git
cd sc-im/src/
```

# Install

You can modify the Makefile by running `vim Makefile`, but this is not necessary in Fedora 27.  Simply run:

```bash
make
sudo make install
```

# Running command

You can run sc-im by simply typing `scim <filename>`

# Errata 

If you need to link the sc-im binaries to your bin directory run:

```bash
sudo ln -s $(which scim) /bin/scim
```

This does not build with Gnuplot so you cannot pot lines.  Will update the wiki when I figure this out.