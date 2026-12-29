<p align="center">
  <img src="assets/hero.svg" alt="Ararat" width="100%">
</p>

<p align="center">
  <a href="https://github.com/whos-tac/ararat-releases/releases"><img alt="Release" src="https://img.shields.io/github/v/release/whos-tac/ararat-releases?include_prereleases&label=release&color=4330b5"></a>
  <img alt="Linux x86-64" src="https://img.shields.io/badge/Linux-x86--64-4330b5">
  <img alt="Windows not run" src="https://img.shields.io/badge/Windows-not%20run%20yet-777">
  <img alt="Tauri 2, Rust and React" src="https://img.shields.io/badge/Tauri%202-Rust%20%2B%20React-444">
</p>

<p align="center">
  <a href="#the-idea">Idea</a> ·
  <a href="#install">Install</a> ·
  <a href="#jenesis">Jenesis</a> ·
  <a href="#on-your-phone">Phone</a> ·
  <a href="#ark">Ark</a> ·
  <a href="#under-the-hood">Under the hood</a> ·
  <a href="#how-it-compares">Compare</a> ·
  <a href="#what-is-not-done">What is not done</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release-notes/1.0.0.md">1.0 notes</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shots/today-dark.png">
    <img src="assets/shots/today-light.png" alt="Jenesis Today: the next lesson, the day as a strip and the to-do list" width="900">
  </picture>
</p>

## The idea

School and personal life are spread over a learning platform, a timetable, a mailbox, a calendar and a to-do list. Ararat reads them into one place, keeps each item linked to where it came from, and asks you before it sends or changes anything on your behalf.

The same app has a second side for building software with coding agents, where a change comes with the result of your own checks and a review.

| | **Jenesis** | **Ark** |
|---|---|---|
| For | School and personal life | Building software |
| Does | Today, Calendar, School, Mail, Assistant | Runs agents on your repositories, reviews and checks their changes |
| Needs | A Jenesis server that you run | A coding agent subscription or an API key |
| Where | Laptop app and phone web app | Laptop app |

1.0 is a redesign of the whole app: fewer screens, one top bar, one side panel, the same layout ideas on laptop and phone, and an ibex.

<p align="center">
  <img src="assets/gif/mode-switch.gif" alt="Switching between Jenesis and Ark" width="900">
</p>

## Install

