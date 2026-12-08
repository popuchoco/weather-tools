# Weather Tools 2026

[简体中文（简）](README.zh-Hans.md) | [繁體中文（正體）](README.md)

A VB.NET Windows Forms weather utility that carries forward the conversion tools from the earlier Weather Tools releases and adds Dvorak intensity references, DVTS message parsing, and ATCF best-track data interpretation.

This project is licensed under Apache License 2.0. Historical versions are available as source code or GitHub Releases. The 2026 V6 source code is in [`src/portable`](src/portable).

## Download

Download executables and historical releases from [GitHub Releases](https://github.com/popuchoco/weather-tools/releases).

The 2026 V6 executable is named `WeatherToolsV6.exe`. It does not require ClickOnce, `setup.exe`, an API key, or an additional service.

## 2026 V6 features

- Conversions for wind speed, Beaufort scale, temperature, pressure, and simplified wave height.
- A new apparent-temperature and dew-point page with Steadman, NOAA Rothfusz Heat Index, and Magnus–Tetens dew-point-to-relative-humidity calculations. Results update immediately, and temperature supports °C／°F.
- Dvorak Final-T／T, CI, wind-speed, and central-pressure references for NHC, HKO, and CWA.
- DVTS parsing for AMSU research satellite automated-analysis messages. Open `.txt`／`.dat` files or paste their contents to read T, CI, trend, and analysis-center information.
- DVTS trend charts and ATCF intensity charts plotted against UTC time; export the currently displayed chart to PNG. DVTS agency codes include TAFB (Tropical Analysis and Forecast Branch).
- ATCF track parsing: open or paste ATCF Best Track `b*.dat` data to inspect time, position, VMAX, MSLP, classification, wind radii, and all fields.
- ATCF real-time position analysis: open or paste an `NRL Sector File` to parse Storm ID, Storm Name, YYMMDD, HHMM, LAT, LON, BASIN, VMAX, and MSLP.
- Both ATCF pages can open an intensity chart. ATCF charts use only `TECH=BEST` and `TAU=0`, and merge duplicate wind-radii rows for the same cyclone and UTC analysis time. The X-axis uses UTC; the Y-axis can show `VMAX` (0–200 kts) or `MSLP` (800–1050 hPa).
- ATCF intensity analysis accepts data for one cyclone identifier at a time. `INVEST`, `NINE`, and the official international name are treated as the same cyclone when the identifier matches; names are not used to split the data, and neither cyclone names nor a legend are displayed. Analysis is rejected before charting if the data contains multiple identifiers.
- Optimized main-window dragging: large groups of tab controls are temporarily detached from the main window while it moves, then restored on release to reduce Windows Forms redraw delays.
- The `icon.ico` from earlier versions is retained as the icon for the 2026 V6 executable and main window.

## Apparent temperature and dew-point calculations

The temperature page accepts air temperature, relative humidity, wind speed, and dew point, and updates three results in real time:

- **Steadman／CWA apparent temperature**: `AT = 1.04T + 0.2e − 0.65V − 2.7`; vapor pressure is `e = (RH/100) × 6.105 × exp(17.27T/(237.7+T))`. T is in °C, e in hPa, and V in m/s. This estimate applies to sheltered outdoor conditions and does not account for direct sunlight.
- **NOAA Heat Index**: the simplified equation is first calculated and averaged with air temperature to determine the 80°F threshold. At or above the threshold, the Rothfusz regression and applicable high-/low-humidity adjustments are used. Below it, the simplified equation itself is returned (not the screening average). Results outside the usual range (about 80–110°F and 40–100% RH) are marked as reference-only.
- **Relative humidity from dew point**: uses the Magnus–Tetens approximation, `RH = 100 × exp(a·Td/(b+Td) − a·T/(b+T))`, where `a = 17.625` and `b = 243.04°C`. Air temperature and dew point are limited to −40–60°C, and dew point cannot exceed air temperature.

Temperature and dew point can be entered in °C or °F; wind speed is entered in m/s. Dew-point humidity depends only on air temperature and dew point, so an invalid wind-speed field does not clear that result. Apparent temperature is a formula-based estimate and may not match an individual's perception.

Formula references: [Taiwan Central Weather Administration, “Apparent Temperature Forecast Service”](https://www.cwa.gov.tw/Data/knowledge/announce/service12.pdf), [NOAA/WPC Heat Index Equation](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml), and [Magnus–Tetens reference](https://blog.csdn.net/qq_37521537/article/details/105192708).

The quick wind-speed page displays NHC and JTWC 1-minute classifications separately. JMA 10-minute wind speed is estimated with the [approximate WMO 0.871 ratio](https://cyclone.wmo.int/pdf/Glossary.pdf); CWA and HKO use the nearest Dvorak CI reference row. HKO table values already include averaging-period conversion and are not multiplied by another factor. Cross-agency results are for educational reference only; the nearest CI is not an official Dvorak analysis. Trend assumptions such as CI=T, weakening at approximately T+1, and post-landfall at approximately T+0.5 are also simplified educational estimates.

## ATCF best-track data

2026 V6 can read best-track `.dat` files from these archive directories:

- [NOAA SSD／JTWC ATCF archive](https://www.ssd.noaa.gov/PS/TROP/DATA/ATCF/JTWC/)
- [NOAA/NCEP EMC DECKS archive](https://www.emc.ncep.noaa.gov/gc_wmb/vxt/DECKS/)

The program reads files downloaded by the user and does not download data automatically. Trend charts plot only `TECH=BEST` and `TAU=0`, merging wind-radii rows from the same analysis time. Missing values and MSLP 0 are not treated as valid pressure values.

The ATCF page’s **Clear Data** action clears the input, parsed track table, field details, and file status so another Tracking Data set can be pasted.

Example filename: `bwp132026.dat`:

- `b`: Best Track.
- `WP`: Western North Pacific basin.
- `13`: annual system number.
- `2026`: year.

Field interpretation follows the [ATCF Best Track／Objective Aid／Wind Radii Format](https://science.nrlmry.navy.mil/atcf/docs/database/new/abrdeck.html), including common fields 1–35 and `USERDEFINED`／`userdata` from field 36 onward. An `INITIALS` value of `TAFB` is interpreted as the Tropical Analysis and Forecast Branch, a branch of the NHC.

## ATCF real-time position analysis

This page interprets the `NRL Sector File` core sector position file used by the U.S. Naval Research Laboratory. Obtain a file from one of the sources below, then open it in the program or paste its contents:

- [NRL Sector File](https://www.nrlmry.navy.mil/tcdat/sectors/atcf_sector_file)
- [SSEC NRL Sector File](https://tropic.ssec.wisc.edu/real-time/amsu/herndon/new_sector_file)

Each line has this format:

```text
[Storm ID] [Storm Name] [YYMMDD] [HHMM] [LAT] [LON] [BASIN] [VMAX] [MSLP]
```

Field definitions are based on Hawkins et al. (2001), published in the *Bulletin of the American Meteorological Society*: [Real-Time Internet Distribution of Satellite Products for Tropical Cyclone Reconnaissance](https://journals.ametsoc.org/view/journals/bams/82/4/1520-0477_2001_082_0567_ridosp_2_3_co_2.xml). The program interprets years 70–99 as 1970–1999 and 00–69 as 2000–2069, and displays time in UTC. This page only interprets file contents; it does not download data automatically or replace an official position analysis. Coordinates and MSLP are checked against valid ranges.

After parsing, select **Intensity Trend** to open a new form. The chart retains the cyclone identifier in the upper-right corner (for example, `Cyclone ID: WP09`) but does not display a cyclone name or legend. Records with the same identifier are treated as one cyclone even if the name changes from `INVEST` or `NINE` to an official international name. Analysis is rejected before charting if the data contains multiple cyclone identifiers. The Y-axis is fixed at 0–200 kts for `VMAX` and 800–1050 hPa for `MSLP`. Missing values remain blank rather than being filled with 0.

## DVTS messages

2026 V6 accepts the satellite automated-analysis format used by AMSU research, for example:

```text
WP 01 202408081200 DVTS 1350N 14200E 80.0 5050 S0000 PGTW
```

`5050` represents `T5.0／CI5.0`. Use the center filter above the table to show a specific agency, then select a record to transfer its CI to the NHC, HKO, and CWA reference tables.

The DVTS page’s **Clear Data** action clears the input, parsed records, table, and filter state so that a trend chart cannot accidentally reuse the previous batch when the input is empty.

Select **Trend Analysis** to open a new window. The menu can show all agencies or one agency, and the chart can display T and CI together, T only, or CI only. The upper-right corner shows the cyclone identifier formed from the first two message fields (for example, `Cyclone ID: WP 12`). The legend groups each analysis center with T／CI: T uses a solid line with circle markers, while CI uses a dashed line with square markers. Missing values in the message (such as `////`) remain blank rather than becoming 0. Data-point tooltips show UTC time, agency, T／CI, wind speed, position, and trend code. Select **Export PNG** to save the current chart as a PNG; the default filename includes the center code and the `ALL`, `T`, or `CI` display mode. ATCF intensity-analysis windows also provide **Export PNG** for the currently displayed VMAX or MSLP chart.

## Language packs

The Portable version’s interface and interpretation text are provided by XML language packs in `src/portable/WeatherToolsPortable/languages`. It currently includes Traditional Chinese (`zh-Hant.xml`), Simplified Chinese (`zh-Hans.xml`), and English (`en-US.xml`). All three packs contain the same 466 keys and use one `<string>` element per line to make missing entries easier to spot. The selector in the upper-right corner offers `EN`, `Zh-HanS`, and `Zh-HanT`. Selecting a language restarts the program to apply it and saves the choice in `language.settings.xml` beside the executable for the next launch.

Language packs are user-maintained XML data. Edit the text of each `<string>` element in an IDE and preserve its `key` attribute; the program does not include a language-pack editor. Restart the program after editing an XML file to apply the changes.

`language.settings.xml` stores the current language choice beside the executable. It is not translation content and does not belong in the `languages` folder. When the language is changed from the upper-right menu, the program creates or updates the file automatically. For example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<settings>
  <language file="en-US.xml" />
</settings>
```

The `file` attribute must name one of the language packs shipped with the program: `en-US.xml`, `zh-Hans.xml`, or `zh-Hant.xml`. Users normally do not need to edit this file. If `language.settings.xml` is deleted, the next launch uses Traditional Chinese by default. If the selected language pack is unavailable, the program loads another available pack; if all three are unavailable, it displays an error and stops before opening the main interface.

If the language-pack folder or all language packs are removed, the program displays a bilingual Chinese/English error and stops until at least one valid XML language pack is restored.

## Source code

| File | Purpose |
| --- | --- |
| `Program.vb` | 2026 V6 application entry point |
| `LanguageManager.vb` | XML language-pack loading, saved selection, and startup checks |
| `MainForm.vb` | WinForms interface and feature tabs |
| `AgencyReference.vb` | Dvorak agency reference tables |
| `DvtsParser.vb` | DVTS message parser |
| `DvtsTrendForm.vb` | DVTS T／CI trend chart and agency filter |
| `AtcfParser.vb` | ATCF Best Track field and classification parser |
| `AtcfSectorParser.vb` | NRL Sector File core sector position parser |
| `AtcfIntensityTrendForm.vb` | ATCF VMAX／MSLP intensity chart |
| `CenterDirectory.vb` | Analysis-center codes and agency names |
| `languages/*.xml` | Traditional Chinese, Simplified Chinese, and English packs, editable by users in an IDE |
| `icon.ico` | 2026 V6 executable and main-window icon |

## Historical versions

- v1–v2: early VB.NET Windows Forms source code.
- v2.5–v4: historical executables and installers distributed through GitHub Releases.
- [2016 legacy v5.0](https://github.com/popuchoco/weather-tools/releases/tag/legacy-v5.0-2016): an older archive and original revision notes supplied by a user.
- [2016 legacy v5.5](https://github.com/popuchoco/weather-tools/releases/tag/legacy-v5.5-2016): an older archive and original revision notes supplied by a user.
- [2026 V5 (reset edition)](https://github.com/popuchoco/weather-tools/releases/tag/2026.0): reorganized the VB.NET source and project structure as “Weather Tools 2026 Ver.”, established the current offline Portable architecture, and added the initial wind-speed／Dvorak, DVTS, and ATCF features.
  - [2026 V5 (Ver. 1)](https://github.com/popuchoco/weather-tools/releases/tag/2026.1): added DVTS center filtering, T／CI／ALL trend modes, per-center legends, cyclone IDs, and identifiable PNG filenames to the V5 reset architecture.
  - [2026 V5 (Ver. 2)](https://github.com/popuchoco/weather-tools/releases/tag/2026.2): added DVTS／ATCF clear-data flows for input, parsed results, filters, and file status, and fixed trend charts reusing old data after the input was cleared.
- [2026 V6](https://github.com/popuchoco/weather-tools/releases/tag/v6.0): a major revision of V5, adding three 427-key XML language packs, saved language selection, a reorganized interface, and a clean Portable package while continuing DVTS／ATCF, trend charts, and PNG export.
- [2026 V6.1.6](https://github.com/popuchoco/weather-tools/releases/tag/v6.1.6): based on peer review, fixed Heat Index threshold handling, agency wind-speed labels, ATCF BEST/TAU filtering and deduplication, and file-reading/parser edge cases; also added smoke tests and GitHub Actions validation.
- [2026 V6.1.7](https://github.com/popuchoco/weather-tools/releases/tag/v6.1.7): based on a second review, clarified Sector intensity-chart behavior, added an MSLP missing-value warning, removed a redundant HKO classification branch, and detected and reported conflicting VMAX values among BEST rows at the same time; tests were added.

## Build

Open [`WeatherToolsPortable.sln`](src/portable/WeatherToolsPortable.sln) in Visual Studio 2012 or 2015 and build the `Release` configuration to produce `WeatherToolsV6.exe`. 2026 V6 targets .NET Framework 4.0.

On Windows, run `tests/run-tests.ps1` to build the program and run formula, DVTS／ATCF／Sector parser, and three-language key-parity smoke tests. GitHub Actions runs the same checks when portable source, tests, or workflow files change.

Dvorak, classification, and wave-height calculations are for learning and data interpretation only; they do not replace official warnings, marine forecasts, or on-site observations.

## License

This project is licensed under [Apache License 2.0](LICENSE).
