# Period strip

The strip at the top of the window chooses the period shown by every view. It is the same in **Trends**,
**Processes** and **Predictive analysis**.

```
 Period  From [2026-10-02 16:00]  to [2026-10-09 16:00]  (7 days)     [Last 24 hours] [Last 3 days] [Last 7 days] [Whole period]
 ── server1 ▕▒▒▒▓▓█▒▒▒▒▒▓▓▓▒▒▒▒▒▒█▒▒▒▒▓▓▒▒▒▒▒▒▒▒▒▒▒▓▓▓▒▒▒▒▒▒▒▏
 ── server2 ▕▒▒▒▒▒▒▒▒▒▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▏
 ‹ Whole period    Sat 3     12:00     Sun 4     12:00     Mon 5 …
```

## What the colours mean

Each row is a server. Each block is coloured by the **peak load relative to the thresholds**: the highest value,
among the analysed indicators, of *value ÷ threshold* in that block.

| Colour | Load |
| --- | --- |
| lightest grey | below 40 % of the threshold |
| greys / blue-grey | 40–55 %, 55–75 % |
| amber | 75–90 % |
| orange-red | 90–100 % |
| dark red | over the threshold |

A thin dark-red mark at the start of a block shows where a **critical event** begins.

Indicators that are over their threshold **more than half of the time** (for example a database server whose memory
is always 95 % used) would paint everything dark red and hide the real peaks. They are left out of the colours and
listed under the strip: *"Not counted in the colours because they are over threshold almost all the time: …"*.

Hover over a block to see the server, the time, the block length and the peak in % of the threshold.

## Choosing the period

- **Drag** on the strip: the selected interval becomes the whole strip, and you can drag again inside it to zoom
  further, down to the **single minute**.
- **Click** on the strip: when more than two days are shown, a click opens that day; when more than two hours are
  shown, it opens that hour.
- **Quick ranges**: *Last 24 hours*, *Last 3 days*, *Last 7 days* (counted back from the end of the data),
  *Whole period*.
- **Typed dates**: write `YYYY-MM-DD HH:MM` in *From* and *to* and press Enter (also accepted: `DD/MM/YYYY HH:MM`
  and dates without a time).
- **‹ Whole period**, at the bottom left of the strip, returns to all the data.

Every change of period, from the strip or from the charts (see [Trends](Trends)), is remembered: **‹ Back** above
the charts returns to the previous period, one step at a time.

The time axis adapts to the period: months, days, hours and down to minutes. Blocks are never shorter than the
sampling interval of the data, so a 1-hour period of 5-minute data shows 12 blocks.
