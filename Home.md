<img src="images/nmonscope-128.png" width="96" height="96" alt="nmonScope icon" align="right">

# nmonScope

nmonScope is a desktop application for **exploring, charting and analysing [nmon](https://nmon.sourceforge.io/)
performance files** recorded on AIX and Linux servers. It loads hundreds of files from several servers at once, finds
the periods in which a resource was critical, shows which signals came before them and estimates when the next
problems are likely.

It is a single native executable for macOS, Windows and Linux, with an English and Italian interface.

## Where to start

1. [Install nmonScope](Installation) on your workstation.
2. [Record nmon data](Recording-nmon-data) on the servers you want to watch: a daily job started at midnight, with
   the options nmonScope needs.
3. [Load the files](Loading-data) and pick a period on the [period strip](Period-strip).
4. Read the three views:
   - [Trends](Trends): charts of any nmon section, with thresholds and critical events;
   - [Processes](Processes): which processes used the CPU, and when;
   - [Predictive analysis](Predictive-analysis): critical events, warning signs, recurrence and the next 24 hours.

## Reference

- [Command line](Command-line): options for scripting and checks without the window.
- [Languages](Languages): interface translations and how to add a language.
- [Building from source](Building-from-source): compiling for macOS, Windows and Linux, and releases.
- [Troubleshooting](Troubleshooting): common problems and their causes.

## How it works, in short

```
 nmon files (.nmon)          nmonScope
 ─────────────────          ─────────────────────────────────────────────────────────────
 server1_261001_0000.nmon ┐  parse (in parallel) ──► tables per server and nmon section
 server1_261002_0000.nmon ├─►                        │
 server2_261001_0000.nmon ┘                          ├─► Trends: charts of any section/column
                                                     ├─► Processes: TOP + UARG sections (nmon -T)
                                                     └─► 7 indicators per server ──► thresholds
                                                          ──► critical events ──► warning signs,
                                                              recurrence, forecast
```

Files are grouped by the host name recorded inside them (the `AAA,host` line), so the file name does not matter.
Samples are ordered by their timestamp (`ZZZZ` lines); when two files contain the same instant, the last one loaded
wins, so overlapping files are merged cleanly.
