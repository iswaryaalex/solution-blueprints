<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

# AI Chief of Staff

Your workday, already sorted: a personal AI assistant on an AMD Ryzen AI PC that reads your mail,
meetings, chat and tickets, and tells you what to do first.

A good chief of staff reads everything that comes in, works out what needs you, briefs you each
morning, and checks with you before changing your schedule. This blueprint gives every employee one,
running on their own PC. Chief of Staff stores synced work data on the PC. Depending on the selected
profile, it sends relevant work content to the model provider for jobs such as ranking, chat and summaries.
See [Deployment and Security](DEPLOYMENT.md#what-stays-on-the-pc-and-what-leaves) for the data flow.

It is a Windows desktop app, not a server or Kubernetes deployment, built on the open-source
[Chief of Staff](https://github.com/amd/chief-of-staff) 0.3.0 preview.

## Overview

**The problem:** the first hour of every workday goes on working out what matters, spread across
mail, meetings, chat and tickets.

**What it does:** AI Chief of Staff gathers those sources into one prioritized task list, each task
backed by the messages it came from. Ask about any task in chat, get a briefing every morning, and
let it propose calendar changes that reach Outlook only after you approve them.

**The outcome:** you start the day knowing what matters most, with the evidence one click away, and
nothing in your calendar changes without you.

```mermaid
flowchart TD
    work["Outlook, Teams, Jira and GitHub"]
    context["OneNote, shared documents, local files and Hacker News"]
    subgraph pc["AMD Ryzen AI PC"]
        sync["Sync connected sources"]
        db[("Local database")]
        app["Chief of Staff · tasks, projects and chat"]
        local["Local models via Lemonade"]
        approval["Review a proposed calendar change"]
        sync --> db --> app
        app <--> local
        app --> approval
    end
    work --> sync
    context --> sync
    app <-->|Relevant context and model responses| cloud["Configured cloud model"]
    approval -->|Only when approved| calendar["Outlook calendar"]
```

## Key Capabilities

- **One task list** built from actionable work in Outlook, Teams, Jira and GitHub, with links to
  the source items. Group related tasks in a project so you can review its open follow-ups together.
  OneNote pages, shared documents and local files provide evidence for search and chat.
  A new sync never duplicates a task or overwrites your edits.
- **Chat about a task:** answers cite the messages and links they used.
- **Calendar changes on approval:** it can propose creating, changing or cancelling a meeting you
  organize; Outlook changes only after you approve that exact change.
- **Daily briefing** at 7am (Pacific time by default), and code reviews of GitHub pull requests waiting on you, shown in the app.
- **Dictation:** press Ctrl+Shift+Space and speak; speech is transcribed on the PC.
- **Project instructions:** tell the app where new tasks belong as they arrive.

## How It Works

| Step | What happens |
|------|--------------|
| 1. Sync | The app reads your sources: on first sync the last eight hours, then every 30 minutes |
| 2. Find | Local models find tasks in the new items; a model ranks them |
| 3. Brief | Each morning, a briefing of your day |
| 4. Chat | Ask about any task; answers draw on its evidence |
| 5. Approve | Proposed calendar changes wait for you under **Approvals** |

### Where the AI Runs

| On the PC (Ryzen AI Max GPU) | Cloud model |
|------------------------------|-------------|
| Finding and extracting tasks | Ranking tasks |
| Search | Chat |
| Speech to text and dictation cleanup | Summaries, code reviews, project matching |

Profiles in the app move jobs between the two: **Private** keeps every job off the public cloud,
**Balanced** is the default above, and **Turbo** sends every job to the cloud. The default models
run on the GPU; the NPU isn't used yet.

## Connectors

Everything the assistant knows comes from these sources. It only reads them, apart from calendar
changes you approve.

| Source | What it reads | How you connect | Used for |
|--------|---------------|-----------------|----------|
| Outlook mail | Inbox messages, newest first; skips drafts, automatic replies and bulk senders | Microsoft 365 work account | Tasks, chat |
| Outlook calendar | Your meetings | Microsoft 365 work account | Agenda, briefing; changes only on approval |
| Microsoft Teams | Recent messages in your active chats | Microsoft 365 work account | Tasks, chat |
| OneNote | Your notebooks | Microsoft 365 work account | Search, chat evidence |
| Shared documents | Documents others shared with you in Microsoft 365 (turn on in **Settings → Files**) | Microsoft 365 work account | Search, chat evidence |
| Local folders | Documents in folders you choose, including synced OneDrive | **Settings → Files** | Search, chat evidence |
| GitHub | Your activity in the repositories you add | Personal access token | Tasks, pull-request reviews |
| Jira | Issues you're assigned, reported or watch (up to 50 per sync) | API token | Tasks, chat |
| Hacker News | Stories on topics you choose | Nothing | The briefing's industry news |

Connect sources in onboarding, and change them later in **Settings → Onboarding**.

## Policy

The rules that govern what the assistant does, and where you set them.

| Rule | Where it's set | Default |
|------|----------------|---------|
| Calendar changes need your approval: one exact change at a time, only for meetings you organize, expiring after 24 hours | Built in | Always on |
| Where each job runs: on the PC or a cloud model | Profiles in the Demo layout's model panel, or a model per job | Balanced |
| What each source watches: repositories, topics, Jira project keys, folders | **Settings** | Mail, calendar and Teams after sign-in; the others once you add them |
| Where new tasks are filed | **Settings → Projects**: instructions in plain words | The app decides |
| When it syncs | Every 30 minutes, the briefing at 7am, or **Sync** at any time | On |
| Dictation | **Settings → Voice**: on or off, the shortcut, the speech model | Ctrl+Shift+Space |

## Getting Started

### Prerequisites

| Requirement | Notes |
|-------------|-------|
| Windows 11 PC | Built for AMD Ryzen AI PCs; tested on Ryzen AI MAX+ PRO 395 |
| About 8 GB free disk | For the local models, downloaded on first use |
| Microsoft 365 work account | For mail, calendar, Teams and OneNote |
| A key for the cloud model | For ranking, chat and summaries |

### 1. Install

Download the MSI from the [Releases](https://github.com/amd/chief-of-staff/releases) page and run it.
It installs for your Windows account, without admin rights, and includes everything the app needs.

Windows may show an unknown-publisher prompt: the preview installer isn't code-signed yet.

### 2. Connect Your Accounts

Open **Chief of Staff**. Onboarding walks through five screens, one per [connector](#connectors); you
can skip any and return from **Settings → Onboarding**. Then, in **Settings**, choose what each source
watches.

| Screen | What you provide |
|--------|------------------|
| LLM gateway | Your cloud model key |
| Microsoft | Sign in with your work account: connects mail, calendar and Teams |
| GitHub | A personal access token (optional) |
| Jira | An API token (optional) |
| Hacker News | Topics to follow (optional) |

### 3. Start the First Sync

Choose **Start first sync**. Expected:

- Tasks appear in the list on the left, most important first.
- Today's meetings appear on the right.
- The first start of the local models can take several minutes.

## Try It

Select a task, then type these in its chat.

**Understand a task**

```text
What is this waiting on?
```

```text
Summarize the source.
```

Expected: answers drawn from the task's evidence, naming the sender and thread, or links, they used.

### Follow up across Outlook, Teams and Jira

Choose a project you already follow across these sources. For example, a launch organizer emails
you asking for the presenter’s name by Thursday. Alex volunteers in the project’s Teams chat,
and the Jira issue “Confirm launch review presenter” is still **To Do**.

Sync your connected sources, select a task in the project and ask a question like this one:

```text
What do I still owe for the launch review? Show me which source supports each part of your answer.
```

In this example, you still owe the organizer a confirmed name by Thursday. Alex has volunteered,
and the confirmation task is still open. Check the deadline against the email, the offer against
the Teams message, and the status against the Jira issue. If chat cannot find one of the records,
check the source before following up.

**Plan your day**

```text
What's on my calendar today and what should I prepare?
```

Expected: today's meetings, with what each needs.

**Propose a calendar change** (use a meeting you organize)

```text
Move my next 1:1 to 3 pm tomorrow.
```

Expected: a proposed change under **Approvals**. Outlook doesn't change until you approve it there.

**Dictate**

Press **Ctrl+Shift+Space** and speak a question. Expected: the text appears in the message box,
cleaned up, for you to check and send. Nothing is sent on its own.

**See where each job runs**

Turn on **Settings → Appearance → Demo**. Expected: a model panel showing which model handles each
job; switch between **Private**, **Balanced** and **Turbo**. Demo mode shows your live data, so check
the screen before sharing it.

## Clean Up

Uninstall from **Settings → Apps** in Windows. Your data and sign-ins are kept unless you run the MSI
again, choose **Remove**, and tick **Clear existing app data and settings**.

## Model Compatibility

| Job | Default model | Runs on |
|-----|---------------|---------|
| Finding and extracting tasks | Qwen3-8B | Ryzen AI Max GPU, through Lemonade |
| Dictation cleanup | Qwen3-4B-Instruct | Ryzen AI Max GPU |
| Speech to text | Whisper Base | Ryzen AI Max GPU |
| Search | nomic-embed-text | Ryzen AI Max GPU |
| Ranking, chat, summaries, code reviews | Cloud model | Cloud provider |

## Governance With GAS (Planned)

Running Chief of Staff under AMD GAS, the governed agentic stack, would add what an enterprise needs
before giving an assistant real mailboxes:

| GAS would add | Today |
|---------------|-------|
| Every email screened by Cisco DefenseClaw before the AI reads it | Content is passed to the model as data |
| A permission per request: read, draft locally, or send | Fixed by the app |
| Sends held for a person, to recipients IT pins | Only calendar changes, approved by the user |
| A tamper-evident audit log, ready for Splunk | Local history only |

Not built yet.

## Deployment and Security

What stays on the PC and what leaves, the controls, credentials, rollout and removal, and known gaps:
[DEPLOYMENT.md](./DEPLOYMENT.md).

## Known Limitations

- Windows 11 only.
- Mail is read from the Inbox only; Teams support is best-effort.
- The installer isn't code-signed yet.
- No central management; each PC is set up by its user.

## Third-Party Components

| Component | Purpose | License |
|-----------|---------|---------|
| [Lemonade](https://github.com/lemonade-sdk/lemonade) | Local model server | Apache-2.0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Runs the local models (downloaded on first use) | MIT |
| [Tauri](https://tauri.app/) | Desktop app shell | Apache-2.0 OR MIT |
| [React](https://react.dev/) | Desktop interface | MIT |
| [FastAPI](https://fastapi.tiangolo.com/) | Local backend | MIT |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Task pipeline and chat | MIT |
| [SQLite](https://sqlite.org/) | Local database | Public domain |

Models are downloaded on first use, each under its own license. The app's
[third-party notices](https://github.com/amd/chief-of-staff/blob/main/THIRD_PARTY_NOTICES.html) list
every component. Each third-party component is governed by its own respective license.

## Terms of Use

AMD Solution Blueprints are released under [MIT License](https://opensource.org/license/mit), which
governs the parts of the software and materials created by AMD. Third party Software and Materials
used within the Solution Blueprints are governed by their respective licenses.
