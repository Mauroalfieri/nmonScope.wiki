# Recording nmon data

nmonScope reads the files that nmon writes in *spreadsheet mode* (`nmon -f`). This page explains which options
are needed, and how to schedule a recording that starts every day at 00:00 and covers the whole 24 hours with a
sample every 1, 5 or 10 minutes.

## What nmonScope needs from the files

| nmonScope feature | nmon sections used | nmon option |
| --- | --- | --- |
| Host name, sample times | `AAA,host`, `ZZZZ` | always written with `-f` |
| CPU busy, CPU I/O wait | `CPU_ALL` (Idle%, User%, Sys%, Wait%) | default |
| Memory used | `MEM` (memtotal, memfree, cached, buffers) on Linux; `MEMNEW` (Free%) on AIX | default |
| Swap used | `MEM` (swaptotal, swapfree), Linux only | default |
| Busiest disk | `DISKBUSY` (also `DISKBUSY1`, `DISKBUSY2`… on servers with many disks) | default |
| Fullest filesystem | `JFSFILE` | default (do **not** use `-J` on Linux, it turns it off) |
| Total network | `NET` (all interfaces except `lo`) | default |
| Processes view | `TOP` (per-process CPU) and `UARG` (user and full command line) | **`-T`** |
| Charts of any other section | `VM`, `PAGE`, `PROC`, `FILE`, `DISKREAD`, `DISKWRITE`, `DISKXFER`, `NETPACKET`, `LPAR`, `CPU01`… | default |

So the minimum command is:

```bash
nmon -f -T -s <seconds> -c <count> -m <directory>
```

| Option | Meaning | Why nmonScope needs it |
| --- | --- | --- |
| `-f` | spreadsheet mode: write to a file `<host>_<YYMMDD>_<HHMM>.nmon` and run in the background | nmonScope only reads this format |
| `-T` | top processes **and** their command-line arguments (`TOP` + `UARG` sections) | without it the **Processes** view is empty; `-t` gives `TOP` only, so processes cannot be grouped by user or arguments |
| `-s` | seconds between samples | sets the resolution of charts and events |
| `-c` | number of samples | `-s × -c` must be 86,400 seconds to cover a whole day |
| `-m` | directory where the file is written | keep all files of a server in one folder |

Optional options that do no harm (nmonScope shows their sections in **Trends** but does not analyse them):

- AIX: `-d` (disk service times), `-A` (asynchronous I/O), `-N` (NFS), `-P` (paging space), `-V` (volume groups),
  `-^` (Fibre Channel adapters).
- Linux: `-N` (NFS), `-U` (extra CPU statistics).
- `-I <percent>` (Linux): ignore processes using less than this % of CPU in `TOP`; the default (0.1 %) is fine.

Avoid `-J` (Linux: no filesystem section) and `-x`/`-X` (they set their own interval and count).

## Daily schedule at 00:00

Run one recording per day, started by `cron` at midnight, lasting exactly 24 hours. Choose the interval:

| Interval | `-s` | `-c` | Samples per day | Best for |
| --- | --- | --- | --- | --- |
| 1 minute | `60` | `1440` | 1,440 | troubleshooting, short peaks, precise warning signs |
| 5 minutes | `300` | `288` | 288 | everyday monitoring: the recommended default |
| 10 minutes | `600` | `144` | 144 | long-term trends and capacity planning |

Create the folder once (as root, or as the user that will run nmon):

```bash
mkdir -p /var/log/nmon
```

Then add **one** of these lines to that user's crontab with `crontab -e`.

Every minute, for 24 hours:

```cron
0 0 * * * /usr/bin/nmon -f -T -s 60 -c 1440 -m /var/log/nmon >/dev/null 2>&1
```

Every 5 minutes, for 24 hours:

```cron
0 0 * * * /usr/bin/nmon -f -T -s 300 -c 288 -m /var/log/nmon >/dev/null 2>&1
```

Every 10 minutes, for 24 hours:

```cron
0 0 * * * /usr/bin/nmon -f -T -s 600 -c 144 -m /var/log/nmon >/dev/null 2>&1
```

The five cron fields `0 0 * * *` mean *minute 0, hour 0, every day of the month, every month, every day of the
week*, that is every day at 00:00. With `-f` nmon detaches and runs in the background, so cron returns immediately.

