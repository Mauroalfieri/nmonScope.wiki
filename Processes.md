# Processes

The **Processes** view shows which processes used the CPU in the chosen period. It needs files recorded with
`nmon -T`, which writes the `TOP` (per-process CPU) and `UARG` (user and full command line) sections; see
[Recording nmon data](Recording-nmon-data).

## The list

At the top:

- **Group by**: **PID** (each process separately), **Command** (all processes with the same command name, for
  example every `java`), or **Command + arguments** (same command and same command line, useful to tell apart
  several Java applications).
- **Metric**: `%CPU`, `%Usr` or `%Sys` (if the files do not contain `%Usr`/`%Sys`, `%CPU` is used).
- **Show processes with** *Average CPU* or *Peak* **of at least** a given %: hides small processes.
- **Search**: by command, arguments, user or PID.
- **Refresh list**: rebuilds the list for the current period and servers (servers ticked in **Trends**, or all).

The table shows, for each process or group: server, user, number of PIDs, average and peak of the metric, number of
samples, first and last time seen in the period. CPU values are in % of one CPU, so a process using four CPUs fully
shows 400 %.

Click a row to select it; the details (PIDs, user, average, peak and the full command line) appear below the table.

## The chart

- Select processes by clicking rows, or type a number in **Top** and press **Select top N**; **Deselect** clears
  the selection.
- Tick **Stacked area** to stack the series, or leave it off for separate lines.
- Press **Draw chart**.

**Usage over time** works like the [Trends](Trends) charts: click two points to zoom, scroll horizontally to move,
**‹ Back**, **Zoom +**, **Zoom −** and **Whole period**. When the period changes, the chart is redrawn by itself for
the same processes.
