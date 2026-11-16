# Code Architecture

## Stack

| Concern | Choice |
|---|---|
| Framework | React Native + Expo SDK 58, TypeScript (strict) |
| Navigation | React Navigation, native stack |
| State | Zustand, with the `persist` middleware |
| Persistence | AsyncStorage |
| Export | `expo-file-system` + `expo-sharing` |
| Translations | i18next + react-i18next, `expo-localization` for the device language |
| Tests | Jest (`jest-expo` preset) |

There is no backend and no network code: the app works fully offline.

## Layout

```
index.ts                 entry point, registers App
App.tsx                  providers + navigator
src/
  navigation/            AppNavigator — the stack of screens
  screens/               Home, MatchSetup, TagConfig, Timer, Export
  components/            TimerDisplay, TagGrid, TeamSelector, InjuryTimeModal, StartTimeModal
  hooks/                 useTimer — drives the 1-second tick
  store/                 configStore, matchStore (Zustand, persisted)
  services/              timeFormat, exportService — pure logic, unit-tested
  constants/             default tags, color palette, theme
  types/                 shared TypeScript types
  i18n/                  UI strings, one JSON file per language
```

Business logic — time calculations and export formatting — lives in
`src/services` and never in components, so it can be tested on its own.

## State

Two persisted stores, each saved to AsyncStorage under its own key.

**`configStore`** (`playtrace-config`) — match information, the 16 tags and
the appearance setting and the picked UI language (`null` follows the device).
Everything the user configures.

**`matchStore`** (`playtrace-match`) — the match in progress: phase
(`idle → first_half → half_time → second_half → ended`), current period,
timer state, declared injury times, the measured first-half duration, and the
recorded events.

## Translations

UI strings live in `src/i18n/`, one i18next JSON file per language.
`en.json` is the source of truth; every other file has exactly the same keys.
`src/i18n/index.ts` lists the bundled languages: the Home screen picker reads
that list, and each language is shown by its own name (`language.name`).

The starting language is the device's, if the app has it, otherwise English.
A language picked in the app is stored in `configStore` and wins over the
device setting.

**Rules**

- **Export data is never translated.** Field names, the `1T`/`2T` markers and
  all date and time formats are the public export contract.
- **Tag names are user data.** Changing the language never renames existing
  tags. Only Reset to Defaults uses the selected language's `defaultTags`.

**Adding a language**

1. Copy `en.json` to `<code>.json` (e.g. `es.json`) and translate the values —
   never the keys or the `{{...}}` placeholders.
2. Import the file and add it to `LANGUAGES` in `src/i18n/index.ts`.
3. Run `npm test`: `src/i18n/__tests__` checks that every language has the
   same keys and placeholders as `en.json`, no empty strings, and default tag
   names within 20 characters.

Plural forms use the `_one` / `_other` suffixes; languages with more plural
forms add the suffixes they need.

## Timer and crash recovery

The timer does not count seconds in memory. It stores wall-clock timestamps:

- `startTimestamp` — when the current half started;
- `pausedAccum` — total paused milliseconds in the current half;
- `pauseStartedAt` — when the current pause began, if paused.

Elapsed time is always recomputed as
`now − startTimestamp − pausedAccum − (current pause)`. Because these values are
persisted, killing the app mid-match loses nothing: on restart the elapsed time
is rebuilt from them. `useTimer` only triggers a re-render every second; it
is not the source of truth.

When the first half ends, its elapsed time is saved as `firstHalfElapsed`. This
is the base for `time_continuous` in the second half.

## Events

`matchStore.logEvent` builds each event once, at the moment of tagging, with
all four time references computed from the same elapsed value
(`src/services/timeFormat.ts`). Nothing is derived later at export time, so
the export always reflects exactly what was recorded.

Event fields are snake_case so they serialize to the
[export format](Export-Format-Reference) without mapping.

## Export

`src/services/exportService.ts` builds the JSON and CSV strings, writes the
file to the app cache and opens the system share sheet. The output shape is a
public contract — see [Export Format Reference](Export-Format-Reference) — and
is covered by `src/services/__tests__`.
