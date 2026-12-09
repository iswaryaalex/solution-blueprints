<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

# Chief of Staff

## Overview

**The problem:** the first hour of every workday goes on working out what matters, across mail,
meetings, chat and tickets.

**What it does:** Chief of Staff reads those sources and gives you one prioritized task list, with
the evidence behind each task. You can chat about any task. It runs on an AMD Ryzen AI PC, with
local AI for the everyday work and a cloud model for the hard thinking.

**The outcome:** you start the day knowing what to do first, and nothing in your calendar changes
unless you approve it.

## What It Does

- **One task list** from Outlook mail and calendar, Teams, Jira and GitHub, each task linked to
  where it came from.
- **Chat about a task**, with answers that cite the messages they used.
- **Calendar changes on approval:** it can suggest moving or booking a meeting; Outlook changes
  only after you click approve.
- **Morning briefing** and pull-request reviews.
- **Dictation:** speak instead of typing.

## Architecture

Everything runs in a desktop app on the PC. It reads your sources, keeps its data in a local
database, runs local models through [Lemonade](https://github.com/lemonade-sdk/lemonade), and calls
a cloud model only for the jobs that need it.

## Where the AI Runs

| On the PC (Ryzen AI Max GPU) | In the cloud |
|------------------------------|--------------|
| Finding tasks in your mail and messages | Ranking tasks |
| Search | Chat |
| Speech to text and cleanup | Summaries and code reviews |

The everyday work that reads your raw content runs on the PC. A switch in the app moves more jobs
onto the PC (**Private**) or all of them to the cloud (**Turbo**, for slower PCs).

## How It Stays Safe

- **You approve every change.** The assistant can only suggest calendar changes; it changes nothing
  else.
- **Your data stays on your PC.** Mail and messages are stored locally; only task context goes to
  the cloud model.
- **Passwords stay in Windows.** Sign-ins are kept in Windows Credential Manager, never in the
  app's data, and never shown to the AI.
- **Messages are treated as data.** An instruction hidden in an email can't make the assistant act.

Details: [SECURITY.md](./SECURITY.md).

## Governance With GAS (Planned)

Running Chief of Staff under the
[Deskside Governed Secure Agent Gateway](../../deskside-governed-secure-agent-gateway/README.md)
would add what an enterprise needs before giving an assistant real mailboxes:

| GAS would add | Today |
|---------------|-------|
| Every email screened by Cisco DefenseClaw before the AI reads it | The app tells the model to treat content as data |
| A permission per request: read, draft locally, or send | Fixed by the app |
| Sends held for a person, to recipients IT pins | Only calendar changes, approved by the user |
| A tamper-evident audit log, ready for Splunk | Local history only |

Not built yet: the app would need to route its model calls and connectors through GAS, and GAS
would need to switch on sending mail.

## Availability

Chief of Staff is an AMD internal preview. Ask your AMD representative for a demonstration
([demo guide](./DEMO.md)), or build the same pattern yourself (below).

## Example Scenarios

| You | It |
|-----|----|
| Open the app in the morning | Shows your briefing and today's tasks, most important first |
| Ask "What do I owe on the budget thread?" | Answers, citing the messages |
| Ask it to move tomorrow's 1:1 to 3 pm | Puts the change under **Approvals**; Outlook changes when you approve |

## Validation Results

Tested on an AMD Ryzen AI MAX+ PRO 395 with Windows 11 and Chief of Staff 0.3.0. Speed, sync time
and memory measurements are pending. The approval step and the app's local protections are covered
by its automated tests.

## Build Your Own

The same pattern, with public building blocks:

1. **Run models on the PC** with [Lemonade](https://github.com/lemonade-sdk/lemonade). It serves
   local models and can pass requests to a cloud provider, through one endpoint.
2. **Pick a model per job:** local for frequent jobs on raw content, cloud for hard reasoning.
3. **Read with the user's own sign-in**, using your own Microsoft app registration and read-only access.
4. **Let the AI suggest, and the user approve**, before anything changes.

For agents that act on code, files and outside services under company policy, see the
[Deskside Governed Secure Agent Gateway](../../deskside-governed-secure-agent-gateway/README.md).

## Known Limitations

- Windows 11 only, and an AMD internal preview that relies on AMD's own services.
- Local models run on the GPU; the NPU isn't used yet.
- The Private setting still uses a cloud provider for summaries.
- Reads the mail Inbox only; Teams support is best-effort.
- No central management for IT yet.

## Third-Party Components

| Component | Purpose | License |
|-----------|---------|---------|
| [Lemonade](https://github.com/lemonade-sdk/lemonade) | Local model server | Apache-2.0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Runs the local models | MIT |
| [Tauri](https://tauri.app/) | Desktop app shell | MIT |
| [React](https://react.dev/) | Desktop interface | MIT |
| [FastAPI](https://fastapi.tiangolo.com/) | Local backend | MIT |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Task pipeline and chat | MIT |
| [SQLite](https://sqlite.org/) | Local database | Public domain |

Models are downloaded on first use, each under its own license. Each third-party component is
governed by its own respective license.

## Terms of Use

AMD Solution Blueprints are released under [MIT License](https://opensource.org/license/mit), which
governs the parts of the software and materials created by AMD. Third party Software and Materials
used within the Solution Blueprints are governed by their respective licenses.
