# Development Setup

PlayTrace is a React Native app built with Expo (SDK 58) and TypeScript. One
codebase targets both Android and iOS.

## Requirements

- **Node.js 22.13+ or 24.3+** (required by Expo SDK 58)
- **git**
- To run the app, one of:
  - a phone with [Expo Go](https://expo.dev/go);
  - Android Studio with an emulator;
  - Xcode with the iOS simulator (macOS only).

## Get the code

```bash
git clone https://github.com/<your-username>/PlayTrace-App.git
cd PlayTrace-App
npm ci
```

Fork the repository first if you plan to open a pull request. Use `npm ci`
rather than `npm install`, so you get exactly the versions in
`package-lock.json`.

> **Windows / PowerShell:** if `npm` fails with *"execution of scripts is
> disabled on this system"*, either use `npm.cmd` (e.g. `npm.cmd ci`), use
> Command Prompt or Git Bash, or run once
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`.

## Run

```bash
npx expo start            # dev server; scan the QR code with Expo Go
npx expo start --android  # open in an Android emulator
npx expo start --ios      # open in the iOS simulator
```

The app reloads automatically when you save a file.

## Check your changes

```bash
npm run typecheck   # TypeScript, strict mode
npm test            # Jest: time formats and export schema
```

Both must pass before opening a pull request. There is no linter set up yet.

The tests in `src/services/__tests__` encode the published
[Export Format Reference](Export-Format-Reference). If one fails after your
change, the export contract has moved: that is a breaking change, not a test
to update.

## Builds

Release builds are produced with [EAS Build](https://docs.expo.dev/build/introduction/)
using the profiles in `eas.json` (`development`, `preview`, `production`).
Contributors don't need EAS to work on the app — Expo Go or an emulator is
enough.

The native `android/` and `ios/` folders are generated and not committed.

## Next steps

- [Code Architecture](Code-Architecture) — where things live
- [Contributing Guide](https://github.com/MrValtancoli/PlayTrace-App/blob/main/CONTRIBUTING.md) — branches, commits and pull requests
