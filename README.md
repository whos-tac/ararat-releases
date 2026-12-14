<p align="center">
  <img src="assets/hero.svg" alt="Ararat" width="100%">
</p>

<p align="center">
  <a href="https://github.com/whos-tac/ararat-releases/releases"><img alt="Release" src="https://img.shields.io/github/v/release/whos-tac/ararat-releases?include_prereleases&label=release&color=6f5fd0"></a>
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows%2011-x64-444">
  <img alt="Signed updates" src="https://img.shields.io/badge/updates-signed-2e7d32">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24c8db">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-in%20testing-777">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-ark-works">How it works</a> ·
  <a href="#providers">Providers</a> ·
  <a href="#jev-model-routing">Jev</a> ·
  <a href="#jenesis">Jenesis</a> ·
  <a href="#verify-a-download">Verify</a> ·
  <a href="docs/slides.md">Slides</a>
</p>

<p align="center">
  <img src="assets/ark-workspace-light.png" alt="Ark workspace: the lead agent's conversation beside the Diff island" width="900">
</p>

Ararat is one desktop app (Tauri 2, Rust and React) with two modes.

- **Ark** is a local engineering workspace. A lead agent plans, builders write code in separate Git worktrees, an independent reviewer scores the result, and your own checks run as evidence on the exact change. This is what the installer ships today.
- **Jenesis** is a personal and school assistant for Moodle, WebUntis, mail and calendar. It is in development and not in the installer yet.

This repository only holds the installers and update files. The source is private.

## Install

Download **`Ark_<version>_x64-setup.exe`** from [Releases](https://github.com/whos-tac/ararat-releases/releases), run it, sign in to a provider and open a folder.

| | |
|---|---|
| Platform | Windows 11, 64-bit. A Linux desktop build exists and is in testing |
| Needs | At least one provider (see [Providers](#providers)) |
| Updates | Ark checks this page. Every update is signed and Ark refuses one that isn't |
| Channel | Releases marked *Pre-release* come from the development branch and get features first |

## How Ark works

<p align="center"><img src="assets/pipeline.svg" alt="Task, build, review, verify" width="100%"></p>

```mermaid
flowchart LR
  You([You]) --> Lead[Lead agent]
  Lead --> A[Builder A<br/>worktree 1]
  Lead --> B[Builder B<br/>worktree 2]
  A --> M{{Merge}}
  B --> M
  M --> R[Reviewer]
  R --> C[Owner checks]
  C --> E([Change + evidence])
  J[[Jev]] -.picks models.-> A
  J -.-> B
  J -.-> R
```

| | |
|---|---|
| **Roles** | Each task has a lead, builder, reviewer and verifier, each with its own agent and model. A model never reviews its own work |
| **Parallel runs** | Several planners and builders per task, one Git worktree each. Ark merges them and keeps conflicts for you to resolve |
| **Evidence** | Check results are stored against the exact change they ran on, so a review score always points at a specific diff |
| **Control** | Permission modes from step-by-step approval to Turbo. File saves are verified. On Linux hosts agents run in a sandbox |
| **Remote hosts** | Run plan steps on another machine, such as a home server, and follow them from the status bar |
| **Editor** | IDE mode with find and replace, quick open and find in files, on the workspace the agents use |

<p align="center">
  <img src="assets/ark-files-changed-dark.png" alt="Files island listing a task's changed files" width="440">
  <img src="assets/ark-ide-editor-dark.png" alt="IDE mode with the editor and Find in Files" width="440">
</p>

## Providers

| Provider | How you sign in |
|---|---|
| Claude | Subscription |
| Codex (OpenAI) | Subscription |
| Antigravity (Gemini) | Subscription |
| OpenAI, Anthropic, Gemini | API key |
| Anything else | Custom agent over the Agent Client Protocol |

## Jev model routing

Jev picks the model and effort for each role. It chooses the cheapest option that fits the kind of work, steps up for hard work or after low review scores, and learns from past outcomes. You can still pin a model per role.

## Jenesis

Moodle, WebUntis, mail and calendar in one place, with an offline queue and KDE Plasma widgets. Voice mode is planned. None of it ships in the current installer.

## Verify a download

Each release has a `SHA256SUMS` file. Compare it with your download:

```sh
sha256sum Ark_0.3.0_x64-setup.exe
```

On Windows: `Get-FileHash Ark_0.3.0_x64-setup.exe`.

## Present it

[`docs/slides.md`](docs/slides.md) is this page as a [Marp](https://marp.app) deck:

```sh
npx @marp-team/marp-cli docs/slides.md --preview
```

<sub>Screenshots use labelled sample data, not real accounts or files. Ararat is a student project.</sub>
