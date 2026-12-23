# Wall Flip

A digital watchface for Pebble smartwatches based on flip clock design.

## Screenshots
### Pebble Classic/Steel
![Aplite 1](assets/aplite_1.png)
![Aplite 2](assets/aplite_2.png)
![Aplite 3](assets/aplite_3.png)
![Aplite 4](assets/aplite_4.png)

### Pebble 2/Duo
![Flint 1](assets/flint_1.png)
![Flint 2](assets/flint_2.png)
![Flint 3](assets/flint_3.png)
![Flint 4](assets/flint_4.png)

### Pebble Time/Time Steel
![Basalt](assets/basalt_0.gif)
![Basalt 1](assets/basalt_1.png)
![Basalt 2](assets/basalt_2.png)
![Basalt 3](assets/basalt_3.png)
![Basalt 5](assets/basalt_4.png)

### Pebble Time Round
![Chalk 1](assets/chalk_1.png)
![Chalk 2](assets/chalk_2.png)
![Chalk 3](assets/chalk_3.png)
![Chalk 4](assets/chalk_4.png)

### Pebble Time 2
![Emery](assets/emery_0.gif)
![Emery 1](assets/emery_1.png)
![Emery 2](assets/emery_2.png)
![Emery 3](assets/emery_3.png)
![Emery 4](assets/emery_4.png)

### Pebble Time Round 2
![Gabbro 1](assets/gabbro_1.png)
![Gabbro 2](assets/gabbro_2.png)
![Gabbro 3](assets/gabbro_3.png)
![Gabbro 4](assets/gabbro_4.png)

