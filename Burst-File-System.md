# BFS

For creating a hard disk with BFS do the following steps with bfs.py from https://github.com/brmmm3/plotTools:

1. Initialize hard disk (will overwrite the first 1024 bytes):
```
python3 bfs.py i /dev/sdX
```

2. Write plot files to hard disk:
```
python3 bfs.py w /dev/sdX plotfile1 plotfile2 ...
```

For further possible commands for bfs.py see https://github.com/brmmm3/plotTools.

In mining.conf add to the list of directories:
```
"/dev/sdX"
```

That's it!