<div align="center">

![OpenCognit: The ADE for your coding agents.](docs/img/banner.jpg)

# OpenCognit

**The ADE for your coding agents.**

Run Claude Code, Codex, Gemini, Kimi and more side by side, as conversations or in real terminals. Let one of them orchestrate the others, and have every result checked before it reaches your project. Locally, with the subscriptions you already have.

[![Latest release](https://img.shields.io/github/v/release/OpenCognitOS/opencognit-releases?color=d8b46a&label=release)](https://github.com/OpenCognitOS/opencognit-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopencognit.com%2Fstats.json&query=%24.downloads&label=downloads&color=d8b46a)](https://github.com/OpenCognitOS/opencognit-releases/releases)
[![Stars](https://img.shields.io/github/stars/OpenCognit/OpenCognit?color=d8b46a)](https://github.com/OpenCognit/OpenCognit/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/tETGphzjwF)
[![Website](https://img.shields.io/badge/website-opencognit.com-d8b46a)](https://opencognit.com)

**[⬇ Download for Linux](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-x86_64.AppImage)** · **[⬇ Download for Windows](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-windows-setup.exe)** · [.deb](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-amd64.deb) · [All releases](https://github.com/OpenCognitOS/opencognit-releases/releases) · [Deutsch](README.de.md)

**macOS** (Apple Silicon, beta) — in Terminal: `curl -fsSL https://opencognit.com/mac.sh | sh`

⭐ **Like it? [Star OpenCognit on GitHub](https://github.com/OpenCognit/OpenCognit)** — it helps others find it.


</div>

![Grid of agent sessions](docs/img/grid.jpg)

> **This repository used to host the open-source OpenCognit agent platform.** That project is discontinued. Its code stays available under the MIT license in the [`legacy`](../../tree/legacy) branch. OpenCognit continues as the desktop app described here, which is a commercial product and not open source. This repository is now its public home: releases, issues, and discussion.

## What it does

- **Many agents, one place.** Real PTY sessions for each CLI, in a focus view or a grid. Several logins per CLI (work and private) stay separate.
- **Proof instead of claims.** Below an answer you read what the tests and commands really showed, and what is still open. It comes from their output, not from what the agent says.
- **Conversations you can steer.** Change an earlier message and go on from there, queue the next one while the agent works, and see everything it has read, changed and run. Commands, links, files and the sign-in of a CLI work right in the chat.
- **An orchestrator that hands out work.** One agent starts others, gives each a numbered task and its own set of files, and is told when they report back. Agents cannot write outside their files, and two open tasks cannot overlap.
- **A task board that works on its own.** The autopilot does the cards you choose, at night too, within the limits you set. Only what passes your tests comes into the project, and nothing is committed.
- **Guardrails before anything runs.** Every shell command an agent wants to run is checked against your rules: block, ask you, or warn. Commits are scanned for secrets first.
- **See what is happening.** A live graph shows which agent reads or changes which file and warns when two work in the same place.
- **Agents that learn.** When something costs an agent several tries, it proposes a lesson. Accept it, and every new agent knows it from the start, whatever the CLI.
- **Work that survives.** Sessions resume after a restart, checkpoints let you jump back, scheduled and overnight tasks run in their own worktree and leave a report.
- **Your usage, added up.** Tokens of all CLIs from their local logs, per day, model and project.


## One harness for every agent

![Harness: what flows into every agent, graded A to D](docs/img/harness.jpg)

Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same `AGENTS.md`, the same MCP servers and the same guardrails for every agent — and a **grade from A to D** that tells you when something is off: an `AGENTS.md` that's too large, references to files that no longer exist, a tool missing in one CLI, outdated decisions in the project memory. One click hands the cleanup to an agent.

## A look inside

![A conversation](docs/img/chat.jpg)

A conversation: what is proven stands below the answer, with the files that changed.

![Guardrails](docs/img/guardrails.jpg)

Guardrails: a push waits for your approval, or is decided right away in autonomous mode.

![The orchestrator hands out tasks and reports back what is done, what failed and what needs your decision](docs/img/orchestrator.jpg)

The orchestrator hands out tasks and reports back what is done, what failed and what needs your decision.

![The task board, live](docs/img/live-board.jpg)

The task board, live: the autopilot does the cards you choose, each in its own copy of the project, and checks them with your tests. You accept what is finished.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/start.jpg" alt="Start" /><br /><b>Start</b><br />Open a project and put your team together, or describe a goal and leave the team to the orchestrator.</td>
    <td width="50%" valign="top"><img src="docs/img/preview.jpg" alt="Live preview" /><br /><b>Live preview</b><br />The result right next to your agents.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/architecture.jpg" alt="Architecture" /><br /><b>Architecture</b><br />Your modules as a map, read from the real imports, with the agents where they work.</td>
    <td width="50%" valign="top"><img src="docs/img/neurons.jpg" alt="Neurons" /><br /><b>Neurons</b><br />Your code as a map. Reads and edits run as pulses, and you see two agents on the same file before it becomes a conflict.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/usage.jpg" alt="Usage" /><br /><b>Usage</b><br />Tokens of every CLI from their local logs, with the API value.</td>
    <td width="50%" valign="top"><img src="docs/img/editor.jpg" alt="Editor" /><br /><b>Editor</b><br />Your files, the changes of the agents and Git, without leaving the window.</td>
  </tr>
</table>

A deeper graph of functions and calls comes from the open-source [Graphify](https://github.com/Graphify-Labs/graphify), built locally.

## Privacy

OpenCognit runs on your machine and uses the subscriptions you already have with each CLI vendor. It has no server of ours in the loop and sends no telemetry. The event log stays in a local database; full terminal output is never stored in it. The app itself only goes online for a short, documented list of things: the update check, a package-name lookup on npm/PyPI before an agent installs something, and features you switch on yourself. The [full list](https://opencognit.com/docs/en/security) says when, where and what, so you can check it with a firewall such as OpenSnitch or Portmaster.

## Price

- **Free:** up to 4 agents at the same time and 2 projects.
- **Pro:** €49 / $49 once, no limits, with twelve months of updates. No subscription: your version keeps working for good, and another twelve months cost $29 if you want them. The licence is checked offline.

## Install

Download the installer for your system from the [latest release](https://github.com/OpenCognitOS/opencognit-releases/releases/latest):

| System | File |
|---|---|
| Linux | `OpenCognit-linux-x86_64.AppImage` or `OpenCognit-linux-amd64.deb` |
| Windows | `OpenCognit-windows-setup.exe` |
| macOS (Apple Silicon, beta) | in Terminal: `curl -fsSL https://opencognit.com/mac.sh \| sh` |

You need at least one of the supported CLIs. The setup finds the ones you have and installs others with a click. Windows may warn about an unknown publisher, because the installer does not carry a purchased certificate yet: “More info”, then “Run anyway”.

## Questions and problems

- **Something broken?** [Open an issue](../../issues/new/choose).
- **An idea or a question?** Use [Discussions](../../discussions) or join the [Discord](https://discord.gg/tETGphzjwF).

## Licence

OpenCognit Desktop is proprietary software, © OpenCognit. The former open-source project in the `legacy` branch remains under the MIT license.
