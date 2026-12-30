# LongCount

[Open the Maya calendar](https://alexsocop.github.io/LongCount/kin.html) · [Download the offline application](https://raw.githubusercontent.com/alexsocop/LongCount/main/kin.html) · [Python command line](#python-command-line)

LongCount is free, open-source software for reading Maya calendar dates. Convert a Gregorian or Julian date to the Maya Long Count, read the corresponding day in Mayan numerals and glyphs, or work backward from a partially preserved inscription.

The [browser application](kin.html) includes date searches, distance calculations, lunar ages, eclipse predictions, and exports. The [Python program](long_count.py) provides Gregorian and Long Count conversion in a terminal.

[Quick start](#try-a-conversion) · [Calendar defaults](#why-two-results-can-differ) · [Find dates](#find-dates-from-incomplete-information) · [Distances](#calculate-distances) · [Astronomy](#ritual-cycles-and-astronomy) · [Credits](#project-and-acknowledgments)

## Try a conversion

1. Open [LongCount](https://alexsocop.github.io/LongCount/kin.html) and select **Date Converter**.
2. Leave **Input calendar** on **Western date (Gregorian date)**.
3. Enter `2012/12/21` and select **Convert**.

With the default settings, you should see this diary entry.

> 13.0.0.0.0 – 4 Ajpuʼ – 8 Kumkʼu – G9 — 2012/12/21

Read the line from left to right as **Long Count – Cholqʼij – Haabʼ – Lord of the Night — Gregorian date**. To reverse the conversion, choose **Long Count date** and enter `13.0.0.0.0`.

To run the application offline, save [kin.html](https://raw.githubusercontent.com/alexsocop/LongCount/main/kin.html) and open it in a modern browser with JavaScript enabled. If the link displays source code, use **Save As** and keep the `.html` extension. The file embeds the numeral font, period glyphs, and calculation libraries. No installation, server, or build step is required.

## Why two results can differ

**Check the correlation and Haabʼ mode before comparing dates.** The application shows the active settings above the input fields.

| Tool | Default correlation | Haabʼ model |
| --- | ---: | --- |
| Today and Date Converter | 584283 | Community Gran Wayebʼ, switchable to standard |
| Find dates, Distances, and Eclipses | 584285 | Standard continuous 365-day Haabʼ |
| Python command line | 584283 | Community Gran Wayebʼ, switchable to standard |

The **correlation** connects Long Count `0.0.0.0.0` to a Julian Day Number (JDN). Increasing the correlation by one day moves a fixed Long Count one day later on the Western calendar. Changing only the **Haabʼ mode** changes the Haabʼ label while keeping the date, Long Count, Cholqʼij, and Lord of the Night fixed.

For example, keep the correlation at `584283`, open **Advanced calendar settings**, and switch to **Standard continuous 365-day Haabʼ**. Only the Haabʼ entry changes.

> 13.0.0.0.0 – 4 Ajpuʼ – 3 Kʼankʼin – G9 — 2012/12/21

To reproduce this result in **Find dates**, change its correlation to `584283` and search for `13.0.0.0.0`. For a reproducible comparison, record the input calendar, correlation, Haabʼ mode, year numbering, and any lunar settings.

## Browser guide

| Section | Use it to |
| --- | --- |
| **Today** | Read the device’s local date in diary format, Mayan numerals, and period glyphs. |
| **Date Converter** | Convert one known date and inspect the Calendar Round, Gregorian and Julian dates, JDN, elapsed Maya days, ritual cycles, and lunar ages. |
| **Find dates** | Recover candidate dates from incomplete Long Counts, Calendar Round clues, or astronomical conditions. |
| **Distances** | Add or subtract a distance number, infer an unknown interval, or solve a sequence of linked dates. |
| **Eclipses** | List solar and lunar eclipses visible from Chichén Itzá during a four-year window beginning on a Long Count date. |
| **About** | Read the project history, community acknowledgments, and research credits. |

### Entering a date

The browser accepts year-first and day-first Western dates. Use the same separator throughout a date. All the examples below represent 5 January 2026 when interpreted in the indicated order.

| Input style | Year first | Day first |
| --- | --- | --- |
| Slashes | `2026/01/05` | `05/01/2026` |
| Hyphens | `2026-01-05` | `05-01-2026` |
| Periods | `2026.01.05` | `05.01.2026` |
| Compact, zero-padded | `20260105` | `05012026` |
| Compact, unpadded | `202615` | `512026` |

When a compact entry has several valid readings, choose the intended date from the list. For example, `2026111` can mean 11 January or 1 November 2026, among other possibilities. Use separators and a four-digit year to avoid ambiguity.

**Calendar and year numbering.** Choose Gregorian, Julian, the mixed 1582 option, or Long Count. The mixed option interprets dates through `1582/10/04` as Julian and later input as Gregorian. For historical work, choose a calendar explicitly when local adoption dates matter. Historical numbering uses `-1` for 1 BCE and skips year zero. Astronomical numbering uses `0` for 1 BCE and `-1` for 2 BCE.

**Advanced calendar settings** starts collapsed. It contains the correlation, Haabʼ mode, output format, year numbering, day names, Maya new moon anchor, and Extended Long Count option. Reset the correlation or new moon separately, or use **Reset settings** to restore the converter defaults. The browser remembers the panel’s open or closed state and your selected interface language when local storage is available.

### Reading a Long Count

Enter five integers separated by periods or spaces, in the order `Bʼakʼtun.Kʼatun.Tun.Winal.Kin`. The converter totals the elapsed days and normalizes the components, including signed values.

| Input | Normalized result | Meaning |
| --- | --- | --- |
| `0.0.0.0.-1` | `-1.19.19.17.19` | One day before the epoch |
| `13.0.0.0.-1` | `12.19.19.17.19` | One day before `13.0.0.0.0` |
| `20.0.0.0.0` | `0.0.0.1.0.0.0.0.0` | One Piktun, shown in extended form |

The five usual positions have these values.

| Unit | Days | Normalized position |
| --- | ---: | --- |
| Bʼakʼtun | 144,000 | Leading coefficient in the five-part count |
| Kʼatun | 7,200 | 0–19 |
| Tun | 360 | 0–19 |
| Winal | 20 | 0–17 |
| Kin | 1 | 0–19 |

One Tun contains **18 Winal**. Each other step up the count multiplies by 20. **Show the Extended Long Count** adds four higher positions. The converter and Python program automatically use extended output when the absolute value of the normalized Bʼakʼtun coefficient reaches 20.

`Alautun.Kʼinchiltun.Kalabtun.Piktun.Bʼakʼtun.Kʼatun.Tun.Winal.Kin`

This is an output convention. Enter a five-part count even when the result will use nine positions. Read the numeral grid across each row, then down. The four rows pair Bʼakʼtun with Kʼatun, Tun with Winal, Kin with Cholqʼij, and Haabʼ with the Lord of the Night. A rounded outline and a minus sign mark a negative coefficient in this application.

<details>
<summary>Long Count arithmetic and higher units</summary>

For a count written as B.K.T.W.D, elapsed days equal 144,000 × B + 7,200 × K + 360 × T + 20 × W + D. Normalization uses floor division and nonnegative remainders, including for dates before the epoch.

| Higher unit | Equivalent | Days |
| --- | --- | ---: |
| Piktun | 20 Bʼakʼtun | 2,880,000 |
| Kalabtun | 20 Piktun | 57,600,000 |
| Kʼinchiltun | 20 Kalabtun | 1,152,000,000 |
| Alautun | 20 Kʼinchiltun | 23,040,000,000 |

The extended display is a computational convention. It makes no historical claim about how exceptionally large values were written.

</details>

### Find dates from incomplete information

Use `*` or an empty position for an unknown value, commas for alternatives, and hyphens for inclusive ranges. For example, `9.*.0.*.15` fixes the Bʼakʼtun, Tun, and Kin. A field containing `1,3,5-7` accepts 1, 3, 5, 6, or 7.

**Try the lunar-age example** in **Find dates**. With the research defaults, enter the following clues or use the built-in example button.

| Field | Value |
| --- | --- |
| Long Count | `9.*.0.*.15` |
| Cholqʼij number | `2` |
| Maya age (days) | `15` |
| Days of tolerance | `1` |

The three matches are `9.7.0.12.15`, `9.12.0.6.15`, and `9.17.0.0.15`. Expand any row to inspect the calculations and glyphs.

You can also paste a Calendar Round such as `4 Ajaw 8 Cumku` into the Cholqʼij number field. **Group by Calendar Round** brings recurring dates together. A complete standard Calendar Round repeats every **18,980 days**.

Under **Calendar settings**, the initial search interval runs from `0.0.0.0.0` through `19.19.19.17.19`. The default result limit is 500 and can be raised to 10,000. If a search reaches the limit, narrow the interval or add clues before treating the list as complete. For dates before the epoch, move the lower bound earlier.

### Calculate distances

A distance number counts from the right. Enter `1` for one Kin or `17.15.3` for 17 Tun, 15 Winal, and 3 Kin. Choose addition, subtraction, or both directions. Leave an interval blank to infer it from the dates on either side.

The built-in three-date example starts with two known dates and adds one day to the second.

```text
9.0.0.0.0  +  0.0.17.15.3  =  9.0.17.15.3     (6,423 days)
9.0.17.15.3  +  0.0.0.0.1  =  9.0.17.15.4     (1 day)
```

Add earlier or later steps to extend the chain. A known date can appear anywhere in it. Each date has its own filters. If too many combinations are possible, constrain a date or a distance.

### Ritual cycles and astronomy

**Find dates** and **Distances** accept the following additional clues. Enter the number alone for G and Y.

| Field | Interpretation |
| --- | --- |
| G | Lord of the Night, 1–9 |
| Y | Seven-day cycle, 1–7 |
| 819-day count | Direction and day 0–818. Four directional stations span 3,276 days. |
| Maya moon age | Estimated age using a mean lunation of 29.5306 days from the selected new moon, initially `9.17.0.0.0` |
| Astronomical moon age | Days since the calculated conjunction. A new moon on the reference civil day is displayed as day zero. |
| Solar or lunar eclipse | Select either type or both. Clear **Visible at Chichén Itzá only** to search worldwide. |

Enter lunar ages as whole days from 0 to 29. The default tolerance is **±2 days**. For lunar ages, the application rounds the calculated age to tenths before applying the tolerance. For eclipses, tolerance counts days from the event. Eclipse filters require a search span of at most 500 years.

**Worked comparison.** In Date Converter, use `1988/11/16`, correlation `584283`, and standard Haabʼ. The result is `12.18.15.9.19`, `4 Kawoq 2 Keh`, `G1`, `Y5`, and `West 796`. The Gregorian date and Julian date `1988/11/03` share JDN `2447482`. The Maya and astronomical lunar ages are approximately 9.10 and 6.90 days respectively because the two methods use different reference points.

**Eclipses** always uses local visibility at Chichén Itzá and reports peak times in Universal Time. Try the starting date `9.17.19.13.16` with correlation `584285`. The results include the solar eclipse of `0790/07/20` and the lunar eclipse of `0790/12/30` in Gregorian dates. The application limits astronomical calculations to astronomical years −4000 through 5000. Ancient eclipse predictions depend on the model of Earth’s rotation and the visibility criteria. Results can differ from those of other calculators.

### Export results

Open **Advanced results** for a single conversion. In a search or distance calculation, use the checkboxes to select the rows or chains to keep. You can also select all, clear the selection, or toggle highlighted rows. Choose **ODS** (default), **XLSX**, **TXT**, or **PDF**, then select **Export**. The export includes the calculation settings.

## Calendar conventions

Both implementations use an integer **Julian Day Number** to connect a civil date to the Long Count. The Julian calendar is a way to write a date. The JDN identifies the day itself. For whole-day correlations, `elapsed Maya days = JDN − correlation`. The browser also accepts fractional correlations, using the containing civil day for calendar results and the fractional reference instant for astronomy.

At `0.0.0.0.0`, the standard alignment is `4 Ajpuʼ 8 Kumkʼu`, `G9`, `Y3`, and `East 3`. The Cholqʼij cycles through 13 coefficients and 20 day names in 260 days. The standard Haabʼ consists of 18 periods of 20 days and five days of Wayebʼ. The browser numbers ordinary days 0–19 and Wayebʼ 0–4.

### Names and languages

The default Cholqʼij names are Kʼicheʼ. The Haabʼ month names are Yucatec. **Kej** is a Cholqʼij day and **Keh** is a Haabʼ month. The project uses **Keme** for the sixth day.

<details>
<summary>Day and month names in calendar order</summary>

**Cholqʼij** — Imox, Iqʼ, Aqʼabʼal, Kʼat, Kan, Keme, Kej, Qʼanil, Toj, Tzʼiʼ, Bʼatzʼ, E, Aj, Iʼx, Tzʼikin, Ajmaq, Noʼj, Tijax, Kawoq, Ajpuʼ.

**Haabʼ** — Pop, Wo, Sip, Sotzʼ, Sek, Xul, Yaxkʼin, Mol, Chʼen, Yax, Sak, Keh, Mak, Kʼankʼin, Muwan, Pax, Kʼayab, Kumkʼu, Wayebʼ.

</details>

Use **Day names** to compare the Kʼicheʼ, Imixʼ–Ajaw, and colonial forms in detailed results. For example, the same Calendar Round can appear as `4 Kawoq 2 Keh`, `4 Kawak 2 Keh`, or `4 Cauac 2 Ceh`. In searches, unmarked `Kan` selects the fifth day in Kʼicheʼ and combined modes, and the fourth in colonial or Imixʼ–Ajaw mode. `Kʼan` always selects the fourth day.

The interface supports English, Spanish, Kʼicheʼ, Traditional Chinese (Taiwan), Japanese, Arabic, Hindi, Indonesian, Portuguese, and Bengali. Arabic uses a right-to-left layout while calendar notation retains its reading order.

### Community Gran Wayebʼ adjustment

The community model draws on knowledge shared in Guatemala by **Francisco Castro** and **Willy Barreno**. At the end of each 52-Haabʼ block, **13 days of Gran Wayebʼ replace the final five days of Wayebʼ**. The resulting block spans `52 × 365 − 5 + 13 = 18,988` days. This is eight days longer than a standard Calendar Round.

The model anchors `0 Gran Wayebʼ` to `2013/01/02`. The table uses correlation `584283`.

| Gregorian date | Long Count | Cholqʼij | Community Haabʼ | G |
| --- | --- | --- | --- | --- |
| 2012/12/21 | 13.0.0.0.0 | 4 Ajpuʼ | 8 Kumkʼu | G9 |
| 2013/01/01 | 13.0.0.0.11 | 2 Bʼatzʼ | 19 Kumkʼu | G2 |
| 2013/01/02 | 13.0.0.0.12 | 3 E | 0 Gran Wayebʼ | G3 |
| 2013/01/14 | 13.0.0.1.4 | 2 Kʼat | 12 Gran Wayebʼ | G6 |
| 2013/01/15 | 13.0.0.1.5 | 3 Kan | 0 Pop | G7 |

The calculation takes the nonnegative remainder of the days since the anchor modulo 18,988. Positions 0–12 belong to Gran Wayebʼ. Starting at position 13, the ordinary Haabʼ resumes at `0 Pop`. This rule extends backward and forward in time. It represents one community-informed interpretation and makes no claim to describe every Maya community or historical period.

An Ajqʼij also shared an excerpt from *Concepción Maya del Tiempo y sus Ciclos: Texto para Docentes* by Virginia Ajxup Pelicó, Pedro Eligio Ajxup Poroj, and Juan Zapil Xivir. The passage describes a 13-day Gran Wayebʼ at the end of a 52-year block. The publication year, publisher, edition, and page number remain unconfirmed.

## Python command line

The terminal program uses Python 3 and its standard library. Run the following command from the repository root to open the interactive menu.

```bash
python long_count.py
```

Choose a Haabʼ mode to start. Use the arrow keys and Enter, or select a numbered option. Press Q to go back. The terminal remembers the last displayed date during the session and can show its extended count. Interactive Gregorian input is year-first, using `YYYY-MM-DD`, `YYYY.MM.DD`, or `YYYY/MM/DD`.

For a single conversion, pass the date components as separate arguments.

```bash
python long_count.py --from-gregorian 2012 12 21
python long_count.py --from-lc 13 0 0 0 0 --haab-mode standard
python long_count.py --from-lc 0 0 0 0 -1
python long_count.py --help
```

| Option | Effect |
| --- | --- |
| `--corr 584283` | Set the integer epoch correlation. The default is 584283. |
| `--haab-mode great` or `--haab-mode standard` | Select the community model (default) or the continuous Haabʼ. |
| `--haab-day-base 0` or `--haab-day-base 1` | Number ordinary Haabʼ days from zero (default) or one. Gran Wayebʼ always runs from 0 to 12. |
| `--strict-lc` | Reject out-of-range lower Long Count components instead of normalizing them with `--from-lc`. |

Python uses historical year numbering and hyphenated diary output. Use the browser for Julian calendar input, compact dates, year zero, glyphs, searches, distance chains, astronomy, and file exports.

## Project and acknowledgments

[Myron Alexander Socop Arango](https://alexsocop.github.io/) began LongCount around 2024. [Sia MingYean](https://smy1.github.io/) collaborated during the initial phase, which focused on reading the Maya calendar and converting between Gregorian and Long Count dates.

The later research tools draw on [*Maya Calendar Calculations*](https://classicmayan.org/portal/doc/171) by Christian Prager and Tobias Mercer at the University of Bonn. Their [web application](https://classicmayan.org/calendar-calculations/) informed the date search, distance, and astronomy workflows. LongCount implements these calculations independently.

### Repository and contributions

| Path | Purpose |
| --- | --- |
| [kin.html](kin.html) | Main self-contained browser application |
| [long_count.py](long_count.py) | Interactive terminal and command-line converter |
| [hoy.html](hoy.html) | Earlier daily calendar page written by Sia MingYean and edited by Alex Socop |
| [assets/glyphs/](assets/glyphs/) | SVG artwork for the five Long Count periods |
| [assets/fonts/](assets/fonts/) | Mayan numeral font and license |

[Open an issue](https://github.com/alexsocop/LongCount/issues) or submit a pull request. For calculation reports, include the input, calendar, correlation, Haabʼ mode, expected result, and actual result. For language or cultural corrections, include the current wording, proposed wording, and relevant linguistic or community context.

### License and bundled components

LongCount is distributed under the [GNU General Public License, version 3](LICENSE). The bundled components retain their own license notices.

- [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19 provides lunar and eclipse calculations.
- [fflate](https://github.com/101arrowz/fflate) 0.8.2 packages spreadsheet exports and compresses PDF data.
- [Noto Sans Mayan Numerals](assets/fonts/NotoSansMayanNumerals-Regular.woff2) supplies the Unicode numerals `U+1D2E0–U+1D2F3` under the [SIL Open Font License](assets/fonts/OFL.txt).
- A DejaVu Sans Mono subset supports searchable English PDF output. Its license notice is included in [kin.html](kin.html).
