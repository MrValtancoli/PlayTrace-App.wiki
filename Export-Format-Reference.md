# Export Format Reference

PlayTrace exports a match as **JSON**, **CSV**, **XML** (since v1.3) or
**ZCL** (since v1.4). All four are a **public contract**: JSON and CSV are
consumed by analysis scripts in Python, R and spreadsheets, XML by video
analysis software, ZCL by the Zona Calcio Lab tools. Field names and their meaning do not change within a major
version; any change is announced in the release notes and on this page.

- File name: `PlayTrace_YYYYMMDD_HHMM.json` / `.csv` / `.xml` / `.zclclips.json` (device local time at export)
- Encoding: UTF-8, line endings `\n`
- All times are **device local time**; no time zone is stored.

## The four time references

Every event carries all four, recorded at the moment of tagging.

| Field | Example | Meaning |
|---|---|---|
| `timestamp_absolute` | `30/12/25 15:23:45` | Real-world wall clock, `DD/MM/YY HH:MM:SS` |
| `time_period` | `23:45 1T` | Time within the current half |
| `time_match` | `68:30 (2T)` | Broadcast-style match time with half indicator |
| `time_continuous` | `71:30` | Position in a continuously edited video of the match |

`1T` / `2T` mean first half / second half. All clock values are `MM:SS`, where
minutes are not capped (`100:00` is valid). Paused time is excluded from every
reference except `timestamp_absolute`.

### `time_period`
Elapsed time in the current half. Up to and including the regular half
duration it is `MM:SS`; from one second past it, it switches to injury-time
notation `<half_duration>+<N>`, where `N` is the started minute of injury time.

| Elapsed in a 45' half | `time_period` |
|---|---|
| 45:00 | `45:00 1T` |
| 45:01 – 46:00 | `45+1 1T` |
| 46:01 – 47:00 | `45+2 1T` |

