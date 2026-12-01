<div align="center">

<img src="docs/art/jarvis-banner.svg" width="100%" alt="Jarvis: a glowing orb of light that pulses and ripples on a black background">

# Jarvis

**Talk to your computer like Jarvis.**

Jarvis sees your screen, points, draws, clicks and calls tools, all grounded in your own notes.

<p>
<img alt="Platforms: macOS, Windows, Linux" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-desktop-0b3a46?style=flat-square&labelColor=000000">
<img alt="Models: Gemini, Claude, ChatGPT, local" src="https://img.shields.io/badge/Gemini%20%C2%B7%20Claude%20%C2%B7%20ChatGPT%20%C2%B7%20local-models-0b3a46?style=flat-square&labelColor=000000">
<img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-0b3a46?style=flat-square&labelColor=000000">
</p>

[Install](#install) · [How it works](#how-it-works) · [Shortcuts](#shortcuts) · [Second brain](#second-brain) · [Models](#models) · [Safety](#safety) · [Credits](#credits)

**[⭐ Star the repo](https://github.com/EricTechPro/jarvis)** · **[Join the community →](https://www.skool.com/erictech)**

</div>

---

## Why Jarvis

- **It sees what you see.** Point it at your screen and ask.
- **It shows you.** Jarvis points, draws on screen, and clicks when you need it to.
- **It knows your work.** Answers are grounded in your own notes, your second brain.
- **It talks back.** Replies come out loud.
- **You choose the model.** Gemini, Claude, ChatGPT, or a model running on your own machine.

## Install

**macOS and Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
```

**Windows (PowerShell)**

```powershell
curl.exe -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.ps1 | powershell -NoProfile -ExecutionPolicy Bypass -Command -
```

**Build from source**

```bash
git clone https://github.com/EricTechPro/jarvis.git
cd jarvis/showcase/tauri
(cd sidecar && npm ci && npm test)
./build.sh
```

You'll need Rust, Node.js 22+, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

## How it works

1. **Hold ⌃ + ⌥ and talk.**
2. Jarvis reads your notes.
3. It answers out loud.
4. It points, draws or clicks.

<p align="center">
<img src="docs/art/jarvis-shows-you-how.gif" width="49%" alt="Jarvis rings the button to click">
<img src="docs/art/jarvis-explains.gif" width="49%" alt="Jarvis sketches an answer on screen">
</p>

## Shortcuts

| Action    | Mac         | Windows / Linux    |
| --------- | ----------- | ------------------ |
| Talk      | `⌃ + ⌥`     | `Ctrl + Alt`       |
| Highlight | `⌃ + ⌘`     | —                  |
| Type      | `⌥ + ⌘`     | `Ctrl + Shift`     |
| Show      | `⌃ + ⌥ + S` | `Ctrl + Shift + S` |

On Mac, highlight by holding `⌃ + ⌘` and circling the area.

## Second brain

Your notes folder is Jarvis's memory. Every chat starts by reading your `AGENTS.md`.

```
your-notes/
├── AGENTS.md          # every chat starts here
├── _context/
│   └── index.md       # read first
├── _raw/              # your sources, read-only
├── _research/         # Jarvis's outputs
├── projects/
│   └── index.md
└── .agents/
```

A simple `AGENTS.md` to start from:

```md
- Read _context first
- Cite _raw, never edit it
- Put outputs in _research
```

## Models

| Provider    | How to connect                                                           | Notes                                      |
| ----------- | ------------------------------------------------------------------------ | ------------------------------------------ |
| **Gemini**  | Free API key from [Google AI Studio](https://aistudio.google.com/apikey) | Free to start                              |
| **Claude**  | Subscription                                                             |                                            |
| **ChatGPT** | Subscription                                                             |                                            |
| **Local**   | Ollama or LM Studio                                                      | Needs vision, tool calls, and 32k+ context |

## Safety

Risky things start off. You can change the first two in the panel. The other two are fixed.

| Setting        | Default           | What it controls                  |
| -------------- | ----------------- | --------------------------------- |
| `allowActions` | `false`           | File edits, commands, app control |
| `skipAllow`    | `false`           | Risky steps ask you first         |
| `rawReadOnly`  | `true` *(fixed)*  | `_raw` is never written           |
| `telemetry`    | `false` *(fixed)* | Nothing goes to the developer     |

Your data goes only to the model you pick. See [PRIVACY.md](PRIVACY.md).

## Settings

Copy a starter into `~/Jarvis/Data/settings.json`. Your API keys stay in your keychain.

- [Classic starter](docs/settings.classic.example.json)
- [Live starter](docs/settings.live.example.json)

## Talk

Jarvis was presented at DevFest Vancouver 2026.

- [Gemini Live Agents slides (PDF)](slides/Gemini%20Live%20Agents.pdf)
- [Full slide deck folder](slides/)

## Credits

- Based on [Roamies](https://github.com/KenKaiii/Roamies) by Ken Kai
- Agent: Ken Kai's [gg-framework](https://github.com/KenKaiii/gg-framework)
- Modified by Eric Tech, 2026-11-22: renamed, second brain added, updater turned off
- License: [AGPL-3.0](LICENSE). If you ship changes, share the source.
- Other licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<p align="center">
<sub>Art by Ken Kai. Not affiliated with Marvel, Disney or Valve. <a href="https://github.com/EricTechPro/jarvis/issues">Takedown request</a></sub>
<br>
<sub>Made by Eric Tech</sub>
</p>
