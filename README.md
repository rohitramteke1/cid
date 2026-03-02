<p align="center">
  <img src="images/icon.png" alt="CID Logo" width="512"/>
</p>

<h1 align="center">CID — Error Sound Alerts</h1>

<p align="center">
  <strong>Get yelled/cursed at by ACP/CID/AB-Black every time your terminal throws an error.</strong><br/>
  Because silent failures are the worst kind.
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/publishers/rohitramteke">
    <img src="https://img.shields.io/visual-studio-marketplace/v/rohitramteke.cid?label=VS%20Marketplace&logo=visual-studio-code&color=blue" alt="Marketplace Version" />
  </a>
  <a href="https://marketplace.visualstudio.com/publishers/rohitramteke">
    <img src="https://img.shields.io/visual-studio-marketplace/d/rohitramteke.cid?label=Installs&color=green" alt="Installs" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License" />
  </a>
</p>

---

## What is CID?

ACP/CID monitors your terminal output and editor diagnostics in real time. The moment it detects an error, it plays a random audio clip — so you stop staring at the screen waiting for things to fail.

---

## ✨ Features

- 🔊 **Audio alerts on terminal errors** — detects errors from shell command output automatically
- 🧠 **Editor diagnostics monitoring** — alerts when your active file has errors or warnings from the language server
- 🎲 **Random sound playback** — picks a different random sound from the bundled `media/` folder on every alert
- 🎵 **Custom sound support** — point CID to any `.mp3`, `.wav`, or `.ogg` file on your machine
- 🎚️ **Volume control** — set playback volume from 0–100%
- 🔇 **Snooze alerts** — silence for 15 min, 30 min, 1 hour, or 2 hours
- 🌙 **Quiet hours** — automatically suppress alerts during a configured time window (e.g. 22:00–07:00)
- 🧩 **Custom error patterns** — define your own regex patterns to match terminal output
- 🚫 **Exclude patterns** — suppress false positives (e.g. git commit messages containing "fix")
- ⚡ **Status bar indicator** — see CID's current state at a glance
- ⚙️ **Settings UI** — full in-editor dashboard, no JSON editing required

---

## 📦 Installation

### From the VS Code Marketplace

1. Open VS Code
2. Press `Ctrl+P` (or `Cmd+P` on macOS) and run:
   ```
   ext install rohitramteke.cid
   ```
3. Or visit the [Marketplace page](https://marketplace.visualstudio.com/publishers/rohitramteke) and click **Install**

### From a `.vsix` file (manual)

1. Download the `.vsix` from the [Releases](https://github.com/rohitramteke1/cid/releases) page
2. In VS Code press `Ctrl+Shift+P` → **Extensions: Install from VSIX...**
3. Select the downloaded file

---

## 🚀 How to Use

CID activates automatically when VS Code starts — no setup needed.

- **Run any terminal command** that errors → CID plays a sound
- **Open a file with code errors** → CID alerts on language server diagnostics

### Commands

Open the command palette with `Ctrl+Shift+P` (or `Cmd+Shift+P`):

| Command | Description |
|---|---|
| `CID: Show Quick Actions` | One-stop menu for all controls |
| `CID: Open Settings` | Open the full settings dashboard |
| `CID: Play Test Sound` | Verify your audio is working |
| `CID: Snooze Alerts` | Temporarily silence alerts |
| `CID: Clear Snooze` | Resume alerts immediately |
| `CID: Set Quiet Hours` | Configure a daily quiet window |

---

## ⚙️ Configuration

All settings live under `cid.*` in VS Code settings, or use **CID: Open Settings** for the UI.

| Setting | Default | Description |
|---|---|---|
| `cid.enabled` | `true` | Master on/off switch |
| `cid.monitorTerminal` | `true` | Monitor terminal shell output |
| `cid.monitorDiagnostics` | `true` | Monitor editor diagnostics |
| `cid.diagnosticsSeverity` | `"error"` | `"error"` or `"warningAndError"` |
| `cid.volumePercent` | `70` | Playback volume (0–100) |
| `cid.customSoundPath` | `""` | Path to a custom sound file |
| `cid.cooldownMs` | `1500` | Min ms between any two alerts |
| `cid.terminalCooldownMs` | `1500` | Cooldown for terminal alerts |
| `cid.diagnosticsCooldownMs` | `1500` | Cooldown for diagnostics alerts |
| `cid.quietHoursEnabled` | `false` | Enable quiet hours |
| `cid.quietHoursStart` | `"22:00"` | Quiet hours start (24h HH:mm) |
| `cid.quietHoursEnd` | `"07:00"` | Quiet hours end (24h HH:mm) |
| `cid.patternMode` | `"override"` | `"override"` replaces built-ins; `"append"` adds to them |
| `cid.patterns` | _(built-in list)_ | Regex patterns that trigger terminal alerts |
| `cid.excludePatterns` | _(built-in list)_ | Regex patterns that suppress false positives |

### Using a custom sound

```json
"cid.customSoundPath": "/Users/you/sounds/my-alert.mp3"
```

Supports `.mp3`, `.wav`, `.ogg`. Falls back to bundled sounds if the file isn't found.

### Adding your own sounds to the rotation

Drop any `.mp3`, `.wav`, or `.ogg` file into the `media/` folder inside the extension directory. CID will automatically include it in the random rotation — no config needed.

---

## 🛠️ Development Setup

```bash
# Clone the repo
git clone https://github.com/rohitramteke1/cid.git
cd cid

# Install dependencies
npm install

# Compile TypeScript
npm run compile

# Watch mode (auto-recompile on save)
npm run watch

# Run tests
npm test
```

Press `F5` in VS Code to launch the **Extension Development Host** with CID loaded.

---

## 📦 Packaging & Publishing

```bash
# Install vsce
npm install -g @vscode/vsce

# Build a .vsix package
npm run package

# Login and publish
vsce login rohitramteke
vsce publish
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run `npm run lint` and `npm test`
5. Open a Pull Request against `main`

Ideas: new bundled sounds, framework-specific error patterns, UI improvements to the settings webview.

---

## 📄 License

[MIT](./LICENSE) © Rohit M. Ramteke