### `time_match`
Match time as shown on a TV scoreboard. The second half starts from the regular
half duration (`45:00` for 45' halves), **ignoring first-half injury time**.
Injury time is not converted to `+N` here: 47 minutes into the first half is
`47:00 (1T)`.

### `time_continuous`
Where the event sits in a video that was cut at the first second of play, with
the half-time interval removed and the two halves joined.

The second half therefore starts at the **measured** duration of the first
half — the time actually played until **End 1st Half** was pressed — not at
`half_duration + declared injury time`. The declared injury time is a whole
number of minutes and would drift from the video by up to a minute.

> Matches recorded with builds before the fix for
> [#26](https://github.com/MrValtancoli/PlayTrace-App/issues/26), or already in
> progress when the app was updated, fall back to
> `half_duration + declared injury time` for the second-half base.

**When a half was started late.** With **Started late**, a half begins from
the match time the analyst declares, and `time_continuous` follows it: the
first half starts at the declared time, and the second half is still based on
the first half's measured duration. This matches the video as long as the
first half was tagged in full, which is the usual case (for example, the
second half started a few seconds after the whistle).

If only part of the first half was tagged — or none of it, when tagging
starts in the second half — the app cannot know how long the first-half video
is, and `time_continuous` no longer matches a video of the whole match. Use
`time_match` for those matches. A first half tagged for 26 seconds and a
second half started late at 44:55 put an event at 44:57 of the second half at
`89:57 (2T)` in `time_match`, but at `45:23` (0:26 + 44:57) in
`time_continuous`.

### Worked example
45' halves; the first half is measured at 48:00 (3 minutes declared).

| Moment | `time_period` | `time_match` | `time_continuous` |
|---|---|---|---|
| 1st half, 23:45 | `23:45 1T` | `23:45 (1T)` | `23:45` |
| 1st half, 47:00 | `45+2 1T` | `47:00 (1T)` | `47:00` |
| 2nd half, 23:30 | `23:30 2T` | `68:30 (2T)` | `71:30` |
| 2nd half, 35:45 | `35:45 2T` | `80:45 (2T)` | `83:45` |

## JSON

```json
{
  "match_info": {
    "competition": "Serie A",
    "date": "2026-06-10",
    "venue": "San Siro",
    "home_team": "Milan",
    "away_team": "Inter",
    "half_duration": 45
  },
  "configuration": {
    "tags": [
      { "id": 1, "name": "Goal", "color": "#00FF00", "kind": "normal" },
      { "id": 4, "name": "Corner", "color": "#1E90FF", "kind": "normal" },
      { "id": 16, "name": "Note", "color": "#FFD700", "kind": "note" }
    ],
    "injury_time": { "first_half": 3, "second_half": 5 }
  },
  "periods": [
    { "period": 1, "start_absolute": "10/06/26 15:03:12", "duration": "47:47" },
    { "period": 2, "start_absolute": "10/06/26 16:05:40", "duration": "49:12" }
  ],
  "events": [
    {
      "tag_id": 1,
      "tag_name": "Goal",
      "team": "home",
      "timestamp_absolute": "10/06/26 15:23:45",
      "time_period": "23:45 1T",
      "time_match": "23:45 (1T)",
      "time_continuous": "23:45",
      "note": null
    },
    {
      "tag_id": 16,
      "tag_name": "Note",
      "team": null,
      "timestamp_absolute": "10/06/26 15:31:02",
      "time_period": "31:02 1T",
      "time_match": "31:02 (1T)",
      "time_continuous": "31:02",
      "note": "Back four too deep, gap between the lines"
    }
  ],
  "metadata": {
    "schema_version": 3,
    "app_version": "1.4.0",
    "export_timestamp": "10/06/26 17:05:12",
    "total_events": 2,
    "match_duration": "96:59",
    "platform": "Android"
  }
}
```

| Field | Type | Notes |
|---|---|---|
| `match_info.date` | string | `YYYY-MM-DD`, as entered |
| `match_info.half_duration` | integer | Minutes per half |
| `configuration.tags` | array | **Enabled tags only**, `id` 1–16 |
| `configuration.tags[].kind` | string | `normal` or `note` (since v1.4); see [`note`](#note-since-v14) |
| `configuration.injury_time.*` | integer | Declared injury minutes per half |
| `periods` | array | Measured boundaries of the halves that have ended; see below |
| `events` | array | Tagged events only, in tagging order |
| `events[].tag_name` | string | Tag name at the moment of tagging |
| `events[].team` | string or null | `home`, `away`, or `null` when the event was not attributed |
| `events[].note` | string or null | Free text from a note tag, or `null` (since v1.4) |
| `metadata.schema_version` | integer | Version of this schema: `3` since v1.4, `2` in v1.1–v1.3 |
| `metadata.export_timestamp` | string | `DD/MM/YY HH:MM:SS` |
| `metadata.total_events` | integer | Tagged events only — period boundaries are not events |
| `metadata.match_duration` | string | **Measured**: the halves actually played, `MM:SS` |
| `metadata.platform` | string | `Android` or `iOS` |

### `periods` (since v1.1)

The real boundaries of each half, so a match can be segmented and its true
duration computed.

| Field | Type | Notes |
|---|---|---|
| `period` | integer | `1` or `2` |
| `start_absolute` | string | `DD/MM/YY HH:MM:SS` when the half began |
| `duration` | string | `MM:SS` actually played |

A half appears only once it has ended, because only then is its duration
known. Exporting during a half therefore reports the halves completed so far.

`start_absolute` describes the match, not a tap: if the analyst started the
timer late and declared the match time it had reached, this is the
**reconstructed** kick-off. That is the opposite rule from an event's
`timestamp_absolute`, which is always the real moment of the tap.

### `team` (since v1.1)

Attribution of an event to one side of the match.

| Value | Meaning |
|---|---|
| `home` | The team named in `match_info.home_team` |
| `away` | The team named in `match_info.away_team` |
| `null` (JSON) / empty (CSV) | The analyst did not attribute this event |

Attribution is **optional**, and the names are deliberately not repeated here:
they live in `match_info` and can be corrected without touching the events.

An export can mix attributed and unattributed events in the same match: the
selector clears after each event unless the analyst locks it, so anything
tagged without choosing a side stays unattributed rather than being assigned
to the wrong one. Treat `null` as "unknown", never as "home".

Player attribution is planned separately
([#33](https://github.com/MrValtancoli/PlayTrace-App/issues/33)) and will add
its own fields without changing this one.

### `note` (since v1.4)

Free text attached to an event by a **note tag**: a tag configured as a note
in Tag Configuration (✎). Pressing it records the event at once, then opens a
field where a note *can* be typed.

| Value | Meaning |
|---|---|
| text | The note, trimmed, at most 280 characters; may contain commas, quotes and line breaks |
| `null` (JSON) / empty (CSV) | No note: a normal tag, or a note tag closed with **No note** |

- **Timed at the press, not at the save.** The four time references are those
  of the moment the tag was pressed; typing the note does not move the event.
- **A note tag may carry no note.** Filter on `configuration.tags[].kind`, not
  on `note`, to find every event from note tags.
- **Exports from v1.1–v1.3** (`schema_version` 2) have no `note` field and no
  `kind`: read them as `null` and `normal`.
- Notes are user text: never translated, written as typed.

## CSV

One row per record, with a fixed 19-column header (18 before v1.4). Match information is
repeated on every row so the file can be filtered and pivoted on its own.
An export with nothing recorded contains only the header.

```
type,tag_id,tag_name,team,timestamp_absolute,time_period,time_match,time_continuous,note,competition,date,venue,home_team,away_team,half_duration,injury_time_1st,injury_time_2nd,app_version,export_timestamp
```

**The `type` column (since v1.1).** The CSV is a single timeline: each half
opens with a `period` row, followed by the `tag` rows of that half.

| `type` | Meaning |
|---|---|
| `tag` | An event the analyst tagged |
| `period` | The start of a half |

On a `period` row, `tag_id`, `tag_name` and `team` are empty,
`timestamp_absolute`
holds the start of the half and `time_period` holds its measured duration
(`47:47 1T`); `time_match`, `time_continuous` and `note` are empty.

> **Since v1.4 the `note` column sits after `time_continuous`**, so every
> column from `competition` on moved one place to the right. Read columns by
> name, not by position.

> **The number of rows is not the number of events.** Filter on the type
> column first: `df[df.type == "tag"]`. Because `tag_id` is empty on period
> rows, pandas reads that column as `float64` with `NaN` unless you filter
> first.

> **JSON and CSV are deliberately different here.** In JSON the periods are a
> separate block and `events` stays tags only; in CSV they share one stream,
> because a spreadsheet reads better as a single sequence. The information is
> the same.

Values containing a comma, double quote or line break are wrapped in double
quotes, with inner quotes doubled (RFC 4180): `"Stadio ""Grande"", Torino"`.

**Formula protection (since v1.1).** Text values that start with `=`, `+`,
`-`, `@`, a tab or a carriage return are prefixed with a single quote `'`, so
Excel, LibreOffice and Google Sheets show them as text instead of running
them as formulas. A tag named `-1 lost ball` is written as `'-1 lost ball`.
Numeric columns are never prefixed, and the JSON export is not affected.

If you read the CSV in code and need the original text, strip a leading `'`
from text columns — or use the JSON export, which always carries the values
unchanged:

```python
text_cols = events.select_dtypes("object").columns
events[text_cols] = events[text_cols].apply(
    lambda c: c.str.replace(r"^'(?=[=+\-@\t\r])", "", regex=True))
```

The CSV does not include tag colors, the list of configured tags,
`schema_version`, `total_events`, `match_duration` or `platform`; use the JSON
export if you need them.

## XML (since v1.3)

A **Sportscode-style XML** timeline, for video analysis software: Once,
Hudl Sportscode, Nacsport, LongoMatch. Import it next to the match video and
each tagged event becomes a clip.

There is no published specification for this format; PlayTrace follows the
structure every one of these programs reads. A file in exactly this shape was
imported into **Once Sport Analyser** with every clip on the right second
([#40](https://github.com/MrValtancoli/PlayTrace-App/issues/40)).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<file>
  <ALL_INSTANCES>
    <instance>
      <ID>1</ID>
      <start>1420.0</start>
      <end>1428.0</end>
      <code>Corner</code>
      <label>
        <group>Team</group>
        <text>Milan</text>
      </label>
      <free_text>Back four too deep</free_text>
    </instance>
  </ALL_INSTANCES>
  <ROWS>
    <row>
      <code>Corner</code>
      <R>30</R>
      <G>144</G>
      <B>255</B>
    </row>
  </ROWS>
</file>
```

### Clips

PlayTrace records instants; these programs work with clips. Each event becomes
a window around its **`time_continuous`**, the position in a video cut at the
first second of play with the interval removed:

- `start` = `time_continuous` − *before*, never below 0
- `end` = `time_continuous` + *after*

*Before* and *after* are set on the Export screen, next to the XML button, in
whole seconds from 0 to 60 (default **5** and **3**). The app remembers the
last values; they affect the XML only.

Because the times come from `time_continuous`, the video must start at the
first second of play and have the interval cut out — see
[`time_continuous`](#time_continuous), including the note on halves started
late.

### Fields

| Element | Meaning |
|---|---|
| `instance` | One clip per tagged event. |
| `ID` | 1, 2, 3… in the order of `start`. |
| `start`, `end` | Seconds from the first frame of the video, one decimal. |
| `code` | The timeline row: the tag name **at tagging time**, like `tag_name`. |
| `free_text` | Only on events with a note (since v1.4): the note text. |
| `label` | Only on events attributed to a side (`team` in JSON/CSV): `group` is `Team`, `text` is the team name from Match Info — or `Home` / `Away` when the name is empty. Unattributed events have no label. |
| `row` | One per `code` used in the file, in tag order, with the tag's colour as `R`, `G`, `B` (0–255). Tags never used get no row. |

Notes:

- **Order.** Instances are sorted by `start`; events at the same second keep
  the order in which they were tagged.
- **Team names, not sides.** In a video program "Corner / Milan" reads better
  than "Corner / home", so the label carries the name. JSON and CSV keep the
  stable values `home` / `away`. Once shows the label after the code
  ("Corner / Milan").
- **Renamed tags.** A tag renamed during the match produces two rows (old and
  new name), because `code` is the name at tagging time — the same rule as
  `tag_name`. Each `code` always has a matching `row`.
- **Not translated.** Like the rest of the export, `Team`, `Home` and `Away`
  are always in English, whatever the language of the app.
- **Escaping.** `&`, `<`, `>`, `"` and `'` in names are escaped, so a team
  called "Inter & Co" does not break the file.
- **Colours** are written for every row; whether a program applies them is up
  to the program (Once does not show them in its event list).

## ZCL — Zona Calcio Lab clip format (since v1.4)

The **zcl-clips** format, shared by the Zona Calcio Lab tools: ClipTrimmer,
MatchRazor, ZclClipViewer and FootballDataHub. The format has its own
specification and JSON Schema in
[ZonaCalcioLab/clip-format](https://github.com/ZonaCalcioLab/clip-format);
this section describes only how PlayTrace fills it. The output is validated
against `zcl-clips-1.schema.json` by the test suite.

```json
{
  "format": "zcl-clips",
  "version": 1,
  "generator": {"name": "PlayTrace", "version": "1.4.0"},
  "match": {
    "competition": "Promozione",
    "date": "2026-10-11",
    "venue": "Stadio Comunale",
    "home": "Home FC",
    "away": "Away FC",
    "period_duration": 45
  },
  "sources": [
    {"id": "live", "title": "Live tagging, no video yet", "kickoffs": {"1": 0, "2": 2843}}
  ],
  "clips": [
    {"source": "live", "period": 1, "t": 1425, "pre": 5, "post": 3,
     "label": "Shot", "team": "home",
     "extra": {"playtrace": {"tag_id": 3, "timestamp_absolute": "11/10/26 15:23:45"}}},
    {"source": "live", "period": 2, "t": 1350, "pre": 5, "post": 3,
     "label": "Goal",
     "extra": {"playtrace": {"tag_id": 1, "timestamp_absolute": "11/10/26 16:33:12"}}}
  ]
}
```

### How PlayTrace fills it

| zcl-clips | From PlayTrace |
|---|---|
| `generator` | `PlayTrace` and the app version (`app_version`) |
| `match` | Match Info: `competition`, `date`, `venue`, `home`, `away`, `period_duration` = half duration. Empty fields are left out |
| `sources` | One source, `id` `live`, with no `uri`: live tagging has no video. Its `kickoffs` are positions in a continuous recording (since v1.4, see below) |
| `clips` | One **instant** clip per tagged event, in tagging order |
| `period` | `1` or `2`, the event's half |
| `t` | Seconds from that half's kick-off |
| `pre`, `post` | The clip window set on the Export screen, the same as for XML (5 s and 3 s by default) |
| `label` | The tag name **at tagging time**, like `tag_name` |
| `team` | `home` / `away`; left out when the event is not attributed |
| `note` | The event's note (since v1.4); left out when there is none |
| `extra.playtrace` | `tag_id` and `timestamp_absolute` |

### Times

ZCL uses **period time**, not video time: `t` counts from the kick-off of the
event's half, and added time simply continues — 45+2 in the first half is
`2820`. The receiving tool turns it into a video position with the kick-off of
each half in the video, which it asks for (PlayTrace does not know it).

`t` is taken from `time_match`, which keeps the seconds: in the first half it
is its value, in the second half its value minus `half_duration × 60`. It is
not taken from `time_period`, which past the regulation time is in whole
minutes (`45+2 1T`) and would lose up to 59 seconds.

Like `time_match`, the second-half values assume the half duration was not
changed in Match Info after the match.

### Kick-offs of the live source

The live source has no video, but its `kickoffs` place the halves on a
**continuous recording** of the match — cut at the first second of play,
interval removed, halves joined, the same edit as
[`time_continuous`](#time_continuous):

| Key | Value |
|---|---|
| `"1"` | Always `0` |
| `"2"` | The first half's **measured** duration in seconds, added time included — the same base as `time_continuous`. Written only once the second half has kicked off |

A tool with such a recording therefore needs **one offset**, where the first
half starts in its video:

```
video_time = offset + kickoffs[period] + t
```

With `kickoffs` `{"1": 0, "2": 2843}`, a second-half clip at `t` `600` is
3443 s into the match, exactly its `time_continuous` (57:23). With a recording
that is not cut that way, the tool asks for each half's kick-off as before.

### Notes

- **Team values, not names.** Unlike the XML label, ZCL keeps the stable
  values `home` / `away`; the names are in `match`.
- **Not translated.** The source title and every value are the same whatever
  the language of the app.
- **No video yet.** A file exported from PlayTrace never contains `uri` or
  section clips (`start` / `end`); tools add them later.

## Tag set file

A tag set is the 16-tag configuration, shared from **Tag Configuration ›
Share tag set** and loaded with **Import tag set**. It is a separate file from
the match export: it carries configuration, never events.

```json
{
  "type": "playtrace-tagset",
  "version": 1,
  "app_version": "1.3.0",
  "tags": [
    { "id": 1, "name": "Goal", "color": "#00FF00", "enabled": true, "kind": "normal" },
    { "id": 2, "name": "Shot on Target", "color": "#FFD700", "enabled": true, "kind": "normal" }
  ]
}
```

(The example shows 2 tags; a real file always has 16.)

| Field | Type | Meaning |
|---|---|---|
| `type` | string | Always `playtrace-tagset`. Tells the file apart from a match export. |
| `version` | integer | Format version, currently `1`. A file with another version is rejected. |
| `app_version` | string | PlayTrace version that wrote the file. Informational only. |
| `tags[].id` | integer | Button position, 1–16. |
| `tags[].name` | string | Button label, at most 20 characters; may be empty. |
| `tags[].color` | string | `#RRGGBB` hex colour. |
| `tags[].enabled` | boolean | Whether the button appears in the match grid. |
| `tags[].kind` | string | `normal` or `note` (since v1.4). Optional: files without it read as `normal`. |

**Import rules.** The file must contain exactly 16 tags with ids 1 to 16, in
any order, each with valid fields. Anything else is rejected as a whole and the
current tags are left untouched. A valid file replaces all 16 tags, after a
confirmation. Recorded events keep the tag name they had when they were tagged.

You can generate a tag set with a script — for example to prepare the same
board for a whole staff — as long as it follows these rules.

## Reading the data

**Python (pandas)**
```python
import json
import pandas as pd

with open("PlayTrace_20260610_1705.json", encoding="utf-8") as f:
    data = json.load(f)
events = pd.DataFrame(data["events"])

# or
events = pd.read_csv("PlayTrace_20260610_1705.csv", encoding="utf-8")
```

**R**
```r
library(jsonlite)
data <- fromJSON("PlayTrace_20260610_1705.json")
events <- data$events

# or
events <- read.csv("PlayTrace_20260610_1705.csv", encoding = "UTF-8")
```

To turn a `MM:SS` field into seconds, split on `:` —
`time_continuous` is the one to use for seeking in an edited video.
