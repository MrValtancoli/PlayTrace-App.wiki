# Getting Started

This page takes you from installing PlayTrace to exporting the data of your
first tagged match.

## Install

### Android
1. Download the latest APK from the
   [releases page](https://github.com/MrValtancoli/PlayTrace-App/releases/latest).
2. Open it on your device. Android will ask you to allow installation from
   unknown sources — this is expected for an app distributed outside the Play Store.

### iOS
iOS builds are not published yet: the app has not been validated on real
iPhones ([#24](https://github.com/MrValtancoli/PlayTrace-App/issues/24)). Developers can run
the app from source — see [Development Setup](Development-Setup).

## Before the match

From the home screen:

1. **Match Info** — set competition, date (`YYYY-MM-DD`), venue, home and away
   teams, and the half duration in minutes (default 45). Changes are saved
   automatically.
2. **Tag Config** — you have 16 tag buttons. For each one you can:
   - rename it (up to 20 characters);
   - tap the color dot to cycle through the available colors;
   - switch it off if you don't need it — a disabled tag stays in its place in
     the grid as an empty, inactive button, and is left out of the export.

   **Reset to Defaults** restores the default set (Goal, Shot on Target,
   Corner, Foul, …).

## During the match

Tap **Go to Match**, then:

| Moment | Action |
|---|---|
| Kick-off | **Start 1st Half** |
| Something to record | Tap the tag button — the event is saved immediately |
| Stoppage you want to exclude | **Pause** / **Resume** |
| Half-time whistle | **End 1st Half**, then enter the declared injury time in minutes |
| Second-half kick-off | **Start 2nd Half** |
| Final whistle | **End Match**, then enter the declared injury time |

Tags can only be recorded while a half is running.

**If the app is closed or crashes mid-match**, just reopen it: the timer is
rebuilt from the saved start time and pauses, and all events already tagged are
kept.

## After the match

Tap **Export Data** (or **Export** on the home screen) and choose **JSON** or
**CSV**. The file is named `PlayTrace_YYYYMMDD_HHMM.json` / `.csv` and opens
the system share sheet, so you can save it, email it or send it to a
computer.

What the files contain, and how the four time references differ, is described
in the [Export Format Reference](Export-Format-Reference).

To start over, tap **New Match**. This clears the recorded events, so export
first.
