# PlayTrace Wiki

**PlayTrace — Analyze The Game** is a free, open-source mobile app for real-time
football match tagging, built for coaches, video analysts and scouts who need
precise event timing data. It works fully offline.

> **Status:** released for Android — get the
> [latest version](https://github.com/MrValtancoli/PlayTrace-App/releases/latest).
> The codebase is cross-platform (React Native + Expo), but iOS is not
> validated yet — help with testing on real iPhones is welcome
> ([#24](https://github.com/MrValtancoli/PlayTrace-App/issues/24)).

## 📚 Documentation

### For users
- **[Getting Started](Getting-Started)** — install the app and tag your first match
- **[Workflows and Use Cases](Workflows-and-Use-Cases)** — live and video workflows, for coaches, scouts and video analysts
- **[Export Format Reference](Export-Format-Reference)** — the JSON/CSV schema and the four time references

### For contributors
- **[Development Setup](Development-Setup)** — run PlayTrace from source
- **[Code Architecture](Code-Architecture)** — how the codebase is organized
- **[Contributing Guide](https://github.com/MrValtancoli/PlayTrace-App/blob/main/CONTRIBUTING.md)** — how to contribute

## 🚀 Quick links

- **[Download the latest release](https://github.com/MrValtancoli/PlayTrace-App/releases/latest)**
- **[Report a bug](https://github.com/MrValtancoli/PlayTrace-App/issues/new?template=bug_report.yml)**
- **[Request a feature](https://github.com/MrValtancoli/PlayTrace-App/issues/new?template=feature_request.yml)**
- **[Discussions](https://github.com/MrValtancoli/PlayTrace-App/discussions)**

## ⚽ Key features

- ⏱️ Match timer with pause/resume, 1st/2nd half flow and injury time entry
- 🔁 Crash-safe timing: the clock is rebuilt from saved timestamps if the app is closed mid-match
- 🏷️ 16 customizable tag buttons (name, color, on/off)
- 📊 Four time references recorded on every event
- 📤 Export to JSON and CSV, shared through the system share sheet
- 📴 Fully offline — no account, no server, no network calls

## 🤝 Contributing

Contributions are welcome — bug reports, testing on different devices,
documentation and code. PlayTrace is maintained by
[Roberto Valtancoli](https://github.com/MrValtancoli), who makes the structural
and roadmap decisions; please open an issue to discuss larger changes before
starting work.

New here? The [Welcome Contributors issue](https://github.com/MrValtancoli/PlayTrace-App/issues/1)
lists good first tasks.

## 📄 License

PlayTrace is released under the [MIT License](https://github.com/MrValtancoli/PlayTrace-App/blob/main/LICENSE).
