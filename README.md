<div align="center">

# Painel Notch

### Your whole working day, in the MacBook notch.

A native macOS app for people who run their work from **one Mac**: your machines, AI coding agents and AI subscription limits,<br>
plus your **client websites, git repositories and weekly focus**, at a glance from the top of the screen.<br>
Read-only. No server, no account, secrets in the Keychain.

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white)](#install)
[![Swift](https://img.shields.io/badge/Swift-SwiftUI%20%2B%20AppKit-F05138?logo=swift&logoColor=white)](#architecture)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B%20(stdlib%20only)-3776AB?logo=python&logoColor=white)](#architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Read-only](https://img.shields.io/badge/data-read--only-2ea44f)](#privacy--security)
[![Fork of FleetNotch](https://img.shields.io/badge/fork%20of-FleetNotch-555)](https://github.com/bisnishub/fleetnotch)

<img src="docs/assets/demo.gif" width="720" alt="Hover the notch for the legend, click to open the drawer with Macs, servers, agents and AI accounts, ask a quick question">

<sub>Demo recorded by the upstream FleetNotch project in demo mode: every name, number and email is made up.</sub>

[Why](#why-painel-notch) · [What it adds](#what-painel-notch-adds) · [Install](#install) · [Configure the new cards](#configure-the-new-cards) · [Privacy](#privacy--security) · [Credits](#credits) · [Português](README.pt-BR.md)

</div>

## Why Painel Notch

I am a solo developer. On a normal day I have Claude Code and Codex working in several repositories, a handful of client websites in production
and a weekly plan in a notes vault. The questions I kept asking were always the same: *is any client site down? did a deploy fail? did I leave
work uncommitted somewhere? how close am I to my AI limits? is my weekly plan still current?*

[FleetNotch](https://github.com/bisnishub/fleetnotch), by Edu Cavalcanti, already answered the fleet part beautifully: one dot per machine in the
notch, amber or red only when something needs you. Painel Notch is my fork of it, extended for the **one-Mac freelancer or small studio**:
everything FleetNotch does, plus cards for the things that break a client relationship when nobody is looking.

## What Painel Notch adds

Four read-only card types (Settings › Agents › Type), each one a small, tested collector in Python's standard library:

| Type | What it watches | Turns amber / red when |
|---|---|---|
| `sites` | your websites, and optionally the last Vercel deploy of each | a site is slow or down, or the last deploy failed |
| `metaads` | today's spend, conversations and active campaigns of a Meta ad account | cost per conversation goes above your limit, or no campaign is running |
| `git` | every repository in a folder: uncommitted changes and unpushed commits | work has been left unsaved for more than N days |
| `foco` | the weekly-focus note in your notes vault (a line like `Semana de: YYYY-MM-DD`) | the note is more than 7 days old |

Also in this fork:

- **Settings keep your fields.** The Settings window round-trips every field of the new card types (covered by a test that runs the real Swift `ConfigStore`).
- **Translated.** The new strings pass the same translation check as the rest of the app (English, Spanish and French; `python3 teste_i18n.py`).
- **Tokens never touch `config.json`.** Vercel and Meta tokens are saved to the Keychain from the Settings window.

## Install

Requires macOS 14 or later and the Xcode Command Line Tools (`xcode-select --install`). The app is built on your own Mac; nothing is downloaded at runtime.

```bash
git clone https://github.com/mhrzfrota/painel-notch
cd painel-notch
./install.sh
```

The installer compiles the app, puts it in `~/Applications` and starts it at login. To remove it, see [Uninstall](#uninstall).

## Configure the new cards

Add the cards from Settings › Agents, or paste them into `config.json` (full example in [docs/config-mf-exemplo.json](docs/config-mf-exemplo.json),
field reference in [docs/agents.md](docs/agents.md)):

```json
{
  "agentes": [
    { "id": "sites", "tipo": "sites", "nome": "Sites",
      "sites": [{ "nome": "Client A", "url": "https://example.com" }],
      "vercelProjetos": { "Client A": "prj_example" } },
    { "id": "git", "tipo": "git", "nome": "Git", "pasta": "~/Projects", "dias": 1 },
    { "id": "foco", "tipo": "foco", "nome": "Weekly focus", "arquivo": "~/Notes/weekly-focus.md" }
  ]
}
```

Run the collector tests with `python3 teste_coleta.py`.

## Credits

Painel Notch is a fork of **[FleetNotch](https://github.com/bisnishub/fleetnotch)** by [Edu Cavalcanti](https://www.instagram.com/eduardocavalcanti/),
released under the MIT License. All of the core app (the notch, the drawer, rings, Macs, servers, AI accounts, email, quick ask, settings and the
first-run assistant) is his work; this fork adds the cards above. Upstream releases are merged into this fork.

---

## Everything inherited from FleetNotch

The rest of this document comes from the upstream project and describes the features both apps share.

Notch apps show your music. Monitoring apps show one Mac in a wall of graphs. FleetNotch answers the only question you
ask fifty times a day: **is everything I run OK right now?** One dot per machine in the notch. Amber or red only when
something needs you. Click, and the whole picture opens like a watch face.

## New in 0.3

<img src="docs/assets/styles.gif" width="720" alt="Switching from Full to Light mode, cycling ring styles, opening an AI account's per-model usage and the clipboard history">

- **Light and Full.** Light is icons and rings only, numbers on hover or click; Full is everything in view. Pick it in Settings or the
  first-run assistant; the drawer morphs between them (Reduce Motion: a quick cross-fade).
- **Ring styles, Apple Watch–style.** Presets (Classic, Activity, Monochrome, Pastel, Neon, Graphite, Pride, AI brand colors) and an
  editor per ring: color or gradient, thickness, track, glow, rounded ends, with a live preview. Save your own; reset any time.
  Amber and red still win over any style.
- **Per-model usage for each AI account.** Click an account's ring: today, 7 days or month, model by model (Fable, Opus, Sonnet, Haiku,
  GPT…), input, output and cache tokens, and an estimated cost from a **local, editable price table**. Read incrementally from the logs
  Claude Code and Codex already write; no API calls, nothing leaves your Mac, zero CPU when idle.
- **More of your way:** accent color, density, which metrics the Mac rings show (CPU, GPU, RAM, disk, temperature), compact or full
  numbers, closed-notch behavior (all signals, only alerts, or none), open on hover, sound and haptics, and a configurable global shortcut.
  All with "restore defaults".
- **A menu bar panel** in the same design as the notch: the fleet in one sentence, every Mac as a tiny watch face, AI accounts, what
  needs you, and keyboard shortcuts (<kbd>⌘O</kbd> island, <kbd>⌘,</kbd> Settings, <kbd>⌘Q</kbd> quit).
- **Clipboard history (opt-in, off by default).** The last things you copied (text, links, images, files) in the drawer; click to copy
  again. Memory only, limit and expiry you choose, "clear history", and it **never** keeps items macOS or password managers mark as
  sensitive (`org.nspasteboard.ConcealedType`, `TransientType`, `AutoGeneratedType`) or anything from excluded apps (1Password,
  Keychain Access and your own list). Never shown in demo mode.

<table><tr>
<td><img src="docs/assets/account-models.png" width="420" alt="An AI account's usage per model: tokens and estimated cost"></td>
<td><img src="docs/assets/drawer-light.png" width="420" alt="Light mode: rings and icons only"></td>
</tr><tr>
<td><img src="docs/assets/settings-appearance.png" width="420" alt="Settings: Light or Full, ring style presets and the per-ring editor"></td>
<td><img src="docs/assets/menu-bar.png" width="300" alt="The menu bar panel"></td>
</tr></table>

## Features

### 1. Every Mac you own, without installing anything on them

<img src="docs/assets/drawer.png" width="640" alt="The drawer: activity rings for each Mac, connected devices, servers, email, Orca and sync">

- Finds your Macs on **Tailscale** and reads them over **SSH with a key**. A tiny probe goes in through stdin and leaves nothing behind.
- CPU, GPU and memory as Apple Watch–style rings, temperature (no sudo), memory pressure, disks, top processes.
- **Everything plugged in**: displays, external drives, USB and Thunderbolt, Bluetooth with battery levels, audio output.
- One-click **safe actions** with a preview and a two-click confirm: free caches that rebuild themselves, empty the Trash, eject a disk, restart an app.

### 2. Linux servers too

<img src="docs/assets/server.png" width="640" alt="A server page: CPU, RAM, disk, chosen systemd services and Docker containers">

A POSIX `sh` probe (dash, bash and busybox) for your VPSs: CPU, RAM, disks, load, uptime, the **systemd services you pick**
and your **Docker containers** (restarting or unhealthy ones turn amber). Add a server straight from your `~/.ssh/config`.

### 3. AI agents and AI subscriptions, side by side

<img src="docs/assets/agent.png" width="640" alt="An agent page: channels, services, last error">

- **Pluggable agent status**: [Hermes Agent](docs/agents.md#hermes) (including each profile it serves), [OpenClaw](docs/agents.md#openclaw)
  (gateway `/readyz`), or **any agent with a health URL**. Pick a photo for each one; several agents become an AirDrop-style row.
- **AI subscription usage** as rings: Claude (Claude Code rate limits, through a [one-line statusline](#claude-ring)) and ChatGPT/Codex,
  with when each window resets.
- **Quick ask**: <kbd>⌃⌥Space</kbd>, type, <kbd>Return</kbd>. Answered by the **Claude Code or Codex CLI you are already signed in to**
  (no API key), in an empty temp folder, **with every tool disabled**. Or bring your own API key.

<img src="docs/assets/quick-ask.png" width="640" alt="Quick ask answered inside the drawer">

### 4. Email at a glance, never the body

Unread counts and the latest header (from, subject, time) for each account, through **Composio** (bring your key) or plain
**IMAP**. Connection problems surface before your automations break. The body is never requested.

### 5. Native settings and a first-run assistant

<table><tr>
<td><img src="docs/assets/settings-agents.png" width="420" alt="Settings: agents"></td>
<td><img src="docs/assets/onboarding-ssh.png" width="420" alt="First-run assistant: SSH key step"></td>
</tr></table>

A real macOS Settings window (<kbd>⌘,</kbd>) for machines, servers, email, AI accounts, agents, modules and block order,
colors and alert thresholds. With no config, a first-run assistant discovers your Macs on Tailscale, explains and installs the
SSH key (you type the remote password in Terminal, once; the app never sees it) and walks you through the rest.

Hover the closed notch and every dot, square, arrow, eye and ring gets a name:

<img src="docs/assets/notch-legend.png" width="320" alt="The notch legend">

## Install details

```sh
git clone https://github.com/bisnishub/fleetnotch && cd fleetnotch && ./install.sh
```

`install.sh` compiles with `swiftc` (Command Line Tools only, no Xcode project), installs `~/Applications/FleetNotch.app` and a LaunchAgent (opens at login). Run it again to update.
The app is built on your own Mac, so there is no download to notarize and Gatekeeper has nothing to block.
Try it with fake data first: **Settings › General › Demo data**.

**Speaks English, Português, Español and Français.** It follows your Mac's language, shows up in System Settings › General ›
Language & Region › Applications for a per-app choice, and Settings › General › Language switches it live.

**Requirements:** macOS 14+ and Apple's Command Line Tools (`xcode-select --install`; they bring `swiftc` and `/usr/bin/python3`).
Optional: Tailscale (to find your Macs), Remote Login on the Macs you want to see, a Composio key (email), Claude Code or Codex (quick ask).

### Claude ring

Claude Code hands its statusline your plan's usage (5-hour and weekly windows). `install.sh` copies a small statusline to
`~/.claude/fleetnotch-statusline.py` that saves only those percentages and reset times (no credential, no prompt) to
`~/.claude/deck-rate-limits.json`, where FleetNotch reads them. Turn it on in `~/.claude/settings.json` (until you do, `install.sh`
prints the exact line to add, already chained with your current statusline if you have one):

```json
"statusLine": {"type": "command", "command": "~/.claude/fleetnotch-statusline.py"}
```

Already have a statusline? Keep it: `"command": "~/.claude/fleetnotch-statusline.py ~/.claude/your-statusline.sh"` passes it the
same input. The ring fills after your next Claude Code message. ChatGPT/Codex needs nothing: its usage is read from the Codex sessions.

### Uninstall

```sh
launchctl bootout gui/$(id -u)/app.fleetnotch
rm -rf ~/Applications/FleetNotch.app ~/Library/LaunchAgents/app.fleetnotch.plist \
       ~/Library/Application\ Support/FleetNotch ~/Library/Caches/FleetNotch ~/Library/Logs/fleetnotch \
       ~/.claude/fleetnotch-statusline.py ~/.claude/deck-rate-limits.json
while security delete-generic-password -s FleetNotch >/dev/null 2>&1; do :; done   # keys saved in the Keychain
```

If you turned on the Claude ring, also take `~/.claude/fleetnotch-statusline.py` out of the `statusLine` command in
`~/.claude/settings.json` (remove the line, or leave just your own statusline if you chained one). Nothing was installed on
the Macs and servers you watched (only cleanup actions leave a log in `~/Library/Logs/fleetnotch` there).

## Privacy & security

- **No server, no telemetry, no account.** Everything runs on your Mac. The only network calls are the ones you configure:
  SSH to your machines, your agents' local health URLs, and (only if you add them) Composio, IMAP, UAZAPI, or an AI API.
- **Read-only by design.** The probes only read. Agents are never restarted or messaged. Actions on your Macs are a fixed,
  audited list, always with a preview and a second click, and logged to `~/Library/Logs/fleetnotch/acoes.log`.
- **Secrets live in the Keychain**, never in `config.json` and never on a command line (they go to `/usr/bin/security` through stdin).
- **SSH keys, not passwords.** The assistant can create `~/.ssh/id_ed25519`; installing it on another Mac happens in Terminal,
  where you type that Mac's password once.
- **Email: headers only.** Composio's ready-made Gmail tools return a slice of the body, so headers go through the proxy with a
  closed field list (`fields=`/`$select=`). The app shows the estimated monthly Composio calls before you choose an interval.
- **Per-model usage is local.** It reads the JSONL logs Claude Code (its `projects` folder in `~/.claude` and in Orca profiles) and Codex (`~/.codex/sessions`)
  already write, only the usage fields, from where it stopped last time; prices come from a table on your Mac. No API call, ever.
- **Clipboard history is opt-in and memory-only**: off until you turn it on, never written to disk or logs, and it skips anything marked
  concealed, transient or auto-generated and anything copied from excluded apps.
- **Quick ask in a sandbox**: empty temp folder, Claude Code with `--tools ""` and no MCP or user settings, Codex in a read-only
  sandbox with shell, exec, browser, apps and plugins disabled; 90 s timeout; the question goes through stdin.

Found a problem? See [SECURITY.md](SECURITY.md).

## Architecture

```mermaid
flowchart LR
  subgraph Mac["Your Mac"]
    UI["FleetNotch.app<br/>Swift · notch (Core Animation) · drawer (SwiftUI)<br/>Settings · first-run assistant"]
    C["coleta.py<br/>one JSON line every 20 s"]
    KC[("Keychain")]
    CFG[["config.json<br/>~/Library/Application Support/FleetNotch"]]
    UI <-- "stdout lines / signals" --> C
    UI --- CFG
    C --- CFG
    C -. "secrets via /usr/bin/security" .- KC
  end
  C -- "ssh + sonda.py (stdin)" --> M["Other Macs<br/>(Tailscale)"]
  C -- "ssh + sonda_linux.sh (stdin)" --> S["Linux servers"]
  C -- "local files · /readyz · health URL" --> A["AI agents<br/>Hermes · OpenClaw · any"]
  C -- "tool call · proxy with fields=" --> E["Composio / IMAP"]
  UI -- "pergunta.py · empty temp dir, no tools" --> Q["Claude Code / Codex CLI"]
```

- **The app is a thin shell.** It draws whatever `coleta.py` prints (one JSON line per cycle) and only redraws when a new line arrives: about 0.02% of a core when idle. The collector itself uses about 0.1–0.2%, plus a one-second probe on each Mac every 20 s.
- **All logic is Python with the standard library only**, so it runs on the system Python and is testable in a terminal: `python3 coleta.py --uma`.
- Agents are adapters in [`agentes.py`](agentes.py); [docs/agents.md](docs/agents.md) shows how to add one. The config format is in [docs/config.md](docs/config.md).

## Roadmap

- [ ] More languages (see [i18n/README.md](i18n/README.md): one JSON file per language)
- [ ] Homebrew formula that builds from source (same as `install.sh`, nothing to notarize)
- [ ] Linux probe over SSH for Raspberry Pi and NAS boxes (ARM, BusyBox)
- [ ] More agent adapters (n8n, LangGraph servers, custom MCP servers)
- [ ] Notifications when something turns red (0.3 already plays an optional sound)
- [ ] Widgets (WidgetKit) with the same rings

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md): tests run in a terminal (`python3 teste_coleta.py`,
`python3 teste_acoes.py`), the UI has an automated glitch test, and screenshots must come from **demo mode**, never your own data.

## License

[MIT](LICENSE) © 2026 Eduardo Cavalcanti
