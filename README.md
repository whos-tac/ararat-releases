<p align="center">
  <img src="assets/hero.svg" alt="Ararat: one desktop app, two modes" width="100%">
</p>

<p align="center">
  <a href="https://github.com/whos-tac/ararat-releases/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/whos-tac/ararat-releases?include_prereleases&label=download&color=7c6bb0&style=for-the-badge"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Windows%2011-x64-555?style=for-the-badge">
  <img alt="Signed updates" src="https://img.shields.io/badge/updates-signed-2e7d32?style=for-the-badge">
  <img alt="Built with Tauri 2" src="https://img.shields.io/badge/Tauri-2-24c8db?style=for-the-badge">
</p>

<p align="center">
  <a href="#-install">Install</a> ·
  <a href="#-two-modes">Modes</a> ·
  <a href="#-how-ark-works">How it works</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="docs/slides.md">Slides</a>
</p>

> **Tip:** this page is built as a walkthrough. Scroll it section by section, or open the
> [slide version](docs/slides.md) and present it full screen (see [Present it](#-present-it)).

---

## 🏔️ Two modes

<p align="center"><img src="assets/modes.svg" alt="Ark and Jenesis" width="100%"></p>

| | **Ark** | **Jenesis** |
|---|---|---|
| What it is | A local workspace where coding agents build, review and verify your changes | A personal and school assistant |
| Works with | Claude, Codex, Gemini / Antigravity, API keys, custom agents | Moodle, WebUntis, mail, calendar |
| Status | **Released** (0.3.0 pre-release) | **In development**, not in the installer yet |

---

## 🔁 How Ark works

<p align="center"><img src="assets/pipeline.svg" alt="Task, build, review, verify" width="100%"></p>

Every task has a **lead**, a **builder**, an **independent reviewer** and a **verifier**. Builders each get their own Git worktree, so parallel runs never collide. Checks are stored as evidence tied to the exact change they ran on. A model never reviews its own work.

```mermaid
flowchart LR
  You([You]) --> Lead[Lead agent]
  Lead --> B1[Builder A<br/>worktree 1]
  Lead --> B2[Builder B<br/>worktree 2]
  B1 --> Merge{{Merge}}
  B2 --> Merge
  Merge --> Review[Independent reviewer]
  Review --> Checks[Owner checks<br/>tests, build, diff]
  Checks --> Done([Evidence + clean change])
  Jev[[Jev<br/>auto model pick]] -.-> B1
  Jev -.-> B2
  Jev -.-> Review
```

<p align="center">
  <img src="assets/ark-workspace-light.png" alt="Ark workspace: the lead agent's conversation beside the Diff island" width="860">
</p>

---

## ✨ Features

| | |
|---|---|
| 🧑‍🤝‍🧑 **Agents with roles** | Lead, builder, reviewer and verifier, each its own agent and model |
| ⚡ **Parallel runs** | Several planners and builders per task, merged for you, conflicts kept for you to resolve |
| 🧭 **Jev auto routing** | Picks the cheapest model and effort that fits the work, and learns from review scores |
| 🔌 **Your providers** | Claude, Codex and Antigravity subscriptions, OpenAI, Anthropic and Gemini keys, your own agents |
| 🛡️ **You stay in control** | Permission modes from step-by-step approval to Turbo, verified file saves, sandboxed agents on Linux |
| 🖥️ **Remote hosts** | Run plan steps on another machine such as a home server and follow them from the status bar |
| ✍️ **A real editor** | IDE mode with find and replace, quick open and find in files, on the same workspace the agents use |

<p align="center">
  <img src="assets/ark-files-changed-dark.png" alt="Files island listing a task's changed files" width="420">
  <img src="assets/ark-ide-editor-dark.png" alt="IDE mode with the editor and Find in Files" width="420">
</p>

---

## 📦 Install

1. Open the [**Releases page**](https://github.com/whos-tac/ararat-releases/releases) and download **`Ark_<version>_x64-setup.exe`**.
2. Run it.
3. Sign in to a provider (a Claude, Codex or Antigravity subscription, or an API key) and open a folder.

Ark updates itself. Every update is signed and Ark refuses one that isn't. To check a download, compare its SHA-256 with the `SHA256SUMS` file on the release.

**Preview releases** are marked *Pre-release*. They come from the development branch and get new features first.

**Requirements:** Windows 11 64-bit and at least one agent provider. A Linux desktop build is in testing.

---

## 🗺️ Roadmap

| Area | State |
|---|---|
| Ark workspace, roles, parallel runs, reviewer | ✅ Released |
| Jev auto model selection | 🔨 In development |
| Linux desktop build | 🧪 Testing |
| Jenesis: Moodle, WebUntis, mail, calendar | 🔨 In development |
| KDE Plasma widgets | 🔨 In development |
| Voice mode | 📝 Planned |

---

## ❓ FAQ

<details><summary><b>Is Ark open source?</b></summary>

No. This repository only holds the released installers and update files. The source code is private.
</details>

<details><summary><b>Does it send my code anywhere?</b></summary>

Ark runs on your machine. Your code only goes to the agent providers you sign in to, under their own terms.
</details>

<details><summary><b>Can I use my own agent or model?</b></summary>

Yes. Besides the built-in providers you can add custom agents over the Agent Client Protocol.
</details>

<details><summary><b>Is Jenesis available?</b></summary>

Not yet. It is under development and the current installer ships Ark.
</details>

<details><summary><b>How do updates work?</b></summary>

Ark checks this page for updates. Updates are signed and verified before they install.
</details>

---

## 🎤 Present it

[`docs/slides.md`](docs/slides.md) is the same story as a [Marp](https://marp.app) deck. Open it in VS Code with the Marp extension, or run:

```sh
npx @marp-team/marp-cli docs/slides.md --preview
```

<sub>Screenshots use labelled sample data, not real accounts or files. Ararat is a student project.</sub>
