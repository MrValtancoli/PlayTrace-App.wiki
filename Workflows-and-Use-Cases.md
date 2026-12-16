# Workflows and Use Cases

PlayTrace records *when* things happen in a match, with enough precision to
find them again later. This page shows how that fits into real work: two
workflows — live at the pitch and from a recording — and how coaches, scouts
and video analysts each get value out of them.

New to the app? Start with [Getting Started](Getting-Started).

---

## Workflow 1 — Tagging live at the pitch

The fast path, built for one-tap tagging while watching the game.

**Before kick-off**
1. **Match Info** — teams, date, competition and the half duration.
2. **Tag Config** — enable only the tags you need. Fewer tags means bigger
   buttons: with six enabled, the grid shows six large targets instead of
   sixteen small ones.

**During the match**
- **Start 1st Half** at the whistle. Missed it? **Started late** lets you
  enter the match time the half has already reached, and the clock runs from
  there.
- Tap a tag the moment the action happens.
- To attribute events to a side, tap the team above the grid before the tag.
  The choice clears after each event, so a forgotten choice leaves the event
  unattributed instead of wrong. Tap the lock 🔓 to keep the same side for a
  long spell of one team's play.
- **End 1st Half** at the whistle, then confirm the injury time shown on the
  board.

**After the match**
- **Export** straight away, before starting a new match. **New Match** and
  **Discard match** delete the recorded events.

> If the phone restarts or the app is closed mid-match, reopen it: the clock is
> rebuilt from saved timestamps and every event is kept.

---

## Workflow 2 — Tagging from a recording

Slower and more precise, for a full review after the game.

The key is to **pause the video and the timer together**. While both are
paused, the clock does not advance, so it stays on the timeline of the
footage rather than the wall clock. You can stop, think, take notes and resume
without losing alignment.

**Prepare the video first.** Cut it at the first second of play, remove the
half-time interval and join the two halves. With that edit, the
`time_continuous` of every event is its exact position in the video — see
[Video analysts](#video-analysts) below.

> ⚠️ **Do not seek.** The timer follows the video only while it plays forward
> at normal speed. Rewinding, skipping ahead or playing at 1.5× breaks the
> alignment for every event tagged afterwards. If you need to rewatch an
> action, note it and come back to it after the match. Support for seeking is
> tracked in [#25](https://github.com/MrValtancoli/PlayTrace-App/issues/25).

**Writing notes (since v1.4).** A note tag (✎ in Tag Configuration) records
the event when pressed, then opens a field for the note; the timer keeps
running while you type. From a recording, use this order so the event lands
exactly where the video stopped:

1. pause the video **and** the app,
2. press the note tag,
3. type the note and save it,
4. resume the video and the app together.

Tags can be pressed while the clock is paused, and the time stays frozen. At
the pitch there is nothing to pause: the event is timed at the press, and the
note can be typed afterwards without shifting it.

---

## Coaches

**Goal:** quick evidence for the half-time talk, and a factual record of the
match.

Configure a small set of tags around what you want to discuss — for example
*Shot*, *Turnover*, *Corner against*, *Pressing won* — and attribute them to
your team or the opponent.

**At half time**, open **Export** to see the list of events tagged so far,
with their match times. It answers "when did we lose the ball in the last
fifteen minutes?" at a glance.

> PlayTrace does not yet show totals per tag inside the app. For counts, export
> the CSV and filter or pivot it in a spreadsheet — a pivot on `tag_name` and
> `team` gives the totals in a few seconds.

**After the match**, the CSV is a timeline you can share with your staff, and
the period rows tell you exactly how long each half lasted.

---

## Scouts

**Goal:** record what one player does, consistently, across several matches.

Attributing an event to a specific player is planned
([#33](https://github.com/MrValtancoli/PlayTrace-App/issues/33)) but not
available yet. Today the effective approach is to **build the tag set around
the player you are watching**: tags such as *Duel won*, *Duel lost*,
*Progressive pass*, *Ball loss*, *Shot* then describe that player's actions
only.

Keep the same tag set for every match of the same player, so the exports
compare like with like. Store a note of the configuration you used: sharing a
tag set between devices is planned too
([#34](https://github.com/MrValtancoli/PlayTrace-App/issues/34)).

Use `team` to separate actions that matter for the evaluation from those that
do not — for example, attribute to the player's side only the actions you want
to count.

---

## Video analysts

**Goal:** turn a list of tagged events into video clips, without searching the
footage by hand.

This is what `time_continuous` is for. On a video cut at the first second of
play with the interval removed, an event exported at `72:30` sits at `72:30`
in the player. No arithmetic, no injury time to remember. The second half
starts at the first half's *measured* duration, so it stays aligned even when
the half ran past the time on the board.

**Clip every event with ffmpeg** — read the CSV, keep the tag rows, and cut ten
seconds before and after each event:

```python
import pandas as pd

events = pd.read_csv("PlayTrace_20260610_1705.csv", encoding="utf-8")
events = events[events["type"] == "tag"]  # skip the period rows

def seconds(mmss):
    minutes, secs = mmss.split(":")
    return int(minutes) * 60 + int(secs)

for i, row in enumerate(events.itertuples(), start=1):
    start = max(0, seconds(row.time_continuous) - 10)
    name = f"{i:03d}_{row.tag_name}".replace(" ", "_")
    print(f'ffmpeg -ss {start} -i match.mp4 -t 20 -c copy "{name}.mp4"')
```

`-c copy` is fast but cuts on the nearest keyframe, so a clip can start a
second or two early. Drop it to re-encode when you need frame-accurate cuts.

**Prefer `time_continuous` for video, and the other references for
reporting:** `time_match` is the minute as a broadcaster would say it
(`68:30`), `time_period` is the position inside a half, and
`timestamp_absolute` is the real wall-clock time, useful when combining
PlayTrace with other recordings. All four are described in the
[Export Format Reference](Export-Format-Reference).

---

## Tips that apply to everyone

- **Configure tags before the match.** You can change them during play, but
  the grid rearranges immediately and you lose your muscle memory.
- **Export as soon as the match ends.** It is the only copy of your data, and
  it lives on the phone.
- **Treat an empty `team` as unknown**, never as the home side.
- **Use the CSV for spreadsheets and the JSON for code.** The JSON keeps
  periods in their own block and carries everything; the CSV is one timeline
  that reads well in Excel.
