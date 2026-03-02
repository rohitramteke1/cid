# Changelog

All notable changes to **CID - Error Sound Alerts** will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-27-02

### 🎉 Initial Release

#### Added
- **Terminal monitoring** — detects errors in shell command output using configurable regex patterns
- **Editor diagnostics monitoring** — plays an alert when the active file has errors or warnings from the language server
- **Random sound playback** — picks a random sound from the bundled `media/` folder on each alert, so it never gets repetitive
- **Custom sound support** — point CID to any `.mp3`, `.wav`, or `.ogg` file on your machine via `cid.customSoundPath`
- **Volume control** — set playback volume from 0–100% via `cid.volumePercent`
- **Snooze alerts** — silence all alerts for 15 min, 30 min, 1 hour, or 2 hours
- **Quiet hours** — configure a daily time window (e.g. 22:00–07:00) to suppress alerts automatically
- **Custom error patterns** — define your own regex patterns to match terminal output via `cid.patterns`
- **Exclude patterns** — suppress false positives (e.g. git commit messages) via `cid.excludePatterns`
- **Pattern mode** — `override` replaces built-in patterns entirely; `append` adds your patterns on top
- **Diagnostics severity control** — choose between `error` only or `error + warning`
- **Per-source cooldowns** — separate cooldown timers for terminal and diagnostics alerts
- **Status bar indicator** — shows CID's enabled/snoozed state at a glance
- **Settings UI** — full in-editor settings dashboard, no JSON editing required
- **Quick Actions menu** — single command palette picker to toggle features, snooze, test sound, and more
- **Cross-platform audio** — native playback on macOS (afplay), Windows (PowerShell MediaPlayer), and Linux (ffplay, mpv, mpg123, vlc, and more)
- **Windows fallback** — falls back to a console beep if the primary audio player fails
- **Linux player fallback** — warns with a helpful message if no supported audio player is found

---

_For questions or bug reports, visit the [GitHub Issues](https://github.com/rohitramteke1/cid/issues) page._