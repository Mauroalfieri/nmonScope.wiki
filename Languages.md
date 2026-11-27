# Languages

The interface is available in **English (US)** and **Italian** and starts in English. Change it with the menu with
the globe icon in the top right corner; the choice is remembered.

## Language files

Texts live in the `lang` folder, one file per language named after its locale code: `en_US.lng`, `it_IT.lng`, …

```
# comment
language.name = English (US)
view.trend = Trends
status.analysis_done = Analysis complete: {events} on {servers}.
count.server.one = {n} server
count.server.other = {n} servers
date.day_month = {month} {day}
num.decimal = .
```

- One `key = text` per line; lines starting with `#` are comments; `\n` starts a new line.
- Words in braces such as `{n}` or `{server}` are filled in by the program: keep them as they are, in any order.
- `language.name` is the name shown in the menu.
- `day.*`, `month.*` and `date.*` give the names of days and months and the order of the parts of a date;
  `date.short_dt` uses [strftime codes](https://docs.rs/chrono/latest/chrono/format/strftime/), for example
  `%m/%d %H:%M`.
- `num.decimal` is the decimal separator.
- `count.<noun>.one` and `count.<noun>.other` hold the singular and plural forms.

## Where the files are read from

At start-up nmonScope looks, in this order, in:

1. a `lang` folder next to the executable;
2. inside the macOS app, `nmonScope.app/Contents/Resources/lang`;
3. a `lang` folder in the current folder.

The English and Italian files are also built into the executable, so the program works without the folder. A file
on disk always takes precedence, so you can correct a text without recompiling. Keys missing from a language fall
back to English.

## Adding a language

1. Copy `en_US.lng` to a new file named after the locale, for example `fr_FR.lng` or `de_DE.lng`.
2. Translate the texts after the `=` signs and set `language.name`, for example `Français`.
3. Put the file in the `lang` folder next to the executable (on macOS: right-click the app → Show Package Contents →
   `Contents/Resources/lang`).
4. Restart nmonScope: the language appears in the menu.

To ship it with the program, add it to the repository's `lang` folder and to the `BUILTIN` list in `src/i18n.rs`,
and open a pull request.

## Saved choice

The language picked in the menu is stored in a small text file:

| System | File |
| --- | --- |
| macOS | `~/Library/Application Support/nmonScope/language` |
| Windows | `%APPDATA%\nmonScope\language` |
| Linux | `~/.config/nmonScope/language` (or `$XDG_CONFIG_HOME/nmonScope/language`) |

Delete it to go back to English.
