# Command line

```
nmonScope [--lang CODE] [FILES OR FOLDERS…]
nmonScope --check FILES OR FOLDERS…
nmonScope --screenshot OUT.png [--view andamento|processi|analisi] [--dark] [--event] [--detail]
          [--then-hours N] [--zoom] [--lang CODE] FILES OR FOLDERS…
```

On macOS the executable is inside the app: `/Applications/nmonScope.app/Contents/MacOS/nmonScope`.

## Opening files

```bash
nmonScope /data/nmon/server1 /data/nmon/server2/server2_261001_0000.nmon
```

Folders are scanned for `.nmon` files, sub-folders included.

## Language for one run

```bash
nmonScope --lang it_IT /data/nmon/server1
```

Starts in the given language without changing the saved choice (see [Languages](Languages)).

## Analysis without the window

```bash
nmonScope --check /data/nmon/server1
NMON_EVENTS=events.txt nmonScope --check /data/nmon/server1
```

Loads the files, runs the analysis with the default settings and prints a summary: load and analysis time,
thresholds per server, every critical event with its warning signs, recurrence, forecast and the top processes.
With `NMON_EVENTS` the list of critical events is also written to a file, one per line:
`server,indicator,YYYYMMDDHHMM,duration in seconds,peak,severity` (severity as `Alta`, `Media` or `Bassa`: high, medium, low).

On Windows, run it from a Command Prompt or PowerShell window: the output appears there.

## Screenshots

```bash
nmonScope --screenshot trends.png --view andamento /data/nmon/server1
nmonScope --screenshot analysis.png --view analisi --dark /data/nmon/server1
```

Loads the data, opens the view, saves an image of the window and exits. Useful for reports and for checking a
build.

| Option | Effect |
| --- | --- |
| `--view` | `andamento` (Trends), `processi` (Processes, with the top 5 processes drawn) or `analisi` (Predictive analysis) |
| `--dark` | dark theme |
| `--event` | selects the most severe recent critical event |
| `--detail` | also opens its detail chart |
| `--then-hours N` | after loading, switches to the last N hours |
| `--zoom` | zooms twice into the middle third of the period, as two chart selections would |
