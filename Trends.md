# Trends

The **Trends** view draws charts of the nmon sections for the chosen period, with thresholds and critical events.

## Choosing what to draw

The left column has:

- **Servers**: tick the servers to show. With up to four servers all are ticked after loading; with more, only the
  first one.
- **Resources**: the nmon sections found in the files of the ticked servers (`CPU_ALL`, `MEM`, `DISKBUSY`,
  `JFSFILE`, `NET`, `CPU01`…). Each one becomes a chart. `CPU_ALL`, `MEM` and `DISKBUSY` are selected by default.
- **Columns**: the columns of the chosen sections (for example `User%`, `Sys%`, `Wait%`). With nothing selected,
  every column is drawn.
- **Highlight critical events**: shades the critical periods related to each chart (CPU events on `CPU_ALL`,
  memory events on `MEM`, and so on).
- **Loaded files**: the files read, with their host.

Lists have a filter field and *All* / *None* shortcuts.

With one server each column has its own colour; with several servers each server has its colour and the columns are
told apart by the line style. A legend is shown on charts with up to 8 series; with more, hover over the lines.
Each chart title shows its peak value and where it occurred.

Thresholds of the analysis are drawn as dashed red lines on `DISKBUSY` and `JFSFILE`.

## Zooming and moving in time

The time axis of all charts is always the chosen period, and the [period strip](Period-strip) follows every change.

- **Click two points** on a chart: the first click fixes the start (a vertical line appears, and the interval
  follows the mouse), the second click fixes the end. The interval fills the charts; repeat to zoom further, down to
  the minute. `Esc` cancels the first click.
- **Scroll horizontally** (trackpad, or `Shift` + mouse wheel) to move the period earlier or later, keeping its
  length.
- **‹ Back** returns to the previous period; it appears after the first zoom and stays until you are back where you
  started.
- **Zoom +** halves the period around its centre, **Zoom −** doubles it, **Whole period** shows all the data.

Hovering shows the time and value under the pointer on every chart at once.

## Critical events panel

On the right, the critical events of the period: high severity first, then medium and low, newest first within each
severity (up to 80 rows; narrow the period to see the others):

- the pills **High**, **Medium**, **Low** show how many events of each severity there are; click one to hide or show
  that severity;
- each row shows the indicator, the server, the day and time, the duration, the peak and the threshold;
- click a row to highlight the event on the charts (the period is widened if the event is outside it) and to see
  what happened in the minutes before: the indicators that were higher than usual or rising, and whether this kind
  of event recurs at the same time of day;
- **Show detail** opens a chart of all indicators around the event, in % of their thresholds, with the warning
  window shaded before the event. This chart has its own **Zoom +**, **Zoom −** and **Full view** buttons; drag to
  move and right-drag to zoom into an area. **Back to charts** (or `Esc`) closes it.

How events and severities are computed is explained in [Predictive analysis](Predictive-analysis).
