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
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shots/ark-workspace-dark.png">
    <img src="assets/shots/ark-workspace-light.png" alt="Ark workspace: the lead agent beside the Diff island" width="900">
  </picture>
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
  <img src="assets/gif/01-mode-switch.gif" alt="Switching between Ark and Jenesis" width="900">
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
  <img src="assets/gif/02-fleet-run.gif" alt="Ark fleet run: parallel builders, reviewer, checks" width="900">
</p>

<p align="center">
  <img src="assets/shots/ark-fleet-running-light.png" alt="Fleet running several tasks at once" width="900">
</p>

| | |
|---|---|
| **Independent review** | A model never reviews its own work. Builder and reviewer are different models by rule |
| **Parallel runs** | Many items at once, each isolated, so a slow or failing item blocks nothing else |
| **Evidence** | Check results are tied to the exact diff they ran on, so a score always points at a specific change |
| **You stay in control** | Permission modes from step-by-step approval to Turbo. File saves are verified. On Linux hosts agents run in a sandbox |
| **Your own backend** | Ark does not have to run on the laptop in front of you. Set up your own host, such as a home server or a VM, and Ark runs its agents and plan steps there. You follow and steer them from the desktop app, including from the status bar |
| **Real editor** | IDE mode with find and replace, quick open and find in files on the same workspace the agents use |
| **Hang protection** | A stuck agent is cancelled after a timeout and the work moves to another model |
| **Limits aware** | When a provider hits its usage limit, another available model takes the turn until it resets |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shots/ark-fleet-review-dark.png">
    <img src="assets/shots/ark-fleet-review-light.png" alt="Review score, findings and check evidence on one diff" width="900">
  </picture>
</p>

<p align="center">
  <img src="assets/shots/ark-review-dst-light.png" alt="Reviewer finds a P1 and a P2 and sends them back to the builder" width="900">
</p>

<p align="center">
  <img src="assets/ark-ide-editor-dark.png" alt="IDE mode with the editor and Find in Files" width="900">
</p>

### Providers

<p align="center">
  <img src="assets/shots/ark-settings-providers-light.png" alt="Provider settings" width="900">
</p>

| Provider | How you sign in |
|---|---|
| Claude | Subscription |
| Codex (OpenAI) | Subscription |
| Antigravity (Gemini) | Subscription |
| OpenAI, Anthropic, Gemini | API key |
| Anything else | Custom agent over the Agent Client Protocol |

You can mix them in one task: for example one model builds, another reviews.

## Jev

Choosing a model for every role by hand does not scale past a few tasks. **Jev** is the part of Ark that decides, and it learns from results. It is built and merged on the development branch. It is **not in the 0.3.0 installer yet**.

**Classified models.** Ark keeps a class table: each model's tier (light, standard, strong, lead), strengths such as coding, planning, research, design and review, the effort levels it advertises, and flags such as "never default". The highest effort levels (`xhigh`, `max`) are reserved for an explicit choice by you. Jev never raises to them on its own.

**Picking.** For every role Jev ranks the eligible models and takes the cheapest tier that is sufficient for the task kind and difficulty, then the best score. Task kinds today: `ui`, `backend`, `rust`, `plan`, `research`, `review`.
- Complex work, or each retry after a failed or low-scoring attempt (review below 7), steps one tier up. A setting, off by default, can ask you to confirm tier increases.
- A reviewer is never the model that built the change.
- A model marked "never default" is only used once it has proven itself on that kind of work.
- Load and limits count: running jobs lower a model's score, and per-provider caps apply, for example a usage ceiling for Codex and a limit on parallel Claude runs.

**Learning.** Every finished run is recorded per model and task kind: success, mean review score, time and usage. Two runs are enough to start adjusting the score up or down. From five runs an efficiency bonus applies. A model with fewer than three runs for a kind can be given a small exploration share so it gets a fair chance.

**New models.** A model a provider advertises that the class table does not know stays unassignable. It is queued for research (vendor docs, benchmarks), then must pass one small trial item with a review score of 7 or more before it gets an entry.

| Part | State |
|---|---|
| Outcome store | Merged on dev |
| Scoring: kind, tier step-up, learning, efficiency, exploration, load caps | Merged on dev |
| New-model intake queue | Merged on dev |
| Auto and suggest-only modes, task kinds | Merged on dev |
| Class table that updates itself (promote, demote from outcomes) | In progress |
| Settings screen for Jev | In progress |

You can still pin a model for any role.

<p align="center">
  <img src="assets/gif/03-jev-and-usage.gif" alt="Jev routing and usage gauges" width="900">
</p>

<p align="center">
  <img src="assets/shots/ark-plan-jev-light.png" alt="Jev proposes a model class per plan step" width="900">
</p>

<p align="center">
  <img src="assets/shots/ark-usage-gauges-light.png" alt="Usage gauges per provider" width="900">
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
  <img src="assets/gif/04-jenesis-today.gif" alt="Jenesis Today view" width="900">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shots/jenesis-today-dark.png">
    <img src="assets/shots/jenesis-today-light.png" alt="Today: timetable, deadlines and mail in one list" width="900">
  </picture>
</p>

<p align="center">
  <img src="assets/gif/05-jenesis-mail-tasks-calendar.gif" alt="Jenesis mail, tasks and calendar" width="900">
</p>

