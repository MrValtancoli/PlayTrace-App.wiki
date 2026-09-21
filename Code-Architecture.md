# Code Architecture

## Stack

| Concern | Choice |
|---|---|
| Framework | React Native + Expo SDK 57, TypeScript (strict) |
| Navigation | React Navigation, native stack |
| State | Zustand, with the `persist` middleware |
| Persistence | AsyncStorage |
| Export | `expo-file-system` + `expo-sharing` |
| Tests | Jest (`jest-expo` preset) |

There is no backend and no network code: the app works fully offline.

## Layout

```
index.ts                 entry point, registers App
App.tsx                  providers + navigator
src/
  navigation/            AppNavigator — the stack of screens
  screens/               Home, MatchSetup, TagConfig, Timer, Export
  components/            TimerDisplay, TagGrid, InjuryTimeModal
  hooks/                 useTimer — drives the 1-second tick
  store/                 configStore, matchStore (Zustand, persisted)
  services/              timeFormat, exportService — pure logic, unit-tested
  constants/             default tags, color palette, theme
  types/                 shared TypeScript types
```

Business logic — time calculations and export formatting — lives in
`src/services` and never in components, so it can be tested on its own.

## State

Two persisted stores, each saved to AsyncStorage under its own key.

**`configStore`** (`playtrace-config`) — match information, the 16 tags and
the appearance setting. Everything the user configures.

**`matchStore`** (`playtrace-match`) — the match in progress: phase
(`idle → first_half → half_time → second_half → ended`), current period,
timer state, declared injury times, the measured first-half duration, and the
recorded events.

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
