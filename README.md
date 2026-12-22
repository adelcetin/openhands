<h1 align="center">Openhands - Open-Source AI Coding Agent on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2b8a3e?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Openhands, AI coding agent, open-source, sandboxed execution, repo-aware edits</i></p>

<p align="center"><img src="./assets/cover.png" alt="Openhands on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Download Button</h2>
​
<p align="center">
  <a href="https://adelcetin.github.io/openhands/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small logistics SaaS, two years into Openhands. The engineer uses it to automate dependency bumps, fix failing CI, and rewrite old endpoint handlers across a busy monorepo.

## Opening question

> Q: What does a typical day with Openhands actually look like?
​
Most mornings start with a queue of small chores: stale branches, flaky tests, a batch of lint failures. The engineer points Openhands at the repo, writes a short task plan, and lets the agent run each step in the sandbox. Reviewing its diffs in the built-in patch viewer takes longer than writing the prompts.

## On the workflow

> Q: How do you start a project or task in Openhands?

Point it at the local repo and let the repo-aware scan finish before typing anything. The engineer usually writes a two or three step plan first, so the agent knows the boundaries. Skipping that step is where tasks drift.

> Q: What happens in the middle of a working session?

Watch the terminal pane. When the agent's plan goes sideways, the engineer stops execution, edits the plan, and restarts from the last checkpoint. The sandbox snapshot means a bad run never touches the working tree, so experimenting is cheap.

> Q: How do you finish and deliver changes?

Everything lands as a reviewable patch. The engineer reads the diff, runs the test suite locally, then commits from the terminal or opens a PR. Openhands is good at proposing the change, but the final merge decision stays human.

## Hot takes

| Topic | Hot take |
|---|---|
| Autonomy | Overrated, keep tasks small |
| Sandboxing | Non-negotiable |
| Plan editing | Worth learning early |
| Prompt length | Shorter is better |
| Multi-step runs | Best in short bursts |

## Closing question

> Q: What would you tell someone starting with Openhands today?

Set the sandbox disk and memory limits before the first real task, not after. The engineer's habit is to cap them at half the machine and leave the defaults otherwise. It keeps long runs from eating the laptop.

## Notes

Openhands is an open-source project maintained by its community and contributors. Windows is a supported platform, and behavior may differ across releases. Refer to the official repository for licensing and trademark details.

<!-- m:0cd23e312b -->