> Jenesis is in development and not in the current installer. All data shown is fictional demo data (a made-up school, people and projects). KDE Plasma widgets have no capture yet.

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
- **Local first, backend optional.** Your repos, worktrees and state live on your machine, or on a backend you run yourself. Code only goes to the providers you sign in to.
- **Provider logins and API keys.** Subscription sign-ins and keys both work, through the Agent Client Protocol where it applies.
- **Our own agent harness.** Jenesis uses its own Rust harness, inspired by open agent frameworks, with tool groups, a conversation store and a knowledge layer with source tracking.

## How it compares

Short version: most tools are one agent in one place. Ararat is a *team* of agents with a judge, plus a life-side that shares the same core. Facts below come from each product's own public pages, read in December 2026.

### Ark vs coding tools

| Tool | What it is | Where it runs | Models | Parallel agents | Review |
|---|---|---|---|---|---|
| **Ark** | Workspace that runs agent teams | Local desktop, or a backend you set up | Claude, Codex, Gemini, API keys, custom | Worktree per builder | In the loop, different model than the builder, plus your checks stored on the diff |
| [Claude Code](https://claude.com/product/claude-code) | Anthropic's coding agent | Terminal, desktop (macOS, Linux, Windows), IDEs, web, mobile, Slack, GitHub | Anthropic models | Several tasks at once; "Projects" threads (beta, Team and Enterprise) | Separate Code Review product for PRs (Team and Enterprise, GitHub) |
| [Codex CLI](https://github.com/openai/codex) | OpenAI's open-source (Apache-2.0) terminal agent | Local; Codex web, desktop app and IDE extensions exist too | Sign in with a ChatGPT plan or use an API key | Not described on its page | Not described on its page |
| [Aider](https://aider.chat) | Terminal pair programmer | Local | Almost any LLM, including local models | Not described | Lints and tests after each change; auto-commits so you can diff and undo |
| [Cursor](https://cursor.com) | AI coding product | Desktop app, CLI and cloud agents | Several vendors plus its own, with Auto | Agents in parallel, including cloud fleets | Separate Code Review product for GitHub PRs |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Open-source (MIT), self-hosted control center for coding agents | Local by default; Docker, VMs or cloud backends | Any LLM; can also drive Claude Code, Codex, Gemini CLI and others | Several at once with one container per conversation | Not described on its page |
| [Devin](https://devin.ai) | Autonomous software engineer | Cloud, desktop and CLI | Mixes several frontier models | Splits large tasks across parallel cloud agents | Devin Review product |
| [Conductor](https://www.conductor.build) | Platform for running teams of coding agents | macOS and iOS apps, cloud sandboxes | Runs Claude Code, Codex, Cursor, OpenCode, Antigravity and others with your own accounts | Yes | Changes panel; no automatic independent review described |
| [Sculptor](https://imbue.com/sculptor/) | Imbue's desktop app for parallel agents | Mac (Apple Silicon) and Linux | Claude Code; Codex added with an OpenAI API key | One container per agent | Flags likely merge conflicts; you review |

What this shows: the field has caught up on parallel agents and multi-model support, and several tools now sell a review product. What Ark bets on is different. Review and your own checks are not an add-on for PRs. They are a mandatory step of every local run, done by a different model than the builder, with the result stored against the exact diff. Jev then chooses models per role automatically.

Where the others are better: Cursor is a full editor with a large product behind it, Aider and Codex CLI are light and open source, Devin and Conductor Cloud need no machine of yours, and Claude Code reaches far more surfaces. Ark is a young local app.

Sources: each tool's own page linked above, read on 14 December 2026. Products change quickly, so check before you decide.

### Jenesis vs school and planning tools

| Tool | What it is | Does Jenesis overlap? |
|---|---|---|
| [Moodle app](https://docs.moodle.org/en/Moodle_app) | Official mobile app for Moodle: offline course content, notifications, quizzes, forums, grades | Jenesis reads the same Moodle data, then merges it with timetable, mail and calendar |
| [Untis](https://www.untis.com/) | School platform for timetables, substitutions, class records and messages, with the Untis Mobile app | Jenesis reads WebUntis too and turns changes into tasks and calendar entries |
| [Motion](https://www.usemotion.com) | AI calendar and task planner that time-blocks work, reschedules, and gathers tasks from email | Same scheduling idea. Jenesis is local, school-aware and runs on your own model logins |
| [Notion AI](https://www.notion.com/product/ai) | AI agent inside Notion that works on your pages and databases and searches connected apps | Notion is the workspace you fill in. Jenesis pulls from the school sources you already have |

Sources: each product's own page linked above, read on 14 December 2026.

Where Jenesis is different: it knows about school sources out of the box and keeps every task linked to where it came from. Where it is behind: those products are finished, polished and available now. Jenesis is not shipped yet.

## Roadmap

| Area | State |
|---|---|
| Ark workspace, roles, parallel runs, reviewer, owner checks | Released |
| Jev auto model selection | Merged on dev, not in the installer yet. Self-updating classification and settings screen in progress |
| Linux desktop build | In testing |
| Jenesis: Moodle, WebUntis, mail, calendar | In development |
| KDE Plasma widgets | In development |
| Voice mode | Planned |

## FAQ

<details><summary><b>Is Ararat open source?</b></summary>

No. This repository only holds released installers and update files. The source is private.
</details>

<details><summary><b>Does my code leave my machine?</b></summary>

Ark runs on your machine or on a backend you set up. Code only goes to the providers you sign in to, under their own terms.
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