## Store
[Rebble App Store](https://apps.rebble.io/en_US/application/6a3d4248cd52370009862b05)
[Pebble App Store](https://apps.repebble.com/6a3d4248cd52370009862b05)

## Configuration options

Configure via the Pebble app settings page: a custom page (no Clay) with three tabs, a live preview of the face pinned above them, and a **Save** button that stays at the bottom. Nothing changes on the watch until you save.

- **Face** — a live preview of your watch's face that doubles as the editor, with a list of the blocks on it below. **Tap a block** (on the face or in the list) and the page shows what that block can be tuned to, then a catalog of every block the slot can take, big and short, each drawn as a miniature of itself and filterable by Time, Date, Activity, Weather and Other. Tap one to place it, or tap the face block again to close.
- **Style** — layout (Classic or Columns), the face, panel and accent colors, the font, the display switches, language and units, with a small live preview on top.
- **Presets** — every preset drawn as a real face thumbnail, plus the share code.

Colors are picked from a sheet with the watch's 64 colors laid out as a honeycomb, with a preview of the picked color beside it.

What a block can be tuned to: its panel color, a **Time zone** picker for the second-time-zone blocks (each block picks its own, so a face can show several zones at once), a **Text** box for the Text block (again one per slot), and, for the blocks that have a choice, a picker for the detail that separates two otherwise identical blocks:

| Block | Choice |
|---|---|
| Steps (small) | Short (`8.2K`) or every digit (`8234`) |
| Digital clock (big or small) | Leading zero shown or hidden |
| Temperature (small) | Weather icon shown or hidden |
| Calendar (big) | Second line reads the weekday or the month |
| AM/PM (small) | Side by side or stacked diagonally |
| Second time zone (big or small) | Labelled with the zone's offset (`+9`), its abbreviation (`JST`), or nothing at all |
| UV index, Air quality (big or small) | Band color off, or the panel painted in the reading's own band color |
| Sunrise / sunset (big or small) | Auto (whichever comes next), Sunrise or Sunset |
| Progress (big or small) | Year, Month, Week or Day |
| Numeric date (small) | Day first (`5/11`) or month first (`11/5`) |
| Calories (big or small) | Total (active + resting) or active only |

Those variations are listed once in the catalog and swapped from the picker, so the catalog stays a list of *what* a block shows rather than every spelling of it.

### General
- **Font** — the typeface every block draws in: Lekton (the default), Bricolage Grotesque, TeX Gyre Adventor, Nunito, Tektur, Aldrich, Quantico, Oxanium or Squada One. The preview draws in it too. Not on Pebble Classic/Steel, which uses the built-in system fonts.
- **Language** — translates month and weekday names, and the Week, Day, Active and Sleep captions. 10 Latin-script languages: English, Espanol, Portugues, Francais, Deutsch, Italiano, Nederlands, Polski, Turkce, Indonesia.
- **Units** — Metric (°C, mm) or Imperial (°F, in). Applies to the weather blocks.
- **Show seconds hand** — adds a seconds hand to the analog clock block (off by default to save battery).
- **Flip animation** — blocks flip like a split-flap when their value changes (on by default).
- **Seam line** — thin line across each block's middle for the flip-display look (on by default).

### Layout
Both faces are two columns. Blocks come in two sizes — **big** (fills a square quadrant) and **small** (half height) — and every column holds exactly one big block, the rest small; picking a second big one auto-swaps the other. The **Layout** setting picks the face:

- **Classic (5 blocks)** — a banner sized to its text, above or below the two columns.
- **Columns (6 blocks)** — no banner. Each column gets a third block in its middle, so it runs one big block plus two small ones, with the big one in any of the three slots. Round screens can't take a full-height column, so there the two middles lift out into small strips above and below the grid, which keeps the circular shape — and, being strips, those two are always small.

- **Banner block** — banner content, classic layout only: Year, Digital clock, Second time zone, .beat time, Month + Day, Weekday + Day, Steps (short or every digit), Distance, Battery, Heart rate, Temperature, Temperature + icon, Max/Min temp, Humidity, Precipitation, UV index (plain or `- color`), Air quality (plain or `- color`), Wind speed, Wind direction, Sunrise / sunset (Auto, Sunrise or Sunset), Progress, Week number, Day of year, Numeric date, Calories, Active minutes, Sleep, Moon phase, or Text.
- **Banner at top** — banner above the columns (on) or below them (off). Classic layout only.
- **Left / Right column middle block** — 6-block layout only. Same choices as the top and bottom blocks below, big or small — so a column can carry its big block in the middle. On round screens these two leave their columns and become the strips above and below the grid, so there they are limited to the banner block list, and every block in the column shifts: the left column is drawn strip / top / bottom and the right column top / bottom / strip. The palette names each slot the way the watch draws it, so a strip is called one.
- **Top / Middle / Bottom block of each column** — fill each slot with:
  - **Date/time:** Day of week, Day of month, Calendar (weekday over day), Calendar + Month (month over day), Analog clock, Digital clock (big or small), Hours (big or small), Minutes (big or small), AM/PM (side-by-side or stacked diagonal), Second time zone (big or small), Month, Year, Month + Day, Weekday + Day, .beat time (big or small), Progress (big or small; year, month, week or day), Week strip (small), Week number (big or small), Day of year (big or small), Numeric date (small)
  - **Activity:** Steps (short `8.2K` or every digit `8234`), Distance (small or big), Battery (small or big), Heart rate (small or big), Calories (small or big; total or active only), Active minutes (small or big), Sleep (small or big), Utility (small)
  - **Weather:** Weather icon, Temperature (big or small), Temperature + icon, Max/Min temp (small or big), Humidity (small or big), Precipitation, UV index (small or big, plain or `- color`), Air quality (small or big, plain or `- color`), Wind speed (small or big), Wind direction (small or big), Sunrise / sunset (small or big; type Auto, Sunrise or Sunset)
  - **Other:** Moon phase (small or big), Text (small)

  The catalog groups them by size first (the column rule pairs one big with one small, so that is the choice that matters) and then by content — Time, Date, Activity, Weather, Other — in that order.

  Big two-line blocks stack a caption over a large value: Calendar, Calendar + Month, Humidity (`Hum` / `47%`), Battery (`Batt` / `82%`), Heart rate (number / `BPM`), Distance (number / `KM`·`M`·`MI`), UV index (`UV Index` / `7`), Wind speed (number / `KM/H`·`MPH`), Air quality (number / `AQI`), Sunrise and Sunset (the time / `Sunrise`·`Sunset`). Max/Min temp (big) stacks the max over the min, with the min drawn in the accent color like the big digital clock. Captions (`Hum`, `Batt`) are translated with the language setting; `UV Index`, `Sunrise` and `Sunset` are not, they read the same everywhere.

  Wind direction draws an arrow rotated to the reported bearing (where the wind blows from) over the 16-point compass word (`WNW`). The small/banner variants of UV index and wind direction pair their icon with the value; wind speed shows its unit inline (`12km/h`), and air quality labels itself (`AQI 42`).

  Sunrise and Sunset pair their own icon with the time, mirrored — the sunrise icon sits to the left of the time, the sunset icon to the right — so the two read as a pair when they sit side by side. Each always shows the *next* one: after this morning's sunrise has been, the block already reads tomorrow's. The block's **Type** picks Sunrise, Sunset or **Auto**, which shows whichever of the two comes next and switches the minute the shown one goes by.

  Utility is three watch-status icons in a row: quiet time, charging and Bluetooth. An active one is drawn in the text color, an inactive one ghosted in the panel's accent shade, so the block reads as three states at a glance rather than three labels.

  Text draws whatever is typed into that slot's **Text** box, up to 15 characters, shrunk to fit the block. Every slot has its own box, so a face can carry several different labels. The font covers letters, digits and `. - / % : @`; anything else draws blank. Like the time zones, the text is not part of a shared face code — an imported face keeps whatever this watch is already set to.

  .beat time is Swatch Internet Time: the day cut into 1000 beats counted from midnight in Biel (UTC+1), with no timezones and no DST, so it reads the same number everywhere. The small block shows `@642`, with the `@` in the panel's accent shade (the same dim colour the icons and the inactive AM/PM use); the big one stacks the count over a `.beat` caption. It advances every 86.4 seconds, repainted on the minute tick.

  Second time zone shows another zone's clock next to its label: the small block draws `10:09 JST` with the label in the panel's accent shade, the big one stacks the clock over the label as its caption. The label is the zone's abbreviation, its offset from UTC (`+9`, `+5:30`), or nothing — whichever the variation select is on; with no label the block is just the other zone's clock. Each block carries its own **Time zone**, picked under Selected Block, so a face can run two or three zones side by side.

  The watch holds no time-zone data. The phone resolves each block's zone to its current UTC offset and abbreviation and pushes both — on a settings save and with every weather refresh — so a DST change lands on its own, and a watch out of contact with the phone keeps the last offsets it was given. A shared face code doesn't carry the zones (they are names, not bytes): an imported face keeps whichever zones this watch is already set to.

  Progress shows how much of the year, month, week or day is gone, named by the year (`2026 84%`), the month, `Week` or the weekday. Weeks start on Monday, for the progress, the Week strip and the ISO week number. The Week strip is the week as seven bars, lit up to today, with today standing taller.

  Moon phase draws the moon as it looks tonight (northern hemisphere) and how much of it is lit; it is worked out on the watch, no phone needed. Calories, Active minutes and Sleep come from Pebble Health and read `--` on watches without it; Sleep is what was slept since midnight.

  Hours and Minutes are shown as standalone two-digit blocks (leading zero kept). AM/PM highlights the active half in the text color and dims the other, like the weekday block.

### Weather
Weather blocks (icon, temperature, humidity, precipitation, max/min, UV index, wind speed, wind direction, air quality, sunrise, sunset) pull current conditions from Open-Meteo using the phone's location. The icon maps WMO weather codes to condition glyphs, and ships in two sizes: a large icon for the big weather block and a small one for the banner and the **Temperature + icon** block.

UV index and air quality come from Open-Meteo's air-quality endpoint (a second request, made only when one of those blocks is placed, and merged into the same push to the watch). Both are current values. The AQI scale follows the **Units** setting: metric sends the European AQI (~0–100), imperial the US AQI (~0–500).

The `- color` variants of UV index and Air quality draw exactly like their plain counterparts, but the panel takes the reading's own band color instead of the configured panel color (the text flips to black or white for contrast). UV follows the WHO bands — green, yellow, orange, red, purple at 0/3/6/8/11. AQI runs green → yellow → orange → red → purple → maroon, banded on whichever scale was fetched (20/40/60/80/100 European, 50/100/150/200/300 US). Before the first reading, and on the black-and-white watches, they fall back to the configured panel color.

Sunrise and sunset come from the daily forecast, two days of it, because the point is the *next* event: past this morning's sunrise the interesting one is tomorrow's. The phone picks which day and sends the watch a time of day, nothing else, so the block never has to work out what it is looking at. Both are shown in the watch's own 12/24-hour style; a polar day or night, where the event doesn't happen at all, reads `--`.

Only the fields the current layout actually needs are requested, and a layout with no weather block skips the fetch (and the GPS fix) entirely. The phone always sends metric; the watch converts to °F, inches and mph on screen, so switching **Units** repaints immediately from the cached reading instead of waiting for the next fetch.

Readings are refreshed every 30 minutes, cached to the watch's own storage (so a reboot shows real data straight away rather than `--`), and pushed as one packed blob rather than a message key per value. The face repaints only the blocks a change actually touches — a weather push wakes the weather blocks, the minute tick the clocks — which is what keeps a screen full of live data off the battery.

### Permissions
The new Pebble app asks for health when you install Wall Flip, for the activity blocks. The weather service, the air-quality service and your location are optional: allow them then, or when a weather block first needs them. Until you do, those blocks read `--`. The settings page's font is optional too, but is only asked about when installing; without it the page uses the phone's own font.

### Share settings
The **Share Settings** section shows a code for the current face — every block, colour and toggle packed into one 66-character string:

```
0420P2134462T38A01ARHZZZZZZTM071E1AG000002W982C4WFB30CBCBKKJ48H2VM
```

Copy it to back a face up or pass it to someone else; paste one into the box and tap **Import** to load it, then **Save** to send it to the watch.

The **Presets** buttons are the same thing: each preset is a stored code, applied the way a pasted one is — everything except **Font**, **Language**, **Units**, **Show seconds** and **Flip animation**, which stay yours. So a new preset is made by building the face, copying its code and dropping it into the `PRESETS` list in `src/pkjs/modules/code.js`.

The alphabet is [Crockford base32](https://www.crockford.com/base32.html) — digits and uppercase letters only, with `I`, `L`, `O` and `U` left out so nothing gets misread as a digit. Case doesn't matter on the way in, `I`/`L` are read as `1` and `O` as `0`, and any spaces or dashes added for readability are ignored, so a code survives being retyped or wrapped by a chat app. Codes carry a version marker and a checksum, so one from a different version, or one that lost characters on the way, is refused instead of half-applied.

### Colors
- **Face background** — color behind the panels.
- **All panels** — master panel color; sets every block and the banner at once. Override any individual one afterward.
- **Per-block panel colors** — each quadrant (Top/Bottom × Left/Right), the banner and the two column middles have their own color picker, shown with the block's options while it is tapped on the preview, so blocks can differ. Changing **All panels** (or applying a preset) refills them.
- **Weekend / accent** — day-of-week panel color on weekends, also used for the inactive AM/PM label.

Text color is automatic: black on light backgrounds, white on dark ones. On the big digital clock (minutes) and the big Max/Min temp (min), the secondary value is drawn in an auto-derived accent shade of the text color (lighter on dark panels, darker on light ones).

## Development

| Command | What it does |
|---|---|
| `npm run build` | Inline the settings page (`src/pkjs/page/` into `src/pkjs/page.js`), then a clean build of the `.pbw` for all seven platforms |
| `npm test` | Host tests — the C formatters and wire parser compiled against a stub SDK, plus the settings page's block catalog (checked against the C enum), share codes, face preview, packing and weather fetch under Node. No SDK or emulator needed |
| `npm run emulator` | Build and install into the Pebble emulator (`npm run phone` for a real watch) |
| `npm run config` | Open the settings page against the emulator |
| `npm run page` | Build the settings page into `build/config-dev.html`, to open in a browser |
| `npm run release` | Release build into `dist/<version>/` — the same bundle with the JS source map dropped and every entry deflated, roughly half the size over Bluetooth |
| `npm run font` | Rebuild the vector fonts (`resources/fonts/*.ffont`) and the page's inlined preview font, from the list in `scripts/fonts.py`. Needs Python with fontTools (`pip install fonttools`) |

## Support
For issues, questions, or suggestions, please open an issue on GitHub.

## License
MIT License - feel free to modify and share!