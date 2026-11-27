# Loading data

## Ways to load files

- **Add nmon files**: pick one or more files (`.nmon`, and also `.txt` or `.csv` exports of nmon data).
- **Add folder**: every `.nmon` file in the folder **and its sub-folders** is loaded.
- **Drag and drop** files or folders onto the window.
- **Command line**: `nmonScope /data/nmon/server1 /data/nmon/server2` (see [Command line](Command-line)).

Loading again adds to what is already loaded; **Clear** empties everything.

While files are read, a progress message shows how many are done. Parsing runs on all CPU cores, in blocks, so
memory stays under control even with thousands of files.

## Servers and files

- Files are grouped by the host name written inside them (`AAA,host`). Files from several servers can be loaded
  together; each server gets its own colour.
- Within a server, samples from all files are merged in time order. If two files contain the same instant, the
  last one loaded wins.
- Sections split by nmon on large servers (`DISKBUSY1`, `DISKBUSY2`, …) are joined back into one section.
- Files that cannot be read, or that contain no nmon data, are listed in a **Files not read** window.

After loading:

- the period is set to the whole data if it is 7 days or less, otherwise to the last 7 days;
- the analysis runs by itself (see [Predictive analysis](Predictive-analysis));
- the status bar shows how many files and servers were loaded, and for how many servers process data (`nmon -T`)
  is available.

The header shows the number of servers and files and the date range of the data.