Get the files from [Releases](https://github.com/whos-tac/ararat-releases/releases). 1.0 is published as a pre-release.

**AppImage (any recent x86-64 Linux)**

```sh
sha256sum -c SHA256SUMS --ignore-missing
chmod +x Ararat_1.0.0_amd64.AppImage
./Ararat_1.0.0_amd64.AppImage
```

**Debian or Ubuntu**

```sh
sudo apt install ./Ararat_1.0.0_amd64.deb
```

| | |
|---|---|
| Needs | `bubblewrap` (agent sandbox) and an unlocked Secret Service keyring such as GNOME Keyring, KWallet or KeePassXC |
| Updates | The AppImage checks this page for signed pre-releases and installs one only when you ask. The deb is updated by hand |
| Windows | Has not been run. There is no 1.0 installer for Windows. The older Ark 0.3.0 Windows installer is still on the releases page |

## Jenesis

Five places, each with one job. Search reaches all of them.

| Place | What is in it |
|---|---|
| **Today** | Your lessons with cancellations and room changes, due and overdue work, your to-dos, the mail that matters and what changed since you last looked |
| **Calendar** | Google Calendar and school timetable together. Add, edit, move and delete appointments, each after you approve the exact change |
| **School** | A page per subject with Moodle assignments and materials, WebUntis exams and homework, grades, announcements and Practice |
| **Mail** | Gmail folders, reading, writing, replying, forwarding, attachments, archive, bin and star. A mail leaves only when you send it |
| **Assistant** | Chat, projects, requests waiting for your approval, what it remembers and what it did |

<p align="center">
  <img src="assets/gif/jenesis-tour.gif" alt="Going through Today, Calendar, School and Mail" width="900">
</p>

<p align="center">
  <img src="assets/shots/calendar.png" alt="Calendar week with lessons and appointments" width="900">
</p>

<p align="center">
  <img src="assets/shots/school.png" alt="School with every subject, what is due and grades" width="900">
</p>

<p align="center">
  <img src="assets/shots/mail.png" alt="Mail with a message open and a to-do found in it" width="900">
</p>

### Practice

Practice is built on your own NotebookLM notebooks: read them, ask questions with cited answers, and make study material from their sources.

<p align="center">
  <img src="assets/gif/practice.gif" alt="Opening a notebook and asking its sources a question" width="900">
</p>

<p align="center">
  <img src="assets/shots/practice.png" alt="Practice: sources, study material and a cited answer" width="900">
</p>

### Assistant

Questions about your own records (what is due, when is the next exam, what is waiting for approval) are answered from the data your server collected. With the Gemini connection set up, the same chat also answers everything else, shows the answer while it is written and takes a picture or file with the question.

<p align="center">
  <img src="assets/shots/assistant.png" alt="The Assistant listing what is due this week" width="900">
</p>

> **About the NotebookLM and Gemini connections.** Google offers no official interface for either use here. Ararat signs in with browser cookies kept on your own server. This can stop working at any time, and those cookies open your whole Google account. Both are off until you sign in yourself.

### Make it yours

Light and dark, several colour sets or your own colours, cut, rounded or square corners, and four fonts including one made for easy reading.

## On your phone

The phone app is a web app that your Jenesis server delivers. Add it to the home screen and it has Today, Calendar, School, Mail and Assistant, with notifications that also arrive when it is closed. There is no app store version.

Connecting accounts is done from the laptop or the server, not from the phone.

<p align="center">
  <img src="assets/shots/phone-three.png" alt="The phone app: Today, Calendar and Mail" width="800">
</p>

<p align="center">
  <img src="assets/gif/phone-tour.gif" alt="Going through the five places on a phone" width="300">
</p>

## Ark

<p align="center"><img src="assets/pipeline.svg" alt="Task, build, check, review" width="100%"></p>

Describe a task and choose how much help you want.

- **One agent**, with you approving its steps or letting it work.
- **Auto:** a lead plans, a builder changes the code in its own Git worktree, your check command runs, and a reviewer scores the diff and lists findings from P0 to P3. Serious findings go back to the builder, for up to six rounds. It passes at 7 out of 10 with no open P0 to P2.
- **Several builders** in parallel, each in its own worktree. You choose which results to merge, and the merge is reviewed again.

The check result and the review are tied to the exact change they looked at. Ark opens a pull request only for a change with a passing check and a finished review.

| | |
|---|---|
| **See the work** | One list of tasks, the conversation, and a side panel with Changes, Files, Run and Plan |
| **Steer it** | Permission modes from step-by-step approval to Turbo, comments on diff lines, pasted screenshots, undo of an agent turn |
| **Edit yourself** | Editor with split view, search, a Git window, and problems and jump to definition for TypeScript, JavaScript, Rust and Python (you install the language server) |
| **Ship it** | Pull request status, checks, review comments and merge from the task. A failed check can be sent to the agent |
| **Keep tasks apart** | Each task has its own worktree and ports, with the local config files you choose copied in |
| **Extend it** | MCP connectors, plugins and skills, project knowledge you can read and forget |
| **Other machines** | Run tasks on a host you set up. This is early and has not been run between two real machines |

<p align="center">
  <img src="assets/gif/ark-task.gif" alt="Describing a task and reading the result" width="900">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/shots/ark-task-dark.png">
    <img src="assets/shots/ark-task-light.png" alt="An Ark task: plan, review score and the changed lines" width="900">
  </picture>
</p>

<p align="center">
  <img src="assets/shots/ark-new-task.png" alt="Starting a task, or picking an open issue" width="900">
</p>

<p align="center">
  <img src="assets/shots/ark-editor.png" alt="The editor beside the conversation" width="900">
</p>

### Providers

| Provider | How you sign in |
|---|---|
| Claude | Subscription |
| Codex (OpenAI) | Subscription |
| Antigravity (Gemini) | Subscription. On Linux you install it yourself |
| OpenAI, Anthropic, Gemini | API key |
| Others | Custom agent over the Agent Client Protocol |

One task can mix them, for example one model building and another reviewing. **Jev**, Ark's model picker, can choose the models for you and learns from the results of your runs, or ask you first. When a provider hits its usage limit, you can have the task continue after the limit resets.

## Under the hood

```mermaid
flowchart LR
  subgraph Laptop
    App[Ararat desktop app<br/>Tauri 2 · Rust · React]
    App --> WT[(Git worktrees)]
    App --> Agents[Claude · Codex · Antigravity · API keys]
  end
  Phone[Phone web app] --> Server
  App --> Server[Your Jenesis server]
  Server --> M[Moodle]
  Server --> U[WebUntis]
  Server --> G[Gmail · Calendar · Tasks]
  Server -.optional.-> N[NotebookLM · Gemini]
```

- **Your machines.** Ark's repositories and state stay on your computer or a host you set up. Jenesis data stays on your server. The Ararat project runs no service that receives it.
- **Offline.** The laptop app shows the last loaded pages when the server is unreachable and keeps your to-do edits to send later.
- **Sandbox.** On Linux with bubblewrap, agent processes and checks have restricted file access. Their network access is not restricted, and the terminal you type in is not sandboxed.

## How it compares

Facts about other products come from their own public pages, read in December 2026. Products change quickly, so check before you decide.

### Ark and other coding tools

| Tool | What it is | Where it runs | Models | Parallel agents | Review |
|---|---|---|---|---|---|
| **Ark** | Workspace for coding agents | Linux desktop, or a host you set up | Claude, Codex, Antigravity, API keys, custom | Worktree per builder | Part of an Auto run, together with your check |
| [Claude Code](https://claude.com/product/claude-code) | Anthropic's coding agent | Terminal, desktop (macOS, Linux, Windows), IDEs, web, mobile, Slack, GitHub | Anthropic models | Several tasks at once; Projects (public beta: Pro, Max, Ultra, Team, Enterprise) | Code Review for pull requests (Team and Enterprise, GitHub) |
| [Codex CLI](https://github.com/openai/codex) | OpenAI's open-source (Apache-2.0) terminal agent | Local, plus IDE extensions and a desktop app | ChatGPT plan or API key | Not described on its page | Not described on its page |
| [Aider](https://aider.chat) | Terminal pair programmer | Local | Almost any model, including local ones | Not described | Runs linters and tests after each change |
| [Cursor](https://cursor.com) | AI coding product | Desktop, CLI, web and cloud agents | Several vendors plus its own | Parallel agents, including cloud fleets | Separate pull request review product |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Open-source (MIT), self-hosted control centre for agents | Local, VM, Docker or cloud | Any model; also drives Claude Code, Codex and others | Several conversations, optionally one container each | Not described on its page |
| [Devin](https://devin.ai) | Autonomous software engineer | Cloud, desktop and CLI | Mixes frontier models | Splits large tasks across cloud agents | Devin Review |
| [Conductor](https://www.conductor.build) | Teams of coding agents | macOS, iOS and cloud sandboxes | Claude Code, Codex, Cursor, OpenCode, Antigravity and others | Yes | Changes panel; a demo shows one model reviewing another |
| [Sculptor](https://imbue.com/sculptor/) | Imbue's app for parallel agents | Mac (Apple Silicon) and Linux | Claude Code and Codex | One container per agent | Flags merge conflicts and suggests fixes (beta) |

**Where the others are stronger:** they are more widely used and tested. Cursor is a full editor with a large product behind it, Aider and Codex CLI are light and open source, Devin and Conductor Cloud need no machine of yours, and Claude Code reaches far more places. **What Ark offers:** builder, your check and a second model's review in one local run, with the results kept next to the change.

### Jenesis and school or planning tools

| Tool | What it is | How Jenesis differs |
|---|---|---|
| [Moodle app](https://docs.moodle.org/en/Moodle_app) | Official Moodle app with offline content, notifications, quizzes, forums and grades | Jenesis puts Moodle next to your timetable, mail and calendar. It does not replace quizzes or forums |
| [Untis Mobile](https://www.untis.com/) | The app that goes with the school timetable system | Jenesis reads the same timetable and turns changes into notices on Today |
| [Motion](https://www.usemotion.com) | AI planner that schedules tasks into your calendar | Motion plans your time for you. Jenesis knows school sources and runs on your own server |
| [Notion AI](https://www.notion.com/product/ai) | Agent inside the Notion workspace | Notion is something you fill in. Jenesis collects from the accounts you already have |

**Where the others are stronger:** they work after a sign-up. Jenesis needs your own server and setup.

## What is not done

- **Windows** has not been run.
- **Linux** has been used on few machines. Expect problems on other distributions and desktops.
- **The Jenesis server is not published here**, so the Jenesis side cannot be set up from this page.
- **Not built yet:** voice, reminders and repeats on to-dos, guests and repeating appointments, help with writing mail.
- **KDE Plasma widgets** were tested on Plasma 6.6 under X11 with made-up data, not on Wayland.

## FAQ

<details><summary><b>Is Ararat open source?</b></summary>

No. This repository holds released installers, update files and this page. The source is private.
</details>

<details><summary><b>Does my data or code leave my machines?</b></summary>

Your code goes to the coding providers you sign in to. Jenesis talks to the school and Google accounts you connect, and sends text to an AI service only if you set one up. See the <a href="docs/privacy.html">privacy policy</a>.
</details>

<details><summary><b>Do I need a subscription?</b></summary>

For Ark you need one provider: a Claude, Codex or Antigravity subscription, or an OpenAI, Anthropic or Gemini API key.
</details>

<details><summary><b>Why a second model for review?</b></summary>

A model tends to approve its own mistakes. A second one reads the diff without that history. If only one model is available, Ark says so in the task.
</details>

<sub>All pictures and GIFs use made-up data and show the app's screens from the development build. Ararat is a student project.</sub>
