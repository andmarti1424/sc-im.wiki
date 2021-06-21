## Setup

First, install the required dependencies:

```sh
sudo dnf install libzip-devel libxml2-devel ncurses-devel byacc git gcc gnuplot
```

Then, clone the repo:

```sh
git clone https://github.com/andmarti1424/sc-im.git
cd sc-im/src/
```

## Install

You can modify the Makefile by running `vim Makefile`, but this is not necessary in Fedora 27.  Simply run:

```bash
make
sudo make install
```

## Execute

You can run sc-im by simply typing `scim <filename>`

If you want to link the sc-im binaries to your bin directory run:

```bash
sudo ln -s $(which scim) /bin/scim
```