Notes:

- **Path of nmon.** Check it with `which nmon`. On AIX `/usr/bin/nmon` runs `topas_nmon`, which is part of the
  system. On Linux install the `nmon` package (`apt install nmon`, `dnf install nmon`, or the binary from the nmon
  site) and adjust the path, for example `/usr/local/bin/nmon`.
- **Which user.** Run it as root to see all processes and all disks; a normal user may get incomplete `TOP` data.
- **Daily file.** nmon names the file after the host and the start time, for example
  `server1_261127_0000.nmon`, so you get one file per day per server.
- **Overlap at midnight.** The last sample of a day is taken at about 00:00 of the next day, while the next
  recording starts. nmonScope merges samples by time, so the tiny overlap is harmless.
- **Time zone.** nmon writes local server time; nmonScope shows times exactly as recorded. Keep servers that you
  compare on the same time zone, or remember the offset.
- **Clock changes (daylight saving).** On the days the clock moves, a 24-hour recording ends one hour early or
  late; nothing breaks, the strip shows a one-hour gap or overlap.

### Starting today without waiting for midnight

To cover the rest of the current day, start one recording by hand with the number of samples left until midnight
(example for 5-minute samples; change `300` to `60` or `600` for the other intervals; run it in `bash` or `ksh93`):

```bash
S=300
C=$(( ( 86400 - (10#$(date +%H) * 3600 + 10#$(date +%M) * 60) ) / S ))
/usr/bin/nmon -f -T -s $S -c $C -m /var/log/nmon
```

### Restarting after a reboot

A reboot stops nmon, and cron starts it again only at the next midnight. On Linux you can save the commands above
as a script and run it at boot as well, so the rest of the day is recorded:

```bash
cat > /usr/local/bin/nmon-rest-of-day.sh <<'SH'
#!/bin/bash
S=300   # 60, 300 or 600: the same interval as the midnight job
C=$(( ( 86400 - (10#$(date +%H) * 3600 + 10#$(date +%M) * 60) ) / S ))
[ "$C" -gt 0 ] && exec /usr/bin/nmon -f -T -s $S -c $C -m /var/log/nmon
SH
chmod +x /usr/local/bin/nmon-rest-of-day.sh
```

```cron
@reboot /usr/local/bin/nmon-rest-of-day.sh >/dev/null 2>&1
```

On AIX, where cron has no `@reboot`, add the script to `/etc/inittab` with `mkitab`, or start it by hand after a
reboot.

### Keeping the folder tidy

Each file is a day of data. Delete old files with a second cron line, for example keeping 90 days:

```cron
30 0 * * * find /var/log/nmon -name '*.nmon' -mtime +90 -exec rm -f {} \;
```

nmonScope reads plain `.nmon` files: if you compress old files, decompress them before loading.

### Checking that it works

```bash
ps -ef | grep [n]mon        # one nmon process running in the background
ls -l /var/log/nmon         # today's file, growing during the day
grep -c '^ZZZZ' /var/log/nmon/$(hostname)_$(date +%y%m%d)_0000.nmon   # samples written so far
grep -c '^UARG' /var/log/nmon/$(hostname)_$(date +%y%m%d)_0000.nmon   # > 0 means -T is active
```

## Choosing the interval and the analysis settings

The analysis settings in **Predictive analysis** are in minutes, so they should match the interval:

| Interval | "For at least … minutes in a row" | "Look for warning signs in the … minutes before" |
| --- | --- | --- |
| 1 minute | 3–5 | 30 |
| 5 minutes | 5–15 | 30–60 |
| 10 minutes | 10–20 | 60 or more |

- An event lasts at least one sample, so with 10-minute data every event is at least 10 minutes long.
- Warning signs need at least 3 samples before the event: with 10-minute data a 30-minute window is too short, use
  60 minutes or more.
- The **Next 24 hours** forecast and the recurrence analysis need several days of history: a week or more gives
  meaningful probabilities.

## Copying the files to your workstation

Any method works, for example a nightly `scp`/`rsync` from each server to a shared folder:

```bash
rsync -av server1:/var/log/nmon/ ~/nmon/server1/
```

Then open the whole folder in nmonScope with **Add folder**; sub-folders are scanned too (see
[Loading data](Loading-data)).
