<p align="center">
  <img src="assets/hero.svg" alt="Ararat" width="100%">
</p>

<p align="center">
  <a href="https://github.com/whos-tac/ararat-releases/releases"><img alt="Release" src="https://img.shields.io/github/v/release/whos-tac/ararat-releases?include_prereleases&label=release&color=6f5fd0"></a>
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows%2011-x64-444">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-in%20testing-777">
  <img alt="Signed updates" src="https://img.shields.io/badge/updates-signed-2e7d32">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24c8db">
  <img alt="Rust and React" src="https://img.shields.io/badge/Rust%20%2B%20React-b7410e">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-yes-6f5fd0">
</p>

<p align="center">
  <a href="#the-idea">Idea</a> ·
  <a href="#install">Install</a> ·
  <a href="#ark">Ark</a> ·
  <a href="#jev">Jev</a> ·
  <a href="#jenesis">Jenesis</a> ·
  <a href="#under-the-hood">Under the hood</a> ·
  <a href="#how-it-compares">Compare</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="docs/slides.md">Slides</a>
</p>

<p align="center">
  <img src="assets/ark-workspace-light.png" alt="Ark workspace: the lead agent's conversation beside the Diff island" width="900">
</p>

## The idea

AI coding tools got good at writing code and bad at being trusted. One agent, one chat, one diff you have to read line by line, and a green checkmark that only means "the model said so".

Ararat is built around the opposite bet: **a change is only as good as the evidence behind it.** So the agent that writes the code is never the one that judges it. Several agents can work at once without stepping on each other. Your own tests and builds run on the exact diff, and the result is stored next to it.

The second half of the bet is that the same machinery should run the rest of a student's life. Deadlines, timetable, mail and calendar are also just sources, tasks and checks. So Ararat is one desktop app with two modes on one core:

| | **Ark** | **Jenesis** |
|---|---|---|
| For | Building software | Running school and personal life |
| Does | Plans, builds in parallel, reviews, verifies | Pulls Moodle, WebUntis, mail and calendar into one picture and acts on it |
| Status | Ships today (0.3.0 pre-release) | In development, not in the installer yet |

<p align="center">
  <img src="assets/slot-mode-switch.svg" alt="Slot: switching between Ark and Jenesis" width="860">
</p>

This repository only holds installers and update files. The source is private.

## Install

