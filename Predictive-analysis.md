# Predictive analysis

The analysis runs by itself after loading and again with **Run analysis again**. It works per server, on seven
indicators derived from the nmon sections, and produces the critical events shown everywhere in the program.

## 1. Indicators

| Indicator | Computed from | Unit |
| --- | --- | --- |
| CPU busy | `CPU_ALL`: 100 − Idle% (or User% + Sys%) | % |
| CPU I/O wait | `CPU_ALL`: Wait% | % |
| Memory used | Linux `MEM`: (total − free − cached − buffers) ÷ total; AIX `MEMNEW`: 100 − Free% | % |
| Swap used | Linux `MEM`: (swap total − swap free) ÷ swap total | % |
| Busiest disk | `DISKBUSY`: the highest busy % among all disks at each sample | % |
| Fullest filesystem | `JFSFILE`: the highest used % among all filesystems at each sample | % |
| Total network | `NET`: sum of read and write KB/s of all interfaces except the Linux loopback `lo` | KB/s |

An indicator is skipped when its section is missing from the files (for example swap on AIX).

## 2. Thresholds — *When a resource is critical*

Each indicator has a checkbox and a threshold:

| Indicator | Default |
| --- | --- |
| CPU busy | above 85 % |
| CPU I/O wait | above 30 % |
| Memory used | above 90 % |
| Swap used | above 30 % |
| Busiest disk | above 80 % |
| Fullest filesystem | above 90 % |
| Total network | above the 99th percentile |

Network traffic has no natural maximum, so its threshold is a **percentile** of the server's own values: "above the
99th percentile" means the busiest 1 % of samples. The others are absolute values.

Further settings:

- **For at least … minutes in a row** (default 5): shorter excursions above the threshold are ignored.
- **Merge two events if less than … minutes apart** (default 10): two excursions separated by a short dip count as
  one event.
- **Look for warning signs in the … minutes before** (default 30): the window examined before each event.
- **Selected period only**: analyse only the chosen period instead of all loaded data. Thresholds given as
  percentiles and the "usual" values are then computed on that period.

See [Recording nmon data](Recording-nmon-data#choosing-the-interval-and-the-analysis-settings) for values that suit
1-, 5- and 10-minute data.

## 3. Critical events and severity

An event is a stretch of samples above the threshold, after merging close stretches and dropping the short ones.
Its duration is from the first to the last sample above the threshold, plus one sampling interval.

| Severity | Rule |
| --- | --- |
| **High** | lasts 30 minutes or more **and** the peak is at least 10 % above the threshold |
| **Medium** | lasts 15 minutes or more, **or** the peak is at least 10 % above the threshold |
| **Low** | everything else |

## 4. Warning signs — *Signals that anticipate critical events*

For every event, each indicator is examined in the window before it and compared with its usual behaviour on that
server (mean and standard deviation over the analysed data):

- **higher than usual**: its average in the window is more than 1 standard deviation above the mean;
- **rising**: its slope over the window, projected over the window length, exceeds 0.75 standard deviations;
- **lead time**: how long before the event it first went above mean + 1 standard deviation.

At least 3 samples are needed in the window; otherwise the event shows *Not enough data before the event*.

The table at the bottom of **Predictive analysis** sums this up per kind of event (indicator × server): for each
warning sign, in how many events it was present, whether it was *higher than usual*, *rising*, or a *ramp of the same
indicator*, and the typical lead time. A row *none / sudden event* means no indicator moved before those events.

## 5. Recurrence — *When they recur*

The heat map counts critical event starts by **day of the week** and **hour**. Filter it by server and by resource.
The note below it says whether events cluster:

- **at the same time of day**: when at least 60 % of the events (and at least 3, on at least 3 different days)
  start within the same 3-hour slot. This often points to a scheduled job: check the [Processes](Processes) view
  in that slot;
- **at regular intervals**: when the gaps between consecutive events vary little (coefficient of variation below
  0.35, with at least 4 events); the typical gap is shown;
- **on the same weekday**: when at least 40 % of the events (with at least 5) fall on the same day.

## 6. Next 24 hours

Starting from the end of the data of each server:

- **Hourly risk**: for each hour of the day, the share of past days in which that hour had at least one sample
  above a threshold. The ribbon shows the next 24 hours; the text gives the riskiest hour (high from 50 %, medium
  from 20 %). Chronic indicators, over threshold more than half of the time, are left out and reported as *Already
  over threshold*.
- **Resources approaching their threshold**: a straight-line trend over the last part of the data (the warning
  window, at least 30 minutes) gives the current value, how many points per hour it is rising and when it would
  reach the threshold; only resources expected within 7 days, or already over, are listed.
- **Warnings**:
  - a server whose data ends more than 12 hours before the others (its forecast starts earlier);
  - *k of n signals that usually come before «…» are active now*: at least half of the warning signs seen before
    past events of that kind are present in the most recent window;
  - an event expected in its usual 3-hour slot, or after its usual interval.
- With less than 3 days of history the probabilities are flagged as indicative.

These are statistics on the recorded history, not a model of the system: they are most useful with weeks of data
recorded at a regular interval.
