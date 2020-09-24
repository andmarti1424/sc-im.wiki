Start by installing all required dependencies.

```
$ sudo apt-get install bison libncurses5-dev libncursesw5-dev libxml2-dev libzip-dev

$ git clone https://github.com/jmcnamara/libxlsxwriter.git
$ cd libxlsxwriter/
$ make
$ sudo make install
```

There can be an error on Ubuntu if you have not installed a YACC pre-processor.  These days Bison is prefered and can be used from the `` package in susing this snippet.

```
$ ##  Installs Bison and M4
$ #
$ sudo apt install libbison-dev
   :

$ ##  Use a symlink to point a yacc command at bison.
$ #     * Use a location for a yacc command that is in your path
$ #     * This example used "$HOME/.local/bin/" which is being in my PATH string
$ #
$ whereis bison
bison: /usr/bin/bison.yacc /usr/bin/bison /usr/share/bison /usr/share/man/man1/bison.1.gz /usr/share/info/bison.info.gz
$ ln -sv  /usr/bin/bison.yacc  $HOME/.local/bin/yacc
$ 
$ make
   :
   :
```

At this point, it is important to refresh the dynamic link library cache:
```
$ sudo ldconfig
```

Proceed with downloading and compiling sc-im.
```
$ cd ..
$ git clone https://github.com/andmarti1424/sc-im.git
$ cd sc-im/src
$ make
$ sudo make install
```
Before installing, you can first perform a test run from the `src/` directory from the command line:
```
 $ ./sc-im
```

Type `sc-im` at the command line prompt to run the program.

For legacy `.xls` file reading support, please refer to [this wiki page](https://github.com/andmarti1424/sc-im/wiki/Ubuntu-16.04.1-with-libxlsreader).

## Configuration

The file `~/.scimrc` contains configuration data. Here is an example.

    set autocalc
    set numeric
    set numeric_decimal=0
    set overlap
    set xlsx_readformulas
    
Other configuration variables are listed in the [help file](https://raw.githubusercontent.com/andmarti1424/sc-im/freeze/src/doc).