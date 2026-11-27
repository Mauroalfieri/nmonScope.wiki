# Troubleshooting

**The Processes view is empty, or says there is no process data.**
The files were recorded without `-T`. Add `-T` to the nmon command (see [Recording nmon data](Recording-nmon-data)).
With `-t` only `TOP` is written: CPU per process is available, but users and command lines are not.

**"Analysis not run: it needs sections such as CPU_ALL, MEM, DISKBUSY or NET and at least 10 samples."**
The files contain too few samples (a recording that just started) or none of the analysed sections. Check that
nmon ran with `-f` and without options that turn sections off (`-J` on Linux).

**Memory, or another resource, is dark red all the time on the strip.**
It is over its threshold more than half of the time, so it is treated as chronic and listed under the strip. If the
threshold is too low for that server (memory on AIX or database servers is often always above 90 %), raise it in
**Predictive analysis** and press **Run analysis again**.

**Gaps in the charts and on the strip.**
nmon was not running: a missing day in the cron schedule, a reboot during the day (the recording stops and only
restarts at the next midnight), or a full filesystem. Check with `grep -c '^ZZZZ' file.nmon` how many samples each
file has.

**Some files are listed in "Files not read".**
They are not nmon files, are truncated, or contain no `ZZZZ` timestamps. Files still being written today are read
up to their last complete sample.

**Times look shifted between servers.**
nmon writes each server's local time; servers in different time zones are not aligned. See
[Recording nmon data](Recording-nmon-data#daily-schedule-at-0000).

**macOS says the app cannot be opened.**
Right-click it and choose **Open** the first time (the app is not signed by an Apple developer).

**Windows shows SmartScreen.**
Choose **More info → Run anyway**.

**Loading many files uses a lot of memory.**
Load fewer days, or one server at a time; with 1-minute samples files are about five times larger than with
5-minute samples.