Download **`Ark_<version>_x64-setup.exe`** from [Releases](https://github.com/whos-tac/ararat-releases/releases), run it, sign in to a provider and open a folder.

| | |
|---|---|
| Platform | Windows 11, 64-bit. A Linux desktop build exists and is in testing |
| Needs | At least one provider: a Claude, Codex or Antigravity subscription, or an OpenAI, Anthropic or Gemini API key |
| Updates | Ark checks this page. Every update is signed and Ark refuses one that isn't |
| Channel | Releases marked *Pre-release* come from the development branch and get features first |

Check a download against the `SHA256SUMS` file on the release:

```sh
sha256sum Ark_0.3.0_x64-setup.exe          # Linux, macOS
Get-FileHash Ark_0.3.0_x64-setup.exe        # Windows PowerShell
```

## Ark

<p align="center"><img src="assets/pipeline.svg" alt="Task, build, review, verify" width="100%"></p>

You describe a task. Ark runs it as a small team:

1. **Lead** reads the task and the repo and makes the plan.
2. **Builders** work in parallel, each in its own Git worktree, so two agents never edit the same checkout.
3. **Ark merges** their branches and keeps real conflicts for you to resolve.
4. A **reviewer** on a different model scores the diff and lists findings by severity.
5. **Owner checks** run: your type checker, tests, formatter, build. The result is stored against that exact change.
6. Findings go back to a builder for **fix rounds** until the change is clean: review score high enough, no serious findings, no new failures.

```mermaid
flowchart LR
  You([You]) --> Lead[Lead agent]
  Lead --> A[Builder A<br/>worktree 1]
  Lead --> B[Builder B<br/>worktree 2]
  A --> M{{Merge}}
  B --> M
  M --> R[Reviewer<br/>different model]
  R --> C[Owner checks]
  C -->|findings| A
  C --> E([Change + evidence])
  J[[Jev]] -.picks models.-> A
  J -.-> B
  J -.-> R
```

<p align="center">
  <img src="assets/slot-ark-fleet-run.svg" alt="Slot: Ark fleet run" width="860">
</p>

| | |
|---|---|
| **Independent review** | A model never reviews its own work. Builder and reviewer are different models by rule |
| **Parallel runs** | Many items at once, each isolated, so a slow or failing item blocks nothing else |
| **Evidence** | Check results are tied to the exact diff they ran on, so a score always points at a specific change |
| **You stay in control** | Permission modes from step-by-step approval to Turbo. File saves are verified. On Linux hosts agents run in a sandbox |
| **Remote hosts** | Run plan steps on another machine, such as a home server, and follow them from the status bar |
| **Real editor** | IDE mode with find and replace, quick open and find in files on the same workspace the agents use |
| **Hang protection** | A stuck agent is cancelled after a timeout and the work moves to another model |
| **Limits aware** | When a provider hits its usage limit, another available model takes the turn until it resets |

<p align="center">
  <img src="assets/slot-review-evidence.svg" alt="Slot: review and evidence" width="860">
</p>

<p align="center">
  <img src="assets/ark-files-changed-dark.png" alt="Files island listing a task's changed files" width="440">
  <img src="assets/ark-ide-editor-dark.png" alt="IDE mode with the editor and Find in Files" width="440">
</p>

### Providers

| Provider | How you sign in |
|---|---|
| Claude | Subscription |
| Codex (OpenAI) | Subscription |
| Antigravity (Gemini) | Subscription |
| OpenAI, Anthropic, Gemini | API key |
| Anything else | Custom agent over the Agent Client Protocol |

You can mix them in one task: for example one model builds, another reviews.

## Jev

Choosing a model for every role by hand does not scale past a few tasks. **Jev** picks the model and the effort level for each role automatically.

- Cheapest option that fits the kind of work. No overkill.
- Steps up for hard work, or after a low review score.
- Learns from outcomes: which model did well on which kind of task.
- Spreads load, so one provider's limit does not stall the run.
- You can still pin a model for any role.

<p align="center">
  <img src="assets/slot-jev-routing.svg" alt="Slot: Jev routing" width="860">
</p>

## Jenesis

Jenesis points the same idea at school and personal life: gather the sources, keep the evidence, let an agent act, and let you check.

| Source | What Jenesis does with it |
|---|---|
| Moodle | Courses, assignments, deadlines |
| WebUntis | Timetable and changes |
| Mail | Gmail context and mail view |
| Calendar | Reconciles deadlines and lessons with your calendar |

On top of that:

- **Today view:** what matters now, from all sources in one list.
- **Tasks tied to their source:** every task links back to the mail, assignment or lesson it came from.
- **Offline queue:** actions you take offline are kept and sent later.
- **KDE Plasma widgets:** today strip, countdown, deadlines and more on your desktop.
- **Voice mode:** planned.

<p align="center">
  <img src="assets/slot-jenesis-today.svg" alt="Slot: Jenesis Today view" width="420">
  <img src="assets/slot-plasma-widgets.svg" alt="Slot: Plasma widgets" width="420">
</p>

> Jenesis is in development. None of it is in the current installer, and the screenshots above will use test data only.

## Under the hood

```mermaid
flowchart TB
  subgraph App[Ararat desktop app: Tauri 2]
    UI[React UI<br/>Ark mode · Jenesis mode]
    Core[Rust core]
  end
  UI <--> Core
  Core --> Jev[Jev routing]
  Core --> Harness[Jenesis Core harness<br/>conversations · tools · knowledge]
  Jev --> P1[Claude]
  Jev --> P2[Codex]
  Jev --> P3[Antigravity / Gemini]
  Jev --> P4[API keys]
  Core --> WT[(Git worktrees)]
  Core --> Chk[Owner checks]
  Harness --> Src[Moodle · WebUntis · Mail · Calendar]
```

- **Tauri 2, Rust and React.** Native shell, small footprint, one codebase for Windows and Linux.
- **Local first.** Your repos, worktrees and state live on your machine. Code only goes to the providers you sign in to.
- **Provider logins and API keys.** Subscription sign-ins and keys both work, through the Agent Client Protocol where it applies.
- **Our own agent harness.** Jenesis uses its own Rust harness, inspired by open agent frameworks, with tool groups, a conversation store and a knowledge layer with source tracking.

## How it compares

Short version: most tools are one agent in one place. Ararat is a *team* of agents with a judge, plus a life-side that shares the same core. Facts below come from each vendor's public pages and docs as of December 2026. Products change quickly, so check their pages before you decide.

### Ark vs coding tools

| Tool | What it is | Where it runs | Models | Parallel isolated agents | Independent review as a built-in step |
|---|---|---|---|---|---|
| **Ark** | Workspace that runs agent teams | Local desktop | Claude, Codex, Gemini, API keys, custom | Yes, worktree per builder | Yes, different model than builder |
| [Claude Code](https://www.anthropic.com/claude-code) | Anthropic's coding agent (terminal, IDE, desktop) | Local | Anthropic models | Via sub-agents and your own worktrees | Not by default |
| [Codex CLI](https://github.com/openai/codex) | OpenAI's open-source terminal agent | Local | OpenAI models | Run several yourself | Not by default |
| [Aider](https://aider.chat) | Open-source terminal pair programmer | Local | Many providers | One session at a time | No |
| [Cursor](https://cursor.com) | AI-first code editor | Local editor, cloud models | Multiple providers | Background agents in the product | No |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Open-source agent platform | Local or hosted, in a sandbox | Many providers | Yes, in sandboxes | No |
| [Devin](https://devin.ai) | Hosted autonomous software engineer | Cloud | Vendor's | Yes, hosted | Vendor-managed |
| [Conductor](https://conductor.build) | Mac app that runs Claude Code agents side by side in worktrees | Local, macOS | Claude Code (check their site for others) | Yes, worktree per agent | No, you review |
| [Sculptor](https://imbue.com/sculptor/) | Imbue's UI for running coding agents in parallel containers | Local | Claude Code | Yes, containers | No, you review |

Where Ark is different: the reviewer and the owner checks are part of the loop, not something you do afterwards, and the model choice per role is automatic (Jev). Where others are better: Cursor is a far more polished editor, Aider and Codex CLI are lighter and open source, Devin needs no machine of yours, and Conductor is a more mature parallel runner today if you live on a Mac.

### Jenesis vs school and planning tools

| Tool | What it is | Does Jenesis overlap? |
|---|---|---|
| [Moodle app](https://moodle.com/app/) | Official mobile client for Moodle | Jenesis reads the same data, then merges it with timetable, mail and calendar |
| [Untis Mobile](https://www.untis.at) | Timetable app for schools using Untis | Jenesis reads WebUntis too and turns changes into tasks |
| [Motion](https://www.usemotion.com) | AI calendar that auto-schedules tasks | Similar scheduling idea. Jenesis is local, school-aware and uses your own model logins |
| [Notion AI](https://www.notion.com/product/ai) | AI inside Notion workspaces | Notion is the workspace you fill in. Jenesis pulls from your existing school sources |

Where Jenesis is different: it knows about school sources out of the box and keeps every task linked to where it came from. Where it is behind: those products are finished, polished and available now. Jenesis is not shipped yet.

## Roadmap

| Area | State |
|---|---|
| Ark workspace, roles, parallel runs, reviewer, owner checks | Released |
| Jev auto model selection | In development |
| Linux desktop build | In testing |
| Jenesis: Moodle, WebUntis, mail, calendar | In development |
| KDE Plasma widgets | In development |
| Voice mode | Planned |

## FAQ

<details><summary><b>Is Ararat open source?</b></summary>

No. This repository only holds released installers and update files. The source is private.
</details>

<details><summary><b>Does my code leave my machine?</b></summary>

Ark runs locally. Code only goes to the providers you sign in to, under their own terms.
</details>

<details><summary><b>Do I need a subscription?</b></summary>

You need at least one provider: a Claude, Codex or Antigravity subscription, or an OpenAI, Anthropic or Gemini API key.
</details>

<details><summary><b>Can I bring my own agent?</b></summary>

Yes, any agent that speaks the Agent Client Protocol.
</details>

<details><summary><b>Why does the reviewer have to be a different model?</b></summary>

A model tends to approve its own mistakes. A second model reads the diff cold, which catches more.
</details>

<details><summary><b>Is Jenesis available?</b></summary>

Not yet. The current installer ships Ark.
</details>

<details><summary><b>How do updates work?</b></summary>

Ark checks this page. Updates are signed and verified before they install.
</details>

## Present it

[`docs/slides.md`](docs/slides.md) is this page as a [Marp](https://marp.app) deck:

```sh
npx @marp-team/marp-cli docs/slides.md --preview
```

<sub>Screenshots use labelled sample data, not real accounts or files. Ararat is a student project.</sub>
