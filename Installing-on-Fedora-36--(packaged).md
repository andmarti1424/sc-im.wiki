There's currently a COPR repo; you can use it by doing

```shell
sudo dnf copr enable marcusmueller/sc-im 
sudo dnf --refresh install sc-im
```

It has XLS/XLSX, wide ncurses and lua support. To get graphing support, `sudo dnf install gnuplot` as well.