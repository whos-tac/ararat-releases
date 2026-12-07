<p align="center">
  <img src="assets/icon.png" width="96" alt="Ark icon">
</p>

<h1 align="center">Ark</h1>

<p align="center">
  <b>A local workspace where coding agents build, review and verify your changes, each in its own lane.</b>
</p>

<p align="center">
  <a href="https://github.com/whos-tac/ararat-releases/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/whos-tac/ararat-releases?include_prereleases&label=download&color=7c6bb0"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011%20x64-555">
  <img alt="Signed updates" src="https://img.shields.io/badge/updates-signed-2e7d32">
</p>

<p align="center">
  <img src="assets/ark-workspace-light.png" alt="Ark workspace: the lead agent's conversation beside the Diff island" width="860">
</p>

## Download

Get the latest installer, **`Ark_<version>_x64-setup.exe`**, from the
[Releases page](https://github.com/whos-tac/ararat-releases/releases) and run it.

- **Preview** releases are marked *Pre-release*. They come from the development branch and get new features first.
- Ark checks this page for updates. Every update is signed, and Ark refuses one that isn't.
- To check a download, compare its SHA-256 with the `SHA256SUMS` file attached to the release.

## What Ark does

- **Agents with roles.** Each task has a lead, a builder, a reviewer and a verifier. The reviewer is independent of the builder, and checks are kept as evidence tied to the exact change they ran on.
- **Parallel runs.** Several planners and builders can work on one task at once, each in its own Git worktree. When they finish, Ark merges their work and keeps any conflicts for you to resolve.
- **Your providers.** Works with Claude, Codex and Antigravity subscriptions over the Agent Client Protocol, with OpenAI, Anthropic and Gemini API keys, and with your own custom agents.
- **You stay in control.** Permission modes from step-by-step approval to Turbo. File saves are verified, and on Linux hosts agents run inside a contained sandbox.
- **Remote hosts.** Run plan steps on another machine, such as a home server, and follow them from the status bar.
- **A real editor.** IDE mode has an editor, find and replace, quick open and find in files, all on the same workspace the agents use.

<p align="center">
  <img src="assets/ark-files-changed-dark.png" alt="Files island listing a task's changed files" width="420">
  <img src="assets/ark-ide-editor-dark.png" alt="IDE mode with the editor and Find in Files" width="420">
</p>

## Requirements

- Windows 11, 64-bit
- At least one agent provider: a Claude, Codex or Antigravity subscription, or an OpenAI, Anthropic or Gemini API key

A Linux desktop build is planned.

## About this repository

This repository only holds the released installers and update files. Ark's source code is private.

Ark is part of **Ararat**, a project at HTL BULME (AURO project work).

<sub>Screenshots use labelled sample data, not real accounts or files.</sub>
